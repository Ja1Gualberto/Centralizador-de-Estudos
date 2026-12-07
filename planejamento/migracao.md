# Migração do protótipo

## Fontes e conteúdo a preservar

| Fonte | Conteúdo |
|---|---|
| [`index.html`](../index.html) | Catálogo de temas com IDs, grupos, pesos e referências; sequência `ORDER`; regras de `schedule`, `due`, `fcQueue` e `nextIvl`; critérios do currículo em `CVC`; guia, bibliografia e CSS. |
| [`banco.json`](../banco.json) | Versão 1: **583 questões** (535 reais e 48 autorais) e **9 casos** (3 com espelho). Conservar IDs, banca, edição/origem, número, seção, enunciado, alternativas, gabarito, comentário, classificação e sinalizações quando disponíveis. |
| Navegador do protótipo | `rp-state` (ajustes, plano, progresso por tema, anotações, conclusões por data, registro de minutos e contagem de novos flashcards), `rp-att` (tentativas locais), `rp-run` (simulado em andamento) e `rp-essay-*` (rascunhos). |
| Armazenamento do Claude | `state/main` e as coleções `questions`, `attempts`, `cases`, `essays`, `cards` e `cv`. Podem conter registros ausentes do JSON e do navegador. |

## Revisão prévia do acervo

1. Cruzar os IDs de tema das questões com `TOPICS`. Preparar uma lista para revisar divergências entre o tema atribuído e o rótulo “Só ENARE” ou “Só USP”, além da questão hoje sem tema.
2. Conferir os vínculos com o edital de referência sem reescrever o histórico das edições. Confirmar o tema de cada item revisado e conservar os dados de origem.
3. Identificar as **7 anuladas**, as **55 com gabarito não oficial** e os **4 enunciados que indicam imagem ausente**. Preservar todos os registros. Anuladas e dependentes de imagem ausente só ficam na consulta; gabaritos não oficiais ficam no treino com aviso. Registrar edições incompletas e manter os seis casos sem espelho disponíveis para treino.
4. Conferir integridade dos IDs, alternativas e gabaritos. Repetir a carga de validação para checar que ela não cria duplicatas nem sobrescreve edições manuais sem confirmação.

## Recuperação dos dados pessoais

1. Identificar o ambiente em que o protótipo foi usado e quais recursos têm dados. A conta do Claude está acessível; a possibilidade de exportar os documentos e coleções do artefato ainda precisa ser verificada. Para o armazenamento local, usar o perfil e a origem do navegador em que os dados foram salvos.
2. Obter cópias das fontes acessíveis, sem limpar o navegador nem gravar de volta no Claude. Manter os arquivos de dados pessoais fora do repositório. Conferir se a origem tem mais registros do que a interface lista antes de usar a tela como inventário.
3. Comparar `rp-state` com `state/main` e as tentativas locais com as do Claude. Evitar assumir que uma fonte sempre é mais recente. Deduplicar registros reconhecíveis e resolver divergências antes de aplicar valores conflitantes ao mesmo plano.
4. Importar para a conta pessoal e para Residência Psi. Manter datas, notas, respostas, tempos e vínculos. Nos flashcards, manter vencimento, intervalo, facilidade, total de revisões e lapsos; nas tentativas, preservar o resultado salvo. Para conclusões antigas gravadas só por data, preservar a data e só associar a um tema se o vínculo puder ser reconstruído de forma confiável.
5. Se algum registro estiver incompleto ou referenciar conteúdo indisponível, guardar a cópia recuperada e registrar a pendência. Exemplo: se um simulado em andamento perdeu uma questão da sua sequência, mostrar a pendência antes de permitir a retomada ou descartar o registro.

## Conferência antes da troca

- Comparar o total do acervo por edição e tipo, o número de casos e a elegibilidade para consulta, treino e simulado.
- Comparar por origem os totais dos dados pessoais descobertos, importados, conciliados e pendentes. Abrir exemplos de anotações, revisões, cartões, simulados, rascunhos, dissertativas e atividades curriculares para verificar o conteúdo, além das contagens.
- Conferir que a carga pessoal pode ser repetida sem duplicar dados e que uma carga de acervo posterior não altera as tentativas concluídas.
- Validar a cópia final em dois dispositivos antes de adotar a nova aplicação para os estudos do dia a dia.
