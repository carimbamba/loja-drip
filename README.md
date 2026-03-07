# 🛍️ Loja Drip - E-commerce Frontend

![Preview do Site](./preview.png)

Bem-vindo ao **Loja Drip**, um projeto frontend de e-commerce moderno e responsivo! Este repositório contém a implementação do frontend para uma loja online de roupas e acessórios, desenvolvida como parte do curso de desenvolvimento fullstack do **Programa Geração Tech 3.0**, realizado pelo **Instituto Euvaldo Lodi (IEL - Ceará)**.

## 📋 Sobre o Projeto

Este projeto faz parte do ecossistema de aprendizado do Geração Tech 3.0, um programa inovador do IEL Ceará que capacita jovens em tecnologias digitais. O foco aqui é no desenvolvimento frontend, criando uma experiência de usuário fluida e atrativa para compras online.

### ✨ Funcionalidades Principais

- 🏠 **Página Inicial**: Destaque de produtos em destaque e navegação intuitiva.
- 📦 **Catálogo de Produtos**: Listagem dinâmica com filtros e busca avançada.
- 🛒 **Carrinho de Compras**: Adição, remoção e gerenciamento de itens.
- 👤 **Autenticação**: Sistema de login e cadastro de usuários.
- 📱 **Responsivo**: Design adaptável para desktop, tablet e mobile.
- 🎨 **Galeria de Imagens**: Visualização detalhada de produtos.
- 📊 **Dashboard de Pedidos**: Visualização de pedidos realizados.

## 🛠️ Tecnologias Utilizadas

- **React**: Biblioteca JavaScript para construção de interfaces.
- **Vite**: Ferramenta de build rápida e moderna.
- **Tailwind CSS**: Framework CSS utilitário para estilização.
- **React Router**: Navegação entre páginas.
- **Context API**: Gerenciamento de estado global (carrinho, autenticação).
- **ESLint**: Linting para manter a qualidade do código.

## 🚀 Como Executar o Projeto

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn

### Instalação

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/loja-drip.git
   cd loja-drip
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Execute o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```

4. Abra seu navegador e acesse `http://localhost:5173`.

### Build para Produção

Para gerar uma versão otimizada para produção:
```bash
npm run build
```

## 📁 Estrutura do Projeto

```
loja-drip/
├── public/                 # Arquivos estáticos
├── src/
│   ├── components/         # Componentes reutilizáveis
│   │   ├── HomePage/       # Componentes específicos da home
│   │   └── AbaProdutos/    # Componentes de listagem de produtos
│   ├── contexts/           # Contextos React (carrinho, etc.)
│   ├── data/               # Dados mock (produtos)
│   ├── pages/              # Páginas da aplicação
│   ├── services/           # Serviços (API)
│   └── assets/             # Imagens e recursos
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests. Este projeto é educativo e visa o aprendizado coletivo.

---

**Desenvolvido com ❤️ por Pedro Vinicius Rodrigues**
