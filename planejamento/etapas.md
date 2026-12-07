# Etapas de implementação

## 0. Inventário e preservação

- Usar os arquivos originais como referência durante toda a migração. Registrar os fluxos de cada aba, inclusive ações pouco visíveis como importar cartões em lote, revisar somente erradas e reabrir rascunhos.
- Obter cópias dos dados disponíveis no Claude e no navegador de origem antes de mudar a forma de uso. Registrar lacunas e conflitos, seguindo o [roteiro de migração](migracao.md).
- Comparar a rotina e as regras de pontuação com casos de referência do protótipo para validar a migração depois.

**Entrega:** inventário conferido e fontes recuperáveis identificadas.

## 1. Base Laravel + React + MySQL e ambiente Docker

1. Montar a base Laravel + React em paralelo ao protótipo, com Inertia como proposta de integração. Preparar `Dockerfile.dev`, `docker-compose.yml`, `.dockerignore` e `.env.example` para usar MySQL desde a primeira migração.
2. Adaptar o wrapper `./centralizador-estudos` e `docker/dev/setup.sh` dos modelos fornecidos. Validar instalação, inicialização e persistência conforme o [planejamento do ambiente](ambiente-desenvolvimento.md).
3. Configurar login pessoal com cadastro público desativado e reaproveitar a navegação e os estilos do HTML. Modelar conta, planos, temas, vínculos tema–plano e tema–prova, edições e acervo. O progresso pertence ao plano; a procedência da questão e os vínculos de edital são independentes.
4. Guardar o estado sincronizado no servidor, com persistência no MySQL. Manter PDFs pessoais acessíveis só após autenticação e validar os arquivos recebidos.

**Entrega:** preparar e subir o ambiente com `./centralizador-estudos setup` e `./centralizador-estudos dev`, confirmar que o MySQL mantém os dados depois de recriar os containers e, com a mesma conta em dois dispositivos, consultar os mesmos planos na mesma instância.

## 2. Curadoria e carga do acervo

- Extrair os temas e referências do HTML. Revisar as classificações divergentes e os registros sem tema antes da carga. Preservar a origem da prova e o vínculo original para conferência.
- Importar o `banco.json` por IDs de origem, mantendo os 583 registros de questão e os 9 casos, inclusive os destinados só à consulta. Separar itens consultáveis, elegíveis para treino e elegíveis para simulado.
- Entregar a gestão do banco: texto colado com prévia, formulário individual e importação em lote de JSON/CSV. Mostrar erros e duplicidades na revisão da carga; manter histórico de tentativas ao retirar questões do uso futuro.

**Entrega:** carga repetível sem duplicação, com contagens conferidas; uma questão da USP sobre Bioética aparece ao filtrar por USP e ao filtrar por Bioética.

## 3. Rotina diária, cronograma e materiais

- Transportar Hoje, Cronograma e Conteúdos com as regras atuais da Residência Psi. Usar identidade própria por tarefa para manter conclusões quando as datas mudarem, já que o protótipo registra a conclusão do dia apenas pela data.
- Permitir mover tarefas manualmente ou redistribuir as pendentes. Ligar a conclusão de teoria às revisões de 7, 30 e 60 dias e ao progresso das provas do plano.
- Entregar criação/edição de temas e organização de links, PDFs, aulas e resumos por tema.

**Entrega:** concluir um tema comum em Residência Psi, ver o progresso nas duas provas, replanejar tarefas futuras e verificar que outro plano e o histórico permanecem intactos.

## 4. Treino e simulados

- Reaproveitar filtros, navegação por questão, marcações, pausa, cronômetro, histórico e tela de gabarito. Separar a correção imediata no Treino da correção ao finalizar no Simulado.
- Gravar respostas, posição e tempo da tentativa no servidor. Aplicar as regras de curadoria antes de montar a sessão. Preservar o resultado e o gabarito usados em tentativas concluídas, independentemente de mudanças posteriores no acervo.
- Validar a retomada em outro dispositivo, o aviso de tempo esgotado e o tratamento de gravações simultâneas.

**Entrega:** iniciar no computador, retomar no celular, receber o aviso sem encerramento automático e terminar com a nota correta e o gabarito disponível.

## 5. Flashcards, desempenho e módulos da USP

- Transportar a fila e o cálculo de intervalos dos flashcards, a criação individual e em lote e o fluxo de questão errada → cartão editável no Treino e no Simulado.
- Organizar Desempenho em módulos com os indicadores do plano selecionado.
- Migrar Dissertativa USP, Currículo USP e Provas. Preservar rascunhos, espelhos disponíveis, autoavaliação e projeção curricular. Vincular parâmetros de pontuação à edição do edital e conferir os valores de referência antes de usá-los.

**Entrega:** completar um ciclo de revisão de cartões, conferir o desempenho, salvar e reabrir uma dissertativa e calcular pontuação curricular para uma edição cadastrada.

## 6. Validação e lançamento

- Ensaiar a importação pessoal em uma base de validação e comparar contagens, datas, resultados, rascunhos e vínculos com as cópias obtidas.
- Percorrer as oito abas e as extensões aprovadas no celular e no computador. Conferir isolamento dos planos, persistência após recarregar, replanejamento sem perda de conclusões e retomada de simulados.
- Fazer a carga final depois de confirmar qual cópia do progresso está mais atualizada. Manter as fontes originais e registrar qualquer dado que não pôde ser recuperado.

**Critério de lançamento:** todas as funcionalidades descritas nos [requisitos](requisitos.md) estão disponíveis, a aplicação funciona sem depender do Claude para novos registros e a conferência da migração foi concluída.
