# Ambiente de desenvolvimento — Etapa 1

O ambiente local será executado com Docker Compose. O wrapper Bash `./centralizador-estudos`, na raiz do projeto, será o ponto de entrada para preparar, iniciar e operar os containers, sem exigir PHP, Composer, Node.js ou MySQL instalados no computador. O modelo do Encurta Link será adaptado aos nomes, dependências e comandos deste projeto.

## Docker Compose e imagem

| Serviço | Papel e configuração prevista |
|---|---|
| `app` | Laravel com PHP CLI; executa `artisan serve` em desenvolvimento e aguarda o MySQL saudável. A verificação de saúde consulta a rota `/up`. Porta padrão no computador: `127.0.0.1:8000`. |
| `vite` | React com atualização em tempo real. Usa a mesma imagem de desenvolvimento e executa o script `npm run dev` do projeto, com porta interna `5173` e publicação padrão em `127.0.0.1:5173`. Verifica o servidor Vite e volta a usar os assets compilados quando ele é desligado, sem deixar `public/hot` apontando para um servidor parado. |
| `worker` | Processa filas do Laravel na mesma imagem. A fila usa MySQL, com tabela criada pelas migrações. Aguarda a aplicação e tem tempo para finalizar o trabalho em andamento ao parar. |
| `mysql` | MySQL 8.4, com volume nomeado `mysql-data` e sem publicar a porta no computador. A verificação de saúde executa uma consulta TCP com o usuário e o banco da aplicação. |
| `phpmyadmin` | Interface local de administração, conectada ao serviço `mysql`. Aguarda o banco saudável e usa por padrão `127.0.0.1:8081`. |

- **`Dockerfile.dev`:** build em estágios com PHP CLI 8.5, Node.js 24 e Composer 2 como referências do modelo. Validar as versões exatas com o Laravel e as dependências antes de fixar as imagens. Incluir `pdo_mysql`, `pcntl` e as extensões exigidas pelo projeto.
- **`docker-compose.yml`:** usar o nome `centralizador-estudos` e compartilhar uma imagem local entre `app`, `vite` e `worker`. Montar o projeto nos três serviços e usar o UID/GID do usuário local, fornecidos pelo wrapper, para que os arquivos gerados não fiquem com dono incorreto. Configurar as portas publicadas com variáveis de ambiente e alinhar as origens e a atualização em tempo real do Vite com essas portas.
- **`.env.example` e `.dockerignore`:** usar `DB_CONNECTION=mysql` e `DB_HOST=mysql`; as variáveis `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` serão a referência tanto para o Laravel quanto para inicializar o container MySQL. O `.env` local fica fora do Git e do contexto de build, assim como dependências e dados locais que a imagem não precisa.

## Wrapper Bash

O wrapper resolve a raiz do projeto pelo caminho do próprio script, usa o Compose desse diretório e emite mensagens claras se a dependência ou o comando estiver ausente. A ajuda pode ser consultada sem Docker. Os comandos da aplicação passam os argumentos recebidos e usam `compose exec` quando o `app` estiver rodando ou um container temporário quando não estiver. Sem terminal interativo, desativam a alocação de TTY. O banner e as mensagens usam a identidade do Centralizador de Estudos.

| Comandos | Comportamento |
|---|---|
| `setup` | Cria o `.env` se necessário, compila a imagem, sobe o MySQL e espera sua verificação de saúde. Executa `docker/dev/setup.sh` dentro do container. |
| `dev [serviços...]` | Verifica se a configuração e as dependências foram instaladas, sobe todos os serviços ou a seleção indicada e aguarda a inicialização. |
| `db` | Sobe apenas MySQL e phpMyAdmin e espera que ambos estejam disponíveis. |
| `stop`, `down`, `restart`, `build` | Para, remove ou reinicia os containers, ou reconstrói a imagem de desenvolvimento. `down` por padrão preserva o volume do MySQL. |
| `status`, `logs`, `config` | Mostra o estado dos containers, acompanha logs dos serviços escolhidos e permite consultar ou validar o Compose (`config --quiet` para validar sem exibir os valores). |
| `artisan`, `composer`, `npm`, `php`, `test` | Executa as ferramentas dentro do container, com `test` chamando `php artisan test`. Comandos que dependam do banco exigem que o MySQL esteja disponível. |
| `shell`, `exec`, `help` | Abre um Bash, executa um comando informado ou exibe a ajuda. |

O `docker/dev/setup.sh` instalará dependências com Composer, limpará a configuração em cache, criará a `APP_KEY` somente se estiver ausente e executará as migrações no MySQL. Em seguida, instalará as dependências frontend com `npm ci` quando houver lockfile e executará `npm run build`. Uma nova execução deve preservar a configuração existente e os dados do banco.

## Critérios de aceite

- Em uma cópia nova do projeto, com Bash, Docker e o plugin Docker Compose disponíveis, `./centralizador-estudos setup` prepara a aplicação; `./centralizador-estudos dev` sobe os serviços e `./centralizador-estudos status` confirma seu estado.
- O Laravel responde na porta configurada, o React atualiza ao editar arquivos com Vite ativo e os assets compilados são servidos quando o Vite é parado. O phpMyAdmin se conecta ao MySQL com o usuário da aplicação.
- Repetir `setup` mantém o `.env` e a `APP_KEY` existentes. Executar `down` e depois `dev` preserva os dados gravados no MySQL.
- `config --quiet`, `artisan migrate:status` e `test` funcionam pelo wrapper. Testes que acessam o MySQL usam uma base de teste separada dos dados de desenvolvimento.
- Para conferir a sincronização da Etapa 1 em dois dispositivos, ambos acessam a mesma instância. As portas do ambiente local continuam limitadas ao loopback por padrão.
