# Aguja Verde Tattoo — Alcoy

Sitio web oficial de **Aguja Verde Tattoo** (Carrer Gregori Casasempere Juan · Santa Rosa, 03802 Alcoy, Alicante).

## Estrutura do Projeto

```text
agujaverde/
├── index.html          # Página principal (Hero, Vídeos, Artista, Piezas en detalle, Reseñas, FAQ, Contacto)
├── styles.css          # Estilos editoriais dark (Syne + Plus Jakarta Sans)
├── main.js             # Preloader leve, autoplay de vídeos ao chegar na dobra, lightbox e triagem WhatsApp
├── studio.json         # Configuração estruturada do estúdio
├── vercel.json         # Headers de segurança HTTP e cache estático na Vercel
├── .gitignore          # Exclusão de vídeos brutos, arquivos locais e segredos
├── .vercelignore       # Exclusão de arquivos não públicos no deploy
└── assets/
    ├── images/         # Imagens otimizadas em WebP (hero, artista, estúdio, posters e portfólio)
    └── videos/         # 5 vídeos otimizados para web (H.264 +faststart, sem áudio)
```

## Segurança e Performance

- Headers HTTP de segurança configurados em `vercel.json` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`).
- Cache imutável de 1 ano para `/assets/(.*)` (imagens WebP e vídeos MP4).
- Imagens convertidas para WebP leve e carregadas com `loading="lazy"` + `decoding="async"` abaixo da dobra.
- Vídeos da segunda dobra comprimidos (`H.264`, `720p`, `-movflags +faststart`), com `poster` WebP, carregamento diferido (`data-src`) e reprodução automática via `IntersectionObserver` ao entrar na dobra.
