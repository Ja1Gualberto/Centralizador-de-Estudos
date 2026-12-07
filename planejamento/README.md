# Planejamento de implementação — Centralizador de Estudos

A primeira versão será de **uso pessoal, com login e sincronização entre celular e computador**. O plano inicial será **Residência em Psicologia — ENARE e USP**, com possibilidade de criar outros planos em paralelo. As entregas serão incrementais; o lançamento inclui todos os fluxos de estudo e gestão do protótipo, além das extensões aprovadas.

## Documentos

- [Requisitos da primeira versão](requisitos.md) — decisões da entrevista e critérios de aceite por funcionalidade.
- [Etapas de implementação](etapas.md) — ordem das entregas, dependências e condições para a troca de aplicação.
- [Migração do protótipo](migracao.md) — inventário, fontes de dados, curadoria e conferência do que for recuperado.
- [Levantamento inicial](levantamento-inicial.md) — registro do contexto e das decisões em aberto antes da entrevista.

## Base do projeto

- [`index.html`](../index.html): referência para as oito telas, o CSS, o catálogo de 44 temas e as regras de agenda, revisões, flashcards, simulados e pontuação.
- [`banco.json`](../banco.json): acervo inicial de 583 questões objetivas e 9 casos dissertativos. O progresso pessoal está no navegador e/ou no armazenamento do Claude.
- **Arquitetura proposta:** Laravel em PHP para autenticação, persistência, importações, correção e regras de estudo; React com Inertia para as telas e interações, no mesmo projeto. Banco relacional; o motor pode ser escolhido conforme a hospedagem.

Instalação como aplicativo e funcionamento offline ficam fora da primeira versão. A referência visual inicial é o protótipo: reaproveitar CSS, paleta, tipografia, tema claro/escuro e diagrama onde fizer sentido. A preferência por preservar ou redesenhar o visual não foi confirmada; essa base é uma proposta para evitar um redesign durante a migração.

**Regra de transição:** preservar os arquivos originais e trabalhar em paralelo. A troca para a nova aplicação depende da conferência do acervo, dos dados pessoais recuperados e dos fluxos de estudo.
