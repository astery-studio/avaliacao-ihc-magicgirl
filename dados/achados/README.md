# Tabelas de achados

Este diretório reúne as tabelas utilizadas na avaliação heurística de usabilidade do aplicativo Magic Girl. Os arquivos preservam a separação entre inspeções individuais, consolidações e registros metodológicos.

## Arquivos

| Arquivo | Registros | Conteúdo |
| --- | ---: | --- |
| [`cenarios-inspecao.csv`](cenarios-inspecao.csv) | 7 | Cenários definidos para orientar a inspeção. |
| [`heuristicas-nielsen.csv`](heuristicas-nielsen.csv) | 10 | Heurísticas de Nielsen e perguntas observadas na avaliação. |
| [`achados-avaliadora_01.csv`](achados-avaliadora_01.csv) | 35 | Achados registrados na inspeção de Carla. |
| [`achados-avaliadora_02.csv`](achados-avaliadora_02.csv) | 31 | Achados registrados na inspeção de Kay. |
| [`consolidacao-humana.csv`](consolidacao-humana.csv) | 27 | Achados consolidados a partir das inspeções humanas. |
| [`consolidacao-ia.csv`](consolidacao-ia.csv) | 51 | Achados consolidados a partir das inspeções realizadas com IA e sua correspondência com a consolidação humana. |
| [`metadados-ia-1.csv`](metadados-ia-1.csv) | 19 | Metadados da primeira avaliação realizada com IA. |
| [`metadados-ia-2.csv`](metadados-ia-2.csv) | 20 | Metadados da segunda avaliação realizada com IA. |
| [`rastreamento-uso-ia.csv`](rastreamento-uso-ia.csv) | 4 | Registro das etapas de uso de IA, das decisões tomadas e de suas justificativas. |

## Formato e proveniência

Os arquivos foram incorporados ao repositório em 9 de dezembro de 2026 a partir das exportações CSV da planilha `AIHC-Planejamento`. Para tornar os dados adequados ao versionamento e ao processamento automatizado, foram aplicadas somente estas normalizações:

- remoção de linhas e colunas totalmente vazias nas bordas das exportações;
- remoção de espaços em branco no início e no fim das células;
- separação das três tabelas da exportação de consolidação da IA em arquivos próprios;
- padronização dos nomes dos arquivos;
- codificação UTF-8, cabeçalho único e terminadores de linha LF.

O conteúdo dos achados, das evidências, das severidades e das recomendações não foi reescrito. As duas exportações fornecidas para a consolidação da IA eram cópias idênticas; por isso, apenas uma versão canônica foi incluída.

## Organização para análise

Cada arquivo contém uma tabela plana, com uma variável por coluna e um registro por linha. As consolidações humana e de IA são as tabelas centrais de resultados. Os achados individuais preservam a rastreabilidade das inspeções, enquanto os cenários, as heurísticas e o rastreamento do uso de IA documentam o método empregado.
