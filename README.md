# Portfólio | Luiz Gustavo Santos Serrano

Site estático criado para hospedar no **GitHub Pages**.

## Estrutura

```text
.
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── favicon.svg
│   └── profile-placeholder.svg
├── .nojekyll
└── README.md
```

## Como trocar a foto

1. Coloque sua foto dentro da pasta `assets/` com o nome:

```text
profile.jpg
```

2. O site já está preparado para carregar essa imagem automaticamente.
3. Se `profile.jpg` não existir, ele usa `profile-placeholder.svg`.

## O que alterar antes de publicar

No arquivo `index.html`, procure por:

```html
https://www.linkedin.com/in/SEU-LINKEDIN-AQUI/
```

Troque pelo seu link real do LinkedIn.

Os links do GitHub já estão configurados para:

- `https://github.com/gustavodevv`
- `https://github.com/gustavodevv/csv-para-postgres`
- `https://github.com/gustavodevv/cmdb-inventory-system`
- `https://github.com/gustavodevv/airflow-postgres-data-pipeline`

## Como hospedar no GitHub Pages

### Opção 1: site principal do perfil

Crie um repositório chamado:

```text
gustavodevv.github.io
```

Suba todos os arquivos deste projeto na raiz do repositório. O site ficará em:

```text
https://gustavodevv.github.io/
```

### Opção 2: repositório separado

Crie um repositório com qualquer nome, por exemplo:

```text
portfolio
```

Depois vá em:

```text
Settings > Pages > Deploy from a branch > main > /root
```

O site ficará em:

```text
https://gustavodevv.github.io/portfolio/
```

## Tecnologias

- HTML5
- CSS3
- JavaScript puro
- GitHub Pages

Não precisa instalar dependências, rodar build ou configurar framework.
