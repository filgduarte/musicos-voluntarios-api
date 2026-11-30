# Músicos Voluntários API

API PHP básica para cadastro de músicos, instrumentos e disponibilidades, com autenticação JWT e persistência em MySQL/MariaDB.

O Objetivo desse projeto é facilitar o gerenciamento de músicos, dos instrumentos que cada um toca e das datas em que estão disponíveis para tocar.

Cada músico pode ter vários instrumentos cadastrados, com uma prioridade para cada um. Essa prioridade permite indicar quais instrumentos são preferenciais para aquele músico, considerando, por exemplo, seu domínio de cada um.

Cada instrumento possui três propriedades:
- essential (essencial): indica que o instrumento precisa obrigatoriamente estar presente para que uma banda seja considerada completa.
- combinable (combinável): indica que o instrumento pode ser combinado com outro tocado pelo mesmo músico, desde que nenhum dos dois seja exclusivo.
- exclusive (exclusivo): indica que o músico que tocar esse instrumento não poderá tocar outro na mesma formação. Essa restrição prevalece mesmo quando o outro instrumento é combinável.

Por exemplo, para permitir que um músico cante e toque violão ao mesmo tempo, os instrumentos podem ser configurados assim:
| Instrumento | essential | combinable | exclusive |
| - | - | - | - |
| Vocal | true | true | false |
| Violão | false | false | false |

É importante destacar que a API foi desenvolvida apenas para armazenar as informações dos músicos, instrumentos e disponibilidades, mas não monta bandas nem aplica regras de formação. As informações ficam disponíveis para que outra aplicação faça as consultas e operações necessárias.

## Requisitos

- PHP 8.0 ou superior, com a extensão `pdo_mysql`.
- Composer.
- MySQL ou MariaDB em execução.

## Configuração

Instale as dependências:

```powershell
composer install
```

Se ainda não existir um `.env`, copie o modelo e altere com suas credenciais:

```powershell
Copy-Item .env.example .env
```

- `DB_PORT` é opcional e possui o valor padrão `3306`.
- `DB_PASS` pode ficar vazio caso o servidor permita essa autenticação.
- Use `DB_CHARSET=utf8mb4` para habilitar acentos e emojis.
- O nome do banco aceita de 1 a 64 letras, números, underscores ou hífens.
- Não coloque aspas nem comentários no final dos valores (comentários devem ocupar linhas próprias).

Configure também `AUTH_USER`, `AUTH_PASS`, `JWT_SECRET`, `JWT_ISSUER` e `JWT_EXPIRATION` para acessar a API. Gere uma chave para `JWT_SECRET` com:

```powershell
php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
```

O `.env` é ignorado pelo Git. Não substitua suas credenciais existentes pelos valores de exemplo.

## Criar o banco e as tabelas

Execute na raiz do projeto:

```powershell
composer db:setup
```

Sem Composer, pode ser executado diretamente:

```powershell
php scripts/setup-database.php
```

Para utilizar outro arquivo de ambiente, sem mudar o `.env` da aplicação:

```powershell
php scripts/setup-database.php --env=.env.test
```

O script conecta ao servidor usando `DB_HOST`, `DB_PORT`, `DB_USER` e `DB_PASS`, cria `DB_NAME` com `DB_CHARSET` e aplica `database/schema.sql`. Não cria usuários nem insere registros de exemplo.

| Tabela | Finalidade |
| --- | --- |
| `musicians` | Dados dos músicos, com telefone, e-mail e aniversário opcionais. |
| `instruments` | Instrumentos e suas propriedades opcionais. |
| `musician_instruments` | Vínculo único entre músico e instrumento, com prioridade inteira. |
| `availabilities` | Disponibilidade única por músico e data. |

As tabelas usam InnoDB para permitir transações. As chaves estrangeiras impedem referências a músicos ou instrumentos inexistentes. Excluir um músico remove seus vínculos e disponibilidades; excluir um instrumento remove seus vínculos. O índice por data atende à consulta de disponibilidades da API.

O comando usa `IF NOT EXISTS`: pode ser repetido sem apagar registros ou recriar tabelas. Ele é uma instalação inicial, não um sistema de migrations: não modifica a estrutura de tabelas que já existam nem garante que estruturas antigas correspondam ao esquema. MySQL confirma comandos DDL implicitamente; em caso de erro, corrija a causa e execute novamente para criar as tabelas restantes.

Uma execução bem-sucedida retorna código `0`; erros retornam código `1`. Se a conexão falhar, confira se o servidor está ativo e se as credenciais têm as permissões necessárias.

### Falha de conexão: MySQL 2002 ou 2003

O comando cria o banco dentro de um servidor existente. Ele não instala nem inicia o serviço MySQL/MariaDB. Esses códigos indicam que a conexão ao endereço e à porta configurados não foi estabelecida.

No Windows, confira os serviços disponíveis:

```powershell
Get-Service -Name '*mysql*','*maria*'
```

Para iniciar um serviço chamado `MySQL80`, execute em um PowerShell como administrador:

```powershell
Start-Service MySQL80
```

Se utilizar o MySQL do XAMPP, inicie o módulo MySQL pelo painel do XAMPP. Escolha a instalação correspondente às credenciais do seu `.env`.

Depois de iniciar o servidor, confira a porta configurada e execute novamente:

```powershell
Test-NetConnection 127.0.0.1 -Port 3306
composer db:setup
```

Substitua endereço e porta pelos valores de `DB_HOST` e `DB_PORT`, quando diferentes. `TcpTestSucceeded: True` indica que há um servidor aceitando conexões nessa porta; a autenticação será verificada pelo comando de preparação.

## Como chamar a API

Envie os corpos das requisições em JSON, com o cabeçalho `Content-Type: application/json`. As respostas também são JSON. Todas as rotas, exceto `POST /login`, exigem o cabeçalho `Authorization: Bearer SEU_TOKEN`.

### Autenticação

Faça login com os valores de `AUTH_USER` e `AUTH_PASS` configurados no `.env`:

```http
POST /login
Content-Type: application/json

{"user":"seu_usuario","pass":"sua_senha"}
```

A resposta de sucesso tem o formato `{"token":"TOKEN_JWT"}`. O token expira após o intervalo em segundos configurado em `JWT_EXPIRATION` (padrão: `3600`). Quando expirar, faça login novamente.


### Rotas disponíveis

| Método | Caminho | Operação / corpo JSON |
| --- | --- | --- |
| `POST` | `/login` | Autenticar: objeto com `user` e `pass`. |
| `GET` | `/musicos` | Listar músicos, incluindo seus instrumentos. |
| `GET` | `/musicos/{id}` | Consultar um músico e seus instrumentos. |
| `POST` | `/musicos` | Criar músicos: lista de objetos. |
| `PATCH` | `/musicos` | Atualizar músicos: lista de objetos com `id`. |
| `DELETE` | `/musicos` | Excluir músicos: lista de IDs. |
| `DELETE` | `/musicos/instrumentos` | Remover um vínculo: objeto com `musician_id` e `instrument_id`. |
| `GET` | `/instrumentos` | Listar instrumentos. |
| `GET` | `/instrumentos/{id}` | Consultar um instrumento. |
| `POST` | `/instrumentos` | Criar instrumentos: lista de objetos. |
| `PATCH` | `/instrumentos` | Atualizar instrumentos: lista de objetos com `id`. |
| `DELETE` | `/instrumentos` | Excluir instrumentos: lista de IDs. |
| `GET` | `/disponibilidades` | Listar disponibilidades. |
| `GET` | `/disponibilidades/{date}` | Consultar disponibilidades de uma data, como `/disponibilidades/2026-12-06`. |
| `POST` | `/disponibilidades` | Criar disponibilidades: lista de objetos. |
| `DELETE` | `/disponibilidades` | Excluir disponibilidades: lista de IDs dos registros. |

As consultas `GET` não precisam de corpo. Em `PATCH`, o ID vai no corpo, e o caminho continua sendo `/musicos` ou `/instrumentos`. Não há rota de atualização de disponibilidades: exclua o registro antigo e crie outro.

### Formato dos dados

Criações e atualizações recebem uma lista de **1 a 100 objetos**. Exclusões em lote recebem uma lista de **1 a 100 IDs**, como `[1,2]`. Envie IDs e prioridades como números inteiros no JSON, sem aspas; IDs devem ser positivos. O login e a remoção de vínculo recebem um objeto, não uma lista.

Os IDs abaixo são ilustrativos. Use os IDs devolvidos pelas criações ou consultas. Para vincular dados, crie primeiro os instrumentos, depois os músicos e, por fim, as disponibilidades.

#### Instrumentos

Corpo de `POST /instrumentos`:

```json
[
  {
    "name": "Violão",
    "essential": true,
    "combinable": true,
    "exclusive": false
  }
]
```

Informe `name` como texto. Os campos `essential`, `combinable` e `exclusive` são opcionais e podem receber `true`, `false` ou `null`; quando omitidos na criação, são gravados como `null`.

Para alterar apenas alguns campos, envie `PATCH /instrumentos`:

```json
[{"id":1,"essential":false}]
```

#### Músicos e vínculos com instrumentos

Corpo de `POST /musicos`:

```json
[
  {
    "name": "Ana Silva",
    "phone": "11999999999",
    "email": "ana@example.com",
    "birthday": "1995-05-20",
    "instruments": [[1, 1], [2, 2]]
  }
]
```

`name` é obrigatório e não pode ficar em branco. `phone`, `email` e `birthday` são opcionais e aceitam texto ou `null`; use uma data no formato `AAAA-MM-DD` para `birthday`. Se informar um e-mail não vazio, ele deve ter formato válido.

`instruments` é opcional e contém pares `[instrument_id, priority]`. Os instrumentos referenciados devem existir, e cada instrumento só pode ser vinculado uma vez ao mesmo músico. A prioridade aceita um número inteiro.

Para alterar o telefone e adicionar ou atualizar a prioridade de um vínculo, envie `PATCH /musicos`:

```json
[{"id":1,"phone":"11988888888","instruments":[[1,2]]}]
```

Campos omitidos no `PATCH` preservam os valores atuais. A lista `instruments` adiciona vínculos ou atualiza prioridades; ela não substitui os vínculos existentes, e `[]` não os remove.

Para remover um vínculo específico, envie `DELETE /musicos/instrumentos` com este objeto:

```json
{"musician_id":1,"instrument_id":2}
```

Nas consultas de músicos, `instruments` retorna objetos com `id`, `name` e `priority`, por exemplo: `[{"id":1,"name":"Violão","priority":2}]`.

#### Disponibilidades

Corpo de `POST /disponibilidades`:

```json
[
  {"musician_id":1,"date":"2026-12-06"},
  {"musician_id":1,"date":"2026-12-13"}
]
```

Informe `musician_id` de um músico existente e `date` no formato `AAAA-MM-DD`. Só pode existir uma disponibilidade por músico e data.

Para consultar um dia específico, use `GET /disponibilidades/2026-12-06`. A resposta é uma lista de registros com `id`, `musician_id` e `date`. O trecho final da URL é uma data, não o ID de uma disponibilidade.

#### Exclusões em lote

Envie `DELETE /musicos`, `DELETE /instrumentos` ou `DELETE /disponibilidades` com uma lista dos IDs dos registros a excluir:

```json
[1,2]
```

Em `/disponibilidades`, use o `id` da disponibilidade retornado na consulta, não o `musician_id`. A exclusão de músicos também remove seus vínculos e disponibilidades; a de instrumentos remove seus vínculos com músicos.

### Respostas e erros

Atualmente, as operações bem-sucedidas retornam HTTP `200`, inclusive criações e exclusões:

| Operação | Corpo da resposta |
| --- | --- |
| Login | `{"token":"TOKEN_JWT"}` |
| Criação | `{"ids":[1,2]}` (os IDs podem vir como números ou strings). |
| Atualização | `{"status":"updated"}` |
| Exclusão | `{"status":"deleted"}` |
| Remoção de vínculo | `{"status":"relation removed"}` |
| Consulta de coleção ou por data | Lista de objetos; `[]` quando não há resultados. |
| Consulta de músico ou instrumento por ID | Objeto encontrado; `[]` quando não existe. |

Os erros tratados têm o formato `{"error":"mensagem"}`:

| HTTP | Situação |
| --- | --- |
| `400` | JSON inválido, formato de corpo incorreto ou falha de validação, como lista vazia, mais de 100 itens ou ID inválido no corpo. |
| `401` | Credenciais inválidas no login (`Invalid credentials`) ou token ausente, inválido ou expirado (`Unauthorized`). |
| `404` | Nenhuma rota corresponde ao método e ao caminho enviados (`Route not found`). |
| `500` | Erro interno nas operações com tratamento de exceções (`Internal server error`), incluindo falhas de banco, como referências inexistentes ou vínculos/disponibilidades duplicados. |

Nas operações em lote de escrita, uma falha desfaz as alterações daquela requisição. Uma resposta de atualização ou exclusão não informa quantos registros foram afetados; se precisar confirmar o resultado, faça uma consulta em seguida.
