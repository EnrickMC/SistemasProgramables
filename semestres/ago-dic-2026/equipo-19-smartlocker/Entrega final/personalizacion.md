# Personalización necesaria antes de ejecutar SmartLocker

Este paquete se preparó para el montaje del equipo. Antes de probarlo en otra red, placa, locker o proyecto Firebase, revisa los parámetros siguientes. Las contraseñas Wi-Fi quedaron como marcadores; los demás valores del proyecto se conservaron según lo solicitado. Mantén privado el repositorio mientras contenga el PIN y la imagen facial.

## Conexión Wi-Fi

Configura la misma red y su contraseña en ambos firmwares:

- `firmware/configuracion.py`: elemento de `WIFI_REDES`.
- `firmware/cam/main.py`: `SSID` y `PASSWORD`.

Reemplaza `CAMBIAR_CONTRASENA_WIFI` con la contraseña correcta de la red local. No subas contraseñas reales a un repositorio público.

## Control de acceso

- `firmware/configuracion.py`: cambia `PIN_CORRECTO` si el locker requiere otro PIN.
- `servidor/ia/permitidos/autorizado.jpg`: sustituye la fotografía de referencia por una imagen autorizada para el uso previsto. Debe ser una imagen legible de frente. El reconocimiento depende de iluminación, distancia y encuadre; la imagen y el PIN son datos sensibles.
- `servidor/ia/reconocer.py`: `UMBRAL` está en `0.29`, que corresponde a la versión final reportada. Vuelve a probarlo si cambia la cámara o la referencia; no asumas que un valor distinto conserva el mismo resultado.

## Dirección de la cámara

- `servidor/ia/reconocer.py`: actualiza `CAM_URL` con la IP actual de la ESP32-CAM y conserva la ruta `/foto_ia`.
- La cámara sirve esa ruta por HTTP en el puerto 80. Si la IP cambia, el reconocimiento no podrá obtener la captura.

## Firebase

- `firmware/cam/main.py`: `FIREBASE_URL` indica el proyecto y la ruta `/accesos.json`.
- `interfaz/ver_accesos.html` y `interfaz/ver_foto.html`: comprueba que la URL base de Firebase corresponda al mismo proyecto.

## MQTT e interoperabilidad

Si cambias el broker, puerto o prefijo de tópicos, actualiza todos los componentes que se comunican:

- `firmware/configuracion.py`: `BROKER`, `PUERTO` y `TOPIC_PREFIX`.
- `firmware/cam/main.py`: broker y tópicos `/foto` y `/rostro`.
- `servidor/ia/reconocer.py`: broker y tópicos `/cmd` y `/rostro`.
- `interfaz/ver_accesos.html`: URL WebSocket del broker y prefijo MQTT.

Los valores actuales usan el broker/prefijo del proyecto. El firmware recibe un tópico `/cmd`; no hay tópicos independientes para cada actuador.

## Placas, pines y parámetros físicos

- `firmware/configuracion.py`: verifica pines del DHT11, HC-SR04, LDR, teclado, buzzer y relevador contra el cableado de la placa que vayas a usar.
- `firmware/cam/main.py`: si cambia el modelo o conexión de cámara, revisa la asignación de pines de `camera.init`.
- Si cambias la placa, verifica qué firmware se carga en cada una (`firmware/main.py` para el controlador y `firmware/cam/main.py` para la cámara) y revisa el puerto COM seleccionado en Thonny o en la herramienta de línea de comandos.
- La configuración espera un relevador activo en LOW, un solenoide de 12 V controlado mediante el relevador de 5 V y un HC-SR04 con umbral de ocupación menor a 9 cm. Comprueba alimentación, aislamiento y montaje antes de energizar.
- Revisa `INTERVALO_DHT_MS`, `INTERVALO_SENSORES_MS`, `TIMEOUT_ROSTRO_MS`, `ESPERA_FOTO_MS` y `OFFSET_HORAS` si cambian las condiciones o zona horaria.
- La cámara y el reconocedor deben conservar la misma resolución RGB565 de 160x120; el código espera ese formato y número de bytes.

## Firmware y software

Versiones y proceso reportados por el equipo:

- ESP32 S1 (controlador): MicroPython v1.29.0.
- ESP32-WROVER-E (ESP32-CAM): `micropython_v1.21.0_camera_no_ble.bin`, MicroPython v1.21.0 del 2023-10-13, sin BLE; driver de cámara de LeMaRiva.
- Flasheo del WROVER-E: esptool 5.6.0 con Python 3.13 en Windows 11, puerto COM9.

Comandos proporcionados para el WROVER-E:

```cmd
py -3.13 -m esptool --chip esp32 --port COM9 erase-flash
py -3.13 -m esptool --chip esp32 --port COM9 --baud 115200 write-flash 0x1000 "C:\RUTA\micropython_v1.21.0_camera_no_ble.bin"
py -3.13 -m esptool --chip esp32 --port COM9 --baud 115200 flash-id
```

En el comando de escritura, `C:\RUTA\...` es un marcador: reemplázalo por la ruta real del archivo BIN antes de flashear.

En Windows, instala las dependencias de escritorio desde esta carpeta:

```cmd
py -m pip install -r requirements.txt
```

Consulta `README.md` para el orden de carga y ejecución. El equipo reporta aprobación física del proyecto; estas versiones describen el montaje documentado y no sustituyen la configuración específica de otra placa o instalación.




## Pantalla OLED

La OLED SSD1306 se utilizo unicamente durante las pruebas iniciales del Sprint 1 para verificar las lecturas de los sensores. Se retiro del montaje y del firmware final; sus pines 21/22 quedaron definidos en configuracion.py, pero no se inicializa en main.py.
