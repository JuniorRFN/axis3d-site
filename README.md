# Axis 3D – Site

Site institucional da **Axis 3D**, a loja de impressão 3D de Nova Serrana/MG.
A página apresenta a loja, os tipos de peça que produzimos e os canais para pedir orçamento.

🔗 **Site publicado:** https://juniorrfn.github.io/axis3d-site/
📸 **Instagram da loja:** [@axis3_d](https://www.instagram.com/axis3_d/)

---

## 📋 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Estrutura de arquivos](#-estrutura-de-arquivos)
- [Como executar localmente](#-como-executar-localmente)
- [Publicação no GitHub Pages](#-publicação-no-github-pages)
- [Fluxo de trabalho](#-fluxo-de-trabalho)
- [Autor](#-autor)

---

## 💡 Sobre o projeto

A Axis 3D produz peças impressas em 3D para casa, decoração, brindes, itens geek e utilitários.
Este site é uma versão simples, feita para dar uma ideia de como a loja pode se apresentar na internet.

## ✨ Funcionalidades

- **Página inicial** com a apresentação da loja e botão para o Instagram
- **Seção "O que fazemos"** com cards dos principais produtos:
  decoração de Natal, troféus, pingentes e chaveiros, luminárias com logo, casa e mesa posta, geek e figures
- **Seção de contato** com links para o Instagram e o Linktree
- **Layout responsivo**, que se adapta ao celular

## 🛠 Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura e conteúdo da página |
| CSS3 | Estilo, grade de produtos (CSS Grid) e responsividade |
| GitHub Pages | Hospedagem gratuita do site |

## 📁 Estrutura de arquivos

```
axis3d-site/
├── index.html     # Página única do site
├── style.css      # Estilos da página
├── .nojekyll      # Faz o GitHub Pages servir os arquivos sem processar com Jekyll
├── README.md      # Documentação do projeto
└── reflexao.md    # Reflexão sobre o desenvolvimento
```

## 💻 Como executar localmente

```bash
git clone https://github.com/JuniorRFN/axis3d-site.git
cd axis3d-site
```

Depois é só abrir o arquivo `index.html` no navegador. Não precisa instalar nada.

## 🚀 Publicação no GitHub Pages

1. No repositório, abra **Settings → Pages**
2. Em **Source**, escolha **Deploy from a branch**
3. Selecione a branch `main` e a pasta `/ (root)` e salve
4. Em alguns minutos o site fica disponível em `https://juniorrfn.github.io/axis3d-site/`

## 🔀 Fluxo de trabalho

O projeto usa **Conventional Commits** e **branches por funcionalidade**, integradas à `main` por Pull Requests.

| Branch | Pull Request | Issue encerrada |
|---|---|---|
| `feat/pagina-inicial` | #4 – Página inicial e estilo base | #1 |
| `feat/produtos` | #5 – Seção de produtos | #2 |
| `feat/contato` | #6 – Seção de contato | #3 |

Tipos de commit usados:

- `feat:` nova funcionalidade
- `fix:` correção de erro
- `style:` mudanças de estilo/CSS
- `docs:` documentação
- `chore:` configuração e manutenção

## 👤 Autor

**Roberto Fernandes Nascimento Junior**
GitHub: [@JuniorRFN](https://github.com/JuniorRFN)
