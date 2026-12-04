# Orquestração com Apache Airflow

## 1. Papel do Airflow

O Apache Airflow coordena o pipeline KE24 e centraliza os registros de execução. A DAG principal usa Airflow 3.4.0, Docker Compose, PostgreSQL 16 para metadados e LocalExecutor.

- DAG: ke24_anomaly_detection_pipeline
- Arquivo: airflow/dags/ke24_pipeline.py
- Execução: manual (schedule=None)
- Concorrência: max_active_runs=1
- Retentativas: retries=0

A ausência de retentativa automática reduz o risco de duplicar gravações após uma falha parcial.

## 2. Fluxo da DAG

Preflight valida o lote, depois uma aprovação humana escolhe **Somente prévia** ou **Publicar lote**. A publicação segue por processamento incremental, análise de anomalias, histórico de alertas, fila/contexto de revisão, snapshot BigQuery e planilha KE24 - Rentabilidade.

O preflight conta arquivos e registros novos e calcula uma impressão SHA-256 do lote. A solicitação de aprovação usa HITLOperator e oferece uma janela de resposta de uma hora, com prévia como opção padrão. A seleção de publicação autoriza as gravações previstas para o lote aprovado.

Quando não há extrações novas, o orquestrador pode usar o caminho rápido sem repetir ingestão; o preflight continua obrigatório. O lote é conferido novamente antes da escrita.

## 3. Orquestrador e componentes

O módulo tools/ke24_full_flow.py executa as etapas de integração:

1. Preflight e validação da origem RAW.
2. Ingestão e atualização da camada processed quando houver dados novos.
3. Machine Learning e preparação dos candidatos a anomalia.
4. Persistência e recorrência de alertas.
5. Fila de revisão no Google Sheets.
6. Sincronização do contexto de investigação.
7. Publicação e reconciliação do snapshot BigQuery.
8. Atualização da planilha de rentabilidade.

| Arquivo | Responsabilidade |
|---|---|
| airflow/dags/ke24_pipeline.py | DAG, preflight, aprovação e ramificações |
| airflow/dags/ke24_branch_rules.py | Interpretação da escolha humana |
| airflow/dags/ke24_task_runner.py | Subprocessos, timeout e diagnóstico |
| airflow/dags/ke24_notifications.py | Registro controlado de falhas |
| tools/ke24_full_flow.py | Orquestração serial e validação das publicações |
| src/pipeline/run_ke24_bigquery_processed.py | Publicação/reconciliação da camada processed |
| src/pipeline/run_ke24_profitability_sheet.py | Sincronização de rentabilidade |

Existe também airflow/dags/ke24_synthetic_dag.py, uma DAG separada para dados sintéticos; ela não é o fluxo operacional principal.

## 4. Configuração e segurança

A infraestrutura está em airflow/compose.yaml e airflow/Dockerfile. Antes de iniciar, configure os arquivos privados do host, credenciais OAuth, chave HMAC, ADC do Google Cloud e diretório de revisão. O fluxo de classificação também precisa das regras privadas de alertas e de empresa/moeda.

Use o overlay airflow/compose.portable.yaml para montar essas duas regras como somente leitura. Configure airflow/.env ou airflow/.local.env com os caminhos absolutos da máquina que executa Docker. Os detalhes de variáveis e arquivos estão em [Configuração e execução](7‐configuracao‐execucao).

Crie o volume externo de autenticação uma vez:

~~~powershell
docker volume create ke24-airflow-auth
~~~

Inicie o compose com o mesmo arquivo de ambiente em todos os comandos:

~~~powershell
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml up -d --build
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml ps
docker compose --env-file airflow/.local.env -f airflow/compose.yaml -f airflow/compose.portable.yaml logs --tail=150 airflow
~~~

Se usar airflow/.env, substitua o caminho. A interface fica em http://127.0.0.1:8080. Restrinja o acesso ao Airflow e aos logs, que podem conter metadados internos.

## 5. Prévia, publicação e recuperação

- Execute prévia e confira a origem, o lote, as contagens e os destinos antes de publicar.
- Uma falha depois de gravar exige reconciliação do Drive, BigQuery e Sheets antes de repetir.
- As gravações em serviços diferentes não formam uma transação atômica reversível.
- A sincronização da planilha ke24_alerts do Looker é um comando separado e não integra esta DAG.

A publicação de rentabilidade pode substituir o snapshot BigQuery. Confira o destino e o escopo aprovado.

## 6. Nota de revisão técnica

A documentação de revisão estática associada ao commit 870930f registrou que, naquela versão de tools/ke24_full_flow.py, a prévia BigQuery ficava condicionada ao estado de sincronização do contexto. Essa observação é histórica e específica à versão analisada; confirme o comportamento no código atual antes de tratá-la como falha presente.