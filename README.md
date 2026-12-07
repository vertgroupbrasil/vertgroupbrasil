<div align="center">

# vertgroupbrasil

O site institucional da Vert Group, em
[vertgroup.com.br](https://www.vertgroup.com.br).

</div>

O site apresenta a Vert: o problema que ela resolve, como funciona o
trabalho com o cliente, os níveis de complexidade, os princípios e as
perguntas frequentes. Tem também uma calculadora em `/calculadora`.

<div align="center">

## Como rodar

</div>

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000). A página principal
está em `app/page.tsx` e cada seção em `components/sections/`. O menu fica
em `config/navigation.ts`.

<div align="center">

## Publicação

</div>

A Vercel publica pela integração com o GitHub: todo PR ganha uma prévia e
o merge na `master` publica em produção.

Next.js, Tailwind CSS e componentes shadcn/ui.
