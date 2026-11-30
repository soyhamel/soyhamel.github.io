---
layout: single
title: Servidor - Chat con Sockets
excerpt: "Documentación del servidor del programa de chat desarrollado con sockets."
date: 2026-11-29
classes: wide
categories:
  - python
  - sockets
  - chat
  - cifrado
tags:
  - python
  - socket
  - threading
  - base64
  - tcp
  - chacha20
  - x25519
  - hkdf
---


El servidor es el programa encargado de gestionar las conexiones de los usuarios, administrar la comunicación entre ellos y controlar el intercambio de mensajes dentro del sistema de chat.

[**→ Ver documentación y código del cliente**]({% post_url 2026-11-29-chat-cliente %})

[**→ Ver proyecto completo en GitHub**](https://github.com/soyhamel/chat-consola)

## Sección 1. Importación de módulos y almacenamiento de información

**Código:**

```python
import socket, threading, random
from pathlib import Path
import base64

lock_usuarios = threading.Lock()

clientes = []
BASE_DIR = Path(__file__).resolve().parent

RUTA_USUARIOS = BASE_DIR / 'usuarios' / 'users.txt'
RUTA_CREAR_FILE = BASE_DIR / 'usuarios'

claves_usuarios = {}
usuario_admin = None
usuarios_conectados = {}
```

Utilizamos `socket` para establecer conexiones TCP; `threading` para atender varios clientes simultáneamente; `random` para seleccionar un nuevo administrador; `pathlib` para gestionar las rutas de los archivos; y `base64` para codificar y decodificar las claves públicas.

La variable `lock_usuarios` controla el acceso simultáneo al registro. `clientes` almacena los sockets conectados.

`BASE_DIR` obtiene la ruta de la carpeta donde se encuentra `server.py`. A partir de ella creamos las rutas `RUTA_USUARIOS` y `RUTA_CREAR_FILE`.

Por último, `claves_usuarios` almacena las claves públicas, `usuario_admin` guarda el administrador actual y `usuarios_conectados` relaciona los sockets con sus respectivos usuarios.

## Sección 2. Preparación del archivo de usuarios

**Código:**

```python
with open(RUTA_USUARIOS, 'w') as archivo:    archivo.write('')
```

Aquí abrimos `users.txt` en modo `'w'` para vaciar su contenido cada vez que se inicia el servidor. Esto permite comenzar una nueva sesión y que los usuarios tengan que registrarse nuevamente. Si el archivo no existe, Python intenta crearlo.

## Sección 3. Eliminación de usuarios

**Código:**

```python
def eliminar_usuario(nombre_usuario):
    with lock_usuarios:
        with open(RUTA_USUARIOS, 'r', encoding='utf-8') as archivo:
            usuarios = archivo.readlines()

        with open(RUTA_USUARIOS, 'w', encoding='utf-8') as archivo:
            for usuario in usuarios:
                if usuario.split(':', 1)[1].strip() != nombre_usuario.strip():
                    archivo.write(usuario)
```

Esta función lee los usuarios almacenados en `users.txt` y comprueba sus nombres. Luego vuelve a abrir el archivo en modo escritura y guarda todos los registros excepto el del usuario que se desconectó.

Utilizamos `lock_usuarios` para evitar que otro hilo modifique el registro al mismo tiempo.

## Sección 4. Selección de un nuevo administrador

**Código:**

```python
def elegir_admin():
    global usuario_admin

    if usuarios_conectados:
        nuevo_admin = random.choice(list(usuarios_conectados.values()))

        usuario_admin = nuevo_admin

        for cliente in clientes.copy():
            try:
                cliente.sendall(
                    f'ADMiN:{usuario_admin}\n'.encode('utf-8')
                )
            except OSError:
                print('No se pudo notificar el nuevo administrador.')

    else:
        usuario_admin = None
```

Esta función comprueba si quedan usuarios conectados. Si hay usuarios, utiliza `random.choice()` para seleccionar uno aleatoriamente y lo establece como administrador.

Luego envía su nombre a todos los clientes mediante el indicador `ADMiN:`. Si no queda ningún usuario conectado, `usuario_admin` vuelve a ser `None`.

## Sección 5. Recepción de mensajes completos

**Código:**

```python
def recibir_lineas(cliente):
    buffer = b''

    while True:
        datos = cliente.recv(1024)

        if not datos:
            return

        buffer += datos

        while b'\n' in buffer:
            linea, buffer = buffer.split(b'\n', 1)

            if linea:
                yield linea.decode('utf-8')
```

Esta función recibe los datos enviados por un cliente en bloques de hasta 1024 bytes y los almacena temporalmente en `buffer`.

Utilizamos el salto de línea (`\n`) para identificar cuándo termina cada mensaje. Cuando encuentra uno, separa el mensaje completo y lo convierte a texto mediante `decode()`.

`yield` permite entregar cada mensaje a la función que está utilizando `recibir_lineas()`, sin necesidad de almacenar todos los mensajes en una lista.

## Sección 6. Gestión de conexiones e identificación de usuarios

**Código:**

```python
def conexion(cliente_actual, direccion):
    nombre_usuario = ''
    print(f'Cliente conectado: {direccion[0]}')
    clientes.append(cliente_actual)

    with open(RUTA_USUARIOS, 'r', encoding='utf-8') as archivo:
        for linea in archivo:
            c_actual, nombres = linea.split(':', 1)

            if c_actual == str(cliente_actual):
                nombre_usuario = nombres
                break

    usuarios_conectados[cliente_actual] = nombre_usuario.strip()
    cantidad = len(usuarios_conectados)
    cliente_actual.sendall(f'cAntIdAd:{cantidad}\n'.encode('utf-8'))
```

Esta función agrega el socket del cliente a la lista `clientes` y busca en `users.txt` el registro que corresponde a ese socket. Cuando encuentra una coincidencia, obtiene su nombre y lo almacena en `nombre_usuario`.

Luego guarda la relación entre el socket y el nombre en `usuarios_conectados`, calcula la cantidad de usuarios conectados y envía ese dato al cliente mediante `cAntIdAd:`.

## Sección 7. Envío de información y claves públicas

**Código:**

```python
cliente_actual.sendall(
    f'ADMiN:{usuario_admin}\n'.encode('utf-8')
)

for nombre, clave in claves_usuarios.items():
    if nombre != nombre_usuario.strip():
        clave_b64 = base64.b64encode(clave).decode('ascii')
        cliente_actual.sendall(
            f'PUBLIC_KEY:{nombre}:{clave_b64}\n'.encode('utf-8')
        )

clave_nueva = claves_usuarios[nombre_usuario.strip()]
clave_b64 = base64.b64encode(clave_nueva).decode('ascii')

for cliente in clientes.copy():
    if cliente is cliente_actual:
        continue

    try:
        cliente.sendall(
            f'PUBLIC_KEY:{nombre_usuario.strip()}:{clave_b64}\n'.encode('utf-8')
        )
    except OSError:
        print('No se pudo enviar la clave publica')
```

Primero informa al nuevo cliente quién es el administrador actual. Después le envía las claves públicas de los demás usuarios conectados.

También comparte la clave pública del nuevo cliente con los usuarios que ya estaban conectados. Para esto utiliza `base64.b64encode()`, que convierte los datos binarios de la clave en texto para poder transmitirlos.

## Sección 8. Distribución de la clave grupal

**Código:**

```python
if mensaje_cliente.startswith('KEY_PACKAGE:'):
    try:
        _, destinatario, nonce_b64, clave_b64 = mensaje_cliente.split(':', 3)

    except ValueError:
        print('PAQUETE DE CLAVE GRUPAL INVALIDO')
        continue

    if usuarios_conectados.get(cliente_actual) != usuario_admin:
        print('UN USUARIO QUE NO ES ADMIN INTENTO DISTRIBUIR UNA CLAVE')
        continue

    cliente_destino = None

    for socket_cliente, nombre in usuarios_conectados.items():
        if nombre == destinatario:
            cliente_destino = socket_cliente
            break

    if cliente_destino is None:
        print(f'EL CLIENTE DESTINATARIO {destinatario} NO ESTA CONECTADO')
        continue

    try:
        cliente_destino.sendall(
            (mensaje_cliente + '\n').encode('utf-8')
        )

        print(f'PAQUETE DE CLAVE GRUPAL ENVIADO A {destinatario}')

    except OSError:
        print(f'NO SE PUDO ENTREGAR LA CLAVE GRUPAL A {destinatario}')

    continue
```

Cuando recibe un mensaje que comienza con `KEY_PACKAGE:`, separa la información del destinatario, el nonce y la clave protegida.

Luego comprueba que el usuario que envía el paquete sea el administrador actual. Si cumple esta condición, busca el socket del destinatario y reenvía el paquete. El servidor no descifra la clave grupal, solamente la recibe y la entrega al cliente correspondiente.

## Sección 9. Distribución de mensajes y desconexiones

**Código:**

```python
if mensaje_cliente == 'exit':
    break

if len(clientes) == 1:
    cliente_actual.sendall('AVISO:1\n'.encode('utf-8'))

else:
    for cliente in clientes.copy():
        if cliente is cliente_actual:
            continue

        try:
            paquete = f'{nombre_usuario.strip()}:{mensaje_cliente}\n'.encode('utf-8')
            cliente.sendall(paquete)
            print(repr(paquete))

        except OSError:
            print('socket de un cliente desconectado')

            if cliente in clientes:
                clientes.remove(cliente)

            cliente.close()
```

Primero comprueba si el mensaje recibido es `exit`; si lo es, sale del bucle de recepción. Si solo hay un cliente conectado, le envía un aviso indicando que no hay otros usuarios.

Si hay más clientes, recorre la lista y envía el mensaje a todos, excepto al usuario que lo envió. También agrega el nombre del emisor antes del contenido del mensaje.

Si ocurre un error al enviar los datos, elimina el socket desconectado de la lista y lo cierra.

## Sección 10. Manejo de excepciones y limpieza de conexiones

**Código:**

```python
except ConnectionAbortedError:
    print(f'Cliente desconectado: {direccion[0]}')
    clientes.remove(cliente_actual)
    cliente_actual.close()

except ConnectionResetError:
    print(f'Cliente desconectado: {direccion[0]}')
    clientes.remove(cliente_actual)
    cliente_actual.close()

finally:
    if cliente_actual in clientes:
        clientes.remove(cliente_actual)

    usuarios_conectados.pop(cliente_actual, None)
    cantidad = len(usuarios_conectados)

    for cliente in clientes.copy():
        try:
            cliente.sendall(
                f'USER_LEFT:{nombre_usuario.strip()}\n'.encode('utf-8')
            )
            cliente.sendall(f'cAntIdAd:{cantidad}\n'.encode('utf-8'))
        except OSError:
            print('No se pudo notificar la desconexión.')

    eliminar_usuario(nombre_usuario)
    cliente_actual.close()

    if nombre_usuario.strip() == usuario_admin:
        elegir_admin()

    del claves_usuarios[nombre_usuario.strip()]
```

Aquí manejamos las excepciones que pueden producirse cuando un cliente pierde la conexión. En ambos casos se elimina su socket de la lista y se cierra.

El bloque `finally` ejecuta la limpieza de la conexión: elimina al usuario de los diccionarios, actualiza la cantidad de conectados y notifica a los demás mediante `USER_LEFT:`. También elimina su registro de `users.txt` y su clave pública.

Por último, si el usuario desconectado era el administrador, se selecciona uno nuevo mediante `elegir_admin()`.

## Sección 11. Registro de usuarios y almacenamiento de claves públicas

**Código:**

```python
def crear_user(cliente_actual):
    global usuario_admin
    usuarios_encontrados = ''
    lista_nombres = []
    nombre = ''

    try:
        while True:
            try:
                datos = cliente_actual.recv(1024)

                if not datos:
                    cliente_actual.close()
                    return False

                usuario_registrado = datos.decode('utf-8').strip()

            except OSError:
                cliente_actual.close()
                return False

            with lock_usuarios:
                with open(RUTA_USUARIOS, 'r', encoding='utf-8') as usuarios:
                    usuarios_encontrados = usuarios.read()

                lista_nombres = []

                for usuario in usuarios_encontrados.splitlines():
                    _, nombre = usuario.split(':', 1)
                    lista_nombres.append(nombre)

                if usuario_registrado not in lista_nombres:
                    if usuario_admin is None:
                        usuario_admin = usuario_registrado

                    with open(RUTA_USUARIOS, 'a', encoding='utf-8') as archivo:
                        archivo.write(f'{cliente_actual}:{usuario_registrado}\n')

                    cliente_actual.sendall(b'ok')

                    datos = cliente_actual.recv(1024).decode('utf-8')

                    clave_b64, nombre = datos.split(':', 1)
                    nombre = nombre.strip()

                    clave_publica = base64.b64decode(clave_b64, validate=True)

                    claves_usuarios[nombre] = clave_publica
                    print(claves_usuarios)

                    return True

                else:
                    cliente_actual.sendall(b'nofound')
                    print('El nombre de usuario ya existe, vuelva a intentar.')

    except FileNotFoundError:
        RUTA_CREAR_FILE.mkdir(exist_ok=True)
        (RUTA_CREAR_FILE / 'users.txt').touch(exist_ok=True)

        cliente_actual.sendall('AVISO:2\n'.encode('utf-8'))
        return False
```

Esta función recibe el nombre elegido por el cliente y lee `users.txt` para recuperar los nombres que ya están registrados. Los almacena en `lista_nombres` y comprueba que el nuevo nombre no esté repetido.

Si está disponible, lo guarda junto con su socket. Si es el primer usuario, también lo establece como administrador. Después envía `ok` al cliente y recibe su clave pública codificada en Base64 para almacenarla en `claves_usuarios`.

Si el nombre ya existe, envía `nofound` para solicitar otro. Si el archivo no existe, crea la carpeta y el archivo, notifica el error y finaliza el registro.

## Sección 12. Creación e inicio del servidor

**Código:**

```python
server = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

server.bind(('0.0.0.0', 50324))
server.listen()


def funciones_hilo(cliente_actual, direccion):
    if not crear_user(cliente_actual):
        return

    conexion(cliente_actual, direccion)


while True:
    print('Esperando conexion')

    cliente_actual, direccion = server.accept()

    hilo = threading.Thread(
        target=funciones_hilo,
        args=(cliente_actual, direccion)
    )

    hilo.start()
```

Primero creamos el socket utilizando IPv4 (`AF_INET`) y TCP (`SOCK_STREAM`). Con `bind()` asociamos el servidor a todas las interfaces de red mediante `0.0.0.0` y al puerto `50324`. Luego `listen()` permite recibir conexiones entrantes.

La función `funciones_hilo()` ejecuta el registro del usuario y, si se completa correctamente, inicia la gestión de su conexión.

Por último, el bucle `while` mantiene el servidor activo. `accept()` espera nuevas conexiones y, cuando recibe una, crea un hilo independiente para atender a ese cliente sin bloquear las demás conexiones.
