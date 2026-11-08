# Análise e Previsão de Sinistros de Trânsito em São Paulo (2025)

> **Projeto Integrador IV — Universidade Virtual do Estado de São Paulo (UNIVESP)**  
> **Tema Oficial:** *"Desenvolver análise de dados em escala utilizando algum conjunto de dados existentes ou capturados por IoT e aprendizagem de máquina. Preparar uma interface para visualização dos resultados."*

<p align="center">
  <img src="https://img.shields.io/badge/UNIVESP-Projeto%20Integrador%20IV-red?style=for-the-badge" alt="UNIVESP PI-IV" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/LightGBM-339933?style=for-the-badge" alt="LightGBM" />
  <img src="https://img.shields.io/badge/Pandas-F2C933?style=for-the-badge" alt="Pandas" />
  <img src="https://img.shields.io/badge/Numpy-F2C933?style=for-the-badge" alt="Numpy" />
  <img src="https://img.shields.io/badge/Matplotlib-F2C933?style=for-the-badge" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/HTML-F2C933?style=for-the-badge" alt="HTML" />
  <img src="https://img.shields.io/badge/CSS-F2C933?style=for-the-badge" alt="CSS" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
</p>


## 📋 Visão Geral

Este projeto foi desenvolvido como **Projeto Integrador IV da UNIVESP (Grupo 18)** e propõe uma solução ponta a ponta orientada ao tema: a análise de dados públicos de sinistro combinada com algoritmos de **Machine Learning supervisionado** e um **dashboard interativo em Power BI ou, como outra opção, uma interface web** para visualização dos resultados obtidos.

Utilizando a base oficial de dados abertos do **InfoSiga (Detran-SP)** do ano de **2025** referente ao município de **São Paulo - SP**, o projeto consolida mais de 42 mil ocorrências viárias e desenvolve um pipeline preditivo capaz de realizar a **triagem de risco e predição de fatalidade de sinistros**, alcançando **ROC-AUC de 0,949** e identificando até **97% dos sinistros com potencial fatal**.

## 🎯 Objetivo

**Objetivo Geral:**  
Analisar os acidentes de trânsito ocorridos em São Paulo em 2025, utilizando análise de dados, Machine Learning e visualização dos resultados em Power BI/Interface Web para identificar padrões e fatores associados às ocorrências.

 **Pergunta Central:** Quais fatores espaço-temporais, cinemáticos e viários melhor discriminam a severidade de um sinistro em São Paulo, e como a inteligência artificial pode atuar preventivamente para antecipar ocorrências com potencial fatal?
<br></br>

## 📝 Fonte de Dados

- **Website:** [InfoSiga - DETRAN SP](https://infosiga.detran.sp.gov.br/#referencia)
- **Período:** 2025 e primeiro semestre de 2026
- **Abrangência:** Estado de São Paulo
<br></br>

## 🏗️ Arquitetura do Pipeline de Dados e ML

O fluxo arquitetural compreende a ingestão de dados brutos, pré-processamento estruturado, modelagem preditiva e exportação para a camada de visualização:

![Arquitetura do Projeto](docs/arquitetura_PI4.drawio.png)

<p align="center">
    <em>Arquitetura desenvolvida utilizando Draw.io</em>
</p>


## 🛠️ Tecnologias e Bibliotecas

| Categoria | Ferramenta / Biblioteca | Aplicação no Projeto |
| :--- | :--- | :--- |
| **Linguagem & Ambiente** | `Python 3.10+` / `Jupyter Notebook` | Processamento analítico, orquestração de scripts e modelagem |
| **Manipulação de Dados** | `Pandas` / `NumPy` | Ingestão em escala, limpeza, vetorização e transformações tabulares |
| **Visualização Estatística** | `Matplotlib` / `Seaborn` | Curvas ROC, Precision-Recall, Matrizes de Confusão e Feature Importance |
| **Machine Learning** | `Scikit-learn` | Pipelines com `ColumnTransformer`, imputação, codificação, métricas e baselines |
| **Gradient Boosting** | `LightGBM` | Algoritmo campeão baseado em árvores histogramas com suporte a desbalanceamento |
| **Business Intelligence** | `Power BI` | Painel interativo com KPIs operacionais, mapas e scores de risco preditivo |

---

## 📊 Workflow do Projeto

O fluxo de trabalho foi estruturado em dois notebooks principais e na camada de visualização:

```
[Dados Brutos InfoSiga 2025] 
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. Ingestão, Limpeza & EDA (01_EDA_Acidentes_SP_2025.ipynb)  │
│    • Filtro SP Capital 2025 (42.671 sinistros)              │
│    • Auditoria de dados ausentes e integridade referencial  │
│    • Análise Exploratória (sazonalidade, turnos, vias)      │
│    • Exportação de bases tratadas em data/processed/        │
└─────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Machine Learning Preditivo (02_machine_learning.ipynb)   │
│    • Alvo binário 'fatal' em 26.322 sinistros confirmados   │
│    • Prevenção ativa de Data Leakage (drop de contagens)    │
│    • Engenharia de Atributos (vulneráveis, massa, vias)     │
│    • Pipelines com ColumnTransformer (imputers + OHE)       │
│    • Tratamento de desbalanceamento (scale_pos_weight)      │
│    • Validação Cruzada 5-Folds (ROC-AUC, F1, PR-AUC)        │
│    • Modelos: LightGBM, Random Forest, Decision Tree, LR    │
│    • Threshold Tuning (limiar operacional 0.20)             │
│    • Avaliação diagnóstica (ROC, Precision-Recall, Matriz) │
│    • Feature Importance (interpretabilidade White-Box)      │
│    • Análise de Erros e exportação de scores de risco       │
└─────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Interface Visual & Suporte à Decisão (Dashboard)          │
│    • Ingestão de ml_previsoes_sinistros_2025.csv            │
│    • KPIs de acidentalidade e severidade viária             │
│    • Filtros por região, tipo de via, veículo e período     │
│    • Mapa de calor  │
└─────────────────────────────────────────────────────────────┘
```

---

### Fase 1: Coleta, Limpeza e Análise Exploratória (`01_EDA_Acidentes_SP_2025.ipynb`)
1. **Coleta de Dados Abertos:** Extração de três bases públicas do InfoSiga (Sinistros, Veículos e Pessoas) referentes ao ano de 2025.
2. **Filtro Espacial e Temporal:** Seleção exclusiva do município de São Paulo (código IBGE 3550308) no período de 2025, totalizando **42.671 sinistros**.
3. **Auditoria de Integridade:** Validação de chaves primárias e relacionamentos entre veículos, condutores e ocorrências.
4. **Análise Exploratória de Dados (EDA):**
   * Padrão temporal: concentração crítica nos finais de semana e no período noturno/madrugada.
   * Tipologia de veículos: proeminência de motocicletas na proporção de acidentes e gravidade.
   * Vias de circulação: rodovias urbanas e vias expressas como focos de maior letalidade.
5. **Persistência:** Exportação dos dados tratados para a pasta `data/processed/`.

---

### Fase 2: Pipeline de Machine Learning (`02_machine_learning.ipynb`)
1. **Definição da Variável-Alvo e Desbalanceamento:**
   * Isolamento de **26.322 ocorrências com desfecho confirmado** (*SINISTRO FATAL* vs. *SINISTRO NÃO FATAL*).
   * Alvo binário: `fatal` (1 = Fatal, 0 = Não Fatal).
   * Desbalanceamento severo: apenas **3,86% dos sinistros foram fatais** (1.015 óbitos para 25.307 não fatais), demandando métricas especializadas (PR-AUC, Recall, F1 da classe minoritária).
2. **Tratamento Rigoroso de Vazamento de Dados (*Data Leakage*):**
   * Exclusão mandatória de contagens preenchidas após o socorro (`qtd_gravidade_*`, `tipo_registro`), garantindo que o modelo utilize somente características conhecidas no momento da ocorrência.
3. **Tratamento de Nulos e Binarização:**
   * Imputação arbitrária documentada para contagens com ausência (`qtd_* = 0`).
   * Imputação conforme dicionário oficial para `tipo_local = "NAO DISPONIVEL"`.
   * Binarização dos indicadores de tipo de acidente (`tp_sinistro_*`).
4. **Engenharia de Atributos do Domínio Viário (*Feature Engineering*):**
   * `hora_sinistro_decimal`: conversão contínua da hora do sinistro (ex: 23:30 $\rightarrow$ 23.5) para capturar o ciclo circadiano do tráfego.
   * `usuario_vulneravel`: flag indicando envolvimento de pedestre, motociclista ou ciclista.
   * `veiculo_pesado` & `conflito_massa_critico`: colisão envolvendo veículos de grande porte (ônibus/caminhão) contra usuários desprotegidos.
   * `madrugada_fim_de_semana`: sinistros na madrugada de sexta a domingo (associação a excesso de velocidade e consumo de álcool).
   * `horario_pico`: faixas de tráfego denso (7h-9h e 17h-20h).
   * `via_alta_velocidade`: identificação de rodovias e vias expressas (Marginais).
5. **Divisão Estratificada e Pré-processamento Automatizado:**
   * Separação em **80% treino (21.057 registros)** e **20% teste (5.265 registros)** com estratificação por `fatal`.
   * Montagem do `ColumnTransformer`:
     - *Numéricas:* `SimpleImputer(strategy="median", add_indicator=True)` + `StandardScaler()`.
     - *Categóricas:* `SimpleImputer(strategy="constant", fill_value="NAO DISPONIVEL")` + `OneHotEncoder(handle_unknown="ignore", min_frequency=10, max_categories=50)`.
6. **Estratégia de Balanceamento:**
   * Ajuste dos pesos de perda dos algoritmos com base na razão real de classes ($w \approx 24{,}78$), via parâmetro `scale_pos_weight` (LightGBM) e `class_weight='balanced'` (Random Forest, Decision Tree e Regressão Logística).
7. **Modelagem e Validação Cruzada Estratificada:**
   * Avaliação em **5 Folds estratificados** comparando 4 algoritmos:
     - **LightGBM** (Modelo Campeão)
     - **Random Forest** (Ensemble Bagging)
     - **Decision Tree** (Árvore podada com `max_depth=6`, `min_samples_leaf=20`)
     - **Regressão Logística** (Baseline linear ponderado)
8. **Ajuste de Limiar de Decisão (*Threshold Tuning*):**
   * O limiar padrão de 0,50 foi calibrado para **0,20**. Em contextos de segurança e saúde pública, o custo de um Falso Negativo (não socorrer um acidente fatal) é crítico. Com o limiar 0,20, o modelo opera como uma **triagem de risco preventiva**, capturando **97% dos sinistros fatais do teste**.
9. **Interpretabilidade (*Feature Importance*):**
   * Extração das 20 características mais influentes do LightGBM, demonstrando que `hora_sinistro_decimal`, coordenadas geográficas (`latitude_num`, `longitude_num`), motocicletas e atropelamentos comandam a severidade.
10. **Exportação da Base de Inteligência:**
    * Exportação de `data/processed/ml_previsoes_sinistros_2025.csv` com probabilidades calibradas e score de risco (0 a 100) para alimentação do Power BI.
<br></br>

## 🏆 Resultados e Comparativo dos Modelos

### Desempenho no Conjunto de Teste (5.265 ocorrências / 203 fatais)

| Modelo | Arquitetura | ROC-AUC | PR-AUC (AP) | Recall (0.50) | Recall (Limiar 0.20) | F1-Score (0.20) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 🥇 **LightGBM** | Ensemble (Gradient Boosting) | **0,949** | **0,556** | **84,2%** | **97,0%** (197/203) | **0,422** |
| 🥈 **Random Forest** | Ensemble (Bagging) | 0,944 | 0,501 | 41,9% | 78,8% | 0,434 |
| 🥉 **Decision Tree (Otimizada)** | Árvore Podada (`depth=6`) | 0,907 | 0,347 | 85,2% | **97,5%** | 0,245 |
| 🎖️ **Regressão Logística** | Linear Ponderado | 0,933 | 0,460 | 87,2% | **97,0%** | 0,284 |

> **Destaque do Modelo Campeão:** O **LightGBM** obteve o melhor equilíbrio global com a maior área sob a curva Precision-Recall (**PR-AUC = 0,556**) e **ROC-AUC de 0,949**. Sob o limiar operacional de **0,20**, ele identificou **197 dos 203 casos fatais** do teste, viabilizando sua aplicação como sistema de triagem de emergência.

---

## 📈 Visualizações Diagnósticas dos Modelos

As visualizações geradas automaticamente pelo notebook em `reports/figures/` comprovam o rigor estatístico do projeto:

<p align="center">
  <img src="reports/figures/02_curva_roc_modelos_machine_learning_2025.png" width="48%" alt="Curva ROC" />
  <img src="reports/figures/03_curva_precision_recall_modelos_machine_learning_2025.png" width="48%" alt="Curva Precision-Recall" />
</p>

<p align="center">
  <img src="reports/figures/04_matrizes_confusao_comparativo_2025.png" width="48%" alt="Matrizes de Confusão" />
  <img src="reports/figures/05_feature_importance_lightgbm_2025.png" width="48%" alt="Feature Importance" />
</p>

### Principais Fatores Críticos Revelados (*Feature Importance*)
1. **Horário Decimal (`hora_sinistro_decimal` - líder isolado com >500 divisões):** O período noturno e as madrugadas concentram o maior perigo devido à visibilidade reduzida e à pista livre, incentivando maior velocidade média.
2. **Georreferenciamento (`latitude_num` e `longitude_num`):** A letalidade concentra-se geograficamente em rodovias radiais, vias expressas e eixos perimetrais da capital.
3. **Usuários Vulneráveis (`qtd_motocicleta`, `qtd_pedestre`, `usuario_vulneravel`):** A ausência de deformação veicular protetiva faz com que o impacto recaia diretamente sobre o corpo da vítima.
4. **Colisão Frontal (`tp_sinistro_colisao_frontal`):** É o evento de trânsito mais letal devido à soma vetorial das velocidades dos veículos envolvidos.

## 📁 Estrutura do Repositório

```
acidentes-transito-sp-data-ml-powerbi/
│
├── README.md                                     # Documentação principal do projeto
├── LICENSE                                       # Licença Apache 2.0
├── .gitignore                                    # Filtros de arquivos ignorados no Git
│
├── dashboard/                                    # Camada de Apresentação e Visualização
│   └── dashboard_sinistros_sp_capital_2025.html  # Visualizador / Dashboard interativo
│
├── data/                                         # Camada de Dados
│   ├── raw/                                      # Bases brutas extraídas do InfoSiga
│   ├── dictionary/                               # Dicionários de dados
│   └── processed/                                # Bases processadas e enriquecidas
│       ├── sinistros_sp_2025_limpo_eda.csv       # Base tratada de sinistros (EDA)
│       ├── veiculos_sp_2025_limpo_eda.csv        # Base tratada de veículos (EDA)
│       ├── pessoas_sp_2025_limpo_eda.csv         # Base tratada de pessoas (EDA)
│       └── ml_previsoes_sinistros_2025.csv       # Base com scores de risco e predições ML
│
├── docs/                                         # Documentações Técnicas e Acadêmicas
│   ├── arquitetura_PI4.drawio                    # Modelo original da arquitetura (Draw.io)
│   ├── arquitetura_PI4.drawio.png                # Imagem renderizada da arquitetura
│   └── Relatorio_Tecnico_Machine_Learning_*.docx # Relatório técnico detalhado de ML
│
├── notebooks/                                    # Cadernos Jupyter de Experimentação
│   ├── 01_EDA_Acidentes_SP_2025.ipynb            # Ingestão, auditoria, limpeza e EDA
│   └── 02_machine_learning.ipynb                 # Feature engineering, modelagem e avaliação
│
└── reports/figures/                              # Gráficos em alta resolução (300 DPI)
    ├── 01_comparacao_metricas_machine_learning_2025.png
    ├── 02_curva_roc_modelos_machine_learning_2025.png
    ├── 03_curva_precision_recall_modelos_machine_learning_2025.png
    ├── 04_matrizes_confusao_comparativo_2025.png
    └── 05_feature_importance_lightgbm_2025.png
```

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
* Python 3.10 ou superior
* Gerenciador de pacotes `pip`
* Jupyter Notebook ou VS Code com extensão Jupyter
* Power BI Desktop (opcional, para visualização de relatórios `.pbix`)

### Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/lohan-ribeiro/acidentes-transito-sp-data-ml-powerbi.git

# 2. Acesse a pasta do projeto
cd acidentes-transito-sp-data-ml-powerbi

# 3. Crie e ative um ambiente virtual
# No Windows:
python -m venv .venv
.\.venv\Scripts\activate

# No Linux/macOS:
python3 -m venv .venv
source .venv/bin/activate

# 4. Instale os pacotes necessários
pip install -r requirements.txt  

# 5. Tudo pronto. Escolha a melhor forma de executar os notebooks:
# 1-Instalar a extensão do jupyter notebook no VScode
# ou
# 2-Para iniciar o notebook digite no terminal:
jupyter notebook
```

> Nota: Caso opte pelo segundo método, fique ciente que sera aberto uma nova guia no navegador. Navegue ate a pasta `notebooks` e escolha qual deseja executar.

### Execução dos Notebooks

Para reproduzir os resultados com precisão, execute os cadernos na pasta `notebooks/` na seguinte ordem:

1. **`01_EDA_Acidentes_SP_2025.ipynb`**
   * Realiza a auditoria, limpeza e consolidação dos arquivos brutos do InfoSiga, gerando as bases limpas em `data/processed/`.
2. **`02_machine_learning.ipynb`**
   * Executa a engenharia de atributos, treina e valida os 4 modelos, plota as curvas ROC/PR/Matrizes/Feature Importance e exporta a base `ml_previsoes_sinistros_2025.csv`.
<br></br>

## ⚠️ Cuidados Metodológicos

1. **Correlação ≠ Causalidade:** Não afirmar que uma variável causa o acidente apenas porque apresenta correlação ou importância no modelo
2. **Qualidade dos Dados:** Verificar cobertura e representatividade da base
3. **Documentação:** Registrar valores ausentes e decisões de tratamento
4. **Evitar Vazamento de Dados (Data Leakage):** Garantir separação correta entre treino e teste
5. **Classes Desbalanceadas:** Usar métricas adequadas (Recall, F1-score) se houver desproporção
6. **Rigor Analítico:** Apresentar apenas o que os dados realmente sustentarem
<br></br>

## 👥 Integrantes do Grupo (UNIVESP — Grupo 18)

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/lohan-ribeiro">
        <img src="https://github.com/lohan-ribeiro.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Lohan Ribeiro Cerqueira</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/rafanatdaniel-stack">
        <img src="https://github.com/rafanatdaniel-stack.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Rafael Dias de Santi</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/FelipeSilva-Oliveira">
        <img src="https://github.com/FelipeSilva-Oliveira.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Felipe da Silva Faria de Oliveira</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/RodrigoBitener">
        <img src="https://github.com/RodrigoBitener.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Rodrigo Souza Machado Bitener</b></sub>
      </a>
    </td>
  </tr>

  <tr>
    <td align="center">
      <a href="https://github.com/Isac-Teixeira">
        <img src="https://github.com/Isac-Teixeira.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Isac Teixeira Almeida</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="">
        <img src="https://github.com/identicons/wanderley.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Wanderley Maciel Souza</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Wellington-Souza1990">
        <img src="https://github.com/Wellington-Souza1990.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Wellington dos Santos de Souza</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/waarruda">
        <img src="https://github.com/waarruda.png" width="100px" style="border-radius: 50%;">
        <br>
        <sub><b>Wilson Ademar de Arruda</b></sub>
      </a>
    </td>
  </tr>
</table>



## 📄 Licença

Este projeto é distribuído sob os termos da licença **Apache 2.0**. Consulte o arquivo [`LICENSE`](LICENSE) para mais detalhes.

## 📚 Saiba Mais

Quer entender melhor como o projeto foi desenvolvido? Confira a documentação abaixo:

[Relatório Final do Projeto Integrador](docs/Relatorio_Final_PIV_Acidentes_Transito_SP_Considerações_finais_.pdf)<br/>
[Relatório Técnico de Machine Learning](docs/Relatorio_Tecnico_Machine_Learning_Sinistros_SP.pdf)<br/>
[Relatório da Arquitetura do Projeto](docs/Relatório_Arquitetura_PI4_Sinistro_SP_2025.pdf)<br/>

