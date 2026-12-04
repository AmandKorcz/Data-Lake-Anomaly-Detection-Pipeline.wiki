# Data Lake Anomaly Detection Pipeline

Wiki de documentação técnica e acadêmica do projeto, desenvolvido como portfólio de Engenharia de Software.

O pipeline processa extrações SAP KE24 para organizar dados, validar a qualidade, detectar registros atípicos e apoiar a revisão humana. Os sinais produzidos pelo modelo são exploratórios e não confirmam erro financeiro ou fraude.

## Documentação técnica

- [1. Arquitetura](1-arquitetura)
- [2. Ingestão e validação](2-ingestao-validacao)
- [3. Processamento de dados e rentabilidade](3-processamento-dados)
- [4. Detecção de anomalias](4-deteccao-anomalias)
- [5. Alertas, revisão humana e dashboards](5-alertas-dashboard)
- [6. Orquestração com Apache Airflow](6-airflow)
- [7. Configuração e execução](7-configuracao-execucao)
- [8. Execução local para avaliação](8-execucao-local-avaliador)
- [RFC — Request for Comments](RFC-RequestForComments)

## Formas de execução

O projeto inclui um fluxo integrado com serviços Google e Airflow e um modo de execução local para avaliação com arquivos Excel. No modo local, os arquivos ficam em data/raw, os resultados são gravados no projeto e não é necessário configurar tokens Google. Consulte a página [Execução local para avaliação](8-execucao-local-avaliador).

## Segurança e interpretação

Não publique arquivos Excel reais, tokens, credenciais, chaves privadas nem arquivos .env. As anomalias são indicadores para análise humana e não decisões automáticas. A publicação em serviços externos exige configuração apropriada e autorização da pessoa responsável.