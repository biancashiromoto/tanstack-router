# TanStack Market

Loja fictícia criada para explorar o roteamento com [TanStack Router](https://tanstack.com/router). Os produtos, usuários e carrinhos vêm da API pública [DummyJSON](https://dummyjson.com).

<!-- Escreva aqui, com suas palavras, por que você criou o projeto e o que queria aprender. -->

## O que dá para fazer

- Ver os destaques da página inicial
- Navegar por categorias, com paginação
- Buscar produtos com autocomplete (a partir de 2 caracteres)
- Ver detalhes e avaliações de um produto
- Entrar com um usuário de teste
- Ver o perfil e o carrinho desse usuário (somente leitura)

> Os descontos exibidos são **simulados**: a aplicação os gera com um componente aleatório.

## O que o projeto explora

| Recurso | Onde ver |
|---|---|
| Rotas baseadas em arquivos, com parâmetros tipados | `src/routes/` |
| Rotas protegidas com `beforeLoad` e redirecionamento | `_auth.tsx` |
| Carregamento de dados antes da renderização, com cache do TanStack Query | `_product.tsx` e `services/` |
| Paginação guardada na URL e validada com `validateSearch` | `_product.$category.tsx` |
| Divisão de código por rota | `vite.config.ts` |
| Pré-carregamento de rotas por intenção de navegação | `main.tsx` |
| Componentes compostos (`Card.Root`, `Card.Media`, `Card.Content`) | `components/Card/` |

## Stack

React 19, TypeScript (modo estrito), TanStack Router, TanStack Query, Material UI, Sass e Vite.

## Como rodar

Requer Node.js 18, 20 ou 22 em diante.

```bash
git clone https://github.com/biancashiromoto/tanstack-router.git
cd tanstack-router
npm install
npm run dev
```

A aplicação abre em `http://localhost:3000`.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção e checagem de tipos |
| `npm run serve` | Serve o build localmente |

### Usuário de teste

Usuário `emilys`, senha `emilyspass`. É uma credencial pública da DummyJSON.

## Limitações conhecidas

- A autenticação é apenas demonstrativa: os dados do usuário ficam no `localStorage`, e a proteção de rotas acontece só no navegador.
- O carrinho não permite adicionar nem remover itens.
- Ainda não há testes automatizados nem CI.
- O pacote principal passa de 500 kB após a minificação.
- A acessibilidade ainda não foi auditada.
