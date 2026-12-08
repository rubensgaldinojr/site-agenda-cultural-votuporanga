# Continuar daqui (nota de passagem para uma nova sessão do Claude)

> Leia este arquivo primeiro, depois `radio-agenda-cultural-site/BACKLOG.md` (fases, itens, decisões) e
> `radio-agenda-cultural-site/themes/rac-kadence-child/README.md` (o que cada parte do tema faz).
> Atualizado em dezembro/2026, ao trocar de conta Claude.

## O projeto
Site da **Rádio Agenda Cultural** (Votuporanga, SP), em WordPress: **tema filho do Kadence** (`radio-agenda-cultural-site/themes/rac-kadence-child`) com
templates PHP que reproduzem os mockups de `radio-agenda-cultural-site/docs/mockups/*.dc.html`, usando dados reais do WP (CPT `estacao` via ACF,
CPT `livro`, posts, comentários, usuários). Plugins próprios que **não devem ser alterados**: `racr-player-radio` (player persistente) e
`catalogo-livros-rac`. ACF é a versão **gratuita** (campos criados por código, sem Repeater/Galeria). Plugins do site: ACF, CPT UI, Rank Math, LiteSpeed Cache.

## Onde estamos
| Item | Situação |
|---|---|
| Fases 1, 2, 3A, 3B-1, 3B-2, 4 e 5A | ✅ testadas no site real e **mergeadas na `main`** (tema **0.7.2**, PRs #1 a #6) |
| **Fase 5B (Contato)** | 🔨 código pronto e testado no simulador (tema **0.8.0**), **ainda NÃO mergeada**: está na branch `claude/amazing-davinci-glkobd`, aguardando o teste do Rubens no site real (principalmente a entrega do e-mail) |
| Logos e favicon | ✅ gerados em `radio-agenda-cultural-site/docs/logos/` (LEIA-ME lá); também na branch acima, não mergeados; o Rubens sobe no WordPress por conta própria (Personalizar → Identidade do site) |
| Fase 5C (revisão geral) | ⏳ acessibilidade, desempenho, 404, SEO (Rank Math), conferência final, domínio final |
| E-mail do domínio (Hostinger) | ⏳ criar `contato@radioagendacultural.com.br`, DNS (MX/SPF/DKIM), SMTP no WordPress; o Rubens quer ajuda passo a passo; depois trocar o "E-mail de destino" da página Contato |

**Importante:** a branch de trabalho tem **3 commits à frente da `main`** (logos, backlog e Contato 0.8.0). Uma sessão nova deve partir **dessa branch** (ou, se ela
já tiver sido mergeada, da `main`), nunca da `main` antiga. Antes de qualquer coisa, rode `./radio-agenda-cultural-site/scripts/verificar-estado.sh`.

## Como o Rubens trabalha (combinados)
- Fala português. Comentários de código em português. Explicar o plano **antes** de codar e avisar o que é arriscado ou precisa de teste manual.
- Fluxo de cada etapa: **planejar → implementar na branch → testar no simulador → o Rubens sobe o zip e testa no site real → aprova → só então PR → merge → reiniciar a branch a partir da `main`**.
- **Nunca abrir PR sem aprovação explícita.** O Rubens faz o merge **pelo navegador** (botão do GitHub). **O Claude deve sempre indicar explicitamente a hora de fazer o merge**, com o passo a passo (Merge pull request → Confirm merge), e **não** pedir para clicar em "Delete branch".
- Depois do merge: `git fetch origin && git checkout -B <branch-de-trabalho> origin/main && git push --force-with-lease -u origin <branch-de-trabalho>`.
- A cada etapa entregue, dar **um comando único** para ele rodar no Terminal do Mac e **destacar a versão do tema** a subir. O caminho local dele tem espaços (usar aspas):
  ```bash
  cd "/Users/administrador/Documents/Radio Agenda Cultural/site-agenda-cultural-votuporanga" && git fetch origin && git checkout <branch> && git pull && ./radio-agenda-cultural-site/scripts/verificar-estado.sh && ./radio-agenda-cultural-site/scripts/gerar-zip-tema.sh
  ```
  O zip sai em `radio-agenda-cultural-site/themes/rac-kadence-child-<versão>.zip`; a versão vem do `style.css` da pasta em que ele está (por isso confirmar a branch antes).
- Se o macOS pedir senha/keychain do GitHub: orientar **Negar**, concluir pelo navegador; se aparecer prompt de Username/Password no terminal: Ctrl+C.
- Decisões de produto já tomadas estão na seção "Decisões tomadas" do BACKLOG (não reabrir sem motivo). Tudo provisório (textos do mockup) fica até o Rubens enviar os reais.

## Regras técnicas que não podem ser quebradas
- Todo template tem **exatamente um** `<main id="primary">`; o player (no `wp_footer`) fica fora dele. O plugin faz **navegação persistente** (troca só o `#primary` por fetch,
  o áudio não para): por isso filtros são **links** (não formulários GET), formulários enviam por **fetch**, scripts novos usam `RAC.aoCarregar(fn)` ou delegação, e
  tudo que é ligado fora do `#primary` (window, timers, observers) é desligado antes de religar. Scripts dentro do conteúdo trocado não executam.
- Cores só por `var(--token)` de `assets/css/tema.css` (claro/escuro por `data-theme`); ponto de quebra 900px; sem cores soltas (os testes conferem).
- O Kadence pinta todo `<button>` em hover/foco (fundo azul/sombra): botões do tema precisam de reset (veja o bloco "BOTÕES x KADENCE" em `base.css`).
- Em formulário com campo oculto `name="action"`, **`form.action` vira o input**: usar `form.getAttribute('action')`.
- Páginas podem estar em cache (LiteSpeed): formulários não usam nonce; anti-spam = campo-armadilha + tempo mínimo + limites.

## Testes (simulador, fora do WordPress)
`radio-agenda-cultural-site/tests/harness/` (README lá). Servidor: `php -S localhost:8099 router.php` dentro dessa pasta. Playwright já vem no ambiente
(`NODE_PATH=$(npm root -g) node teste-XXXX.js`). Suítes: `teste.js`, `teste-fase2.js`, `teste-fase3a.js`, `teste-fase3b1.js`, `teste-fase3b2.js` (~4 min),
`teste-fase4.js`, `teste-pontos.js`, `teste-sobre.js`, `teste-contato.js` e PHP puro (`teste-home.php`, `teste-conteudo.php`, `teste-fase4.php`, `teste-sobre.php`,
`teste-contato.php`). O simulador **não** executa SQL, não envia e-mail de verdade e não tem Kadence/ACF/LiteSpeed reais: o que depende disso é testado no site real.
Antes de entregar qualquer mudança: rodar tudo (regressão completa) e só entregar com 0 falhas.

## Próximos passos sugeridos
1. O Rubens sobe o **0.8.0**, testa o formulário de Contato no site real (e-mail chegou? caiu em spam? aparece em "Mensagens de contato"?) e responde.
2. Corrigir o que aparecer; ele aprova; **indicar explicitamente a hora do merge** (PR com a 5B + logos); reiniciar a branch.
3. Ajudar com o **e-mail do domínio na Hostinger** (B-63) e trocar o destino do formulário.
4. **Fase 5C**: revisão geral (B-61) e a conversa sobre B-62 (busca, política de privacidade/LGPD, imagem de compartilhamento Open Graph).
5. Pendências com ele: dados reais da Home e do Sobre (B-46), imagens reais dos topos (B-38), mockup da Literatura (B-03), "Permitir comentários" na Home (B-47).
