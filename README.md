# Aguja Verde Tattoo — Alcoy

Sitio web oficial de **Aguja Verde Tattoo** (Carrer Gregori Casasempere Juan · Santa Rosa, 03802 Alcoy, Alicante).

## Estrutura do Projeto

```text
agujaverde/
├── index.html          # Página principal (Hero, Trabajos, Artista, Piezas en detalle, Reseñas, FAQ, Contacto)
├── styles.css          # Estilos editoriais dark (Syne + Plus Jakarta Sans)
├── main.js             # Preloader, scroll morph, lightbox, showcase interativo e triagem WhatsApp
├── studio.json         # Configuração estruturada do estúdio
├── vercel.json         # Headers de segurança HTTP e cache estático na Vercel
├── .gitignore          # Exclusão de mídias brutas, arquivos locais e segredos
├── .vercelignore       # Exclusão de arquivos não públicos no deploy
└── assets/
    └── images/         # Imagens otimizadas de produção (hero, artista, estúdio e portfólio)
```

## Segurança e Deploy

- Headers HTTP de segurança configurados em `vercel.json` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`).
- Cache imutável de 1 ano para `assets/images/`.
- Arquivos brutos locais (`assets/videos/`, `info.txt`) e arquivos de configuração/documentação (`studio.json`, `README.md`) são excluídos do deploy público via `.vercelignore`.
