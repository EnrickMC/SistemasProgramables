# SmartLocker - entrega final

Proyecto de Sistemas Programables, ISC TecNM Leon, equipo 19. Esta carpeta contiene una copia organizada para la entrega final; la estructura por sprints se conserva en las carpetas hermanas.

## Estructura

- `firmware/main.py` y `firmware/configuracion.py`: controlador ESP32 S1.
- `firmware/hal/`: sensores, actuadores y cliente MQTT.
- `firmware/cam/main.py`: firmware de la ESP32-CAM.
- `servidor/ia/`: reconocimiento facial con OpenCV y referencia autorizada.
- `servidor/mqtt_bridge.py`: punto de entrada del flujo de reconocimiento/MQTT.
- `servidor/requirements.txt`: dependencias del proceso Python.
- `firebase/esquema.md` y `firebase/reglas.json`: esquema aprobado y reglas existentes, copiados sin cambiar su contenido.
- `interfaz/`: panel de estado y consulta de accesos.
- `hardware/esquematico.png`: diagrama de bloques actualizado al broker usado por el codigo; no es un plano de cableado Fritzing. La OLED se uso solo en pruebas iniciales del Sprint 1 para validar sensores; se retiro del montaje y firmware final.
- `docs/reporte_final.pdf`: reporte final con portada, indice y esquematico como anexo.
- `docs/salida_esperada_reconocimiento_simulada.txt`: ejemplo simulado, no evidencia de ejecucion.
- `Conclusiones/`: conclusiones individuales finales en PDF.
- `evidencias/`: fotografias del prototipo.

## Instalacion del reconocedor

Desde esta carpeta, instala dependencias en Windows con:

```cmd
py -m pip install -r servidor\requirements.txt
```

Antes de ejecutar, revisa `personalizacion.md` y configura Wi-Fi, direccion actual de la camara y parametros del montaje. Carga `firmware/` al controlador, `firmware/cam/main.py` a la ESP32-CAM y ejecuta el proceso de escritorio desde esta carpeta:

```cmd
py servidor\mqtt_bridge.py
```

mqtt_bridge.py inicia reconocer.py. El reconocedor solicita la captura por HTTP en `/foto_ia`, compara el rostro con la referencia usando Haar Cascade e histogramas, y publica `cmd=1` cuando la similitud es igual o superior a 0.29. El TXT de salida es una simulacion de los mensajes que imprime el codigo; su valor de similitud es inventado y no representa una prueba.

## Enlaces

- Video: https://youtu.be/l1iNZ4U15hg
- Simulacion Wokwi: https://wokwi.com/projects/475606090794091521

## Integrantes

- Martinez Barcenas Carlos Enrique (23240394)
- Mora Vazquez Christian Omar (23241074)
- Munoz Vazquez Cesar Adrian (23240346)

## Estado antes de subir

El esquema Firebase se conserva sin cambios, como fue aprobado. El archivo `firebase/reglas.json` tiene una condición de acceso con vencimiento al 30/11/2026 a las 00:00 (hora del centro de Mexico); al momento de esta revision ya vencio. Si se aplica ese archivo, Firebase negara lecturas y escrituras hasta que se actualice la regla correspondiente.

Mantén este repositorio privado mientras contenga la imagen facial de referencia y el PIN del firmware. El broker MQTT configurado es público y no autentica comandos; este prototipo es para demostración académica, no para proteger bienes reales.
