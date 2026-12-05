# Portfólio

Site estático de página única, sem frameworks e sem build. HTML, CSS e
JavaScript puro.

## Seções

- Hero com efeito de digitação.
- Sobre e perfil.
- Stack e habilidades.
- Trajetória.
- Doze cards de projetos.
- Contato via GitHub.

## Recursos técnicos

- Layout responsivo (desktop, tablet e celular).
- Menu mobile com fechamento por `Esc` e clique fora.
- Scroll reveal com `IntersectionObserver`.
- Barra de progresso de leitura.
- Seção ativa destacada no menu.
- Respeito a `prefers-reduced-motion`.
- Fontes via Google Fonts, com fallback de sistema.
- Nenhum dado pessoal no HTML.

## Rodar localmente

```bash
python -m http.server 8000
# http://localhost:8000
```

Ou abra `index.html` diretamente.

## Deploy

O workflow `.github/workflows/pages.yml` publica a pasta na branch `main` usando
GitHub Pages.

1. Crie o repositório `portfolio` e envie o conteúdo desta pasta.
2. Em **Settings → Pages**, escolha **Source: GitHub Actions**.
3. O próximo push em `main` publica o site.

## Estrutura

```
portfolio/
├── index.html
├── css/style.css
├── js/main.js
├── .github/workflows/pages.yml
└── README.md
```

## Personalizar

- **Cores:** variáveis no topo de `css/style.css` (`--accent`, `--bg`, ...).
- **Textos:** direto no `index.html`.
- **Projetos:** cards na seção `#projetos`; troque `href`, título, descrição e tags.
- **Links:** perfil e repositórios no hero, contato e rodapé.

## Licença

MIT.
