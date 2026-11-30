# SmartLocker - materiales del Sprint final

Esta carpeta conserva el paquete original de trabajo por sprint. La copia organizada para una entrega independiente esta en `../Entrega final/`.

## Contenido de este paquete

- `firmware/`: firmware del controlador ESP32 y modulos MicroPython.
- `servidor/cam/main.py`: firmware para la ESP32-CAM.
- `servidor/IA/`: reconocedor Python e imagen de referencia.
- `firebase/`: esquema aprobado y reglas actuales, sin cambios.
- `interfaz/`: panel y consulta del historial.
- `evidencias/`: fotografias del prototipo.
- `docs/reporte_final.pdf`: reporte tecnico con portada e indice.
- `requirements.txt`: dependencias del reconocedor de escritorio.

Instala dependencias desde esta carpeta con `py -m pip install -r requirements.txt` y ejecuta el reconocedor con `py servidor/IA/reconocer.py`, despues de revisar `personalizacion.md` y configurar la IP de la camara.

La salida simulada de reconocimiento se encuentra en `../../Sprint 2/Entregables/salida_esperada_reconocimiento_simulada.txt`. Es ilustrativa y no representa una captura ni una prueba ejecutada.

Video: https://youtu.be/l1iNZ4U15hg
Simulacion: https://wokwi.com/projects/475606090794091521

