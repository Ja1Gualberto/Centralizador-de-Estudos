# Levantamento inicial — migração do protótipo

Este registro descreve o estado **antes da entrevista**. Para consultar as decisões tomadas depois, veja os [requisitos da primeira versão](requisitos.md) e as [etapas de implementação](etapas.md).

## Objetivo

Planejar por etapas a migração do protótipo de estudos de residência para uma aplicação Laravel + React, reaproveitando o visual, os fluxos, as regras e o acervo existentes. Entrevistar o usuário antes de fechar o escopo da primeira versão.

## Requisitos

- Usar PHP (Laravel) e React. Nesta fase, fazer levantamento e planejamento antes de implementar.
- Pedido registrado: “Quero que me faca as seguinte perguntas e gerando um planejamento de implementacao por etapas sem perder oque ja foi feito hoje em @index.html @banco.json apenas reaproveitando oque existe nesses arquivos:”
- Conduzir as 13 perguntas reapresentadas pelo usuário: público e foco; três fluxos prioritários; login, sincronização e migração; múltiplos planos e progresso; cronograma; temas e materiais; classificação das questões; curadoria; cadastro e importação; treino e simulado; revisões e flashcards; desempenho e módulos USP; visual, celular, instalação e uso offline.

## Decisões no momento do levantamento

- O usuário havia confirmado apenas a stack e o reaproveitamento dos dois arquivos. As 13 perguntas ainda estavam sem resposta.
- Sugestões ainda não aprovadas naquele momento: Laravel + React com Inertia no mesmo projeto; Residência em Psicologia como plano inicial; separar plano, tema e edição de prova; priorizar rotina diária, questões e revisão de erros, e flashcards.

## Estado do trabalho no momento do levantamento

### Concluído

- Inspeção somente leitura dos arquivos e do Git. Levantamento inicial entregue com as 13 perguntas e a proposta técnica.
- Inventário confirmado: 44 temas no HTML; 583 questões no JSON (535 reais e 48 autorais), 9 casos, 7 questões anuladas, 55 com gabarito não oficial e 4 com imagem ausente. Há questões associadas a temas marcados como exclusivos da outra prova.
- Até aquele momento, o assistente não havia alterado arquivos, feito commits ou enviado mudanças. O `git status --short` já mostrava os dois arquivos da raiz como não rastreados e as versões em `Residência Psi 2027/` como removidas.

### Em andamento

- Conduzir a entrevista e apresentar um plano incremental indicando o que seria reaproveitado e como verificar que nada se perdeu.

### Dependências

- O escopo definitivo dependia das respostas da entrevista.
- A migração pessoal depende dos dados acessíveis no navegador original e/ou no armazenamento do Claude. Esses dados não estão no `banco.json`.

## Próximos passos previstos

1. Apresentar as perguntas na conversa, por blocos se útil, e oferecer um plano provisório enquanto as decisões estiverem em aberto.
2. Ordenar o plano em preservação e inventário, base Laravel + React e importação, migração dos fluxos prioritários, demais módulos existentes e validação antes da troca.
3. Ajustar a ordem e os critérios de aceite conforme as respostas. Prever conferência de contagens, IDs e vínculos, importação repetível sem duplicação e verificação dos dados pessoais acessíveis antes de substituir o protótipo.

## Arquivos de referência

- [`index.html`](../index.html): protótipo com Hoje, Cronograma, Conteúdos, Flashcards, Simulados, Desempenho, Currículo USP e Provas. Concentra estilos, catálogo de temas e regras de estudo.
- [`banco.json`](../banco.json): acervo versionado (`v: 1`) com questões, alternativas, gabaritos, metadados, vínculos com temas e casos dissertativos.

## Regras e armazenamento do protótipo

- Parte do estado é gravada no `localStorage` (`rp-state`, `rp-att`, `rp-run`, `rp-essay-<id>`). O protótipo usa `window.claude.use('db')` para sincronização e recursos como flashcards, questões e casos cadastrados, dissertativas e currículo.
- O cronograma tem temas novos de segunda a quinta, revisão na sexta e simulados em sábados alternados. As revisões de tema ocorrem em 7, 30 e 60 dias, e os flashcards têm uma fila própria por dificuldade.
- O simulado revela o gabarito no final, avisa quando o tempo acaba e pode ser retomado no mesmo navegador. No momento do levantamento, a correção imediata e a retomada em outro dispositivo ainda estavam em aberto.
