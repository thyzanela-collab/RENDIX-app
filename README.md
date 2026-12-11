# RENDIX

Aplicativo Android de controle financeiro para motoristas de aplicativo, desenvolvido com React Native e Expo. A interface usa tema escuro com detalhes amarelos; ganhos, despesas, meta diária e relatórios básicos ficam salvos localmente no aparelho.

## Executar

```sh
cd mobile
npm install
npx expo start
```

Use o Expo Go para testar durante o desenvolvimento ou `npx expo run:android` para executar em um dispositivo/emulador Android.

## Estrutura

- `mobile/App.tsx`: painel, lançamentos, relatórios, ajustes e formulários.
- `mobile/app.json`: identidade e configuração Expo.

## Escopo da primeira versão

Inclui cadastro local de ganhos e despesas, resumo diário, cálculo do lucro líquido, meta diária editável, perfil personalizado do motorista e do veículo, jornada diária com horas e quilômetros, gráficos semanais/mensais interativos e exportação compartilhável em PDF e CSV compatível com Excel. O layout se adapta a celulares e tablets em ambas as orientações. Os dados permanecem salvos localmente no aparelho.
