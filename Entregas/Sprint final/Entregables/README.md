# SmartLocker — paquete de entrega

## Contenido

- `firmware/`: módulos MicroPython de la ESP32.
- `servidor/IA/`: reconocimiento facial en Python.
- `servidor/cam/`: servidor HTTP/MQTT de la ESP32-CAM.
- `firebase/`: esquema observado del registro de accesos.
- `firebase/reglas.json`: copia de las reglas proporcionadas para el proyecto.
- `interfaz/`: páginas HTML del historial/estado disponibles en cache.
- `evidencias/`: fotografías del prototipo recibidas (24/11/2026).
- `servidor/IA/permitidos/autorizado.jpg`: imagen de referencia facial requerida por la IA.
- `personalizacion.md`: valores que deben revisarse o cambiarse para otro montaje/red/proyecto.
- `docs/reporte_final.pdf`: reporte técnico final sin portada; el equipo agregará la portada manualmente.
- `docs/reporte_final_editable.docx`: fuente editable del reporte para facilitar la incorporación manual de la portada.
- [Conclusiones finales.txt](../Conclusiones/Conclusiones%20finales.txt): conclusiones individuales del proyecto integrado.
- Las carpetas `Conclusiones/` de cada sprint incluyen las versiones TXT originales y PDFs sencillos sin portada.

## Configuración previa

Se ocultaron únicamente las contraseñas Wi-Fi. Se conservaron el PIN, la IP de cámara y la URL Firebase originales porque son necesarios para esta entrega. Mantén el repositorio privado hasta revisarlo con el equipo.

Antes de ejecutar o adaptar el paquete, revisa [personalizacion.md](./personalizacion.md).

En Windows, desde esta carpeta, instalar dependencias del servidor:

```cmd
py -m pip install -r requirements.txt
```

Orden general de ejecución:

1. Cargar `firmware/` al ESP32 y configurar Wi-Fi y PIN en `firmware/configuracion.py`.
2. Cargar `servidor/cam/main.py` a la ESP32-CAM con Wi-Fi y proyecto Firebase configurados.
3. La imagen facial de referencia está en `servidor/IA/permitidos/autorizado.jpg`.
4. Ejecutar `py servidor/IA/reconocer.py` en el equipo con Python.

La simulación del proyecto está disponible en [Wokwi](https://wokwi.com/projects/475606090794091521). El equipo reporta 8 reconocimientos correctos en 15 pruebas; el resultado puede variar según la iluminación. No se reportaron aperturas para personas no autorizadas.

Video de entrega: [YouTube](https://youtu.be/l1iNZ4U15hg) | [Carpeta de Google Drive](https://drive.google.com/drive/folders/1Ze4T1FHn5ILGAo26Nn2jsaVPOdMgsV1F).

Las páginas de `interfaz/` pueden borrar registros de Firebase. Mantén el repositorio privado mientras contenga la imagen facial y el PIN incluidos para esta entrega.
