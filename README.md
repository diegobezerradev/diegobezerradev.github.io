# diegobezerradev.github.io

Site oficial de desenvolvedor para hospedar **Políticas de Privacidade**, páginas de suporte e o arquivo único `app-ads.txt` de todos os aplicativos e jogos (mantendo os repositórios de código-fonte privados).

## Estrutura Multi-App

```text
.
├── .nojekyll
├── app-ads.txt                 # Arquivo único na raiz do domínio (válido para TODOS os apps no AdMob)
├── index.html                  # Vitrine com os cards de todos os apps/jogos
├── symo/                       # Exemplo: app SYMO
│   ├── index.html              # https://diegobezerradev.github.io/symo/
│   └── privacy-policy.html     # https://diegobezerradev.github.io/symo/privacy-policy.html
└── <novo-app>/                 # Para cada novo app ou jogo:
    ├── index.html              # https://diegobezerradev.github.io/<novo-app>/
    └── privacy-policy.html     # https://diegobezerradev.github.io/<novo-app>/privacy-policy.html
```

## Como adicionar um novo App ou Jogo

1. Crie uma pasta com o nome curto do app (ex.: `meu-jogo/`).
2. Copie `symo/privacy-policy.html` para `meu-jogo/privacy-policy.html` e ajuste nome, `applicationId` e recursos usados (AdMob, Billing, etc.).
3. Adicione um novo `<article class="app-card">` na grade em `index.html`.
4. Faça `git push` — em ~30 segundos estará no ar em:
   - `https://diegobezerradev.github.io/meu-jogo/privacy-policy.html`
5. No **Google Play Console** de **todos** os seus apps, use sempre:
   - **Site do desenvolvedor:** `https://diegobezerradev.github.io`
   - Assim o único arquivo `https://diegobezerradev.github.io/app-ads.txt` cobre **todos** os seus apps e jogos no Google AdMob automaticamente!
