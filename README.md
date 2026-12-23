# Etéreo — Landing Page

Landing page oficial para la agencia creativa **Etéreo**, dedicada a diseño, video, dron, contenido, marketing digital, campañas de publicidad y sitios web / landing pages.

## Estructura del proyecto

```text
/
├── index.html          # Landing page completa (HTML5, Tailwind CSS CDN, JS vanilla)
└── assets/
    ├── img/            # Logo original y 22 piezas del portafolio (Diseño & RRSS, Fotografía, Dron)
    └── video/          # Carpeta lista para futuros videos locales
```

## Despliegue en Vercel o Netlify

Este sitio es estático y no requiere paso de compilación:

- **Vercel:** Importa `Arizao/etereo-landing`, deja *Framework Preset* en `Other` y haz clic en **Deploy**.
- **Netlify:** Importa `Arizao/etereo-landing`, deja *Build command* vacío y *Publish directory* en `/` (raíz).

## Configuración rápida antes de publicar

En `index.html`:
1. Número de WhatsApp ya configurado (`WHATSAPP_NUMBER = '5215532474200'`).
2. Correo configurado (`etereo.estudio.des@gmail.com`) e Instagram (`@etereo.estudio.des` — https://www.instagram.com/etereo.estudio.des/).
3. Confirma en YouTube Studio que el video del Demo Reel (`S5YBWXsfoN4`) tenga habilitada la opción **Permitir inserción** para reproducirse dentro del sitio.
