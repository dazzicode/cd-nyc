# cd-nyc

Contagem regressiva comemorativa para viagem a Nova York (`Vue 3 + TypeScript + Vite`) com estética **Midnight Manhattan & Art Déco**.

## Configuração da viagem

As datas, códigos de rota (`GRU → JFK`) e textos exibidos ficam centralizados em `TRIP_CONFIG` no arquivo `src/App.vue`.

## Como rodar localmente

```bash
npm install
npm run dev
```

## Como fazer deploy no GitHub Pages (`gh-pages`)

O projeto está configurado com `base: '/cd-nyc/'` em `vite.config.ts` e com a pasta `dist/` liberada no `.gitignore`.

### 1. Gerar o build de produção
Execute na raiz do projeto para validar os tipos e atualizar a pasta `dist/`:

```bash
npm run build
```

### 2. Commitar as alterações e a pasta `dist/` na `main`
```bash
git add .
git commit -m "atualiza build do countdown nyc"
git push origin main
```

### 3. Publicar a pasta `dist/` na branch `gh-pages`
```bash
git subtree push --prefix dist origin gh-pages
```

> Se o Git retornar erro de *non-fast-forward* ao atualizar a `gh-pages`, force a atualização da subárvore de `dist/`:
> ```bash
> git push origin $(git subtree split --prefix dist main):gh-pages --force
> ```

### 4. Conferir no GitHub
No repositório, acesse **Settings → Pages** e confirme que **Source** está configurado como **Deploy from a branch**, selecionando a branch **`gh-pages`** e a pasta **`/ (root)`**.

---


```
VERSION: 0.0.2-nyc
```

