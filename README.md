# lr-assets — La Redacción

Motor y recursos de la skill `la-redaccion-carrusel-v2` (carruseles 4:5, segunda generación).

- `lr_carrusel2.py` — motor: un spec.json → placas PNG 1080×1350 + ZIP + `_preview.png`.
- `lr_logo.png` — logo LR oscuro original (512 px, fondo transparente). No redibujar ni recolorear.
- `setup.sh` — baja las tipografías de Google Fonts y arma `assets/`.
- `examples/*.json` — un spec de ejemplo por formato (las rutas `fotos/...` son de muestra).

Uso: `bash setup.sh && python3 lr_carrusel2.py examples/historias.json`

## Placa de video
Una placa con `video` sale como `<prefix>_NN_video.mp4` (1080×1350) y entra así en el ZIP: texto arriba, video entero en la caja de la foto (el sobrante con el mismo video desenfocado), con marco, rótulos y leyenda del diseño encima.

```json
{"title": "…", "text": "…", "video": {"src": "clips/descargo.mp4", "start": 0, "max": 59, "audio": true, "credit": "VIDEO: REDES DE …"}}
```

`src` (archivo o lista, se unen en orden), `start`, `max` (seg; por defecto 60, el tope de Instagram en carrusel), `crop` [w, h, x, y], `credit`, `audio` (por defecto false), `color` (por defecto true). Nada cruza hacia ni desde la placa de video. No sirve en El Dato ni Panorama. Necesita ffmpeg.
