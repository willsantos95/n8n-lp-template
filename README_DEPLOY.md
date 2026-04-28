# Projeto convertido para Vite SPA

Este projeto foi convertido de TanStack Start/SSR/Worker para React + Vite SPA estática.

## Build esperado

Ao rodar:

```bash
npm install
npm run build
```

O Vite deve gerar:

```txt
dist/index.html
dist/assets/
```

## Deploy no EasyPanel

Use o Dockerfile incluído no projeto.

Configuração do app:

```txt
Port: 80
```

O container usa Nginx para servir os arquivos estáticos.

## Arquivos principais alterados

- Criado `index.html`
- Criado `src/main.tsx`
- Criado `src/App.tsx`
- Alterado `vite.config.ts`
- Alterado `package.json`
- Alterado `Dockerfile`
- Criado `nginx.conf`
- Removido TanStack Start/Router/Cloudflare Worker
