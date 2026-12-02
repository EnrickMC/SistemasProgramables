# CineSphere 4D

Proyecto de la materia **Sistemas Programables** (ISC TecNM León, ago-dic-2026) — Equipo 4:
Aguirre García Gabriel Enrique (23240414), Becerra Godinez Cristofer Haret (23240370), Ramos López Héctor Daniel (23240423).

Una esfera de efectos 4D para ver videos: humidificadores con aromas (cítrico, mar) y humo, ventiladores que giran con un
motor paso a paso y un servo. Los efectos se programan en una línea de tiempo sobre el video, o los activa sola una IA
que mira la escena con una cámara: la ESP32-CAM (por USB o stream WiFi) o, como alternativa, una webcam USB conectada
a la PC (en la demostración final usamos una webcam Logitech porque la ESP32-CAM tuvo fallos de último momento).

```
PC: Interfaz JavaFX ──Bluetooth──▶ ESP32 (firmware MicroPython) ──▶ humidificadores, ventiladores, motor, servo
         │  ▲                         │ UART
         │  └── video + IA ◀── servidor/ia (Python, CLIP) ◀─┬─ USB/WiFi ── ESP32-CAM
         │                                                  └─ USB ─────── webcam USB (alternativa)
         └──────────┬─────────────────┘
                    ▼
        Firebase Realtime Database (presets, historial de la IA, eventos)
```

## Estructura

```
Equipo-04-CineSphere/
├── firmware/              ESP32 (MicroPython): se sube a la placa con mpremote
│   ├── main.py            arranque: Bluetooth "CineSphere" con PIN, paso a paso y bucle de efectos
│   ├── config.py          pines y parámetros
│   ├── commands.py        órdenes JSON compartidas (BLE y WiFi)
│   ├── sequencer.py       ejecuta la secuencia de la línea de tiempo
│   ├── hal/               controladores: humidificadores, ventiladores, paso a paso, servo, LED
│   ├── net/               Bluetooth (ble_server), WiFi/HTTP de respaldo
│   ├── cam/               enlace UART con la ESP32-CAM (cam_link)
│   └── esp32cam/          programa de la ESP32-CAM (se sube a la cámara, no al ESP32)
├── servidor/              programas de la PC en Python
│   ├── ia/                IA de escenas: deteccion_efectos.py, clasificador.py (CLIP), lectores de video
│   ├── mqtt_bridge.py     puente a Firebase (sube las detecciones de la IA)
│   ├── verificar_dependencias.py   revisa librerías y modelos (lo usa interfaz/instalar.bat)
│   └── requirements.txt   dependencias de Python (pip install -r requirements.txt)
├── interfaz/              aplicación JavaFX (Maven): línea de tiempo, video, conexión, cámara, presets
│   ├── instalar.bat       revisa e instala todo lo necesario en una PC nueva
│   └── iniciar.bat        abre la interfaz (revisa antes que esté todo)
├── firebase/
│   ├── reglas.json        reglas de la Realtime Database
│   ├── esquema.md         qué se guarda y dónde
│   └── config_ejemplo.json   (config_local.json y llave_servicio.json son tuyos y NO se suben)
├── hardware/              piezas STL, esquemático y modelos 3D
├── docs/                  documentación (guía de Firebase, capturas)
└── README.md
```

## Instalación

Requisitos: Windows 10/11, conexión a internet la primera vez (se descargan ~2 GB) y unos 3 GB libres.

### Opción rápida: `interfaz\instalar.bat`

Doble clic en **`interfaz\instalar.bat`** (también se puede correr desde cualquier carpeta). Revisa cada cosa y solo instala lo que falte:

| Paso | Qué revisa | Si falta |
|---|---|---|
| 1 | JDK 25 o más nuevo | lo instala con `winget` (Eclipse Temurin 25) |
| 2 | Python 3.10 o más nuevo | lo instala con `winget` (Python 3.13) |
| 3 | Entorno virtual de la IA en `%LOCALAPPDATA%\CineSphere\venv` | lo crea |
| 4 | Librerías de `servidor/requirements.txt` | `pip install -r requirements.txt` dentro del entorno |
| 5 | Modelos de la IA (CLIP ~600 MB y YuNet) | los descarga |
| 6 | Librerías de la interfaz (JavaFX, Firebase…) | las descarga con Maven |
| 7 | `firebase/config_local.json` | solo avisa: es opcional |

Se puede correr las veces que quieras: si todo está instalado solo dice `[OK]`. Para **solo revisar** sin instalar nada:

```powershell
.\interfaz\instalar.bat /revisar
```

Si `winget` instala Java o Python por primera vez, cierra la ventana y vuelve a correr `interfaz\instalar.bat` para que tome
las rutas nuevas.

### Opción manual

1. Instala el **JDK 25** ([adoptium.net](https://adoptium.net)) y **Python 3.10+** ([python.org](https://www.python.org/downloads/)).
2. Crea el entorno de la IA (queda **fuera del repositorio**, pesa ~1 GB con torch y OpenCV):

```powershell
py -3 -m venv $env:LOCALAPPDATA\CineSphere\venv
```

3. Instala las dependencias de Python, desde `servidor/`:

```powershell
& $env:LOCALAPPDATA\CineSphere\venv\Scripts\python.exe -m pip install -r requirements.txt
```

4. Las librerías de la interfaz las baja Maven solo la primera vez que se ejecuta (paso siguiente).

La interfaz encuentra el entorno sola. Para usar otra carpeta, define la variable `CINESPHERE_VENV` con su ruta.
Para revisar el entorno a mano: `& $env:LOCALAPPDATA\CineSphere\venv\Scripts\python.exe servidor\verificar_dependencias.py --modelos`.

## Ejecución

**Interfaz**: doble clic en **`interfaz\iniciar.bat`** (revisa que esté todo y abre la interfaz), o desde `interfaz/`:

```powershell
.\mvnw javafx:run
```

**IA de la cámara**: la interfaz la abre sola con *Probar cámara* o con un bloque *IA automática*. Para correrla a mano
con su propia ventana, desde `servidor/`:

```powershell
& $env:LOCALAPPDATA\CineSphere\venv\Scripts\python.exe ia\deteccion_efectos.py
```

La fuente de video se elige sola (`servidor/ia/fuente_video.py`), en este orden:

1. **ESP32-CAM por USB**, si se detecta su adaptador CH340.
2. **Webcam USB de la PC** (p. ej. Logitech C920), si no llega video de la CAM por USB. Se prefiere una webcam externa
   sobre la integrada de la laptop; sus cuadros se reducen a 240 × 176 para que la IA trabaje igual que con la CAM.
3. **ESP32-CAM por WiFi** (`http://IP/stream`), si no hay ninguna de las anteriores.

Si mientras usa la webcam se conecta la ESP32-CAM por USB, cambia sola a la CAM. Para usar solo la CAM por USB se pasa su
puerto (`ia\deteccion_efectos.py COM8`); con `--ip 192.168.1.72` se indica la IP de la CAM para el paso 3. En
`fuente_video.py`, `WEBCAM_ACTIVA = False` desactiva la webcam y `WEBCAM_INDICE = <n>` fuerza una webcam en particular.

**Firmware del ESP32** (MicroPython 1.28, puerto COM5 en nuestra PC), desde `firmware/`:

```powershell
& $env:LOCALAPPDATA\CineSphere\venv\Scripts\python.exe -m mpremote connect COM5 cp -r config.py main.py commands.py sequencer.py hal net cam : + reset
```

**Firmware de la ESP32-CAM** (puerto COM8), desde `firmware/esp32cam/`:

```powershell
& $env:LOCALAPPDATA\CineSphere\venv\Scripts\python.exe -m mpremote connect COM8 cp config.py main.py : + reset
```

Detalles de pines y parámetros: encabezados de `firmware/config.py` y `firmware/esp32cam/config.py`.

## Presets y Firebase

- **Guardar** (cabecera de la interfaz) abre la ventana *Presets*: guarda la línea de tiempo **asociada al video abierto**
  (se carga sola cada vez que abras ese video) o **suelta** (se elige de la lista).
- La **IA automática** guarda el historial de lo que detectó y qué activó; los botones Enviar, Probar, Detener, etc.
  quedan como eventos con el estado de cada actuador.
- Todo se guarda en la PC (`%USERPROFILE%\.cinesphere\`) y, si Firebase está configurado, también en la nube.
  Configurarlo: [docs/firebase_guia.md](docs/firebase_guia.md). Esquema: [firebase/esquema.md](firebase/esquema.md).
