# Execução local do pipeline KE24 para avaliação

Este roteiro permite clonar o projeto e executar a análise a partir de Excel local. A execução foi preparada para que professores avaliadores possam reproduzir o processamento sem credenciais privadas da conta Google.

O fluxo começa em data/raw, valida e processa os dados e treina um Isolation Forest com períodos anteriores do próprio lote. Ele avalia o período mais recente de cada grupo empresa/moeda. Não consulta Google Drive, BigQuery, Google Sheets, fila de revisão nem histórico de alertas; os arquivos gerados ficam no repositório local.

## 1. Clonar o repositório

Abra o PowerShell e execute:

~~~powershell
git clone https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline.git
cd Data-Lake-Anomaly-Detection-Pipeline
~~~

## 2. Preparar Python

Confira a instalação:

~~~powershell
python --version
~~~

Crie e ative um ambiente virtual:

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
~~~

Instale somente as dependências necessárias para o fluxo local:

~~~powershell
python -m pip install -r requirements_local.txt
~~~

Para este roteiro não é necessário configurar OAuth, tokens Google, conta GCP ou Docker. Para confirmar que o ambiente virtual está ativo:

~~~powershell
python -c "import sys; print(sys.executable)"
~~~

O caminho deve apontar para .venv dentro do repositório.

## 3. Disponibilizar os arquivos Excel

Os Excel de entrada não são incluídos no repositório: precisam ser entregues separadamente aos avaliadores por um canal autorizado. Se você já tiver acesso aos exemplos anonimizados, consulte a pasta compartilhada do projeto no Google Drive. Esse link é apenas para obter os arquivos; o pipeline local não acessa o Drive.

Copie um ou mais arquivos KE24 .xlsx diretamente para:

~~~text
data/raw/
~~~

Confira se o PowerShell os encontra:

~~~powershell
Get-ChildItem .\data\raw\*.xlsx
~~~

Os arquivos devem seguir o contrato KE24 e incluir campos como sales_quantity, period e period_year. Ao usar vários arquivos, confira se têm o mesmo layout e ordem de colunas. Arquivos temporários do Excel com prefixo ~$ são ignorados.

O .gitignore exclui o conteúdo de data/raw, então os arquivos Excel não são baixados no clone.

## 4. Executar o pipeline local

Na raiz do projeto, com .venv ativo, execute:

~~~powershell
python -m src.pipeline.run_ke24_local
~~~

Na primeira execução, o programa cria uma chave HMAC local em runtime/secrets/ke24_hmac_dev.key para pseudonimizar identificadores. A pasta runtime é ignorada pelo Git. Mantenha a chave entre execuções se precisar preservar os mesmos tokens e não a envie ao repositório.

## 5. Acompanhar as etapas

O terminal apresenta as etapas separadas visualmente:

1. **Ingestão local e pseudonimização:** lê os Excel de data/raw, cria metadados, remove linhas finais de totais e pseudonimiza identificadores.
2. **Validação de qualidade:** verifica schema KE24, metadados, campos obrigatórios e medidas financeiras.
3. **Camada processed:** converte medidas e campos temporais e grava o Parquet processado.
4. **Engenharia de atributos:** prepara medidas e atributos derivados usando os dados de treino.
5. **Treinamento temporal:** treina um Isolation Forest por grupo empresa/moeda com períodos anteriores do lote.
6. **Detecção e exportação:** avalia o período mais recente e grava resultados locais com scores e indicadores.

Cada grupo precisa de pelo menos 20 registros de treino e de registros no período reservado para avaliação. A divisão usa as datas presentes nos Excel. Esse modo não utiliza resultados de execuções anteriores.

## 6. Conferir os arquivos gerados

| Caminho | Conteúdo |
|---|---|
| data/staging/ke24_staging.parquet | Extrações consolidadas e pseudonimizadas |
| data/staging/ke24_column_mapping.csv | Mapeamento de colunas de origem e nomes técnicos |
| data/processed/ke24_processed.parquet | Dados validados e transformados |
| data/curated/ke24_local_anomaly_results.csv | Scores e sinalizações do período reservado |

Confirme que os três artefatos principais foram criados:

~~~powershell
Test-Path .\data\staging\ke24_staging.parquet
Test-Path .\data\processed\ke24_processed.parquet
Test-Path .\data\curated\ke24_local_anomaly_results.csv
~~~

Os três comandos devem retornar True. Para ler algumas linhas do CSV:

~~~powershell
Import-Csv .\data\curated\ke24_local_anomaly_results.csv | Select-Object -First 5
~~~

Os resultados incluem identificadores pseudonimizados. Dados intermediários e saídas locais também são ignorados pelo Git.

## 7. Interpretar as contagens

O resumo final apresenta os registros usados para treino, os registros avaliados, quantas anomalias foram sinalizadas pelo Isolation Forest e a contagem auxiliar pelo percentil 95 do próprio treino. Esses dois critérios são diferentes e não devem ser somados.

Como não há rótulos confirmados para cada registro, as sinalizações não medem precisão ou recall e não confirmam fraude. São registros considerados atípicos em relação aos dados de treino. O resultado representa a análise deste lote e não um histórico acumulado.

## 8. Solução de problemas

| Problema | O que verificar |
|---|---|
| Nenhum .xlsx encontrado | Arquivos diretamente em data/raw e extensão .xlsx |
| Schema reprovado | Nomes, quantidade e ordem das colunas segundo o contrato KE24 |
| Medida ou período inválido | Valores de sales_quantity, period e period_year |
| Menos de 20 registros de treino | Volume de períodos anteriores por empresa/moeda |
| Nenhum período para avaliar | Cada grupo precisa de dados em mais de um período |
| ModuleNotFoundError | Ambiente .venv ativo e requirements_local.txt instalado |
| Arquivo de saída bloqueado | Feche Parquet/CSV aberto em outro programa e repita a execução |