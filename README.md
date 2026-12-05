# Cifra para baixo

App web (PWA) para músicos: lê cifras em PDF ou texto, converte os acordes para as notas do contrabaixo (ou mantém a cifra original), marca as partes da música, monta um repertório e mostra tudo em modo **revista** para o palco. Funciona offline e guarda os dados no próprio aparelho (IndexedDB).

## Estrutura

```
cifra-baixo/
├── app/                  ← o app que vai para o iPad (é isto que se publica)
│   ├── index.html        ← todo o código: HTML, CSS e JavaScript
│   ├── sw.js             ← service worker (funcionamento offline)
│   ├── manifest.webmanifest
│   ├── icons/            ← ícones do app
│   ├── lib/              ← jsPDF (MIT) e pdf.js (Apache 2.0), locais para rodar offline
│   └── LEIA-ME.md        ← passo a passo de instalação no iPad
├── versao-claude/
│   └── index.html        ← a mesma página na versão que roda no link do Claude
├── package.json
└── README.md
```

## Rodar no computador

Precisa de Node.js instalado.

```bash
npm start
```

Abra http://localhost:5173. O service worker e o banco funcionam em `localhost`. Se você abrir o `index.html` direto, com dois cliques, o app funciona, mas sem a parte offline.

## Publicar e instalar no iPad

O app é publicado sozinho no GitHub Pages a cada `push` na `main` que mexa em `app/` (workflow em `.github/workflows/pages.yml`):
**https://fernandesteu.github.io/cifra-baixo/**

1. Na primeira vez, em Settings → Pages → Source, escolha **GitHub Actions**. (Alternativa: arrastar a pasta `app/` para https://app.netlify.com/drop.)
2. No iPad, abra o endereço no Safari e toque em **Compartilhar → Adicionar à Tela de Início**.
3. Abra sempre pelo ícone.

Detalhes em `app/LEIA-ME.md`.

## Publicar uma versão nova

1. Edite `app/index.html`.
2. Em `app/sw.js`, mude o valor de `VERSAO` (por exemplo, `cifra-baixo-v2`). Sem isso, o iPad continua usando a versão guardada.
3. Faça commit e push na `main`: o GitHub Pages publica sozinho. No iPad, abra o app com internet, feche e abra outra vez.

O repertório não se perde em atualizações, porque fica no IndexedDB do aparelho.

## Onde estão os dados
- **Banco:** IndexedDB `cifra-baixo`. O store `songs` guarda `{ id, title, text, updated }` e o store `meta` guarda a chave `order`, com a ordem do repertório.
- **Preferências:** `localStorage`, com o modo Baixo/Original, o tamanho da letra e a última cifra aberta.
- **Compartilhar / backup:** os botões Compartilhar repertório e Importar repertório usam um `.json` com `{ app, tipo: "repertorio", versao, exportado, ordem, musicas[] }`. A importação deixa escolher entre substituir o repertório ou adicionar ao final.

## Formato da cifra (texto)
- Linha de acordes acima da linha de letra, alinhados por coluna (fonte monoespaçada).
- `[Refrão]`, `[Estrofe 1]`…: começo de uma parte.
- `{Cresce}`, `{Pausa}`…: comentário, que aparece em azul na folha e na revista.
- No editor, `/` no começo da linha abre o menu de partes e comentários.
