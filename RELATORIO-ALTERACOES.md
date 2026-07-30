# Relatório de revisão — IS Patrimônio

Data da revisão: 29/07/2026

## Resumo

Foi realizada uma revisão técnica do pacote estático, com atualização completa da identidade do aplicativo, correções de responsividade, ajustes específicos para Safari/iPhone, melhorias no PWA/service worker e correções funcionais identificadas durante a inspeção do código.

## Arquivos alterados

- `index.html`
- `manifest.json`
- `sw.js`
- `README.md`
- `icon-192.png`
- `icon-512.png`

## Arquivos adicionados

- `assets/logo-is-patrimonio.png`
- `icon-maskable-512.png`
- `apple-touch-icon.png`
- `favicon.ico`
- `favicon-16.png`
- `favicon-32.png`
- `.nojekyll`
- `RELATORIO-ALTERACOES.md`

## Arquivo removido

- `icon.svg` — continha a identidade anterior e deixou de ser referenciado.

## Arquivos preservados sem alteração

- `config.js`
  - SHA-256: `86cf917cb2366aab39dd2ee133dd1b10f9df6fd2072f41ce8e7552e417865b83`
- `supabase/schema.sql`
  - SHA-256: `a2dfea503ba76076bfb633d5f0ce91b95fa534f5d906032f65e911b84806f78d`

Nenhuma tabela, migration, política RLS, função, trigger, credencial, URL ou chave do Supabase foi modificada.

## Bugs e problemas encontrados

1. Os arquivos `icon-192.png` e `icon-512.png` tinham dimensões reais de 1254 × 1254, apesar dos nomes indicarem tamanhos diferentes.
2. O `manifest.json`, cabeçalho, tela de login e metatags ainda utilizavam o nome anterior.
3. O cabeçalho podia ultrapassar a largura de iPhones menores devido à soma da marca, texto e três botões de tema.
4. O aplicativo usava `100vh`, comportamento que pode causar cortes no Safari móvel quando as barras do navegador ou o teclado virtual aparecem.
5. As safe areas laterais do iPhone não eram consideradas.
6. Campos com fonte inferior a 16 px podiam provocar zoom automático no Safari ao receber foco.
7. A regra global `-webkit-appearance:none` também atingia checkbox e radio, podendo prejudicar a exibição desses controles no Safari.
8. A barra de navegação inferior ocupava toda a janela mesmo quando o conteúdo estava limitado ao frame desktop.
9. O gráfico SVG utilizava `overflow:visible`, o que podia causar conteúdo excedente em telas estreitas.
10. Campos de valores do painel administrativo tinham largura fixa e podiam comprimir ou cortar o nome do ativo.
11. A linha de edição de metas de categoria podia exceder a tela em smartphones.
12. A leitura de números tratava qualquer ponto como separador de milhar; entradas como `123.45` podiam virar `12345`.
13. Limpar um valor de ativo e salvar não zerava o valor anterior no banco, pois campos vazios eram omitidos do `upsert`.
14. Os rascunhos de categorias eram inicializados apenas uma vez; categorias adicionadas ou recebidas por realtime podiam ficar sem estado de edição e gerar erro ao salvar.
15. Estados de aporte e patrimônio não eram sincronizados quando os dados selecionados eram atualizados sem mudança do ID.
16. A criação de um novo snapshot podia deixar um registro parcial caso a gravação dos valores falhasse depois da criação do mês.
17. A lista de recursos externos do service worker não correspondia exatamente aos arquivos usados pelo `index.html`.
18. O `config.js` não possuía fallback offline no cache, impedindo o carregamento do shell em determinadas situações sem rede.
19. O registro do service worker não solicitava verificação imediata de atualização.
20. Cálculos percentuais não protegiam todos os casos de divisão por zero.

## Correções realizadas

- Aplicação do novo logo no cabeçalho, login, favicon, Apple Touch Icon e ícones PWA.
- Geração de ícones reais em 16, 32, 180, 192 e 512 px.
- Criação de ícone maskable dedicado, com área segura para launchers Android.
- Remoção do fundo externo ao emblema no arquivo principal, mantendo transparência ao redor do círculo.
- Alteração da marca visível para **IS Patrimônio**.
- Atualização de título, metatags, nome do PWA e documentação.
- Inclusão de `mobile-web-app-capable`, `application-name`, descrição e favicons compatíveis.
- Ajustes de safe area nos quatro lados da tela.
- Uso de `100dvh` e `visualViewport` para reduzir cortes com Safari e teclado virtual.
- Redução adaptativa da marca e do seletor de temas em telas estreitas.
- Correção de largura da navegação inferior e dos botões.
- Fontes de formulário com 16 px em dispositivos móveis para evitar zoom automático.
- Preservação da aparência nativa de checkbox e radio.
- Campos numéricos com `inputMode="decimal"` para teclado adequado no iPhone.
- Grids, valores, cabeçalho administrativo e linhas de categorias adaptados para smartphones.
- Parser monetário compatível com formatos `1.234,56`, `1234,56` e `1234.56`.
- Campos vazios de patrimônio passam a ser gravados como zero.
- Sincronização dos rascunhos após atualizações realtime.
- Guarda para ausência de mês ao salvar aportes ou valores.
- Rollback do snapshot recém-criado se a gravação dos valores falhar.
- Tratamento de erro no logout.
- Proteção contra divisão por zero em indicadores.
- Atualização do cache PWA e alinhamento das URLs externas com o HTML.

## Funcionalidades inspecionadas/testadas

- Carregamento e validação da configuração do Supabase.
- Verificação de sessão.
- Login e logout pelo fluxo de código.
- Carregamento paralelo de categorias, ativos, snapshots, valores e aportes.
- Atualização realtime das cinco tabelas utilizadas.
- Dashboard principal.
- Histórico por ano e mês.
- Análise por período.
- Gráficos SVG.
- Temas escuro, claro e Burn.
- Cadastro, edição, ativação/desativação e exclusão de ativos.
- Criação e atualização de snapshots mensais.
- Registro de aportes.
- Cadastro, edição e exclusão de categorias.
- Cálculos de totais, crescimento, aportes e alocação.
- Mensagens de erro, toast e estados de carregamento.
- Manifesto PWA.
- Registro, instalação, ativação e atualização do service worker.
- Estrutura para publicação em subdiretório do GitHub Pages.
- Sintaxe do JavaScript/JSX.
- Existência e dimensões dos arquivos de imagem.
- Ausência de referência ao logo antigo.
- Preservação byte a byte de `config.js` e `supabase/schema.sql`.

## Testes concluídos com sucesso

- Validação sintática do bloco JavaScript/JSX com o compilador TypeScript em modo JSX.
- Validação JSON do `manifest.json`.
- Validação sintática do `sw.js` com Node.js.
- Verificação de todos os caminhos locais referenciados no HTML, manifesto e service worker.
- Verificação das dimensões reais dos ícones.
- Verificação de transparência do logo principal e dos ícones comuns.
- Verificação de que o pacote não contém chave `service_role`.
- Verificação de que os hashes de `config.js` e `supabase/schema.sql` permanecem iguais aos originais.
- Verificação estática de layout para larguras de 320, 375, 390, 430, 768, 1024 e 1440 px.

## Limitações de validação

- Não foi realizado login real nem escrita no banco para evitar alterações nos dados publicados do usuário.
- Testes reais de CRUD, RLS, realtime e autenticação dependem de credenciais válidas e de uma sessão controlada no Supabase.
- O ambiente de revisão não disponibilizou acesso de rede completo aos CDNs e ao projeto Supabase; por isso, a validação em navegador foi complementada por inspeção estática, validação sintática e testes locais dos arquivos.
- O modo offline mantém o shell do aplicativo, mas dados financeiros e autenticação continuam dependendo do Supabase.
- A validação final em um iPhone físico deve ser feita após a publicação, especialmente para teclado, instalação PWA e safe areas.

## Orientações finais para publicação

1. Faça backup do repositório atual.
2. Extraia o pacote e envie todos os arquivos para a raiz do repositório.
3. Confirme que `config.js` continua presente e não foi substituído por um arquivo de exemplo.
4. Publique pela branch `main` e pasta `/ (root)` em **Settings → Pages**.
5. Aguarde o deploy terminar.
6. Abra a aplicação em janela anônima e valide o login.
7. No iPhone, remova o atalho antigo da Tela de Início antes de instalar novamente, para garantir a atualização do nome e do ícone.
8. Caso o navegador mantenha a versão anterior, faça uma recarga completa ou limpe os dados do site uma única vez.

## Checklist final

- [x] Nome exibido: **IS Patrimônio**.
- [x] Novo logo aplicado no aplicativo e PWA.
- [x] Integração do Supabase preservada.
- [x] Banco de dados e schema não alterados.
- [x] Correções de responsividade para iPhone e telas pequenas.
- [x] Safe areas e teclado virtual considerados.
- [x] Erros funcionais identificados no código corrigidos.
- [x] Manifesto e service worker atualizados.
- [x] Pacote completo preparado para GitHub Pages.
