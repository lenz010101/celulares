---
workflow: general-video
flow: automation
storyboard: no
message: "Reparación de celulares — edición profesional 30s para Reels/TikTok/Facebook"
destination: reels-tiktok-facebook
aspect: 1080x1920
language: es
length: 30s
---

## Intent

Reel de 30s para un taller de reparación de celulares, cortado del footage base 11.mp4
(1:51, 1080x1920 vertical). Se conserva el audio original y se edita al ritmo del footage
con motion graphics estilo HUD urbano: hook de apertura con frase de impacto, captions
kinetic amarillo/azul por cada servicio, HUD mono en esquinas y CTA de cierre.

## Assets

- assets/video.mp4 — corte de 0 a 30s del footage 11.mp4 (1080x1920, 30fps, H.264/AAC).
  Reproduce a pantalla completa con su audio original durante toda la pieza.

## Customizations

- Hook 0-2.6s: "¿SE TE ROMPIÓ EL CELULAR?" kinetic slam con whoosh, flash y shake.
- Captions de servicios 2.8-22.4s (cadencia ~2s): PANTALLA, BATERÍA, CÁMARA, PLACA,
  CARGADOR, RESPUESTA EN 24H, GARANTÍA INCLUIDA, REPARACIÓN EXPRÉS + highlight
  "EL RESULTADO HABLA SOLO" + "TU CELULAR. COMO NUEVO.".
- HUD mono esquinas superiores durante el cuerpo.
- CTA final 22.6-30s: "REPARALO HOY" + pill WHATSAPP + respuesta 24H.
- Paleta: #0e1522 fondo, #c6d6fb azul periwinkle, #06ccff cian, #ffd60a amarillo, #fff.
  Fuentes: Archivo Black (display) + JetBrains Mono (labels).

## Notes

- No se puede transcribir la voz (whisper no instalado); los captions son palabras clave
  de retención, no transcripción.
- Render exclusivamente en la nube (GitHub Actions); nunca render local.