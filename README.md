# Bat Pass Generator

Aplicativo mobile gerador de senhas com temática do Batman, feito com React Native, Expo e TypeScript.

## Como funciona

A tela principal (`src/screens/Home`) exibe o logo do Batman e um campo com a senha gerada. Com os botões da tela é possível:

- **GENERATE** — gerar uma nova senha;
- **COPY** — copiar a senha gerada para a área de transferência (via `expo-clipboard`).

As senhas têm 8 caracteres, sorteados entre letras maiúsculas, letras minúsculas, números e caracteres especiais. A lógica de geração fica em `src/services/passwordService.ts`.

## Estrutura

- `App.tsx` — ponto de entrada do app, que renderiza a tela `Home`;
- `src/screens/Home/` — tela principal;
- `src/components/` — componentes `BatLogo` (logo) e `BatButton` (botões de gerar e copiar);
- `src/services/passwordService.ts` — geração das senhas;
- `assets/` — imagens e ícones do app.

## Stack

- React Native + Expo
- TypeScript
- `expo-clipboard` para copiar a senha

## Como rodar

```bash
npm install
npm start
```

Depois, abra o projeto no emulador ou no celular com o aplicativo Expo Go, seguindo as instruções do terminal. Também há os scripts `npm run android`, `npm run ios` e `npm run web`.
