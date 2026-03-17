# 🌸 Florescer Acessórios — Catálogo Digital

<div align="center">

![Florescer Logo](final_florescer.png)

**Catálogo digital mobile-first para a loja Florescer Acessórios**

Acessórios em aço inox — Não escurece · Antialérgico · Durável

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)

[Ver Demo](#demo) · [Funcionalidades](#funcionalidades) · [Tech Stack](#tech-stack) · [Como Rodar](#como-rodar)

</div>

---

## 📋 Sobre o Projeto

Catálogo digital desenvolvido para a loja **Florescer Acessórios**, especializada em semijoias e acessórios em aço inox. O projeto foi criado com foco em **experiência mobile**, permitindo que clientes naveguem pelos produtos, filtrem por categorias e montem uma lista de interesses enviada diretamente pelo WhatsApp.

O painel administrativo permite que a lojista gerencie todo o catálogo — adicionar, editar, ocultar e remover produtos — sem necessidade de conhecimento técnico.

## ✨ Funcionalidades

### Para o Cliente
- **Navegação por categorias** — Anéis, Colares, Pulseiras, Tornozeleiras, Brincos e Braceletes
- **Subcategorias** — Regulável, Com Numeração, Clássicos, Duplos, Choker, Argolas, etc.
- **Filtros inteligentes** — Por cor (Prata/Dourado), faixa de preço e tamanho
- **Busca** — Pesquisa por nome, cor ou categoria
- **Carrinho/Lista de desejos** — Seleciona múltiplas peças e envia tudo de uma vez pelo WhatsApp
- **Mensagem formatada** — Lista completa com nomes, preços e total

### Para o Administrador
- **Painel protegido por senha** (hash SHA-256) com acesso por gesto secreto (toque triplo na logo)
- **Cadastro de produtos** com upload de foto, nome, categoria, preço, cor e tamanho
- **Edição inline** de nome, preço, tamanho e cor sem necessidade de recadastrar
- **Controle de visibilidade** — Ocultar produtos sem estoque e reativar quando disponíveis
- **Gerenciamento organizado** — Busca, filtro por categoria e agrupamento visual
- **Dados em tempo real** — Alterações refletem instantaneamente para todos os visitantes

## 🛠 Tech Stack

| Tecnologia | Uso |
|---|---|
| **HTML5 / CSS3 / JavaScript** | Interface completa em arquivo único (SPA) |
| **Firebase Firestore** | Banco de dados NoSQL em tempo real (plano gratuito) |
| **ImgBB API** | Hospedagem gratuita de imagens dos produtos |
| **Google Fonts** | Tipografia — Cormorant Garamond + Quicksand |
| **WhatsApp API** | Integração para envio de lista de interesses |

## 🎨 Design

- **Mobile-first** — Otimizado para smartphones (380px+)
- **Paleta** baseada na identidade visual da marca Florescer (#ECF0E6, #C8B89A, #A69478)
- **Tipografia** — Cormorant Garamond (display/serif) + Quicksand (corpo/sans)
- **Componentes** — Cards, pills, drawers, modais e micro-animações
- **Responsivo** — Grid adaptativo para tablet (3 colunas) e desktop (4 colunas)

## 📱 Screenshots

<div align="center">
<i>Em breve</i>
</div>

## 🚀 Como Rodar

### Pré-requisitos
- Conta no [Firebase](https://firebase.google.com/) (plano gratuito Spark)
- Conta no [ImgBB](https://api.imgbb.com/) (API key gratuita)

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/florescer-catalogo.git
```

2. Configure suas credenciais no `index.html`:
   - Firebase config (apiKey, projectId, etc.)
   - ImgBB API key
   - Número do WhatsApp

3. No Firebase Console:
   - Crie um banco Firestore em modo de teste
   - Região: `southamerica-east1`

4. Abra `index.html` no navegador ou faça deploy:

| Plataforma | Como |
|---|---|
| **Netlify** | Arraste a pasta em [app.netlify.com/drop](https://app.netlify.com/drop) |
| **GitHub Pages** | Settings → Pages → Source: main branch |
| **Vercel** | Import do repositório GitHub |

### Acesso ao Painel Admin

1. Toque **3 vezes** na logo do hero
2. Aparece o botão "+" no canto inferior esquerdo
3. Digite a senha configurada

> A senha é armazenada como hash SHA-256 no código fonte — segura para repositórios públicos.

## 📁 Estrutura

```
florescer-catalogo/
├── index.html              # Aplicação completa (SPA)
├── final_florescer.png     # Logo da marca
├── README.md               # Documentação
├── LICENSE                  # Licença MIT
└── .gitignore              # Arquivos ignorados
```

## 🔒 Segurança

- Senha do admin armazenada como **hash SHA-256** (não exposta no código)
- Painel admin acessível apenas via gesto secreto + senha
- Firestore rules configuráveis para controle de escrita
- Imagens hospedadas externamente (ImgBB) — sem custo de storage

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

Desenvolvido com 🤍 para **Florescer Acessórios**

</div>
