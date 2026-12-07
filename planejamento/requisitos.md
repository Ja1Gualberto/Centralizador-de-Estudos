# Requisitos da primeira versão

Os itens abaixo compõem o mesmo lançamento, mesmo que sejam implementados em etapas. As decisões ainda abertas estão indicadas no final.

## Acesso e planos

| Requisito | Critério de aceite |
|---|---|
| Login pessoal, com cadastro público desativado. | Com a mesma conta, celular e computador exibem os mesmos planos, anotações, materiais, histórico e progresso. |
| Vários planos ativos, começando com Residência Psi. | É possível criar e usar outro plano em paralelo, inclusive sem vinculá-lo a uma prova. O progresso de um plano não altera o de outro. |
| Temas vinculáveis a ENARE, USP ou ambas no plano de residência. | Concluir a teoria de um tema conta para as provas às quais ele está vinculado naquele plano. Tema comum aparece no progresso das duas provas sem exigir duas marcações. |
| Criar e editar temas em qualquer plano, inclusive Residência Psi. | Alterar nome, descrição ou referências mantém o histórico e os vínculos com as questões. Cada tema aceita anotação pessoal, links, PDFs, aulas e resumos. |

## Hoje, Cronograma e Conteúdos

| Requisito | Critério de aceite |
|---|---|
| Preservar o painel Hoje. | Exibe atividade do dia, conclusão, revisões pendentes, fila de flashcards, próximo simulado, minutos estudados, meta semanal e progresso/contagem regressiva quando houver provas. |
| Manter a rotina do plano Residência Psi. | Segunda a quinta têm temas novos, sexta tem revisão, sábados alternados têm simulados alternando ENARE e USP e domingos ficam livres. Pesos de 1 a 3 dias, fases, reta final, datas editáveis e avisos de atraso ou falta de tempo têm como referência o HTML. As datas estimadas continuam identificadas como estimativas. |
| Oferecer replanejamento manual e automático. | Uma tarefa pendente pode mudar de data manualmente ou ser redistribuída com as demais pendências. Nenhuma opção altera atividades concluídas nem as associa a um tema diferente. |
| Preservar o acompanhamento em Conteúdos. | Busca e filtros funcionam; é possível marcar teoria e questões, registrar revisões, indicar confiança de 0 a 3 estrelas e manter anotações. As três revisões vencem em 7, 30 e 60 dias a partir da conclusão da teoria. |

## Banco, treino e simulados

| Requisito | Critério de aceite |
|---|---|
| Revisar a classificação antes de importar o acervo inicial. | Uma questão de uma edição da USP sobre Bioética pode ser encontrada pelo filtro de banca e pelo filtro de tema. A origem da questão fica preservada quando seu tema muda; o vínculo de um tema com o edital é independente da origem de uma questão histórica. |
| Aplicar as regras de curadoria. | Questões anuladas ou com imagem necessária ausente ficam só para consulta. Questões com gabarito não oficial entram apenas no treino, com aviso, sem contar na nota dos simulados. Se mais de uma condição se aplicar, prevalece a restrição de consulta. |
| Oferecer três formas de entrada no banco. | É possível colar texto, conferir a prévia e salvar; cadastrar uma questão em formulário; ou importar questões em lote por JSON ou CSV. A validação identifica registros incompletos e duplicados antes da gravação. O conteúdo cadastrado continua administrável, inclusive quando precisar retirar um lote sem apagar o histórico de tentativas. |
| Permitir que a pessoa escolha Treino ou Simulado. | No Treino, a correção aparece após cada resposta. No Simulado, o gabarito e os comentários só são enviados ao concluir. Mantêm-se provas reais e autorais, seleção por edição ou personalizada, filtros por tema/temas estudados, nunca feitas/erradas da última vez e opções de tempo. Edições com lacunas não são apresentadas como cadernos integrais. |
| Persistir tentativas em andamento no servidor. | É possível começar no computador e retomar no celular com a mesma ordem, posição, respostas, marcações, estado de pausa e tempo. Ao esgotar o tempo, o simulado avisa e permite continuar. |
| Preservar resultados e histórico. | A revisão exibe acertos, erros, respostas em branco, tempo total e por questão, desempenho por tema e comentários quando disponíveis. Corrigir ou arquivar uma questão no acervo não altera silenciosamente a nota de uma tentativa concluída. Mantém-se a opção de remover uma tentativa do histórico. |

## Flashcards, desempenho e USP

| Requisito | Critério de aceite |
|---|---|
| Preservar o fluxo de flashcards. | Criar, editar, apagar, filtrar por tema e criar em lote no formato `frente :: verso`. A fila prioriza revisões vencidas e respeita o limite de novos por dia. Mantém as avaliações Errei, Difícil, Bom e Fácil e o retorno no mesmo dia ao marcar Errei. Preservar o guia de uso e os atalhos do computador. |
| Criar flashcard a partir de erros nos dois modos. | O botão aparece após uma resposta errada no Treino ou no gabarito do Simulado e abre um cartão editável com o conteúdo disponível da questão. |
| Organizar Desempenho em módulos. | O painel reúne acertos por tema/prova, evolução dos simulados, tempo por questão, revisões pendentes e indicadores atuais de flashcards e dissertativas. As métricas respeitam o plano selecionado. |
| Preservar Dissertativa USP. | Casos reais, autorais e pessoais podem ser treinados com cronômetro, rascunho e contagem de palavras. Ao terminar, é possível comparar com o espelho quando existir, autoavaliar os critérios e consultar as respostas salvas. |
| Preservar Currículo USP. | É possível cadastrar atividades, registrar carga horária, marcar como previstas ou comprovadas e acompanhar pontuação atual e projetada. Categorias, limites e fórmula são associados à edição do edital aplicável. |
| Preservar Provas. | O guia mantém formato, orientações, bibliografia e links oficiais de ENARE e USP, identificando a edição das regras apresentadas. |

## Decisões a validar durante o detalhamento

- **Planos além de Residência Psi:** rotina e comportamento da agenda de um plano sem prova ou data final. A rotina confirmada de Residência Psi é o ponto de partida; um editor geral da rotina semanal não foi confirmado.
- **Classificação:** o filtro por banca e por tema está confirmado. O acervo atual tem até um tema por questão; o vínculo com múltiplos temas ainda não foi definido.
- **Cronômetro:** o aviso sem encerramento foi confirmado. Validar se o tempo continua parado ao ocultar ou fechar a página, como no protótipo, e como proteger uma tentativa de alterações simultâneas em dois dispositivos.
- **Materiais e desempenho:** detalhar campos de aulas/resumos, limites de PDF e apresentação dos indicadores, mantendo o que já existe como referência.
- **Migração pessoal:** o acesso à conta do Claude foi confirmado. Ainda é preciso verificar a extração dos dados da conta e o acesso ao navegador/perfil original para itens salvos localmente.
