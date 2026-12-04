# Data Lake Anomaly Detection Pipeline

Wiki de documentação técnica e acadêmica do projeto, desenvolvido como portfólio de Engenharia de Software.

O pipeline processa extrações SAP KE24 para organizar os dados, validar sua qualidade, detectar registros atípicos e apoiar a revisão humana. Os sinais do modelo são exploratórios e não confirmam erro financeiro ou fraude.

## Documentação técnica

- [1. Arquitetura](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/1%E2%80%90arquitetura)
- [2. Ingestão e validação](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/2%E2%80%90ingestao%E2%80%90validacao)
- [3. Processamento e rentabilidade](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/3%E2%80%90processamento%E2%80%90dados)
- [4. Detecção de anomalias](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/4%E2%80%90deteccao%E2%80%90anomalias)
- [5. Alertas e dashboards](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/5%E2%80%90alertas%E2%80%90dashboard)
- [6. Orquestração com Apache Airflow](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/6%E2%80%90airflow)
- [7. Configuração e execução](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/7%E2%80%90configuracao%E2%80%90execucao)
- [8. Execução local para avaliação](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/8%E2%80%90execucao%E2%80%90local%E2%80%90avaliador)
- [RFC completo do projeto](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/blob/main/docs/RFC-RequestForComments.md)

## Modos de execução

O fluxo integrado utiliza serviços Google e pode ser orquestrado pelo Airflow. O modo local para avaliação começa pelos arquivos Excel em data/raw, grava os resultados localmente e não exige tokens Google. Consulte a página [Execução local para avaliação](https://github.com/AmandKorcz/Data-Lake-Anomaly-Detection-Pipeline/wiki/8%E2%80%90execucao%E2%80%90local%E2%80%90avaliador).

## Segurança e interpretação

Não publique arquivos Excel reais, tokens, credenciais, chaves privadas nem arquivos .env. A publicação em serviços externos exige configuração apropriada e autorização da pessoa responsável. As anomalias são indicadores para análise humana, não decisões automáticas.