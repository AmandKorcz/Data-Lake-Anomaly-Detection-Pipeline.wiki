# Configuração e execução

Há dois modos de execução. O **modo local para avaliação** lê Excel em data/raw e não exige serviços Google ou Docker. O **modo integrado** usa Drive, BigQuery, Sheets e Airflow e depende de credenciais e configurações privadas.

## 1. Pré-requisitos

| Modo | Requisitos |
|---|---|
| Avaliação local | Python, Git, arquivos Excel KE24 disponibilizados separadamente e requirements_local.txt |
| Integrado local | Python, requirements.txt, credenciais Google autorizadas, IDs dos recursos e acesso ao BigQuery |
| Airflow | Docker Compose, modo integrado configurado e arquivos privados montados no container |

O container usa Airflow 3.4.0, runtime do projeto em /opt/ke24-venv e PostgreSQL 16.

## 2. Clonar e instalar

~~~powershell
git clone https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline.git
cd Data-Lake-Anomaly-Detection-Pipeline
python -m venv .venv
.\.venv\Scripts\Activate.ps1
~~~

Para avaliação local:

~~~powershell
python -m pip install -r requirements_local.txt
~~~

Para a integração completa:

~~~powershell
python -m pip install -r requirements.txt
~~~

O roteiro reproduzível dos avaliadores está em [Execução local para avaliação](8‐execucao‐local‐avaliador). Esse modo não exige OAuth, conta GCP ou Docker.

## 3. Arquivos de configuração

Os exemplos versionados devem conter somente placeholders:

| Arquivo | Uso |
|---|---|
| config/.env.example | Exemplo de IDs Google; copie para config/.env e preencha localmente. |
| airflow/.env.example | Exemplo de caminhos no host e senha PostgreSQL; copie para airflow/.env. |
| config/ke24_schema.json e config/ke24_quality_rules.json | Contrato KE24 e regras de qualidade. |
| config/ke24_privacy_policy.json | Política de proteção e pseudonimização de colunas. |
| config/ke24_alert_rules.example.json | Exemplo público da estrutura; não contém todos os limites privados por empresa. |
| config/ke24_business_checks.v1.json | Verificações de negócio implementadas. |

config/.env é lido pela integração Python. airflow/.env e airflow/.local.env servem à interpolação do Compose. Mantenha esses arquivos fora do controle de versão. O comando python -m tools.ke24_setup_local --write cria airflow/.local.env sem sobrescrever um arquivo existente; revise os caminhos e complete a configuração local.

## 4. IDs e credenciais Google

Preencha os IDs necessários no arquivo local config/.env:

~~~dotenv
KE24_DRIVE_RAW_FOLDER_ID=ID_DA_PASTA_RAW
KE24_DRIVE_PROCESSED_FOLDER_ID=ID_DA_PASTA_PROCESSED
KE24_DRIVE_ALERTS_FOLDER_ID=ID_DA_PASTA_ALERTS
KE24_REVIEW_SPREADSHEET_ID=ID_DA_PLANILHA_DE_REVISAO
KE24_LOOKER_SPREADSHEET_ID=ID_DA_PLANILHA_DE_ALERTAS
KE24_PROFITABILITY_SPREADSHEET_ID=ID_DA_PLANILHA_DE_RENTABILIDADE
~~~

Os IDs de pastas e planilhas devem ser distintos. No Windows, o Drive procura por padrão os arquivos OAuth em %LOCALAPPDATA%\KE24\oauth:

~~~text
oauth-client.json
drive-token.json
drive-write-token.json
~~~

oauth-client.json contém a configuração do cliente; os tokens autorizam leitura e escrita, respectivamente. Para BigQuery, use ADC do Google Cloud ou configure GOOGLE_APPLICATION_CREDENTIALS. Não publique tokens, credenciais ADC, chaves HMAC, aliases ou regras financeiras privadas.

A chave HMAC é uma chave local de 32 bytes (64 caracteres hexadecimais). Na execução do avaliador, uma chave de desenvolvimento é criada em runtime/secrets/, pasta ignorada pelo Git.

## 5. Regras e dados privados

| Conteúdo | Caminho ou variável | Uso |
|---|---|---|
| Regras de alertas | runtime/rules/ke24_alert_rules.json ou KE24_ALERT_RULES_FILE | Limites financeiros privados por empresa. |
| Regras empresa/moeda | runtime/rules/ke24_company_currency.json ou KE24_COMPANY_CURRENCY_RULES_FILE | Verificações dependentes da moeda. |
| Aliases | runtime/review/company_aliases.json | Nomes legíveis nas saídas de revisão; os identificadores de origem continuam protegidos. |
| Snapshot remoto | KE24_REVIEW_SNAPSHOT_FILE_ID | ID opcional da integração de snapshots de revisão. |

Arquivos *.example.json descrevem a estrutura e não são uma configuração corporativa completa.

## 6. Airflow com Docker Compose

Copie o exemplo ou gere o ambiente privado:

~~~powershell
Copy-Item airflow/.env.example airflow/.env
# ou: python -m tools.ke24_setup_local --write
~~~

Preencha caminhos absolutos no computador que executa Docker:

| Variável | Conteúdo no host | Uso no container |
|---|---|---|
| AIRFLOW_POSTGRES_PASSWORD | Senha aleatória para o banco local | PostgreSQL |
| KE24_DRIVE_RAW_FOLDER_ID | ID da pasta RAW do Drive | Variável Airflow |
| KE24_OAUTH_HOST_DIR | Diretório com arquivos OAuth | /home/airflow/AppData/Local/KE24/oauth |
| KE24_HMAC_HOST_FILE | Chave HMAC | /run/secrets/ke24_hmac_key, somente leitura |
| KE24_REVIEW_HOST_DIR | Aliases e arquivos de revisão | /home/airflow/AppData/Local/KE24/review |
| GOOGLE_APPLICATION_CREDENTIALS_HOST_FILE | Arquivo ADC JSON | /run/secrets/google-adc.json, somente leitura |

Para classificação, use airflow/compose.portable.yaml. Ele monta as regras privadas indicadas por KE24_ALERT_RULES_HOST_FILE e KE24_COMPANY_CURRENCY_HOST_FILE como somente leitura. Crie o volume externo de autenticação uma vez:

~~~powershell
docker volume create ke24-airflow-auth
~~~

Inicie e acompanhe o ambiente com o mesmo arquivo de ambiente:

~~~powershell
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml up -d --build
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml ps
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml logs -f airflow
~~~

Se usar airflow/.env, substitua o caminho nos comandos. Acesse http://127.0.0.1:8080 e inicie manualmente a DAG ke24_anomaly_detection_pipeline. Escolha prévia ou publicação somente após conferir lote e destinos.

## 7. Fluxos integrados

~~~powershell
# Prévia completa, sem liberar publicações externas
python -m tools.ke24_full_flow --preview

# Execução assistida, com confirmação antes das escritas
python -m tools.ke24_full_flow --guided

# Prévia de componentes individuais
python -m src.pipeline.run_ke24_drive_ingestion
python -m src.pipeline.run_ke24_bigquery_processed
python -m src.pipeline.run_ke24_profitability_sheet
python -m src.pipeline.run_ke24_drive_looker_sync
~~~

A publicação de rentabilidade pode substituir o snapshot do BigQuery. Leia a saída e confira o destino antes de autorizar escrita.

## 8. Diagnóstico e segurança

| Sintoma | Conferir |
|---|---|
| DAG não aparece | Container, montagem de airflow/dags e logs |
| Falha OAuth | Validade e escopos do token, caminho OAuth no host |
| Regras privadas ausentes | Caminhos *_HOST_FILE e overlay portátil |
| BigQuery ou Sheets não atualiza | ADC, permissões, IDs e etapa de sincronização |
| Falha depois de gravar | Reconciliar os destinos antes de repetir |

Mantenha arquivos locais, dados, tokens, chaves e configurações privadas fora do Git. Execute prévias antes de gravar; após a publicação, confira Drive, BigQuery, Sheets e dashboards. Para avaliação sem credenciais Google, siga [Execução local para avaliação](8‐execucao‐local‐avaliador).