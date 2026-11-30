---
layout: single
title: Cliente - Chat con Sockets
excerpt: "Documentación del cliente del programa de chat desarrollado con sockets."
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
  - prompt-toolkit
---

El cliente es el programa encargado de conectarse al servidor para establecer la comunicación con él y poder intercambiar mensajes con los demás usuarios. En esta documentación se explica su funcionamiento, desde el establecimiento de la conexión y el registro del usuario hasta el intercambio de claves y el cifrado de los mensajes.

Para comprender la parte encargada de gestionar las conexiones, los usuarios y la distribución de los mensajes, puedes consultar la documentación del servidor:

[→ Ver documentación y código del servidor]({% post_url 2026-11-29-chat-server %})

[**→ Ver proyecto completo en GitHub**](https://github.com/soyhamel/chat-consola)

## Sección 1. Importación de módulos y almacenamiento de información

**Código:**

```python
import socket, threading, sys, re, base64, secrets, os
from prompt_toolkit import PromptSession
from prompt_toolkit.patch_stdout import patch_stdout
from cryptography.hazmat.primitives.asymmetric import x25519
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

clave_privada = x25519.X25519PrivateKey.generate()
clave_publica = clave_privada.public_key()

claves_publicas = {}
usuario_admin = None
clave_grupal = None
cantidad = 0
```

Utilizamos `socket` para establecer la conexión con el servidor; `threading` para ejecutar tareas simultáneamente; `sys` para recibir argumentos desde la terminal; `re` para validar la dirección IP; `base64` para codificar y decodificar datos; `secrets` para generar valores aleatorios seguros; y `os` para gestionar el cierre del programa.

También utilizamos `prompt_toolkit` para mejorar la interfaz de consola y `cryptography` para realizar el intercambio de claves y cifrar los mensajes.

Por último, generamos un par de claves X25519: `clave_privada` y `clave_publica`. También declaramos las variables que almacenarán las claves públicas de los demás usuarios, el administrador, la clave grupal y la cantidad de usuarios conectados.

## Sección 2. Creación del socket y validación de la dirección IP

**Código:**

```python
cliente = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

cliente.settimeout(4)

if len(sys.argv) != 2:
    print('Uso incorrecto.')
    print(f'Ejemplo: python {sys.argv[0]} 192.168.1.10')
    sys.exit(1)

ip_server = sys.argv[1]

n = re.search(r'(\b25[0-5]|\b2[0-4][0-9]|\b[01]?[0-9][0-9]?)(\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)){3}', ip_server)

if not n:
    print('IP incorrecta, vuelva a intentar.')
    sys.exit()
```

Primero creamos el socket utilizando IPv4 y TCP. Con `settimeout(4)` establecemos un tiempo máximo de espera de cuatro segundos para las operaciones del socket.

Luego utilizamos `sys.argv` para recibir la dirección IP desde la terminal. Con `re.search()` comprobamos que tenga el formato de una dirección IPv4 válida. Si no se proporciona una dirección o el formato no coincide, el programa muestra un mensaje y finaliza.

## Sección 3. Derivación e intercambio de claves

**Código:**

```python
def derivar_clave(secreto_compartido):
    clave = HKDF(
        algorithm=hashes.SHA256(),
        length=32,
        salt=None,
        info=b'chat-consola-clave-grupal-v1'
    ).derive(secreto_compartido)

    return clave


def obtener_clave_cifrado(clave_publica_otro_usuario):
    secreto_compartido = clave_privada.exchange(clave_publica_otro_usuario)

    clave_cifrado = derivar_clave(secreto_compartido)

    return clave_cifrado
```

La función `obtener_clave_cifrado()` utiliza X25519 para realizar un intercambio entre la clave privada del cliente y la clave pública del otro usuario. Como resultado se obtiene un secreto compartido.

Luego, mediante `derivar_clave()`, utilizamos HKDF con SHA-256 para transformar ese secreto en una clave de 32 bytes que podremos utilizar para cifrar información.

## Sección 4. Cifrado y descifrado de la clave grupal

**Código:**

```python
def cifrar_clave_grupal(clave_cifrada, clave_grupal):
    nonce = secrets.token_bytes(12)

    cifrado = ChaCha20Poly1305(clave_cifrada)

    clave_protegida = cifrado.encrypt(
        nonce,
        clave_grupal,
        None
    )

    return nonce, clave_protegida


def descifrar_clave_grupal(clave_cifrada, nonce, clave_protegida):
    cifrado = ChaCha20Poly1305(clave_cifrada)

    clave_grupal = cifrado.decrypt(
        nonce,
        clave_protegida,
        None
    )

    return clave_grupal
```

Utilizamos `ChaCha20Poly1305` para cifrar la clave grupal con la clave de cifrado obtenida mediante X25519 y HKDF.

Primero generamos un `nonce` aleatorio de 12 bytes y lo utilizamos junto con la clave para cifrar la información. Para recuperarla, utilizamos la función `decrypt()` con los mismos datos.

## Sección 5. Envío de la clave grupal

**Código:**

```python
def enviar_clave_grupal(destinatario, clave_publica_destinatario):
    if clave_grupal is None:
        return

    clave_cifrado = obtener_clave_cifrado(clave_publica_destinatario)

    nonce, clave_protegida = cifrar_clave_grupal(clave_cifrado, clave_grupal)

    nonce_b64 = base64.b64encode(nonce).decode('ascii')
    clave_protegida_b64 = base64.b64encode(clave_protegida).decode('ascii')

    paquete = f'KEY_PACKAGE:{destinatario}:{nonce_b64}:{clave_protegida_b64}\n'

    cliente.sendall(paquete.encode('utf-8'))
```

Esta función comprueba que exista una clave grupal. Luego obtiene una clave de cifrado compartida con el destinatario y utiliza esa clave para proteger la clave grupal.

Después codifica el nonce y la clave protegida mediante Base64 y prepara un paquete identificado como `KEY_PACKAGE:`. Finalmente, lo envía al servidor para que este lo reenvíe al usuario correspondiente.

## Sección 6. Cifrado y descifrado de mensajes

**Código:**

```python
def encriptar_mensaje(clave_grupal, mensaje):
    cifrado = ChaCha20Poly1305(clave_grupal)

    nonce = secrets.token_bytes(12)

    mensaje = mensaje.encode('utf-8')

    mensaje_cifrado = cifrado.encrypt(nonce, mensaje, None)

    mensaje_cifrado_b64 = base64.b64encode(mensaje_cifrado).decode('ascii')
    nonce_b64 = base64.b64encode(nonce).decode('ascii')

    return nonce_b64, mensaje_cifrado_b64
```

Esta función utiliza la clave grupal para cifrar los mensajes mediante `ChaCha20-Poly1305`. Primero genera un nonce aleatorio y convierte el mensaje a bytes utilizando `encode()`.

Luego cifra el contenido y codifica tanto el mensaje cifrado como el nonce mediante Base64. Finalmente, devuelve ambos valores para que puedan enviarse al servidor.

**Código:**

```python
def desencriptar_mensaje(mensaje, clave_grupal):
    global nombre_emisor
    nombre_emisor, nonce_b64, mensaje_cifrado_b64 = mensaje.split(':', 2)

    nonce = base64.b64decode(nonce_b64, validate=True)
    mensaje_cifrado = base64.b64decode(mensaje_cifrado_b64, validate=True)

    descifrado = ChaCha20Poly1305(clave_grupal)

    mensaje_mostrar = descifrado.decrypt(nonce, mensaje_cifrado, None)

    msj = f'{nombre_emisor}: {mensaje_mostrar.decode('utf-8')}'

    return msj
```

Esta función separa el nombre del emisor, el nonce y el mensaje cifrado. Luego decodifica los datos Base64 y utiliza `ChaCha20Poly1305` junto con la clave grupal para recuperar el mensaje original.

Por último, convierte el contenido a texto y agrega el nombre del usuario que lo envió.

## Sección 7. Recepción y procesamiento de mensajes

**Código:**

```python
def recibir_mensaje():
    global usuario_admin, clave_grupal
    buffer = b''

    while True:
        try:
            datos = cliente.recv(1024)

            if not datos:
                break

            buffer += datos

            while b'\n' in buffer:
                respuesta, buffer = buffer.split(b'\n', 1)

                if not respuesta:
                    continue

                mensaje = respuesta.decode('utf-8')
```

Esta función se ejecuta continuamente para recibir los datos del servidor en bloques de hasta 1024 bytes. Utilizamos `buffer` para acumular los datos y el salto de línea para identificar cuándo termina cada mensaje.

Una vez separado el mensaje completo, lo convertimos a texto mediante `decode('utf-8')` para poder identificar qué tipo de información recibimos.

### 7.1. Recepción de claves públicas

**Código:**

```python
if mensaje.startswith('PUBLIC_KEY:'):
    _, nombre, clave_b64 = mensaje.split(':', 2)

    clave_bytes = base64.b64decode(clave_b64, validate=True)

    claves_publicas[nombre] = (
        x25519.X25519PublicKey.from_public_bytes(clave_bytes)
    )

    if usuario_admin == nombre_usuario and clave_grupal is not None:
        enviar_clave_grupal(nombre, claves_publicas[nombre])

    continue
```

Comprueba si el mensaje comienza con `PUBLIC_KEY:`. Luego separa el nombre del usuario y su clave pública, decodifica la clave mediante Base64 y la convierte nuevamente al formato X25519.

Después la almacena en `claves_publicas`. Si el cliente es el administrador y ya tiene una clave grupal, se la envía al nuevo usuario.

### 7.2. Recepción de avisos y cantidad de usuarios

**Código:**

```python
if mensaje.startswith('AVISO:'):
    _, codigo = mensaje.split(':', 1)

    if codigo == '1':
        print('No hay usuarios conectados actualmente, intentelo mas tarde')
    elif codigo == '2':
        print('ERROR: No se pudo agg el nombre. Vuelva a intentarlo')

    continue


if mensaje.startswith('cAntIdAd:'):
    global cantidad

    _, cantidad = mensaje.split(':', 1)

    continue
```

Aquí comprobamos si el servidor envía un mensaje `AVISO:`. Dependiendo del código recibido, mostramos el aviso correspondiente en la consola.

También identificamos `cAntIdAd:` para actualizar la variable `cantidad` con el número de usuarios conectados.

### 7.3. Notificación de usuarios desconectados

**Código:**

```python
if mensaje.startswith('USER_LEFT:'):
    _, usuario_desconectado = mensaje.split(':', 1)

    claves_publicas.pop(usuario_desconectado, None)

    print(f'{usuario_desconectado} SE DESCONECTO')

    continue
```

Cuando recibe `USER_LEFT:`, obtiene el nombre del usuario que se desconectó y elimina su clave pública del diccionario `claves_publicas` mediante `pop()`. Luego muestra una notificación en la consola.

### 7.4. Recepción de la clave grupal

**Código:**

```python
if mensaje.startswith('KEY_PACKAGE:'):
    try:
        _, destinatario, nonce_b64, clave_b64 = mensaje.split(':', 3)

        if destinatario != nombre_usuario:
            continue

        if usuario_admin is None:
            print('ERROR: TODAVIA NO SE CONOCE AL ADMINISTRADOR')
            continue

        if usuario_admin not in claves_publicas:
            print('ERROR: NO SE HA RECIBIDO LA CLAVE PUBLICA DEL ADMIN')
            continue

        nonce = base64.b64decode(nonce_b64, validate=True)
        clave_protegida = base64.b64decode(clave_b64, validate=True)

        clave_publica_admin = claves_publicas[usuario_admin]

        clave_cifrado = obtener_clave_cifrado(clave_publica_admin)

        clave_grupal = descifrar_clave_grupal(
            clave_cifrado,
            nonce,
            clave_protegida
        )

    except (ValueError, KeyError, TypeError) as error:
        print(f'ERROR AL PROCESAR LA CLAVE GRUPAL: {error}')

    continue
```

Primero comprueba que el paquete esté dirigido a su usuario y que conozca al administrador y su clave pública.

Luego decodifica el nonce y la clave protegida, obtiene la clave de cifrado compartida mediante X25519 y HKDF y finalmente utiliza `descifrar_clave_grupal()` para recuperar la clave grupal.

### 7.5. Actualización del administrador

**Código:**

```python
if mensaje.startswith('ADMiN:'):
    admin_anterior = usuario_admin
    _, usuario_admin = mensaje.split(':', 1)

    if usuario_admin == nombre_usuario and usuario_admin != admin_anterior:
        clave_grupal = secrets.token_bytes(32)

        for nombre, clave_publica in claves_publicas.items():
            enviar_clave_grupal(nombre, clave_publica)

    continue
```

El cliente actualiza la variable `usuario_admin` con el nombre recibido. Si el nuevo administrador es el propio usuario, genera una nueva clave grupal de 32 bytes y la distribuye a los demás usuarios utilizando sus claves públicas.

### 7.6. Descifrado y visualización de mensajes

**Código:**

```python
try:
    mensaje_mostrar = desencriptar_mensaje(mensaje, clave_grupal)
    if mensaje_mostrar.strip() == f'{nombre_emisor}: exit':
        pass
    else:
        print(mensaje_mostrar.strip())
except Exception as e:
    print(mensaje)
```

Intenta descifrar el mensaje utilizando la clave grupal. Si el contenido corresponde a `exit`, no muestra nada; de lo contrario, imprime el mensaje en la consola.

Si ocurre algún error durante el procesamiento, muestra el contenido recibido sin descifrar.

## Sección 8. Manejo de errores durante la recepción

**Código:**

```python
except TimeoutError:
    pass
except ConnectionResetError:
    print('El servidor se ha desconectado.')
    sys.exit()
except BrokenPipeError:
    print('El servidor se ha desconectado.')
    sys.exit()
except OSError:
    print('La conexión ha sido cerrada.')
    cliente.close()
    os._exit(0)
```

Aquí manejamos diferentes excepciones. Si ocurre un `TimeoutError`, el programa continúa esperando nuevos datos. Si el servidor se desconecta o se interrumpe la conexión, muestra un aviso y finaliza el programa. En caso de `OSError`, cierra el socket y utiliza `os._exit(0)` para finalizar el proceso.

## Sección 9. Conexión y registro del usuario

**Código:**

```python
try:
    cliente.connect((ip_server, 50324))

    nombre_usuario = input('Ingrese su nombre de usuario> ').strip()

    cliente.sendall(nombre_usuario.encode())

    while True:
        respuesta = cliente.recv(1024).decode('utf-8')

        if respuesta == 'nofound':
            print('Usuario ya existe. Vuelva a intentarlo')

            nombre_usuario = input('Ingrese su nombre de usuario> ').strip()

            cliente.sendall(nombre_usuario.encode())

        elif respuesta == 'ok':
            print('Usuario registrado correctamente.')

            bytes_publica = clave_publica.public_bytes_raw()
            clave_b64 = base64.b64encode(bytes_publica).decode('ascii')
            cliente.sendall(f'{clave_b64}:{nombre_usuario}'.encode())
            break
```

Primero establece la conexión con el servidor utilizando la dirección IP y el puerto `50324`. Luego solicita un nombre de usuario y lo envía al servidor.

Si recibe `nofound`, significa que el nombre ya existe y solicita uno nuevo. Si recibe `ok`, confirma el registro y envía su clave pública codificada en Base64 para que el servidor pueda compartirla con los demás usuarios.

## Sección 10. Interfaz de consola y recepción simultánea

**Código:**

```python
def mostrar_admin():
    return f'EL JEFE DE ESTE GRUPO FACISTA ES {usuario_admin or "Esperando..."}\nHAY {cantidad} USUARIOS CONECTADOS'

sesion = PromptSession(bottom_toolbar=mostrar_admin, interrupt_exception=KeyboardInterrupt)
```

La función `mostrar_admin()` devuelve el nombre del administrador actual y la cantidad de usuarios conectados. Luego utilizamos `PromptSession` para mostrar esta información en la barra inferior de la interfaz de consola.

**Código:**

```python
try:
    hilo = threading.Thread(
        target=recibir_mensaje,
        daemon=True
    )
    hilo.start()
except:
    pass
```

Creamos un hilo que ejecuta `recibir_mensaje()` de manera independiente. Esto permite que el cliente reciba mensajes del servidor mientras el usuario continúa escribiendo en la consola.

Utilizamos `daemon=True` para que el hilo termine cuando finalice el programa principal.

## Sección 11. Envío de mensajes y desconexión

**Código:**

```python
with patch_stdout():
    while True:
        try:
            mensaje = sesion.prompt(f'{nombre_usuario.strip()}> ')
        except KeyboardInterrupt:
            print('Utiliza "exit" para salir del chat')
            continue

        if mensaje == '':
            continue

        if clave_grupal is not None:
            nonce, mensaje_cifrado = encriptar_mensaje(clave_grupal, mensaje)
        else:
            print('NO EXISTE UNA CLAVE GRUPAL QUE CIFRE LOS MENSAJES')
            sys.exit()

        try:
            cliente.sendall((f'{nonce}:{mensaje_cifrado}\n').encode())
            if mensaje == 'exit':
                cliente.close()
                sys.exit()
        except (BrokenPipeError, ConnectionResetError) as e:
            print(f'Error servidor desconectado: {e}')
            sys.exit()
```

Utilizamos `patch_stdout()` para permitir que los mensajes recibidos se muestren sin interferir con lo que el usuario está escribiendo.

Luego solicitamos los mensajes mediante `sesion.prompt()`. Si el usuario presiona `Ctrl+C`, mostramos un aviso indicando que debe escribir `exit` para salir.

Antes de enviar un mensaje comprobamos que exista una clave grupal. Si existe, ciframos el contenido y enviamos el nonce junto con el mensaje cifrado al servidor.

Si el usuario escribe `exit`, cierra el socket y finaliza el programa. También manejamos los errores que pueden ocurrir si el servidor se desconecta durante el envío.
