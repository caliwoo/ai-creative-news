# AI CREATIVE NEWS · Boletín diario

Archivo público del boletín diario de IA creativa de Cali, en español: video generativo (Seedance, Sora, Veo, Kling, Runway, HappyWan, Grok Imagine…), imagen generativa, mundos virtuales / 3D y música generativa. Se arma con noticias de X y de la web.

- **Sitio:** https://caliwoo.github.io/ai-creative-news/
- Cada edición: `https://caliwoo.github.io/ai-creative-news/YYYY-MM-DD/`
- Audio (voz Bella, ElevenLabs): `https://caliwoo.github.io/cali-audio/ai-creative-news/ai-creative-news-YYYY-MM-DD.mp3`

Sitio Hugo. El código fuente está en `main`; el sitio construido se publica en la rama `gh-pages`, que sirve GitHub Pages.

## Publicar un día

```bash
./publish.sh YYYY-MM-DD ruta/al/body.md auto
```

`auto` apunta el botón de audio a la URL convencional de arriba. El script escribe `content/digest/YYYY-MM-DD.md`, construye con Hugo, hace commit en `main` y `gh-pages`, empuja ambas ramas y espera a que la URL en vivo devuelva HTTP 200.
