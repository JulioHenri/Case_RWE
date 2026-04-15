# Estudo RWE: Esclerose Lateral Amiotrófica (ELA) no Pará — 2024

Análise de **Real World Evidence** utilizando dados públicos do DATASUS para embasar estratégias de **Market Access** no tratamento da ELA (CID-10 G12.2) no estado do Pará.

---

## Pergunta de Pesquisa

> Considerando a jornada real do paciente com ELA no SUS, qual é a efetividade de intervenções de suporte ativo (reabilitação, fisioterapia, OPM) comparadas ao acompanhamento medicamentoso convencional, e o que isso significa em termos de sobrevida e acesso ao tratamento?

## Questões de Negócio (Market Access)

1. **Qual é o perfil assistencial da ELA no Pará?** — Volume de atendimentos, procedimentos mais frequentes, concentração geográfica e prevalência de Riluzol.
2. **O suporte ativo melhora a sobrevida?** — Comparação da sobrevida entre pacientes que recebem intervenções de suporte (expostos) vs. acompanhamento convencional (comparadores), ajustada por PSM.
3. **Onde estão as barreiras de acesso?** — Mapeamento dos polos de tratamento, desertos assistenciais e distância percorrida pelos pacientes.
4. **Qual o impacto orçamentário?** — Custo ambulatorial diferencial entre as estratégias terapêuticas.
5. **Os dados públicos sustentam a tomada de decisão?** — Discussão transparente sobre o que os dados do DATASUS permitem (e não permitem) concluir.

---

## Estrutura do Estudo (PECO)

| Componente | Definição |
|------------|-----------|
| **P — População** | Adultos (≥ 18 anos) com diagnóstico de ELA (G12.2) no Pará, atendidos pelo SUS em 2024 |
| **E — Exposição** | Procedimentos de suporte ativo: reabilitação, fisioterapia, suporte ventilatório, OPM de mobilidade |
| **C — Comparador** | Acompanhamento clínico convencional: consultas, exames diagnósticos, medicação padrão |
| **O — Outcome** | Óbito registrado no SIM; tempo de sobrevida (dias entre 1º atendimento e óbito ou censura em 31/12/2024) |

---

## Arquitetura de Dados

Pipeline em camadas **Medallion (Bronze → Silver → Gold)**:

```
DATASUS (FTP/PySUS)
    │
    ▼
┌──────────┐    ┌──────────┐
│ SIA (PA) │    │   SIM    │
│ Parquet  │    │ Parquet  │
└────┬─────┘    └────┬─────┘
     │  Bronze       │
     ▼               ▼
┌──────────┐    ┌──────────┐
│ Limpeza  │    │ Limpeza  │
│ Dedup    │    │ Idades   │
│ SIGTAP   │    │ Datas    │
└────┬─────┘    └────┬─────┘
     │  Silver       │
     ▼               ▼
     └───────┬───────┘
             │  Linkage Determinístico
             ▼  (Sexo + Município + Ano Nasc ±1)
       ┌───────────┐
       │ Coorte    │
       │ Gold      │
       │ + PECO    │
       │ + Indic.  │
       └───────────┘
```

### Fontes de Dados

| Base | Sistema | Descrição |
|------|---------|-----------|
| **SIA/SUS** | Produção Ambulatorial (PA) | Atendimentos, procedimentos, CID, custos |
| **SIM** | Mortalidade (CID-10) | Declarações de óbito, causa básica, dados demográficos |

### Recorte

- **Geográfico**: Pará (UF = PA)
- **Temporal**: Janeiro–Dezembro 2024
- **Populacional**: CID primário G12.2 (ELA)

---

## Técnicas e Métodos Utilizados

### Engenharia de Dados
- Ingestão via **PySUS** (AlertaDengue) — download programático do FTP do DATASUS
- Armazenamento intermediário em **Parquet**
- Limpeza e padronização: tratamento de valores ausentes, conversão de códigos de idade do SUS (4XX → anos), deduplicação por encontro clínico, mapeamento SIGTAP
- **Linkage determinístico** entre SIA e SIM por sexo + município (IBGE 6 dígitos) + janela de ano de nascimento (±1 ano)

### Análise de Sobrevida
- **Kaplan-Meier**: estimação não-paramétrica da função de sobrevida por grupo PECO
- **Teste Log-Rank**: comparação estatística entre curvas de sobrevida
- **Regressão de Cox** (riscos proporcionais): estimação de Hazard Ratios com penalização para lidar com separação quase-completa
- **Censura à direita**: pacientes sem óbito registrado até 31/12/2024 tratados como censurados

### Inferência Causal
- **Propensity Score Matching (PSM)**: regressão logística para estimar probabilidade de exposição
- **Pareamento nearest neighbor** (1:1): cada exposto pareado ao comparador com escore mais próximo
- **SMD (Standardized Mean Difference)**: avaliação de balanceamento pré e pós-pareamento (threshold < 0.1)

### Geoprocessamento
- **Distância Haversine**: cálculo da distância geodésica entre município de residência e local de atendimento
- Identificação de **polos de tratamento** e **desertos assistenciais**
- Análise de fluxo assistencial com visualização geoespacial

### Impacto Orçamentário
- Agregação de custos ambulatoriais (PA_VALAPR) por grupo PECO
- Cálculo de custo médio por paciente/ano e impacto orçamentário total

---

## Como Reproduzir a Análise

### Pré-requisitos

- **Python** 3.10+
- **Google Colab** (recomendado) — o notebook foi desenvolvido e testado nesta plataforma
- Conexão com a internet (para download dos dados do DATASUS)

### Dependências

```
pandas >= 2.2
numpy >= 1.26
matplotlib >= 3.8
seaborn >= 0.13
lifelines >= 0.29
scikit-learn >= 1.4
pysus == 1.0.1 (AlertaDengue fork)
```

### Passo a passo

1. **Abrir o notebook** `case_DSBR_organizado.ipynb` no Google Colab

2. **Instalar o PySUS** — executar a primeira célula de código:
   ```
   !pip install git+https://github.com/AlertaDengue/PySUS.git --upgrade
   ```

3. **Reiniciar a sessão** do Colab (Runtime → Restart session)

4. **Executar as células sequencialmente** — o notebook está organizado em ordem de execução:
   - Fase 1: as células de download do SIM e SIA levam alguns minutos (dados são baixados do FTP do DATASUS)
   - Fase 2: as análises de sobrevida e PSM executam em segundos
   - Fases 3/4: o geoprocessamento depende de um dicionário de coordenadas embutido no código

5. **Tempo total estimado**: ~20–30 minutos (maior parte é download de dados)

### Observações

- O notebook **não roda localmente no Windows** sem o `pyreaddbc` (requer compilador C). No Colab funciona sem problemas.
- Os dados são baixados do DATASUS em tempo real — os resultados podem variar se a base for atualizada.
- O cache do PySUS fica em `~/pysus/`. Na segunda execução, os downloads são mais rápidos.

---

## Estrutura do Repositório

```
case_dsbr/
├── case_DSBR_organizado.ipynb   # Notebook principal (organizado, pt-BR)
├── case_DSBR.ipynb              # Notebook original (versão de desenvolvimento)
├── README.md                    # Este arquivo
└── GUIA_TECNICO_CORRECOES.md    # Guia de correções técnicas identificadas
```

---

## Principais Resultados

| Análise | Resultado |
|---------|-----------|
| Taxa de letalidade (descritiva) | Comparador: 15,7% vs. Exposto: 5,6% |
| Hazard Ratio (Cox, sem ajuste) | 0,61 (p = 0,15) — não significativo |
| Hazard Ratio (Cox, pós-PSM) | 1,00 (p = 0,99) — sem diferença |
| Distância média ao tratamento | 54,16 km |
| Desertos assistenciais | 117 municípios sem atendimento |
| Principal polo | Belém (713 atendimentos) |

**Conclusão**: a diferença observada na análise descritiva desaparece após o ajuste por PSM, sugerindo que o resultado bruto era um artefato de viés de seleção e imortalidade — não um efeito real mensurável com esses dados. A análise reforça a necessidade de dados individualizados (APAC, SIH) e recortes temporais mais amplos para sustentar evidências de efetividade no SUS.

---

## Limitações

- Ausência de identificador único de paciente (CPF/CNS) inviabiliza linkage preciso
- PSM ajustado apenas por sexo e ano de nascimento (2 covariáveis)
- Recorte de 12 meses para doença com sobrevida mediana de 3–5 anos
- Viés de imortalidade na classificação de exposição
- Ausência de dados clínicos (estágio, capacidade funcional, comorbidades)
- SIH e APAC individual não integrados ao pipeline

---

## Autor

Julio — Abril 2025

