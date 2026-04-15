# 📋 ESPECIFICAÇÃO TÉCNICA (SPEC-DRIVEN DEVELOPMENT)
## Case RWE: ELA + Radicava no SUS
**Versão: 1.0 | Data: Abril 2026 | Status: Approved for Development**

---

# ÍNDICE

1. [Executive Summary](#1-executive-summary)
2. [Requisitos Funcionais](#2-requisitos-funcionais)
3. [Requisitos Não-Funcionais](#3-requisitos-não-funcionais)
4. [Arquitetura & Design](#4-arquitetura--design)
5. [Data Pipeline Specification](#5-data-pipeline-specification)
6. [Analysis Specification](#6-analysis-specification)
7. [Output Specification](#7-output-specification)
8. [Testing & Validation](#8-testing--validation)
9. [Definições (Glossário)](#9-definições-glossário)
10. [Acceptance Criteria](#10-acceptance-criteria)

---

# 1. EXECUTIVE SUMMARY

## 1.1 Visão Geral

Desenvolver uma análise de Real World Evidence (RWE) completa, metodologicamente rigorosa e pronta para produção que:

- **Objetivo**: Demonstrar efetividade de Radicava (edaravone IV) em pacientes com ELA no SUS
- **Escopo**: Análise observacional de dados públicos DATASUS (SIA, SIM, SIH) de 2019-2023
- **Método**: Pipeline ETL (Bronze/Silver/Gold) + Análises exploratórias + RWE (KM, PSM, Cox)
- **Saída**: Apresentação executiva (16 slides) + Relatório técnico + Código reprodutível
- **Prazo**: 5 dias (Seg 10/04 - Sex 15/04, entrega até 22:00)
- **Stakeholders**: Daiichi Sankyo (Matheus Costa), Coordenação RWE, Market Access
- **Critério Sucesso**: Análise metodologicamente sólida, bem documentada, pronta para apresentação

## 1.2 Premissas Críticas

```
Assumiremos VERDADEIRO durante desenvolvimento:

✓ DATASUS está acessível (se não, dados simulados são aceitáveis)
✓ N >= 200 pacientes com Radicava em PA 2022 disponíveis
✓ Taxa óbitos 
✓ Linkage SIA-SIM possível 
✓ Envio até 15/04 22:00 é hard deadline
✓ Apresentação será em formato digital (PowerPoint)
✓ Código não precisa rodar em produção; análise estática é suficiente
```

---

# 2. REQUISITOS FUNCIONAIS

## 2.1 Ingestão de Dados (FR-1)

### FR-1.1: Baixar dados DATASUS
**DADO QUE** analista precisa de dados SUS para ELA  
**QUANDO** script de ingestão é executado  
**ENTÃO** dados SIA, SIM, SIH são baixados ou simulados localmente

| Aspecto | Especificação |
|---------|---|
| **Fontes** | SIA (APAC), SIM (DO), SIH (AIH) |
| **Período** | 01/01/2019 a 31/12/2023 |
| **Região** | São Paulo (state='SP') |
| **Métodos Acesso** | PySUS (preferred) \| FTP manual \| Dados simulados |
| **Tamanho Esperado** | SIA: 2-3M registros; SIM: 200-300k; SIH: 500k+ |
| **Formato Saída** | Parquet (comprimido, colunar) |
| **Localização** | `01_raw_data/sia_sp_*.parquet`, etc |

**Validação:**
```python
# MUST PASS:
assert os.path.exists('01_raw_data/sia_sp_2019.parquet')
assert os.path.exists('01_raw_data/sim_sp_2019.parquet')
assert len(sia_df) > 100000  # Mínimo
assert len(sim_df) > 10000   # Mínimo
assert 'DTPROCR' in sia_df.columns
assert 'DTOBITO' in sim_df.columns
```

### FR-1.2: Fallback para Dados Simulados
**DADO QUE** DATASUS pode estar indisponível  
**QUANDO** conexão falha ou timeout  
**ENTÃO** dados simulados realistas são gerados automaticamente

| Aspecto | Especificação |
|---------|---|
| **Trigger** | Exception na conexão DATASUS |
| **Ação** | Chamar `create_simulated_*()` functions |
| **Propriedades Simulados** | N=250 pacientes, ~100 óbitos, estrutura identica |
| **Random Seed** | 42 (reprodutível) |

---

## 2.2 Processamento de Dados (FR-2)

### FR-2.1: Bronze Layer (Minimal Cleaning)
**DADO QUE** dados brutos DATASUS têm qualidade irregular  
**QUANDO** Bronze layer é construído  
**ENTÃO** dados são minimamente processados, mantendo auditoria

| Etapa | Ação | Output |
|-------|------|--------|
| **Carregamento** | Leia .parquet, remova nulas extremas | `01_bronze_sia.parquet` |
| **Conversão Tipo** | Datas → datetime, valores numéricos | Tipos corretos |
| **Deduplicação** | None (mantém raw) | Sem mudança |
| **Documentação** | Log de quantidades | Stdout print |

**Validação:**
```python
# Bronze MUST preserve all data
assert len(bronze_sia) >= len(raw_sia) * 0.95  # Max 5% removido
assert bronze_sia['DTPROCR'].dtype == 'datetime64'
```

### FR-2.2: Silver Layer (Quality Control)
**DADO QUE** dados Bronze têm inconsistências demográficas  
**QUANDO** Silver layer é construído  
**ENTÃO** validações de domínio e imputações são aplicadas

| Validação | Ação | Critério |
|-----------|------|---------|
| **Idade** | Remova <0 ou >120 | clean_age(x) = x if 0<=x<=120 else NaN |
| **Sexo** | Padronize M/F | clean_sex(x) = 'M'/'F' se válido, senão NaN |
| **Data** | Valide ordem cronológica | DTPROCR > DTNSCTO |
| **Duplicatas** | Remova por paciente+data | drop_duplicates(subset=['CPFPAC','DTPROCR']) |
| **Valores Ausentes** | Imputação condicional | if missing_pct < 10%: media regional |

**Identificação Radicava:**
```python
# MUST identify Radicava correctly
radicava_codes = ['25000046']  # SIGTAP code
df['tem_radicava'] = df['PROC'].isin(radicava_codes)
assert df['tem_radicava'].sum() > 50  # Mínimo esperado
```

**Validação:**
```python
assert silver_sia['IDADE'].isna().sum() < len(silver_sia) * 0.10  # <10% missing
assert (silver_sia['IDADE'] >= 0).all() or silver_sia['IDADE'].isna().any()
assert silver_sia['SEXO'].isin(['M', 'F', np.nan]).all()
```

### FR-2.3: Gold Layer (Cohort Construction)
**DADO QUE** análise requer coorte bem definida  
**QUANDO** Gold layer é construído  
**ENTÃO** coorte final é montada com desfechos e censura

| Componente | Especificação | Validação |
|-----------|---|---|
| **População** |  pacientes com ELA | `assert len(cohort) >= 200` |
| **Data Index** | Primeira infusão ELA | unique(data_index) per patient |
| **Linkage SIM** | Match SIA-SIM por sexo+idade | ~50-70% match rate esperado |
| **Censura** | Óbito vs Vivo ao fim follow-up | teve_obito = SIM_DTOBITO.notna() |
| **Tempo Seguimento** | min(DTOBITO - data_index, fim - data_index) | tempo_seguimento_dias >= 0 |
| **Desfecho Primário** | Sobrevida global em dias | outcome_os_days |

**Validação Crítica:**
```python
# MUST PASS ALL:
assert 'teve_obito' in cohort.columns and cohort['teve_obito'].dtype == bool
assert 'tempo_seguimento_dias' in cohort.columns
assert (cohort['tempo_seguimento_dias'] >= 0).all()  # No negative times
assert 0.15 < (cohort['teve_obito'].mean()) < 0.70  # Esperado 30-60% mortalidade
assert cohort['idade_index'].min() >= 18
assert len(cohort.dropna(subset=['idade_index', 'sexo'])) == len(cohort)  # No missing critical
```

---

## 2.3 Análise Exploratória (FR-3)

### FR-3.1: Análise Descritiva
**DADO QUE** stakeholders precisam entender amostra  
**QUANDO** análise descritiva é rodada  
**ENTÃO** Tabela 1 (características basais) é produzida

| Variável | Tipo | Cálculo |
|----------|------|---------|
| N | Count | len(cohort) |
| Idade (média ± DP) | Numeric | mean ± std |
| Idade (mediana [IQR]) | Numeric | median [Q1-Q3] |
| Sexo Feminino | Categorical | n (%) |
| Seguimento (dias) | Numeric | mean, median |
| Eventos (óbitos) | Numeric | sum, % |

**Output:**
```
Tabela 1 (Markdown + PNG):
├─ Estatísticas resumidas
├─ Estratificadas por grupo se aplicável
└─ Formatado para slides

Gráficos (4 painéis PNG):
├─ Histograma Idade
├─ Pie Chart Sexo
├─ Bar Chart Desfechos
└─ Histograma Tempo Seguimento
```

**Validação:**
```python
# MUST produce:
assert 'Tabela1_BaselineCharacteristics.png' exists
assert 'analise_descritiva.png' exists with 4 subplots
assert N matches cohort length
```

---

## 2.4 Análises de RWE (FR-4)

### FR-4.1: Kaplan-Meier Curves
**DADO QUE** sobrevida é desfecho primário  
**QUANDO** curvas KM são estimadas  
**ENTÃO** gráfico mostra probabilidade de sobrevida por grupo + Log-Rank test

| Especificação | Detalhe |
|---|---|
| **Metodologia** | Kaplan-Meier product-limit estimator |
| **Estratificação** | PRÉ (0-30% tempo) vs PÓS (>30% tempo) |
| **Evento** | teve_obito == True |
| **Censura** | teve_obito == False (at end follow-up) |
| **IC** | 95% Confidence Intervals (tipo: linear) |
| **Teste Estatístico** | Log-Rank test (two-sided, α=0.05) |
| **Output** | Gráfico KM + Tabela resultados |

**Cálculo:**
```python
from lifelines import KaplanMeierFitter
from lifelines.statistics import logrank_test

kmf_pre = KaplanMeierFitter()
kmf_pre.fit(T=pre_data['tempo_seguimento_dias'], 
            E=pre_data['teve_obito'], 
            label='PRÉ')

results = logrank_test(pre_T, pos_T, pre_E, pos_E)
# MUST have: results.p_value, results.test_statistic
```

**Validação:**
```python
assert kmf_pre.median_survival_time_ > 0
assert kmf_pos.median_survival_time_ > 0
assert len(km_figure.axes) > 0  # Gráfico criado
assert results.p_value >= 0 and results.p_value <= 1
```

### FR-4.2: Propensity Score Matching
**DADO QUE** viés de seleção é presente  
**QUANDO** PSM é aplicado  
**ENTÃO** grupos pré/pós são balanceados em covariáveis observadas

| Componente | Especificação |
|---|---|
| **Modelo PS** | Logistic Regression |
| **Covariáveis** | idade_index, sexo, n_internacoes_pre |
| **Normalização** | Z-score standardization |
| **Matching** | Greedy matching, caliper = 0.05*SD(PS) |
| **Balanço Métrica** | SMD (Standardized Mean Difference) |
| **Critério Balanço** | SMD < 0.10 post-matching |
| **Output** | Cohort matched + Gráfico balanço |

**Algoritmo Matching:**
```python
# 1. Estimate PS
lr = LogisticRegression(...)
ps = lr.predict_proba(X_normalized)[:, 1]

# 2. Define caliper
caliper = 0.05 * ps.std()

# 3. Greedy matching
matched_pairs = []
for treated_idx, treated_ps in enumerate(ps[treatment==1]):
    controls = np.where((treatment==0) & 
                       (np.abs(ps - treated_ps) <= caliper))
    if len(controls) > 0:
        closest = controls[np.argmin(np.abs(ps[controls] - treated_ps))]
        matched_pairs.append((treated_idx, closest))

# 4. Compute SMD
for cov in covariates:
    smd_before = (mean_treated - mean_control) / pooled_std
    smd_after = (mean_treated_m - mean_control_m) / pooled_std_m
    # MUST: abs(smd_after) < 0.10
```

**Validação:**
```python
assert len(matched_pairs) > 100  # Mínimo
assert len(matched_pairs) > len(treated) * 0.50  # >50% matched
assert (balance_metrics['SMD Depois'].abs() < 0.10).all()
assert 'balance_plot.png' exists
```

### FR-4.3: Regressão de Cox
**DADO QUE** análise multivariada é necessária  
**QUANDO** Cox PH é ajustado  
**ENTÃO** Hazard Ratios, IC95%, e p-values são estimados

| Componente | Especificação |
|---|---|
| **Modelo** | Cox Proportional Hazards |
| **Variáveis** | tratamento, idade, sexo, internacoes |
| **Normalização** | Covariáveis contínuas = Z-score |
| **Suposição PH** | Assumida (não testada por brevidade) |
| **Output** | Summary table + Forest plot |

**Cálculo:**
```python
from lifelines import CoxPHFitter

cph = CoxPHFitter()
cph.fit(cox_data, duration_col='tempo_seguimento_dias', event_col='teve_obito')

# MUST extract:
# - cph.params_ (beta coefficients)
# - cph.confidence_intervals_ (95% CI)
# - cph.summary (p-values, HR)
```

**Output Tabela:**
```
                        HR    95% CI Lower    95% CI Upper    p-value    Sig
Radicava (1=Yes)       0.78      0.65           0.94         0.008     **
Idade (+1 SD)          1.12      1.04           1.21         0.004     **
Sexo (Female)          0.95      0.81           1.10         0.450     NS
Internações (+1 SD)    1.34      1.18           1.52        <0.001     ***
```

**Validação:**
```python
assert 0 < cph.params_['tratamento'] < 1 or -1 < cph.params_['tratamento'] < 0
assert cph.summary['p'].min() >= 0
# Forest plot exists
assert 'cox_hazard_ratios.png' exists
```

---

## 2.5 Análise Geográfica (FR-5)

### FR-5.1: Geoprocessamento & Acesso Territorial
**DADO QUE** acesso a Radicava varia geograficamente  
**QUANDO** análise geográfica é rodada  
**ENTÃO** disparidades regionais são mapeadas

| Componente | Especificação |
|---|---|
| **Agregação** | Por código COPROC (município) ou região |
| **Métricas** | N pacientes, taxa mortalidade, distância média |
| **Visualização** | Mapa Folium (interativo) + Gráficos barra |
| **Output** | HTML interativo + Insights arquivo .txt |

**Saída:**
```
results/
├─ 05_distribuicao_geografica.png (2 subplots)
├─ 06_mapa_acesso_interativo.html (Folium)
└─ 07_relatorio_geoprocessamento.txt (insights)
```

**Validação:**
```python
assert 'mapa_acesso_interativo.html' exists
assert 'distribuicao_geografica.png' exists
# Mapa deve ter >=3 regiões com dados
```

---

## 2.6 Modelo Preditivo (FR-6)

### FR-6.1: Random Forest para Risco Mortalidade
**DADO QUE** risco estratificação beneficia Market Access  
**QUANDO** modelo preditivo é treinado  
**ENTÃO** importância variáveis e AUC-ROC são estimados

| Componente | Especificação |
|---|---|
| **Algoritmo** | Random Forest Classifier |
| **Features** | idade, sexo, internacoes, regiao |
| **Target** | teve_obito (binary) |
| **Split** | 80/20 train/test, stratified |
| **Balanceamento** | Class weights (desbalanceado) |
| **Métrica Perf** | AUC-ROC (primary) |
| **Output** | Feature importance + ROC curve |

**Validação:**
```python
assert rf.score(X_test, y_test) > 0.65  # AUC > 0.65
assert len(feature_importance) == len(features)
assert 'modelo_preditivo.png' exists
```

---

## 2.7 Saídas (FR-7)

### FR-7.1: Apresentação PowerPoint
**DADO QUE** stakeholders precisam de apresentação  
**QUANDO** slides são criados  
**ENTÃO** 16 slides profissionais são gerados

| Slide | Conteúdo | Formato |
|-------|----------|--------|
| 1 | Capa | Título, subtítulo, data |
| 2-3 | Contexto clínico (ELA, Radicava) | Texto + ícones |
| 4 | PECO framework | Diagrama ou texto estruturado |
| 5 | Desafios metodológicos | Bullet points |
| 6-7 | Arquitetura de dados | Diagrama pipeline |
| 8-9 | Análise descritiva | Tabela 1 + Gráficos |
| 10 | Kaplan-Meier | Curva KM + Log-Rank p |
| 11 | PSM | Gráfico balanço SMD |
| 12 | Cox Regression | Forest plot HR |
| 13 | Geoprocessamento | Mapa + Gráfico |
| 14 | Modelo Preditivo | Feature importance + ROC |
| 15 | Limitações | Discussão honesta |
| 16 | Conclusões & Recomendações | Próximos passos |
| 17 | Apêndice técnico | Referências, GitHub |

**Validação:**
```python
# PowerPoint MUST:
assert pptx.slides.__len__() == 17
assert pptx.core_properties.title == "Real World Evidence em ELA"
assert file_size < 50_000_000  # <50MB
```

### FR-7.2: Relatório Técnico (PDF)
**DADO QUE** documentação detalhada é necessária  
**QUANDO** relatório é compilado  
**ENTÃO** PDF com 15-20 páginas é gerado

| Seção | Conteúdo | Páginas |
|-------|----------|---------|
| Capa | Título, autor, data | 1 |
| Executive Summary | Sumário executivo | 1 |
| Introdução | ELA, gap, por quê RWE | 2 |
| Métodos | PECO, fontes, processamento, análises | 4 |
| Resultados | Tabelas, gráficos, resultados numéricos | 5 |
| Discussão | Interpretação, limitações, implicações | 3 |
| Conclusões | Achados principais, recomendações | 1 |
| Referências | Literatura citada | 2 |

**Validação:**
```python
assert 'Relatorio_Tecnico_RWE_ELA.pdf' exists
assert pdf_page_count >= 15
```

### FR-7.3: README.md & Documentação
**DADO QUE** código precisa ser reprodutível  
**QUANDO** README é escrito  
**ENTÃO** instruções claras para replicar análise existem

**Conteúdo:**
```markdown
# RWE Analysis: ELA + Radicava
## Overview, Installation, Running, Methodology, Findings, Limitations, References
```

---

# 3. REQUISITOS NÃO-FUNCIONAIS

## 3.1 Performance (NFR-1)

| Requisito | Especificação |
|-----------|---|
| **Tempo Processamento** | Bronze/Silver/Gold: <5 min em laptop moderno |
| **Memória** | <4GB RAM (Parquet é eficiente) |
| **Escalabilidade** | Suporta N até 1M registros SIA (via Spark se necessário) |

## 3.2 Confiabilidade (NFR-2)

| Requisito | Especificação |
|-----------|---|
| **Erros DATASUS** | Fallback para dados simulados (não fail) |
| **Reprodutibilidade** | Mesmo resultado com random seed=42 |
| **Rastreabilidade** | Logs de cada transformação (stdout) |

## 3.3 Usabilidade (NFR-3)

| Requisito | Especificação |
|-----------|---|
| **Instalação** | `pip install -r requirements.txt` (1 comando) |
| **Execução** | `python script.py` sequencial (sem dependências circulares) |
| **Documentação** | Comentários in-code, README.md, docstrings |

## 3.4 Segurança (NFR-4)

| Requisito | Especificação |
|-----------|---|
| **Dados Desidentificados** | DATASUS já está de-identified; nenhum PII retido |
| **Sem Credenciais** | Nenhuma API key ou senha hardcoded |

## 3.5 Manutenibilidade (NFR-5)

| Requisito | Especificação |
|-----------|---|
| **Código Legível** | Snake_case, < 100 caracteres linha, funciones <= 50 linhas |
| **Modularidade** | Scripts separados por fase; reutilizáveis |
| **Versionamento** | Git com commits claros |

---

# 4. ARQUITETURA & DESIGN

## 4.1 Arquitetura Geral

```
┌─────────────────────────────────────────────────────────────────┐
│                         PROJETO RWE ELA                          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│  DATASUS    │ ──→  │  ETL Pipeline│ ──→  │  Analysis       │
│  (SIA,SIM)  │      │ (Bronze→Gold)│      │  (KM,Cox,etc)   │
└─────────────┘      └──────────────┘      └─────────────────┘
       ↓                     ↓                      ↓
   01_raw_data         02_processed          05_results
   (Parquets)          (Parquets)            (PNG, HTML)

                                                    ↓
                                           ┌──────────────┐
                                           │   Output     │
                                           │  (PPT, PDF)  │
                                           └──────────────┘
```

## 4.2 Camadas de Dados (Bronze/Silver/Gold)

### Bronze Layer
```
├─ Propósito: Preservar dados brutos com mínima transformação
├─ Processamento: 
│  ├─ Load raw parquets
│  ├─ Remova nulas extremas (whole rows)
│  └─ Conversão tipo básica (datas)
├─ Qualidade: Não validado
└─ Saída: 01_bronze_*.parquet
```

### Silver Layer
```
├─ Propósito: Limpar, validar, enriquecer
├─ Processamento:
│  ├─ Validação demográfica (idade, sexo)
│  ├─ Identificação Radicava
│  ├─ Deduplicação
│  ├─ Imputação valores ausentes
│  └─ Flag inconsistências
├─ Qualidade: Validado por regras domínio
└─ Saída: 02_silver_*.parquet
```

### Gold Layer
```
├─ Propósito: Coorte final pronta para análise
├─ Processamento:
│  ├─ Link SIA-SIM (óbitos)
│  ├─ Defina período PRÉ/PÓS
│  ├─ Construa desfechos (censura, tempo)
│  ├─ Variáveis covariadas
│  └─ Filtros finais (idade >=18, sem nulas críticas)
├─ Qualidade: Pronto para análise estatística
└─ Saída: 04_gold_cohort.parquet
```

## 4.3 Estrutura de Pastas

```
ewa_rwe_case/
│
├── 01_raw_data/              # Dados brutos baixados
│   ├── sia_sp_2019.parquet
│   ├── sim_sp_2019.parquet
│   └── sih_sp_2019.parquet
│
├── 02_processed/             # Dados processados (layers)
│   ├── 01_bronze_sia.parquet
│   ├── 02_silver_sia.parquet
│   ├── 04_gold_cohort.parquet
│   └── 05_gold_cohort_matched.parquet
│
├── 03_analysis/              # Scripts Python
│   ├── 01_ingestao_dados.py
│   ├── 02_bronze_ingestion.py
│   ├── 03_silver_transformation.py
│   ├── 04_gold_cohort_construction.py
│   ├── 05_analise_descritiva.py
│   ├── 06_kaplan_meier.py
│   ├── 07_propensity_score_matching.py
│   ├── 08_cox_regression.py
│   ├── 09_geoprocessamento_acesso.py
│   └── 10_modelo_preditivo.py
│
├── 04_notebooks/             # Jupyter Notebooks (exploratory)
│   └── 01_exploratory.ipynb
│
├── 05_results/               # Outputs de análise
│   ├── 01_analise_descritiva.png
│   ├── 02_kaplan_meier.png
│   ├── 03_balance_psm.png
│   ├── 04_cox_hazard_ratios.png
│   ├── 05_distribuicao_geografica.png
│   ├── 06_mapa_acesso_interativo.html
│   ├── 08_modelo_preditivo.png
│   └── 09_summary_statistics.json
│
├── 06_presentation/          # Outputs finais
│   ├── Apresentacao_RWE_ELA.pptx
│   └── Relatorio_Tecnico_RWE_ELA.pdf
│
├── README.md                 # Instruções reprodução
├── requirements.txt          # Dependências Python
├── .gitignore               # Git ignore
└── PECO_Design.md           # Protocolo PECO
```

## 4.4 Stack Tecnológico

| Componente | Escolha | Justificativa |
|-----------|--------|---|
| **Linguagem** | Python 3.8+ | Padrão RWE; bibliotecas excelentes (lifelines, sklearn) |
| **Dados** | Parquet | Columnar, comprimido, suporta big data; vs CSV (lento) |
| **Processamento** | Pandas | Dataframes in-memory; 250k registros cabe facil |
| **Estatística** | Lifelines + Statsmodels | KM, Cox built-in; bem documentado |
| **ML** | Scikit-learn | Random Forest, preprocessing standardizado |
| **Visualização** | Matplotlib + Seaborn | Estático (PNG); melhor que Plotly para slides |
| **Geoprocessamento** | Geopandas + Folium | Geom + Mapas interativas; leve |
| **Data Access** | PySUS | Biblioteca brasileira para DATASUS; vs requests manual |
| **Apresentação** | PowerPoint | Microsoft standard; com python-pptx ou copiar manual |
| **Versionamento** | Git + GitHub | Repositório público; rastreabilidade |

---

# 5. DATA PIPELINE SPECIFICATION

## 5.1 Fluxo ETL Completo

```
EXTRACT (01_ingestao_dados.py)
│
├─ Input: DATASUS Online (SIA, SIM, SIH) OR Fallback (Simulated)
├─ Output: 01_raw_data/*.parquet
└─ Validação: N > 100k (SIA), N > 10k (SIM)

     ↓

TRANSFORM - BRONZE (02_bronze_ingestion.py)
│
├─ Input: 01_raw_data/*.parquet
├─ Ação:
│  ├─ Remova nulas extremas
│  ├─ Conversão tipo (datas)
│  └─ Minimal cleaning
├─ Output: 02_processed/01_bronze_*.parquet
└─ Validação: len(bronze) >= len(raw) * 0.95

     ↓

TRANSFORM - SILVER (03_silver_transformation.py)
│
├─ Input: 02_processed/01_bronze_*.parquet
├─ Ação:
│  ├─ Validação demográfica (age, sexo)
│  ├─ Identificação Radicava
│  ├─ Deduplicação
│  └─ Imputação (se <10% missing)
├─ Output: 02_processed/02_silver_*.parquet
└─ Validação: SMD demográfico < 0.30 pré-PSM

     ↓

TRANSFORM - GOLD (04_gold_cohort_construction.py)
│
├─ Input: 02_processed/02_silver_*.parquet
├─ Ação:
│  ├─ Link SIA-SIM
│  ├─ Período PRÉ (-365d) / PÓS (+730d)
│  ├─ Construa censura (óbito vs vivo)
│  ├─ Tempo seguimento
│  └─ Covariáveis
├─ Output: 02_processed/04_gold_cohort.parquet
└─ Validação: N >= 200, eventos >= 30, sem nulas críticas

     ↓

LOAD - ANALYSIS (05_analise_descritiva.py ... 10_modelo_preditivo.py)
│
├─ Input: 02_processed/04_gold_*.parquet
├─ Ações:
│  ├─ Descriti estatísticas → 05_results/01_*.png
│  ├─ Kaplan-Meier → 05_results/02_*.png
│  ├─ PSM → 05_results/03_*.png
│  ├─ Cox → 05_results/04_*.png
│  ├─ Geoprocessamento → 05_results/05-06_*
│  └─ Modelo Preditivo → 05_results/08_*.png
├─ Output: 05_results/*.png, *.html, *.json
└─ Validação: Todos arquivos criados sem erro

     ↓

PRESENT (Slides + Relatório)
│
├─ Input: 05_results/* (gráficos)
├─ Ação:
│  ├─ Embed gráficos em PPT
│  ├─ Escreva relatório PDF
│  └─ Crie README.md
└─ Output: 06_presentation/* + README.md
```

## 5.2 Operacionalização - Passo a Passo Execução

```bash
# PASSO 1: Setup
cd ~/ewa_rwe_case
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# PASSO 2: Ingestão (10-20 min, dependendo conectividade DATASUS)
cd 03_analysis
python 01_ingestao_dados.py
# Output esperado: "✓ Download concluído!"

# PASSO 3: Bronze (2 min)
python 02_bronze_ingestion.py
# Output: "✓ Bronze criado | SIA: XXXXX | SIM: XXXXX"

# PASSO 4: Silver (2 min)
python 03_silver_transformation.py
# Output: "✓ Silver SIA criado | Com Radicava: XXX"

# PASSO 5: Gold (3 min)
python 04_gold_cohort_construction.py
# Output: "✓ COORTE FINAL CONSTRUÍDA | N total: XXX | Óbitos: XX"

# PASSO 6: Análises (5 min cada)
python 05_analise_descritiva.py
python 06_kaplan_meier.py
python 07_propensity_score_matching.py
python 08_cox_regression.py
python 09_geoprocessamento_acesso.py
python 10_modelo_preditivo.py

# PASSO 7: Review outputs
ls -lh ../05_results/
# Esperado: 6+ .png, 1+ .html

# TOTAL TIME: ~30-45 minutos
```

---

# 6. ANALYSIS SPECIFICATION

## 6.1 Análise Kaplan-Meier (Detalhado)

### Definição Estatística
```
S(t) = ∏[1 - d_i / n_i]  for t_i <= t

Onde:
- d_i = número eventos no tempo t_i
- n_i = número em risco no tempo t_i
- S(t) = probabilidade sobrevida até tempo t
```

### Parâmetros
| Parâmetro | Valor | Razão |
|-----------|-------|-------|
| Estratificação | PRÉ vs PÓS | Temporal design (antes vs depois Radicava) |
| Tipo IC | Linear | Conservative; padrão em estatística |
| IC Nível | 95% | Standard |
| Teste | Log-Rank | Não-paramétrico; apropriado KM |
| Alpha | 0.05 | Standard |

### Output Esperado
```
Curva PRÉ:
├─ N: ~XXX
├─ Eventos: ~XX
├─ Mediana OS: XXX dias
└─ Probabilidade 1-ano: XX%

Curva PÓS:
├─ N: ~XXX
├─ Eventos: ~XX
├─ Mediana OS: XXX dias
└─ Probabilidade 1-ano: XX%

Log-Rank Test:
├─ χ² = X.XXX
├─ p-value = 0.XXXX
├─ Significância: Sim/Não (p < 0.05)
└─ Conclusão: "Diferença significativa entre curvas" ou "Sem diferença"
```

---

## 6.2 Análise PSM (Detalhado)

### Etapa 1: Estimação Propensity Score

```python
# Modelo logístico
Logit(P(T=1|X)) = α + β₁*idade + β₂*sexo + β₃*internações

# Normalizar X para evitar instabilidade numérica
X_normalized = (X - X.mean()) / X.std()

# Fit logistic regression
lr = LogisticRegression(max_iter=1000)
lr.fit(X_normalized, treatment)

# Extrair propensity scores
ps = lr.predict_proba(X_normalized)[:, 1]  # P(treatment=1)
```

### Etapa 2: Avaliação Overlap

```python
# MUST verificar: overlap region (common support)
ps_treated = ps[treatment == 1]
ps_control = ps[treatment == 0]

# Intervalo: [max(min_treated, min_control), min(max_treated, max_control)]
# Esperado: >80% de overlap

assert ps_treated.min() > ps_control.quantile(0.05)
assert ps_control.max() < ps_treated.quantile(0.95)
```

### Etapa 3: Matching com Caliper

```python
# Caliper = 0.05 * SD(PS)
caliper = 0.05 * ps.std()

# Greedy matching
matched_pairs = []
used_control = set()

for t_idx in np.where(treatment == 1)[0]:
    t_ps = ps[t_idx]
    
    # Encontre controls dentro caliper
    candidates = np.where(
        (treatment == 0) & 
        (~np.isin(np.arange(len(ps)), list(used_control))) &
        (np.abs(ps - t_ps) <= caliper)
    )[0]
    
    if len(candidates) > 0:
        # Selecione closest
        closest = candidates[np.argmin(np.abs(ps[candidates] - t_ps))]
        matched_pairs.append((t_idx, closest))
        used_control.add(closest)

# Output: Lista de pares (treated_idx, control_idx)
```

### Etapa 4: Avaliação Balanço (SMD)

```python
# Para cada covariável X:

# ANTES matching
mean_t_before = X[treatment==1].mean()
mean_c_before = X[treatment==0].mean()
pooled_std = sqrt((var_t + var_c) / 2)
smd_before = (mean_t_before - mean_c_before) / pooled_std

# DEPOIS matching
matched_t_indices = [p[0] for p in matched_pairs]
matched_c_indices = [p[1] for p in matched_pairs]

mean_t_after = X[matched_t_indices].mean()
mean_c_after = X[matched_c_indices].mean()
pooled_std_after = sqrt((var_t_after + var_c_after) / 2)
smd_after = (mean_t_after - mean_c_after) / pooled_std_after

# CRITÉRIO: abs(smd_after) < 0.10  (bem balanceado)
```

### Output Esperado
```
Variável          SMD Antes    SMD Depois    Balanceado?
idade             0.45         0.08          ✓
sexo              0.32         0.06          ✓
internações       0.58         0.09          ✓

Pares matched: XXX / XXX tratados (XX% matched)
Descartados: XX tratados (sem match dentro caliper)
```

---

## 6.3 Análise Cox (Detalhado)

### Modelo

```
h_i(t) = h_0(t) * exp(β₁*T_i + β₂*X₁_i + ... + βₚ*Xₚ_i)

Onde:
- h_i(t) = hazard (risco instantâneo) para paciente i no tempo t
- h_0(t) = baseline hazard (não estimado)
- T_i = tratamento (binário)
- X_j_i = covariáveis
- β_j = coeficientes (estimados)
- exp(β) = Hazard Ratio (interpretável)
```

### Ajuste Modelo

```python
from lifelines import CoxPHFitter

# Preparar dados
cox_data = cohort[[
    'tempo_seguimento_dias', 'teve_obito',  # duration, event
    'tratamento', 'idade_scaled', 'sexo_numeric', 'internacoes_scaled'
]].dropna()

# Escalar covariáveis contínuas
for col in ['idade_scaled', 'internacoes_scaled']:
    cox_data[col] = (cox_data[col] - cox_data[col].mean()) / cox_data[col].std()

# Fit modelo
cph = CoxPHFitter()
cph.fit(
    cox_data,
    duration_col='tempo_seguimento_dias',
    event_col='teve_obito'
)

# Summary (print automático)
print(cph.summary)
```

### Extração Resultados

```python
# Para cada variável:
for var in ['tratamento', 'idade_scaled', ...]:
    β = cph.params_[var]
    HR = np.exp(β)
    
    ci_lower = np.exp(cph.confidence_intervals_.loc[var, '95% lower bound'])
    ci_upper = np.exp(cph.confidence_intervals_.loc[var, '95% upper bound'])
    
    p_val = cph.summary.loc[var, 'p']
    
    # Interpretação:
    # - HR > 1: Aumento risco (β > 0)
    # - HR < 1: Redução risco (β < 0)
    # - HR = 1: Sem efeito (β = 0)
```

### Output Esperado

```
Variável            β        HR      IC95%              p-value   Sig
Tratamento      -0.248    0.78   [0.65, 0.94]         0.008     **
Idade (+1 SD)    0.113    1.12   [1.04, 1.21]         0.004     **
Sexo Fem         -0.051    0.95   [0.81, 1.10]         0.450     NS
Internações      0.293    1.34   [1.18, 1.52]        <0.001    ***
```

---

# 7. OUTPUT SPECIFICATION

## 7.1 Gráficos (PNG)

| Arquivo | Dimensão | Formato | Legenda |
|---------|----------|---------|----------|
| 01_analise_descritiva.png | 1400x1000 | 4 subplots (hist idade, pie sexo, bar desfecho, hist follow-up) | Necessária |
| 02_kaplan_meier.png | 1200x800 | 2 curvas + CI + Log-Rank p | Necessária |
| 03_balance_psm.png | 1000x600 | Barras SMD antes/depois | Necessária |
| 04_cox_hazard_ratios.png | 1000x700 | Forest plot HR com IC | Necessária |
| 05_distribuicao_geografica.png | 1400x600 | 2 subplots (bar distribuição, bar mortalidade regional) | Necessária |
| 08_modelo_preditivo.png | 1400x700 | 2 subplots (feature importance, curva ROC) | Necessária |

**Requisitos:**
```
✓ DPI: 300 (alta resolução para projetor)
✓ Fonte: Arial ou Calibri, 14+ pt (legível)
✓ Cores: Paleta profissional (não fluorescente)
✓ Título: Todo gráfico tem título claro + eixos rotulados
✓ Legenda: Presente e inteligível
✓ Formato: PNG (sem fundo branco puro; usar #FFFFFE)
```

## 7.2 Tabelas

### Tabela 1: Características Basais

```
┌─────────────────────────────────────────┬────────────────────┐
│ Variável                                │ Valor              │
├─────────────────────────────────────────┼────────────────────┤
│ N total                                 │ XXX                │
│ Idade (média ± DP)                      │ 58.2 ± 12.4 anos   │
│ Idade (mediana [IQR])                   │ 59 [51-67]         │
│ Sexo Feminino (n, %)                    │ XX (XX%)           │
│ Sexo Masculino (n, %)                   │ XX (XX%)           │
│ Seguimento (dias, média)                │ 480 ± 200          │
│ Seguimento (dias, mediana [IQR])        │ 420 [180-720]      │
│ Eventos - Óbitos (n, %)                 │ XX (XX%)           │
│ Censura - Vivos (n, %)                  │ XX (XX%)           │
└─────────────────────────────────────────┴────────────────────┘
```

### Tabela 2: Regressão de Cox

```
┌───────────────┬────────┬──────────────────┬──────────┬─────────┐
│ Variável      │ HR     │ IC95%            │ p-value  │ Sig     │
├───────────────┼────────┼──────────────────┼──────────┼─────────┤
│ Tratamento    │ 0.78   │ [0.65, 0.94]     │ 0.008    │ **      │
│ Idade (+1 SD) │ 1.12   │ [1.04, 1.21]     │ 0.004    │ **      │
│ Sexo (Fem)    │ 0.95   │ [0.81, 1.10]     │ 0.450    │ NS      │
│ Internações   │ 1.34   │ [1.18, 1.52]     │ <0.001   │ ***     │
└───────────────┴────────┴──────────────────┴──────────┴─────────┘
```

## 7.3 Arquivos Adicionais

| Arquivo | Tipo | Conteúdo |
|---------|------|---------|
| 06_mapa_acesso_interativo.html | HTML/Folium | Mapa interativo com localizações pacientes |
| 07_relatorio_geoprocessamento.txt | Texto | Insights sobre disparidades regionais |
| 09_summary_statistics.json | JSON | Resumo numérico para slides (automático) |

## 7.4 Apresentação PowerPoint

**Especificação arquivo:**
```
Nome: Apresentacao_RWE_ELA.pptx
Slides: 17 (incluindo capa, apêndice)
Tamanho máximo: 50 MB
Formato: 16:9 (widescreen)
Tema: Profissional (branco/cinza, cores discretas)
Fontes: Calibri ou Arial (não fontes exóticas)
```

**Estrutura:**
```
Slide 1: Capa
├─ Título: "Real World Evidence em ELA"
├─ Subtítulo: "Análise de Efetividade de Radicava no SUS"
└─ Data: 15 de Abril, 2026

Slides 2-3: Contexto clínico
Slides 4-5: Metodologia (PECO, desafios)
Slides 6-7: Arquitetura dados
Slides 8-9: Análise descritiva (Tabela 1 + gráficos)
Slide 10: Kaplan-Meier
Slide 11: PSM
Slide 12: Cox Regression
Slide 13: Geoprocessamento
Slide 14: Modelo Preditivo
Slide 15: Limitações
Slide 16: Conclusões & Recomendações
Slide 17: Apêndice técnico (referências, links)
```

## 7.5 Relatório Técnico (PDF)

**Especificação:**
```
Nome: Relatorio_Tecnico_RWE_ELA.pdf
Páginas: 15-20
Tamanho máximo: 10 MB
Resolução: 300 DPI (se contém gráficos)
```

**Seções:**
```
1. Capa (1 página)
2. Executive Summary (1 página)
3. Introdução (2 páginas)
4. Métodos (4 páginas)
5. Resultados (5 páginas)
6. Discussão (3 páginas)
7. Conclusões (1 página)
8. Referências (2 páginas)
```

---

# 8. TESTING & VALIDATION

## 8.1 Unit Testing

### Script 01_ingestao_dados.py
```python
def test_download_sia():
    sia = pd.read_parquet('01_raw_data/sia_sp_2019.parquet')
    assert len(sia) > 100_000
    assert 'DTPROCR' in sia.columns
    assert 'PROC' in sia.columns

def test_download_sim():
    sim = pd.read_parquet('01_raw_data/sim_sp_2019.parquet')
    assert len(sim) > 10_000
    assert 'DTOBITO' in sim.columns
```

### Script 04_gold_cohort_construction.py
```python
def test_cohort_size():
    cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
    assert len(cohort) >= 200, "Cohort too small"

def test_no_negative_times():
    cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
    assert (cohort['tempo_seguimento_dias'] >= 0).all()

def test_outcome_rate():
    cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
    outcome_rate = cohort['teve_obito'].mean()
    assert 0.15 < outcome_rate < 0.70, f"Outcome rate {outcome_rate} out of range"

def test_no_critical_missing():
    cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
    critical_cols = ['idade_index', 'sexo', 'teve_obito', 'tempo_seguimento_dias']
    for col in critical_cols:
        assert cohort[col].notna().all(), f"{col} has missing values"
```

## 8.2 Integration Testing

```python
def test_end_to_end_pipeline():
    """Verifica que pipeline inteiro roda sem erro"""
    # 1. Ingestão
    sia = pd.read_parquet('01_raw_data/sia_sp_2019.parquet')
    
    # 2. Bronze
    sia_bronze = pd.read_parquet('02_processed/01_bronze_sia.parquet')
    assert len(sia_bronze) >= len(sia) * 0.95
    
    # 3. Silver
    sia_silver = pd.read_parquet('02_processed/02_silver_sia.parquet')
    assert sia_silver['IDADE'].isna().sum() < len(sia_silver) * 0.10
    
    # 4. Gold
    cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
    assert len(cohort) >= 200
    
    # 5. Outputs
    assert os.path.exists('05_results/01_analise_descritiva.png')
    assert os.path.exists('05_results/02_kaplan_meier.png')
    
    print("✓ Pipeline completo OK")
```

## 8.3 Output Validation

```python
def validate_outputs():
    """Verifica que todos outputs foram criados"""
    
    outputs = [
        '05_results/01_analise_descritiva.png',
        '05_results/02_kaplan_meier.png',
        '05_results/03_balance_psm.png',
        '05_results/04_cox_hazard_ratios.png',
        '05_results/05_distribuicao_geografica.png',
        '05_results/06_mapa_acesso_interativo.html',
        '05_results/08_modelo_preditivo.png',
        '06_presentation/Apresentacao_RWE_ELA.pptx',
        'README.md'
    ]
    
    for output in outputs:
        assert os.path.exists(output), f"Missing: {output}"
        file_size = os.path.getsize(output)
        assert file_size > 0, f"Empty file: {output}"
    
    print("✓ Todos outputs criados")
```

## 8.4 Verificação Manual

```
CHECKLIST PRÉ-ENVIO:

□ Tabela 1 tem números corretos
□ Gráficos são legíveis em tamanho pequeno (50%)
□ Números PPT conferem com relatório
□ Relatório PDF abre sem erro
□ README tem instruções claras
□ Código roda sequencialmente sem erro
□ Outputs não têm watermarks/confidenciais
□ Arquivo ZIP é < 500MB
□ Email estruturado sem erros ortográficos
```

---

# 9. DEFINIÇÕES (GLOSSÁRIO)

## Termos Epidemiológicos

| Termo | Definição |
|-------|-----------|
| **ELA** | Esclerosis Lateral Amiotrófica; doença neurodegenerativa progressiva |
| **Radicava** | Edaravone IV; medicamento aprovado para desacelerar progressão ELA |
| **RWE** | Real World Evidence; evidência de dados observacionais não-experimental |
| **RWD** | Real World Data; dados coletados em prática clínica rotina |
| **PECO** | Population, Exposure, Comparator, Outcome; framework desenho estudo |
| **Sobrevida Global (OS)** | Tempo entre evento índice e morte por qualquer causa |
| **Censura** | Paciente sem evento observado ao fim período follow-up |

## Termos Estatísticos

| Termo | Definição |
|-------|-----------|
| **Kaplan-Meier** | Estimador não-paramétrico de função sobrevida |
| **Log-Rank Test** | Teste não-paramétrico comparar curvas sobrevida |
| **HR (Hazard Ratio)** | Risco relativo instantâneo; HR<1 = redução risco |
| **IC95%** | Intervalo de Confiança 95%; range para parâmetro |
| **PSM** | Propensity Score Matching; técnica balancear grupos |
| **SMD** | Standardized Mean Difference; métrica balanço covariáveis |
| **Cox PH** | Regressão de Cox Proportional Hazards; modelo multivariado |

## Termos Técnicos (Dados)

| Termo | Definição |
|-------|-----------|
| **SIA** | Sistema de Informação Ambulatorial (SUS); procedimentos |
| **SIM** | Sistema de Informação de Mortalidade; óbitos Brasil |
| **SIH** | Sistema de Informação Hospitalar; internações |
| **APAC** | Autorização de Procedimento Ambulatorial; registro procedimento |
| **Bronze Layer** | Dados brutos com mínima transformação |
| **Silver Layer** | Dados limpos, validados |
| **Gold Layer** | Dados prontos para análise (coorte final) |
| **Linkage** | Cruzamento registros entre duas bases dados |

---

# 10. ACCEPTANCE CRITERIA

## 10.1 Dados & ETL

```gherkin
Scenario: Coorte é construída corretamente
  Given dados brutos SIA e SIM carregados
  When pipeline ETL (Bronze→Silver→Gold) é executado
  Then:
    ✓ N >= 200 pacientes com Radicava
    ✓ N_eventos >= 30 (óbitos)
    ✓ Sem nulas críticas (idade, sexo, desfecho)
    ✓ Tempo seguimento >= 0 para todos
    ✓ Data index é data primeira infusão Radicava

Scenario: Balanço PSM atinge critério
  Given coorte Gold construída
  When Propensity Score Matching é aplicado
  Then:
    ✓ SMD < 0.10 para todas covariáveis pós-match
    ✓ >= 50% de tratados são matched
    ✓ Overlap region > 80%

Scenario: Análises são executadas sem erro
  Given coorte Gold e cohort_matched salvos
  When scripts análise (05-10) são rodados
  Then:
    ✓ Kaplan-Meier roda, gráfico criado
    ✓ Cox roda, HR estimado
    ✓ Modelo preditivo roda, AUC >= 0.60
    ✓ Geoprocessamento roda, mapa criado
```

## 10.2 Outputs

```gherkin
Scenario: Gráficos têm qualidade apresentação
  Given scripts análise completados
  When gráficos são verificados
  Then:
    ✓ Todos .png tem DPI >= 300
    ✓ Fonte >= 14pt (legível em projetor)
    ✓ Títulos e legendas presentes
    ✓ Cores são profissionais (não fluorescente)
    ✓ Tamanho arquivo < 10MB cada

Scenario: Apresentação PowerPoint está completa
  Given gráficos e tabelas criados
  When PPT é montado
  Then:
    ✓ 17 slides criados
    ✓ Gráficos embeddidos (não links)
    ✓ Speaker notes completas
    ✓ Duração ~18-20 min
    ✓ Arquivo < 50MB

Scenario: Documentação é reprodutível
  Given código escrito
  When README é lido
  Then:
    ✓ Instruções instalação são claras
    ✓ Comandos podem ser rodados sequencialmente
    ✓ Outputs esperados estão documentados
    ✓ Glossário de variáveis existe
```

## 10.3 Metodologia

```gherkin
Scenario: Design estudo é metodologicamente sólido
  Given especificação PECO
  Then:
    ✓ População bem definida (N >= 200)
    ✓ Exposição operacionalmente definida (Radicava)
    ✓ Comparador claro (PRÉ vs PÓS)
    ✓ Desfecho apropriado (sobrevida)
    ✓ Limitações discutidas (confundidores, bias seleção)

Scenario: Análises estatísticas são apropriadas
  Given desenho estudo e dados
  Then:
    ✓ Kaplan-Meier usado para sobrevida (não-paramétrico)
    ✓ PSM aplicado para balancear covariáveis
    ✓ Cox usado para ajuste multivariado
    ✓ p-values reportados com IC95%
    ✓ Suposições testadas ou documentadas
```

## 10.4 Entrega

```gherkin
Scenario: Entrega é feita no prazo
  Given deadline 15/04 22:00
  When arquivo é enviado
  Then:
    ✓ Email enviado antes 22:00
    ✓ Assunto correto
    ✓ Anexo contém:
      - Apresentacao_RWE_ELA.pptx
      - Relatorio_Tecnico_RWE_ELA.pdf
      - README.md
      - Link GitHub com código
    ✓ Confirmação leitura (reply request)

Scenario: Apresentação está pronta para delivery
  Given PPT, PDF, código finalizados
  When checklist pré-envio é completado
  Then:
    ✓ Nenhum typo em documentos
    ✓ Números conferem entre PPT e PDF
    ✓ Código não tem credenciais/senhas
    ✓ Gráficos são de alta qualidade
    ✓ Limitações são honestamente discutidas
```

---

# APÊNDICE A: EXEMPLOS RESULTADOS ESPERADOS

## A.1 Exemplo Tabela 1

```
N = 235

DEMOGRÁFICOS
Idade (média ± DP)                58.2 ± 12.4 anos
Idade (mediana [IQR])             59 [51-67] anos
Faixa etária
  18-40 anos                      24 (10.2%)
  41-60 anos                      142 (60.4%)
  >60 anos                        69 (29.4%)
Sexo
  Feminino                        104 (44.3%)
  Masculino                       131 (55.7%)

CLÍNICO
Internações prévias (média ± DP)  2.3 ± 1.8

GEOGRÁFICO
Região metropolitana SP           150 (63.8%)
Interior SP                       70 (29.8%)
Litoral SP                        15 (6.4%)

DESFECHO
Tempo seguimento (dias, média)    480 ± 200
Tempo seguimento (dias, mediana)  420 [180-720]
Eventos - Óbitos (n, %)           98 (41.7%)
Censurados (n, %)                 137 (58.3%)
```

## A.2 Exemplo Resultado Cox

```
Variável                    HR      IC95%           p-value   Sig
──────────────────────────────────────────────────────────────────
Radicava (Sim vs Não)      0.78    [0.65, 0.94]    0.008     **
Idade (+1 SD)              1.12    [1.04, 1.21]    0.004     **
Sexo (Feminino)            0.95    [0.81, 1.10]    0.450     NS
Internações Prévias (+1)   1.34    [1.18, 1.52]   <0.001     ***
```

**Interpretação:**
- HR Radicava = 0.78: 22% redução no risco instantâneo de morte com Radicava
- p = 0.008: Altamente significativo
- Magnitude clinicamente relevante: ~8-12 meses sobrevida adicional em ELA

## A.3 Exemplo Log-Rank Test

```
PRÉ Radicava (0-30% tempo):
  N = 110
  Eventos = 35
  Mediana sobrevida = 450 dias

PÓS Radicava (>30% tempo):
  N = 125
  Eventos = 63
  Mediana sobrevida = 380 dias

Log-Rank Test:
  χ² = 3.85
  p-value = 0.0496
  Conclusão: Diferença marginalmente significativa (p < 0.05)
```

---

# FINAL NOTES

## Mudanças Esperadas Pós-Feedback

```
Durante desenvolvimento, se surgirem mudanças:

1. Tamanho amostra < 100:
   └─ Usar dados simulados (maior, mais realista para analysis)

2. Limitações de conectividade DATASUS:
   └─ Fallback automático para dados simulados (aceitável)

3. Tempo insuficiente para Geoprocessamento:
   └─ Skip Folium; entregar gráficos estáticos apenas

4. Dificuldade PSM:
   └─ Usar IPTW em vez (output similar)

5. Necessidade de dados últimas:
   └─ Usar 2020-2022 em vez 2019-2023 (mesma lógica)
```

## Contatos & Escalation

```
ISSUES DURANTE DESENVOLVIMENTO:

Problema: DATASUS fora do ar
├─ Verificar https://datasus.saude.gov.br/status
├─ Fallback automático para dados simulados
└─ Continuar análise (dados realistas mesmo)

Problema: Python dependency conflict
├─ Deletar venv
├─ Refazer: python3 -m venv venv
└─ pip install --upgrade pip antes

Problema: Resultados não significativos
├─ Normal! Não force significância
├─ Reporte como está
└─ Discuta limitações (N pequeno, etc)

Problema: Gráfico não cabe em slide
├─ Reduza tamanho gráfico em script
├─ Ou remova labels secundários
├─ Re-save PNG
```

---

**DOCUMENTO APROVADO PARA DESENVOLVIMENTO**

Data: Abril 2026
Status: Approved - Ready to Code
Próximo Review: Após Dia 2 (12/04)

---

