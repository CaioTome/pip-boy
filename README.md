# Pip-Boy — Wasteforged

> ⚠️ **AVISO DE MIGRAÇÃO:** Este repositório foi migrado para o **[Worldforged](https://caiotome.github.io/worldforged/)** ([CaioTome/worldforged](https://github.com/CaioTome/worldforged)).
> No **final de janeiro de 2027**, este repositório e este site serão **deletados definitivamente** para que apenas o Worldforged permaneça ativo.
> Antes disso, faça seu backup em **Menu lateral → Dados & Backup → Exportar Dados da Campanha (`.json`)** e carregue o arquivo no Worldforged em **Menu lateral → Dados & Backup → Carregar Dados da Campanha**.

Aplicação web offline-first (PWA) para jogar **Wasteforged** (adaptação pós-apocalíptica sobre *Ironsworn: Starforged* e *Sundered Isles* — Shawn Tomkin, CC BY 4.0).

**Acesse online:** https://caiotome.github.io/pip-boy/

## Como executar localmente

```bash
# 1. Compilar o dataforged local
cd dataforged
yarn install && yarn build

# 2. Rodar o app (Quasar PWA/SPA)
cd ../stargazer
yarn install
npx quasar dev
```
