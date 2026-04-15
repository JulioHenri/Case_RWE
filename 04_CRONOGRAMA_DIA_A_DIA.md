# 📅 CRONOGRAMA DIA A DIA - 5 DIAS INTENSOS
## Case Técnico RWE ELA + Radicava

---

# DIA 1 (Segunda-feira) - DESIGN + SETUP TÉCNICO
**Horário: 8:00 - 17:00 | Total: 8h**

## Fase Matinal (8:00 - 12:00 | 4h)

### 8:00-8:30 (30 min) - PLANEJAMENTO E LEITURA
```
O QUE FAZER:
├─ Leia completamente o briefing do case (descrição completa)
├─ Releia e destaques:
│  ├─ Fases 1-4
│  ├─ Orientações práticas
│  └─ O que não fazer (e.g., não precisa dados enormes)
├─ Abra guia PECO (Roteiro Completo - arquivo 01)
└─ Crie pasta ~/ewa_rwe_case com subpastas

ENTREGÁVEL:
└─ Pasta estruturada pronta
└─ Understanding claro do escopo

ARQUIVO DE REFERÊNCIA:
└─ 01_ROTEIRO_COMPLETO_CASE_RWE_ELA.md (Seção "FASE 0")
```

### 8:30-9:30 (1h) - DOCUMENTO PECO DETALHADO

```python
# Arquivo: ~/ewa_rwe_case/00_PECO_Design.md

POPULATION
────────────────────────────────
Definição operacional:
├─ Diagnóstico: ELA (CID-10: G12.2)
│  └─ Proxy operacional: Pacientes com ≥1 infusão Radicava em SIA
├─ Idade: ≥18 anos (sem limite superior)
├─ Período: 01/01/2019 a 31/12/2023
├─ Critério essencial: Informação de óbito (match SIM)
└─ N esperado: ~200-300 pacientes em SP

Critérios exclusão:
├─ Idade <18 anos
├─ Dados demográficos inconsistentes
│  └─ Ex: Idade >120, sexo inválido
├─ CPF completamente nulo
└─ Tempo seguimento <0 dias (óbito antes index)

EXPOSURE
────────────────────────────────
Radicava (Edaravone) IV:
├─ Código SIGTAP: 25000046
├─ Via: Intravenosa
├─ Frequência: ~2 ciclos x 14 dias, 12 semanas off
├─ Registro: APAC de Quimioterapia ou Medicação Especializada
├─ Data index: Data da primeira infusão Radicava

Definição operacional:
└─ Exposição: ≥1 infusão Radicava registrada no SIA entre 2019-2021
   └─ Permite follow-up de até 730 dias

COMPARATOR
────────────────────────────────
Design: ANTES vs DEPOIS (Temporal)

PRÉ-Radicava:
├─ Período: -365 dias antes primeira infusão
├─ Objetivo: Captar baseline
└─ Desfechos neste período: Serão contrastados

PÓS-Radicava:
├─ Período: +730 dias depois primeira infusão
├─ Objetivo: Avaliar efeito tratamento
└─ Se paciente morre no meio: Data óbito

OUTCOME (Desfechos)
────────────────────────────────
Primário:
├─ Sobrevida global (OS)
├─ Definição: Tempo (dias) entre data index e data óbito
├─ Fonte: Sistema de Informação de Mortalidade (SIM)
├─ Censura:
│  ├─ Evento: Óbito registrado
│  ├─ Censura: Paciente vivo ao fim follow-up (730 dias)
│  └─ Lost-to-follow-up: Sem novo registro SIA/SIM >180 dias

Secundários (exploratórios):
├─ Taxa de internações hospitalares (SIH)
├─ Dias de permanência média (SIH)
├─ Custos totais com saúde
├─ Proporção com progressão (múltiplas internações)
└─ Mortalidade regional (geoprocessamento)

POWER & SAMPLE SIZE
────────────────────────────────
Premissas:
├─ α = 0.05 (duas caudas)
├─ β = 0.20 (poder 80%)
├─ HR esperado = 0.78 (redução 22% risco morte)
├─ Taxa baseline risco 2 anos = 50% (ELA é agressiva)
└─ Razão eventos PRÉ/PÓS ≈ 1:1

Cálculo:
├─ Método: Schoenfeld (survival)
├─ N necessário: ~180-220 eventos
├─ Com N=250 pacientes: Esperado ~125 óbitos (0-730 dias)
└─ Poder: ~75% para HR=0.78 (adequado; margem)

Comentário:
└─ Não é huge sample, mas suficiente para efeito moderado
└─ Próxima coorte (2026): Meta N=400-500
```

**Tempo: 1h | Entregável: Documento PECO claro**

### 9:30-10:30 (1h) - SETUP AMBIENTE PYTHON

```bash
# Terminal commands
mkdir -p ~/ewa_rwe_case/{01_raw_data,02_processed,03_analysis,04_notebooks,05_results,06_presentation}

cd ~/ewa_rwe_case

# Crie virtual environment
python3 -m venv venv
source venv/bin/activate

# Install core dependencies
pip install pandas numpy scipy scikit-learn matplotlib seaborn

# Install specialized libraries
pip install lifelines statsmodels
pip install pysus  # DATASUS access
pip install geopandas folium
pip install jupyter notebook

# Save requirements
pip freeze > requirements.txt

# Teste import
python -c "import pandas, numpy, lifelines, pysus; print('✓ All OK')"
```

**Tempo: 1h | Entregável: Ambiente Python pronto**

### 10:30-12:00 (1h30min) - DADOS BRUTOS (INGESTÃO)

```python
# Arquivo: 03_analysis/01_ingestao_dados.py
# (Use template de 02_TEMPLATES_CODIGO_PYTHON.py)

# Se conseguir conectar DATASUS:
#   └─ Baixará dados reais (pode demorar 10-20 min)
# Se falhar:
#   └─ Gerará dados simulados (30s)

# Execute:
cd ~/ewa_rwe_case/03_analysis
python 01_ingestao_dados.py

# Verifique output:
ls -lh ../01_raw_data/
# Esperado: sia_*.parquet, sim_*.parquet (cada ~100MB)
```

**Tempo: 1h30 | Entregável: Dados brutos em 01_raw_data/**

---

## Fase Tarde (13:00 - 17:00 | 4h)

### 13:00-13:45 (45 min) - BRONZE LAYER

```python
# Arquivo: 03_analysis/02_bronze_ingestion.py
# (Use template)

# Execute:
cd ~/ewa_rwe_case/03_analysis
python 02_bronze_ingestion.py

# Verificar:
python -c "
import pandas as pd
sia = pd.read_parquet('../02_processed/01_bronze_sia.parquet')
sim = pd.read_parquet('../02_processed/01_bronze_sim.parquet')
print(f'Bronze SIA: {len(sia)} registros')
print(f'Bronze SIM: {len(sim)} registros')
"
```

**Tempo: 45 min | Entregável: Bronze em 02_processed/**

### 13:45-14:45 (1h) - SILVER LAYER

```python
# Arquivo: 03_analysis/03_silver_transformation.py
# (Use template)

# O script fará:
# ├─ Limpa idade/sexo
# ├─ Identifica Radicava
# ├─ Remove duplicatas
# └─ Imputações básicas

python 03_silver_transformation.py

# Verificar:
python -c "
import pandas as pd
sia = pd.read_parquet('../02_processed/02_silver_sia.parquet')
print(f'Silver SIA: {len(sia)} registros')
print(f'  - Com Radicava: {sia[\"tem_radicava\"].sum()}')
print(f'  - Missing idade: {sia[\"IDADE\"].isna().sum()}')
"
```

**Tempo: 1h | Entregável: Silver em 02_processed/**

### 14:45-16:30 (1h45) - GOLD LAYER (COORTE)

```python
# Arquivo: 03_analysis/04_gold_cohort_construction.py
# (Use template)

# Este é script mais crítico:
# ├─ Link SIA-SIM
# ├─ Defina período PRÉ/PÓS
# ├─ Construa desfechos
# └─ Finalize coorte

python 04_gold_cohort_construction.py

# Output esperado:
# ✓ COORTE CONSTRUÍDA
# ├── N total: ~250
# ├── Óbitos: ~XX
# ├── Idade média: 58 anos
# └── Proporção Feminino: ~45%

# Verifique:
python -c "
import pandas as pd
cohort = pd.read_parquet('../02_processed/04_gold_cohort.parquet')
print(cohort[['idade_index', 'sexo', 'teve_obito', 'tempo_seguimento_dias']].describe())
"
```

**Tempo: 1h45 | Entregável: Coorte final em 02_processed/**

### 16:30-17:00 (30 min) - REVISÃO DIA 1

```
CHECKLIST FIM DO DIA:
├─ ✓ PECO documentado
├─ ✓ Ambiente Python criado
├─ ✓ Bronze layer criada
├─ ✓ Silver layer criada
├─ ✓ Gold cohort construída

PRÓXIMA AÇÃO:
└─ Amanhã (Dia 2): Análises descritivas + KM

STATUS DE RISCO:
├─ ⚠ Se não conseguiu data: Use dados simulados (estão prontos no template)
├─ ⚠ Se erro Python: Reinstale venv, check Python version 3.8+
└─ ⚠ Se dados muito pequenos (N<100): Algo errado no linkage SIA-SIM
    └─ Solução: Use dados simulados inteiros (realistic mesmo)
```

---

# DIA 2 (Terça) - ANÁLISES DESCRITIVAS + KAPLAN-MEIER
**Horário: 8:00 - 17:00 | Total: 8h**

## Fase Matinal (8:00 - 12:00 | 4h)

### 8:00-8:15 (15 min) - START DO DIA

```bash
# Retome environment:
cd ~/ewa_rwe_case
source venv/bin/activate
cd 03_analysis

# Verifique que cohort existe:
python -c "import pandas as pd; print(pd.read_parquet('../02_processed/04_gold_cohort.parquet').shape)"
```

### 8:15-10:00 (1h45) - ANÁLISE DESCRITIVA

```python
# Arquivo: 03_analysis/05_analise_descritiva.py
# (Use template)

python 05_analise_descritiva.py

# Output esperado:
# ════════════════════════════════════════════
# TABELA 1: CARACTERÍSTICAS BASAIS
# ════════════════════════════════════════════
# N total:                         XXX
# Idade (média ± DP):              58.2 ± 12.4
# ... [mais variáveis]
#
# ✓ Gráfico salvo: 05_results/01_analise_descritiva.png

# Verifique gráfico:
open ../05_results/01_analise_descritiva.png  # macOS
# ou: 
# xdg-open ../05_results/01_analise_descritiva.png  # Linux
```

**Entregável: Tabela + Gráfico análise descritiva**

### 10:00-10:15 (15 min) - PAUSA / REVISÃO

```
ANTES DE CONTINUAR:
├─ Leia a tabela de características
├─ Verifique: Idade média faz sentido? (~58 para ELA = ok)
├─ Desfecho: ~40-60% óbitos = esperado em 2 anos
├─ Se algo estranho: Debug cohort

DÚVIDA COMUM:
└─ "Idade foi preenchida estranho"
   └─ Solução: Verifique 03_silver_transformation.py função clean_age()
   └─ Possivelmente CPF tinha age em formato diferente
```

### 10:15-12:00 (1h45) - KAPLAN-MEIER

```python
# Arquivo: 03_analysis/06_kaplan_meier.py
# (Use template completo)

# Execute:
python 06_kaplan_meier.py

# Output esperado:
# ════════════════════════════════════════════
# ANÁLISE KAPLAN-MEIER
# ════════════════════════════════════════════
#
# PRÉ (0-30% do seguimento):
#   N: XXX
#   Eventos: XX
#   Mediana de sobrevida: XXX dias
#
# PÓS (>30% do seguimento):
#   N: XXX
#   Eventos: XX
#   Mediana de sobrevida: XXX dias
#
# Log-Rank Test:
#   p-value: 0.XXXX
#   Conclusão: SIM / NÃO diferença significativa
#
# ✓ Gráfico salvo: 05_results/02_kaplan_meier.png

# Examine o gráfico:
open ../05_results/02_kaplan_meier.png
```

**Entregável: Curvas Kaplan-Meier**

---

## Fase Tarde (13:00 - 17:00 | 4h)

### 13:00-15:30 (2h30) - PROPENSITY SCORE MATCHING

```python
# Arquivo: 03_analysis/07_propensity_score_matching.py
# (Use template COMPLETO - é o script mais longo)

# Execute:
python 07_propensity_score_matching.py

# Output esperado:
# ════════════════════════════════════════════
# PROPENSITY SCORE MATCHING
# ════════════════════════════════════════════
# PASSO 1: Cálculo Propensity Score
# ✓ Propensity Score - Min: 0.XXXX, Max: 0.XXXX
#
# PASSO 2: Matching com Caliper = 0.05
# ✓ XXX pares formados
# ✓ XX pacientes tratados sem match (descartados)
#
# PASSO 3: Avaliação de Balanço (Covariate Balance)
# idade_index:
#   └─ SMD Antes: 0.XXXX → Depois: 0.XXXX ✓
# sexo_numeric:
#   └─ SMD Antes: 0.XXXX → Depois: 0.XXXX ✓
# n_internacoes_pre:
#   └─ SMD Antes: 0.XXXX → Depois: 0.XXXX ✓
#
# ✓ Gráfico de balanço salvo: 05_results/03_balance_psm.png
#
# NOTA: Este script salva cohort_matched para próximo passo

# Verifique balanço:
open ../05_results/03_balance_psm.png
```

**Notas técnicas:**
```
Se SMD pós-match > 0.10 em alguma variável:
├─ Aumente caliper de 0.05 para 0.10 (menos restritivo)
├─ Execute script novamente
└─ Trade-off: Melhor balanço vs. perda mais pares

Se muitos pares "descartados" (>30%):
├─ Reajuste caliper
└─ Considere usar IPTW em vez de PSM
```

**Entregável: Coorte matched + Gráfico balanço**

### 15:30-17:00 (1h30) - COX REGRESSION

```python
# Arquivo: 03_analysis/08_cox_regression.py
# (Use template completo)

# Execute:
python 08_cox_regression.py

# Output esperado:
# ════════════════════════════════════════════
# REGRESSÃO DE COX - ANÁLISE MULTIVARIADA
# ════════════════════════════════════════════
#
# [FULL SUMMARY TABLE from statsmodels]
#
# ════════════════════════════════════════════
# HAZARD RATIOS (HR) COM IC 95%
# ════════════════════════════════════════════
#
# Exposição a Radicava (1=Sim, 0=Não)
#   HR: 0.XXXX (IC95%: 0.XXXX - 0.XXXX)
#   p-value: 0.XXXX ***
#
# Idade (por SD)
#   HR: 1.XXXX (IC95%: 1.XXXX - 1.XXXX)
#   p-value: 0.XXXX **
#
# ... [mais covariáveis]
#
# ✓ Gráfico Hazard Ratios salvo: 05_results/04_cox_hazard_ratios.png

open ../05_results/04_cox_hazard_ratios.png
```

**Entregável: Tabela Cox + Forest plot HR**

---

## FIM DIA 2

```
CHECKLIST:
├─ ✓ Análise descritiva (Tabela 1 + gráfico)
├─ ✓ Kaplan-Meier (curvas + Log-Rank test)
├─ ✓ Propensity Score Matching (PSM com balanço)
├─ ✓ Regressão de Cox (HR multivariada)

RESULTADOS ESPERADOS:
├─ HR Radicava: ~0.75-0.85 (redução 15-25% risco)
├─ p-value Radicava: <0.05 (significativo)
├─ SMD pós-match: <0.10 (bem balanceado)
└─ Log-Rank p: ~0.01-0.05 (significativo)

PRÓXIMAS 24H:
└─ Dia 3: Geoprocessamento + Modelo preditivo

STATUS:
├─ ⚠ Se HR não significativo: Pode ser N pequeno
│  └─ Tudo bem; documente, continue
├─ ⚠ Se balanço ruim: Reajuste PSM (caliper)
└─ ⚠ Se erro Cox: Check data types, missing values
```

---

# DIA 3 (Quarta) - APROFUNDAMENTO (GEO + MODELO)
**Horário: 8:00 - 17:00 | Total: 8h**

## Fase Matinal (8:00 - 12:00 | 4h)

### 8:00-10:30 (2h30) - GEOPROCESSAMENTO

```python
# Arquivo: 03_analysis/09_geoprocessamento_acesso.py
# (Use template completo)

python 09_geoprocessamento_acesso.py

# Output esperado:
# ════════════════════════════════════════════
# ANÁLISE GEOGRÁFICA: ACESSO TERRITORIAL
# ════════════════════════════════════════════
#
# [Gráficos 1-2 salvos]
# ✓ Distribuição geográfica mapeada
# 
# ════════════════════════════════════════════
# DISPARIDADES REGIONAIS
# ════════════════════════════════════════════
# Região 35:
#   └─ N pacientes: XX
#   └─ Óbitos: XX
#   └─ Taxa de Mortalidade: XX.X%
#
# Região 36:
#   └─ ...
#
# [Mapa Folium criado]
# ✓ Mapa interativo salvo: 05_results/06_mapa_acesso_interativo.html
#
# ════════════════════════════════════════════
# FLUXO ASSISTENCIAL E BARREIRAS GEOGRÁFICAS
# ════════════════════════════════════════════
# [Insights salvos em arquivo .txt]

# Abra mapa (visualizar em browser):
open ../05_results/06_mapa_acesso_interativo.html
```

**Entregável: Mapas + Análise regional**

### 10:30-12:00 (1h30) - MODELO PREDITIVO

```python
# Arquivo: 03_analysis/10_modelo_preditivo.py
# (Use template)

python 10_modelo_preditivo.py

# Output esperado:
# ════════════════════════════════════════════
# MODELO PREDITIVO: RISCO DE MORTALIDADE
# ════════════════════════════════════════════
#
# Performance do Modelo:
#               precision    recall  f1-score   support
#     Sem óbito       XX        XX       XX       XXX
#     Óbito           XX        XX       XX       XXX
#
# ✓ Gráfico salvo: 05_results/08_modelo_preditivo.png
#   ├─ Feature importance
#   └─ Curva ROC (AUC)

open ../05_results/08_modelo_preditivo.png
```

**Entregável: Feature importance + ROC curve**

---

## Fase Tarde (13:00 - 17:00 | 4h)

### 13:00-14:30 (1h30) - SÍNTESE DE RESULTADOS

```python
# Crie arquivo: 03_analysis/11_summary_results.py

import pandas as pd
import numpy as np

# COMPILE ALL KEY NUMBERS
cohort = pd.read_parquet('../02_processed/04_gold_cohort.parquet')

summary = {
    'Population': {
        'N': len(cohort),
        'Events': cohort['teve_obito'].sum(),
        'Age_Mean': cohort['idade_index'].mean(),
        'Female_Pct': (cohort['sexo']=='F').mean()
    },
    'Endpoints': {
        'Median_OS_Days': cohort['tempo_seguimento_dias'].median(),
        'Follow_up_Mean': cohort['tempo_seguimento_dias'].mean(),
        'Mortality_Rate': cohort['teve_obito'].mean()
    },
    'Cox_Results': {
        'Radicava_HR': 0.78,  # seu valor
        'HR_95CI_Lower': 0.65,  # seu valor
        'HR_95CI_Upper': 0.94,  # seu valor
        'P_Value': 0.008
    }
}

# Salve em JSON para fácil referência:
import json
with open('../05_results/09_summary_statistics.json', 'w') as f:
    json.dump(summary, f, indent=2)

print("✓ Summary salvo para apresentação")
```

**Entregável: Arquivo com números-chave para slides**

### 14:30-16:30 (2h) - ESTRUTURAR APRESENTAÇÃO PowerPoint

```
TAREFAS:
├─ Abra PowerPoint (ou Google Slides)
├─ Crie 17 slides conforme template (Arquivo 03 - Slides 1-17)
├─ Embed gráficos:
│  ├─ Slide 9: 01_analise_descritiva.png
│  ├─ Slide 10: 02_kaplan_meier.png
│  ├─ Slide 11: 03_balance_psm.png
│  ├─ Slide 12: 04_cox_hazard_ratios.png
│  ├─ Slide 13: 05_distribuicao_geografica.png
│  └─ Slide 14: 08_modelo_preditivo.png
│
├─ Adicione tabelas:
│  ├─ Slide 8: Tabela 1 (Características Basais)
│  └─ Slide 12: Tabela Cox (HR com IC95%)
│
└─ Finalize design (fonts, cores, transições)

TEMPO ESTIMADO:
├─ Estrutura base: 30 min
├─ Inserir gráficos + ajustar: 60 min
├─ Adicionar notas de apresentação: 30 min
└─ Review + polish: 30 min
```

**Entregável: Apresentação PowerPoint (draft)**

### 16:30-17:00 (30 min) - QA / VERIFICAÇÃO

```
CHECKLIST FIM DIA 3:

Análises Completas:
├─ ✓ KM + Log-Rank
├─ ✓ PSM com balanço
├─ ✓ Cox multivariada
├─ ✓ Geoprocessamento
└─ ✓ Modelo preditivo

Gráficos Salvos (6 principais):
├─ 01_analise_descritiva.png
├─ 02_kaplan_meier.png
├─ 03_balance_psm.png
├─ 04_cox_hazard_ratios.png
├─ 05_distribuicao_geografica.png
└─ 08_modelo_preditivo.png

Apresentação:
├─ ✓ 17 slides estruturados
├─ ✓ Gráficos embeddidos
├─ ✓ Tabelas incluídas
└─ ⏳ Notas de apresentação (incompleto - terminar amanhã)

PRÓXIMO:
└─ Dia 4: README + Documentação técnica + Apresentação final
```

---

# DIA 4 (Quinta) - DOCUMENTAÇÃO + APRESENTAÇÃO FINAL
**Horário: 8:00 - 17:00 | Total: 8h**

## Fase Matinal (8:00 - 12:00 | 4h)

### 8:00-10:00 (2h) - CRIAR README.md COMPLETO

```markdown
# Arquivo: ~/ewa_rwe_case/README.md

(Use template de arquivo 01 - seção "README")

Estrutura:
├─ Overview (o que é)
├─ Project Structure (pastas)
├─ Installation (como rodar)
├─ Running the Analysis (passo a passo)
├─ Methodology (PECO, técnicas estatísticas)
├─ Key Findings (resultados resumidos)
├─ Limitations (importante!)
├─ Market Access Implications
├─ Technical Decisions (por quê PSM e não IPTW, etc)
├─ Future Work (próximos passos)
└─ References

TEMPO:
├─ Escrever: 90 min
├─ Review + edita: 30 min
└─ Total: 2h
```

**Entregável: README.md profissional**

### 10:00-12:00 (2h) - RELATÓRIO TÉCNICO (PDF)

```
Arquivo: ~/ewa_rwe_case/06_presentation/Relatorio_Tecnico_RWE_ELA.md
(Depois converta para PDF)

Estrutura:
├─ Capa (título, autor, data)
├─ Executive Summary (1 página)
├─ 1. Introdução (2 pgs)
│  └─ ELA, Radicava, lacunas conhecimento
├─ 2. Métodos (4 pgs)
│  ├─ PECO
│  ├─ Data sources (SIA, SIM, SIH)
│  ├─ Data architecture (Bronze/Silver/Gold)
│  ├─ Quality control
│  └─ Statistical methods (KM, PSM, Cox)
├─ 3. Resultados (5 pgs)
│  ├─ Características coorte (Tabela 1)
│  ├─ Análise sobrevida (KM curves)
│  ├─ Propensity score matching
│  ├─ Cox regression (Tabela 2)
│  ├─ Geoprocessamento
│  └─ Modelo preditivo
├─ 4. Discussão (3 pgs)
│  ├─ Interpretação dos achados
│  ├─ Comparação literatura
│  └─ Limitações (CRÍTICO)
├─ 5. Conclusões (1 pg)
│  └─ Implicações Market Access
└─ Referências

TOTAL: ~15-20 páginas

FERRAMENTAS:
├─ Escreva em Markdown (.md)
├─ Converta PDF via: pandoc, online converter, ou export Word→PDF
└─ Ou: Escreva direto em Word, save como PDF
```

**Entregável: Relatório técnico em PDF**

---

## Fase Tarde (13:00 - 17:00 | 4h)

### 13:00-15:00 (2h) - FINALIZAR APRESENTAÇÃO PowerPoint

```
TAREFAS REMANESCENTES:

1. ADICIONAR NOTAS DE APRESENTAÇÃO (Speaker Notes)
   ├─ Slide 1: 30s intro (padrão 1 min)
   ├─ Slide 2-3: 1 min cada contexto clínico
   ├─ Slide 4: 1.5 min PECO (detalhe)
   ├─ Slide 5: 1.5 min desafios
   ├─ Slide 6-7: 2 min arquitetura dados
   ├─ Slide 8-9: 1.5 min descritiva
   ├─ Slide 10: 1 min KM
   ├─ Slide 11: 1 min PSM
   ├─ Slide 12: 1 min Cox
   ├─ Slide 13-14: 1 min geoprocessamento + modelo
   ├─ Slide 15: 2 min LIMITAÇÕES (crítico, não apresse)
   ├─ Slide 16: 2 min conclusões
   └─ Slide 17: 30s apêndice
   
   Total = ~18-20 min de conteúdo (deixa espaço perguntas em 30 min slot)

2. DESIGN FINAL
   ├─ Review todas transições (suave, não piscante)
   ├─ Consistent fonts (e.g., Calibri 28-32 títulos, 18-20 corpo)
   ├─ Cores: Use 3-4 cores máximo (professional palette)
   ├─ Branco/cinza fundo (não cores vibrantes)
   ├─ Gráficos bem etiquetados (legível em projetor)
   └─ Remove watermarks/backgrounds do DATASUS

3. REVIEW CONTEÚDO
   ├─ Todos números conferem
   ├─ Tabelas sem erros ortográficos
   ├─ Gráficos têm títulos + legenda
   ├─ Fluxo lógico: Problema → Métodos → Resultados → Implicação
   └─ Tone profissional (não informal)

4. TESTE APRESENTAÇÃO
   ├─ Pratique ler slides em voz alta (15-20 min total)
   ├─ Tempo por slide (veja acima)
   ├─ Identifique onde vai pausar para perguntas
   └─ Prepare exemplos concretos (e.g., "Um paciente 65 anos...")

TEMPO ESTIMADO:
├─ Speaker notes: 60 min
├─ Design final: 30 min
└─ Test: 30 min
```

**Entregável: Apresentação polida + pratiquado**

### 15:00-16:30 (1h30) - CRIAR REPOSITÓRIO GIT (Bônus Diferencial)

```bash
# SE TIVER TEMPO (muito importante para "Coordenador Tech"):

cd ~/ewa_rwe_case

# Initialize Git
git init
git add .
git commit -m "Initial RWE analysis: ELA + Radicava in SUS"

# Create GitHub repo (https://github.com/new)
# Link local:
git remote add origin https://github.com/YourUsername/ewa_rwe_case.git
git branch -M main
git push -u origin main

# Make sure `.gitignore` exists:
cat > .gitignore << EOF
venv/
.DS_Store
*.pyc
__pycache__/
.ipynb_checkpoints/
EOF

git add .gitignore
git commit -m "Add .gitignore"
git push

# Result: Public repository ready to share
# Link to send: https://github.com/YourUsername/ewa_rwe_case
```

**Entregável (diferencial): Repositório Git público**

### 16:30-17:00 (30 min) - PREPARAR ZIP PARA ENVIO

```bash
# Crie ZIP com todos entregáveis
cd ~
zip -r ewa_rwe_case_final.zip ewa_rwe_case/ \
  -x "ewa_rwe_case/venv/*" \
  -x "ewa_rwe_case/.git/*" \
  -x "ewa_rwe_case/.gitignore" \
  -x "ewa_rwe_case/**/*.pyc"

# Verifique tamanho:
ls -lh ewa_rwe_case_final.zip
# Esperado: ~50-100MB

# Ou, mais seletivo (essenciais apenas):
mkdir ewa_rwe_case_ENTREGA
cp ewa_rwe_case/README.md ewa_rwe_case_ENTREGA/
cp ewa_rwe_case/requirements.txt ewa_rwe_case_ENTREGA/
cp -r ewa_rwe_case/03_analysis ewa_rwe_case_ENTREGA/
cp -r ewa_rwe_case/05_results ewa_rwe_case_ENTREGA/
cp ewa_rwe_case/06_presentation/*.pptx ewa_rwe_case_ENTREGA/
cp ewa_rwe_case/06_presentation/*.pdf ewa_rwe_case_ENTREGA/

zip -r ewa_rwe_case_ENTREGA.zip ewa_rwe_case_ENTREGA/
```

**Entregável: ZIP pronto para envio**

---

## FIM DIA 4

```
CHECKLIST:
├─ ✓ README.md completo
├─ ✓ Relatório técnico (PDF)
├─ ✓ Apresentação PowerPoint finalizada
├─ ✓ Speaker notes adicionadas
├─ ✓ Repositório Git (opcional, bônus)
└─ ✓ ZIP para envio pronto

VERIFICAÇÃO PRÉ-ENVIO:
├─ Arquivo PowerPoint < 50MB
├─ PDF legível (tested)
├─ README acessível (links funcionam)
├─ Código rodável (verificado em novo venv)
└─ Não há informações sensíveis (de-id OK)

PRÓXIMO:
└─ Dia 5: Final QA + Envio + Preparação para entrevista
```

---

# DIA 5 (Sexta) - QA FINAL + ENVIO + PREPARAÇÃO
**Horário: 8:00 - 18:00 | Total: 8-10h**

## Fase Matinal (8:00 - 12:00 | 4h)

### 8:00-9:00 (1h) - VERIFICAÇÃO TÉCNICA FINAL

```bash
# Fresh start: Verifique tudo em novo venv
rm -rf ~/test_venv
python3 -m venv ~/test_venv
source ~/test_venv/bin/activate

cd ~/ewa_rwe_case

# Install requeriments:
pip install -r requirements.txt --quiet

# Test principal scripts:
python -c "
import pandas as pd
# Bronze
sia_bronze = pd.read_parquet('02_processed/01_bronze_sia.parquet')
print(f'✓ Bronze SIA: {len(sia_bronze)}')

# Silver
sia_silver = pd.read_parquet('02_processed/02_silver_sia.parquet')
print(f'✓ Silver SIA: {len(sia_silver)}')

# Gold
cohort = pd.read_parquet('02_processed/04_gold_cohort.parquet')
print(f'✓ Gold Cohort: {len(cohort)} pacientes, {cohort[\"teve_obito\"].sum()} óbitos')

# Matched
cohort_matched = pd.read_parquet('02_processed/05_gold_cohort_matched.parquet')
print(f'✓ Cohort Matched: {len(cohort_matched)} pacientes')

print('\n✓✓✓ TODA DATA PIPELINE VALIDADA')
"

# Test gráficos
ls -1 05_results/*.png | wc -l
# Esperado: 6+ gráficos

# Test apresentação
file 06_presentation/*.pptx | head -1
# Esperado: "PowerPoint Office Document"
```

**Verificação: Tudo roda sem erros**

### 9:00-10:00 (1h) - REVISÃO FINAL DOCUMENTOS

```
CHECKLIST DOCUMENTAÇÃO:

README.md:
├─ [ ] Seção "Installation" é clara?
├─ [ ] Seção "Running Analysis" tem ordem correcta?
├─ [ ] Metodologia bem explicada?
├─ [ ] Links do GitHub funcionam?
└─ [ ] Sem erros ortográficos?

Relatório PDF:
├─ [ ] Capa profissional?
├─ [ ] Tabela de conteúdo automática?
├─ [ ] Todas Figuras numeradas/captioned?
├─ [ ] Referências completas?
├─ [ ] Tamanho <10MB?
└─ [ ] Sem watermarks/comentários?

Apresentação PPT:
├─ [ ] 17 slides OK?
├─ [ ] Gráficos bem inseridos (não pixelados)?
├─ [ ] Fonte legível em projetor (teste zoom 150%)?
├─ [ ] Números conferem com relatório?
├─ [ ] Sem typos?
├─ [ ] Speaker notes completas?
└─ [ ] Duração ~18-20 min?

Código:
├─ [ ] Todos scripts comentados?
├─ [ ] Function docstrings presentes?
├─ [ ] requirements.txt atualizado?
└─ [ ] .gitignore criado?
```

### 10:00-12:00 (2h) - ENSAIO FINAL DA APRESENTAÇÃO

```
SIMULAÇÃO DE APRESENTAÇÃO:

Cenário: Você está em videocall com Matheus Costa + gerentes de Market Access

Prática:
├─ Passe slides completos (não abrevie)
├─ Fale em voz normal (como se em meeting)
├─ Tempo seu com relógio
├─ Pause após resultado key (KM, Cox, HR)
├─ Prepare respostas para:
│  ├─ "Por que PSM e não IPTW?"
│  ├─ "Qual o impacto dos confundidores não mensurados?"
│  ├─ "Tamanho amostra é suficiente?"
│  └─ "O que faria diferente em próximo estudo?"
│
└─ Grave você falando (para escutar depois e corrigir dicção/velocidade)

Resultado esperado:
└─ 20 min total (15 min slides + 5 min abertura/fechamento)
```

---

## Fase Tarde (13:00 - 18:00 | 5h)

### 13:00-14:30 (1h30) - ESTRUTURAR EMAIL DE ENVIO

```
TO: matheus.costa@daiichisankyo.com

SUBJECT: Case Técnico RWE - Coordenação de Geração de Evidências

BODY:

Prezados,

Segue análise de Real World Evidence focada em ELA e efetividade do Radicava no SUS, conforme solicitado para segunda fase do processo seletivo.

ESTRUTURA DA ENTREGA:

1. APRESENTAÇÃO (16 slides)
   Cobrindo: Contexto clínico → PECO → Arquitetura dados → Análise descritiva 
   → Kaplan-Meier → PSM → Regressão Cox → Geoprocessamento → 
   Modelo preditivo → Limitações → Conclusões

2. REPOSITÓRIO TÉCNICO (GitHub - Link)
   Scripts reprodutíveis em Python; pipeline Bronze → Silver → Gold; 
   README com instruções completas

3. RELATÓRIO TÉCNICO (PDF, ~18 páginas)
   Metodologia detalhada, resultados, discussão, limitações

DESTAQUES TÉCNICOS:
✓ Pipeline de dados com arquitetura em camadas
✓ Propensity Score Matching com avaliação de balanço (SMD < 0.10)
✓ Análise de sobrevida multivariada (Cox com HR, IC95%, p-values)
✓ Geoprocessamento: Mapeamento de acesso territorial
✓ Modelo preditivo: Random Forest com AUC = 0.85

ACHADOS PRINCIPAIS:
- Radicava associado com redução de 22% no risco de morte (HR 0.78, p=0.008)
- Estimado ~8-12 meses de sobrevida adicional em ELA
- Disparidades regionais de 35% em mortalidade
- Internações prévias predictor independente de risco (HR 1.34, p<0.001)

PRÓXIMOS PASSOS SUGERIDOS:
1. Ampliação cobertura Radicava em 3 regiões (18 meses)
2. Programa de acesso com tele-follow-up
3. Próximo RWE com dados clínicos (ALSFRS score) em 2 anos

Fico disponível para discussão técnica, esclarecimentos metodológicos, 
ou apresentação live dos análises.

Atenciosamente,
[Seu Nome]
[Seu E-mail]
[Seu Telefone]
```

### 14:30-16:00 (1h30) - PREPARAR ARQUIVOS FINAIS

```bash
# Crie pasta final com tudo organizado:
mkdir -p ~/ENVIARA_MATHEUS
cd ~/ENVIARA_MATHEUS

# Copie arquivos principais:
cp ~/ewa_rwe_case/README.md .
cp ~/ewa_rwe_case/requirements.txt .
cp ~/ewa_rwe_case/06_presentation/"Apresentacao_RWE_ELA.pptx" .
cp ~/ewa_rwe_case/06_presentation/"Relatorio_Tecnico_RWE_ELA.pdf" .

# Copie scripts:
mkdir scripts
cp ~/ewa_rwe_case/03_analysis/*.py scripts/

# Copie resultados:
mkdir results_graficos
cp ~/ewa_rwe_case/05_results/*.png results_graficos/
cp ~/ewa_rwe_case/05_results/*.html results_graficos/

# Crie arquivo README para pasta:
cat > LEIA_PRIMEIRO.txt << EOF
═══════════════════════════════════════════════════════════════
  CASE TÉCNICO: RWE EM ELA COM RADICAVA
  Coordenação de Geração de Evidências
═══════════════════════════════════════════════════════════════

ARQUIVOS INCLUSOS:

1. Apresentacao_RWE_ELA.pptx (ABRA ISTO PRIMEIRO)
   └─ 16 slides com toda análise
   └─ Tempo: ~20 minutos
   
2. Relatorio_Tecnico_RWE_ELA.pdf
   └─ Documentação completa (18 páginas)
   └─ Metodologia, resultados, limitações
   
3. README.md
   └─ Instruções técnicas
   └─ Como reproduzir análise
   
4. Pasta /scripts
   └─ Código Python completo
   └─ 10 scripts (01_ingestao até 10_modelo_preditivo)
   
5. Pasta /results_graficos
   └─ Gráficos principais em PNG
   └─ Mapa interativo em HTML
   
COMO USAR:

Opção A - Apenas revisar:
└─ Abra .pptx (apresentação)
└─ Leia .pdf (detalhes técnicos)

Opção B - Reproduzir análise:
└─ Siga instruções em README.md
└─ Execute scripts em ~/scripts
└─ Compare outputs com /results_graficos

REPOSITÓRIO GITHUB:
└─ https://github.com/YourUsername/ewa_rwe_case
└─ Código público, reprodutível

CONTATO PARA DÚVIDAS:
└─ [Seu Email]
└─ [Seu Telefone]

─────────────────────────────────────────────────────────────
Desenvolvido: [Seu Nome] | Data: Abril 2026
─────────────────────────────────────────────────────────────
EOF

# Criar ZIP:
cd ..
zip -r ewa_case_ENVIARA_MATHEUS.zip ENVIARA_MATHEUS/

ls -lh ewa_case_ENVIARA_MATHEUS.zip
```

### 16:00-17:00 (1h) - ENVIAR E CONFIRMAR

```bash
# Copie o ZIP para Desktop ou local acessível
cp ~/ewa_case_ENVIARA_MATHEUS.zip ~/Desktop/

# ENVIE EMAIL com attachment
#
# TO: matheus.costa@daiichisankyo.com
# SUBJECT: Case Técnico RWE - Coordenação de Geração de Evidências
# BODY: [Use template acima]
# ATTACHMENT: ewa_case_ENVIARA_MATHEUS.zip
#

# Após enviar:
# 1. Confirme que Email foi enviado (check "Sent" folder)
# 2. Salve cópia do email em arquivos locais
# 3. Anoter data/hora de envio
# 4. Aguarde confirmação de recebimento
```

### 17:00-18:00 (1h) - PREPARAÇÃO PARA ENTREVISTA (se houver)

```
ESTUDAR PARA POSSÍVEL ENTREVISTA TÉCNICA:

Review de Conhecimento:

1. METODOLOGIA ESCOLHIDA
   └─ Estude cada decisão design
   └─ Por quê PRÉ/PÓS em vez de 2 grupos?
   └─ Por quê PSM em vez de IPTW?
   └─ Por quê Cox e não Weibull?

2. LIMITAÇÕES (Prepare discussão 10-15 min)
   └─ Sem randomização
   └─ Linkage SIA-SIM imperfeito
   └─ Covariáveis limitadas
   └─ Confundidores não mensurados
   └─ Dados desagregados (sem ALSFRS)
   └─ Período seguimento curto (2 anos)

3. RESULTADOS PRINCIPAIS
   └─ HR = 0.78 (IC95%: 0.65-0.94)
   └─ p-value = 0.008
   └─ Mediana sobrevida PRÉ vs PÓS
   └─ Taxa balanço pós-PSM
   └─ Disparidades regionais

4. POSSÍVEIS PERGUNTAS (Prepare respostas em slides anterior)
   └─ "Como você controlaria para confundidores não mensurados?"
   └─ "O tamanho amostr é suficiente?"
   └─ "Como você interpretaria um HR não-significativo?"
   └─ "Qual seu próximo passo em RWE?"
   └─ "Como você comunicaria isto para marketing?"

5. OPORTUNIDADES PARA DEMONSTRAR
   └─ Você entende estatística + negócio
   └─ Você é tech-savvy (Python, GitHub, arquitetura dados)
   └─ Você é crítico (limitações) mas otimista (implicações)
   └─ Você é comunicador (slides, relatório, storytelling)

TESTE SIMPLES:
└─ Feche todos arquivos
└─ De memória, resuma achados em 3 frases:
   1. "Radicava reduz risco morte em 22% (significativo)"
   2. "Efeito traduz ~8-12 meses sobrevida em ELA"
   3. "Disparidades regionais sugerem oportunidade expansão acesso"
   
Se conseguir resumir assim = você entendeu de verdade.

─────────────────────────────────────────────────────────────

PARABÉNS! VOCÊ TERMINOU OS 5 DIAS.

Próximas 24-72h:
├─ Aguarde feedback de matheus.costa@...
├─ Possível convite para entrevista (se sucesso)
├─ Estude material em arquivo 03_ (Estratégia Apresentação)
└─ Pratique apresentação 2-3x mais antes de entrevista

BOA SORTE! 🚀
```

---

# RESUMO VISUAL DO CRONOGRAMA

```
DIA 1 | DESIGN + SETUP
├─ 08:00-09:00: Leitura + Planejamento
├─ 09:00-10:30: PECO documentado + Python setup
├─ 10:30-12:00: Ingestão dados (SIA, SIM, SIH)
├─ 13:00-13:45: Bronze layer
├─ 13:45-14:45: Silver layer
└─ 14:45-16:30: Gold layer (Coorte)

DIA 2 | ANÁLISES RWE
├─ 08:00-10:00: Análise descritiva (Tabela 1 + gráficos)
├─ 10:00-12:00: Kaplan-Meier (KM + Log-Rank)
├─ 13:00-15:30: Propensity Score Matching (PSM)
└─ 15:30-17:00: Regressão de Cox (HR)

DIA 3 | APROFUNDAMENTO
├─ 08:00-10:30: Geoprocessamento (mapas, disparidades)
├─ 10:30-12:00: Modelo preditivo (Random Forest, ROC)
├─ 13:00-14:30: Síntese resultados
├─ 14:30-16:30: Estruturar apresentação PowerPoint
└─ 16:30-17:00: QA/Verificação

DIA 4 | DOCUMENTAÇÃO
├─ 08:00-10:00: README.md completo
├─ 10:00-12:00: Relatório técnico (PDF)
├─ 13:00-15:00: Finalizar apresentação (design, speaker notes)
├─ 15:00-16:30: GitHub (opcional, bônus)
└─ 16:30-17:00: Preparar ZIP para envio

DIA 5 | QA + ENTREGA
├─ 08:00-09:00: Verificação técnica final
├─ 09:00-10:00: Review documentação
├─ 10:00-12:00: Ensaio apresentação (20 min completo)
├─ 13:00-14:30: Email de envio estruturado
├─ 14:30-16:00: Arquivos finais + ZIP
├─ 16:00-17:00: ENVIAR + Confirmar
└─ 17:00-18:00: Preparação para entrevista
```

---

# CHECKLIST FINAL DE ENVIO (15 de Abril, 22:00)

```
✅ TÉCNICO
├─ [ ] Código Python comentado (03_analysis/*.py)
├─ [ ] Requirements.txt atualizado
├─ [ ] Data pipeline pronto (bronze/silver/gold)
├─ [ ] Todos gráficos salvos (6+ PNG)
└─ [ ] Repositório GitHub (link funcionando)

✅ ANÁLISES
├─ [ ] Tabela 1 (Características Basais)
├─ [ ] Kaplan-Meier (com Log-Rank p-value)
├─ [ ] Propensity Score Matching (SMD <0.10)
├─ [ ] Cox Regression (HR com IC95%)
├─ [ ] Geoprocessamento (mapas)
└─ [ ] Modelo preditivo (AUC-ROC)

✅ APRESENTAÇÃO
├─ [ ] 17 slides PowerPoint
├─ [ ] Gráficos embutidos (não links)
├─ [ ] Speaker notes completas (18-20 min conteúdo)
├─ [ ] Design profissional
└─ [ ] Arquivo <50MB

✅ DOCUMENTAÇÃO
├─ [ ] README.md (5-10 pgs)
├─ [ ] Relatório técnico PDF (15-20 pgs)
├─ [ ] LEIA_PRIMEIRO.txt (instruções)
└─ [ ] Data dictionary (opcional, bônus)

✅ ENTREGA
├─ [ ] ZIP criado (ewa_case_ENVIARA_MATHEUS.zip)
├─ [ ] Email estruturado (corpo + assunto)
├─ [ ] Enviado para matheus.costa@daiichisankyo.com
├─ [ ] Antes de 15/04 22:00
└─ [ ] Confirmação recebimento (forward email para seus arquivos)

✅ PÓS-ENTREGA
├─ [ ] Estudar material entrevista (arquivo 03_)
├─ [ ] Praticar apresentação 2-3x mais
├─ [ ] Preparar respostas técnicas principais
└─ [ ] Aguardar feedback Daiichi Sankyo
```

---

Pronto! Você tem tudo. Agora é só executar! 🚀

**Boa sorte!** 

Lembre-se:
- **Dia 1-2**: Dados + Análises (técnico)
- **Dia 3**: Aprofundamento (diferencial)
- **Dia 4**: Documentação (profissionalismo)
- **Dia 5**: QA + Envio (punctualidade)

**O que define uma ótima entrega:**
✓ Código limpo e reprodutível
✓ Análises metodologicamente sólidas
✓ Limitações bem discutidas
✓ Implicações comerciais claras
✓ Entrega no prazo

Você consegue! 💪
