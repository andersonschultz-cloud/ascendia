# IS Patrimônio

Aplicativo web/PWA para gestão e acompanhamento de patrimônio pessoal, publicado como site estático no GitHub Pages e integrado ao Supabase.

## Estrutura do projeto

```text
IS-Patrimonio/
├── index.html
├── config.js
├── manifest.json
├── sw.js
├── favicon.ico
├── favicon-16.png
├── favicon-32.png
├── apple-touch-icon.png
├── icon-192.png
├── icon-512.png
├── icon-maskable-512.png
├── assets/
│   └── logo-is-patrimonio.png
├── supabase/
│   └── schema.sql
└── RELATORIO-ALTERACOES.md
```

## Supabase

A integração existente foi preservada. Os arquivos `config.js` e `supabase/schema.sql` não foram alterados nesta revisão.

- Não use uma chave `service_role` no front-end.
- A chave presente no `config.js` deve continuar sendo somente a chave pública/anon já utilizada pelo aplicativo.
- Não é necessário executar migrations ou alterar tabelas para publicar esta versão.

## Publicação no GitHub Pages

1. Extraia o pacote.
2. Envie **todo o conteúdo da pasta** para a raiz do repositório no GitHub.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`.
6. Salve e aguarde a conclusão do workflow do GitHub Pages.
7. Após a publicação, abra a URL e faça uma recarga completa para atualizar o service worker.

## Instalação no iPhone

1. Abra a URL publicada no Safari.
2. Toque em **Compartilhar**.
3. Selecione **Adicionar à Tela de Início**.
4. O nome instalado será **IS Patrimônio**.

## Cache e modo offline

O service worker mantém em cache o shell do aplicativo, o novo logo, os ícones, o manifesto e as bibliotecas carregadas. A autenticação e os dados financeiros continuam dependendo da conexão com o Supabase e não são armazenados pelo service worker.

## Validação

Consulte `RELATORIO-ALTERACOES.md` para a relação de arquivos alterados, bugs corrigidos, testes realizados, limitações e checklist de publicação.
