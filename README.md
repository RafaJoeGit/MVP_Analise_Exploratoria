# MVP_Analise_Exploratoria
# MVP – Intenção de mudança de emprego de candidatos a cientista de dados

Análise exploratória e pré-processamento de dados (sem treino de modelos) sobre a base
*HR Analytics: Job Change of Data Scientists*, desenvolvidos em um notebook do Google Colab.

- **Notebook:** `MVP_HR_Analytics_Inicial.ipynb`


## Problema

Quais características de candidatos inscritos em treinamentos de ciência de dados (cidade,
escolaridade, experiência, empresa atual, horas de treinamento) estão associadas à intenção de
procurar um novo emprego (`target = 1`)? Cada linha da base é um candidato. O objetivo analítico
futuro é uma **classificação binária** (alvo `target`); este trabalho termina na preparação dos dados.

Hipóteses investigadas:

- **H1:** cidades com menor índice de desenvolvimento (`city_development_index`) têm maior intenção de mudança.
- **H2:** a intenção varia conforme porte (`company_size`) e tipo (`company_type`) da empresa, incluindo ausências.
- **H3:** as horas de treinamento (`training_hours`) diferem entre quem procura e quem não procura mudar.

## Dados

- **Fonte:** Kaggle, `arashnic/hr-analytics-job-change-of-data-scientists` (arquivo `aug_train.csv`, 19.158 linhas e 14 colunas).
- **Licença:** CC0 1.0 (domínio público, conforme o Kaggle). O arquivo está neste repositório: `aug_train.csv`.
- **Dicionário de variáveis, período, recortes e condições de uso:** seções 1.4 e 1.5 do notebook.

## Como executar

1. Abra o notebook no Google Colab.
2. Na célula de carga (seção 2), confira que `URL_DADOS` aponta para o link *raw* do `aug_train.csv` deste repositório.
3. Use **Ambiente de execução > Executar tudo**. Não há arquivos locais nem credenciais.

## Dependências

Python 3 com `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn` e `scikit-learn` (3 ou superior, por causa do
`TargetEncoder`). As versões efetivamente usadas são impressas na primeira célula de código do notebook.
Semente fixada: `SEED = 42`.

## Estrutura do notebook

| Seção | Conteúdo |
|-------|----------|
| 1 | Problema, hipóteses, objetivo, fonte, licença e dicionário de variáveis |
| 2 | Dependências, semente e carga dos dados por URL |
| 3.1 | Análise exploratória: ausências, duplicidades, inconsistências, valores extremos, estatísticas, Figuras 1 a 4 com interpretações |
| 3.2 | Pré-processamento: divisão estratificada, decisões D1 a D4 com comparação de alternativas, pipeline e verificações antes/depois |
| 3.3 | Conclusões por hipótese, limitações, próximos passos e referências |
| 4 | Declaração de uso de IA |
| 6 | Checklist de entrega |

## Decisões de pré-processamento

- **D1:** ausências categóricas viram a categoria `Nao_informado` (comparada com imputar a moda e remover linhas).
- **D2:** `experience` e `last_new_job` como escala ordinal, com indicador de ausência (comparada com One-Hot).
- **D3:** `city` com *Target Encoding* validado de forma cruzada (comparada com One-Hot completo e agrupado).
- **D4:** `training_hours` com `log1p` e `RobustScaler` (comparada com a escala original e com corte no percentil 99).

A divisão treino/teste (80/20, estratificada) ocorre **antes** de qualquer ajuste; todos os transformadores são
ajustados apenas no treino.


