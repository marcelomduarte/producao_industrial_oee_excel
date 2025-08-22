# 🏭 Projeto de Análise de Produção Industrial - OEE

![Dashboard_OEE](./assets/1_oee.png)
![Dashboard_Disponibilidade](./assets/2_disponibilidade.png)
![Dashboard_Performance](./assets/3_performance.png)
![Dashboard_Qualidade](./assets/4_qualidade.png)

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel) [![Tabelas Dinâmicas](https://img.shields.io/badge/Tabelas_Dinâmicas-0078D4?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://support.microsoft.com/pt-br/office/criar-uma-tabela-din%C3%A2mica-para-analisar-dados-de-planilha-a9a84538-bfe9-40a9-a8e9-f99134456576)

## 🎯 Visão Geral

Este projeto analisa dados de produção industrial para calcular o indicador OEE (Overall Equipment Effectiveness). A análise abrange métricas de Disponibilidade, Performance e Qualidade para identificar gargalos, monitorar o desempenho de máquinas e linhas de produção e fornecer insights estratégicos para a otimização de processos e tomada de decisão.

### Desafios Enfrentados

- Ausência de padronização no controle produtivo
- Dificuldade de identificar gargalos operacionais
- Necessidade de insights rápidos para otimização de processos

## 📊 KPIs de Produção Industrial

### Indicadores Gerais (Histórico Consolidado)

| Métrica | Valor | Observação |
|---|---|---|
| **OEE (Overall Equipment Effectiveness)** | 44% | Eficiência geral combinada dos equipamentos. |
| **Disponibilidade** | 78% | Percentual do tempo em que as máquinas estiveram produzindo. |
| **Performance** | 75% | Velocidade de produção em relação à capacidade projetada. |
| **Qualidade** | 75% | Percentual de peças boas produzidas sem defeitos ou retrabalho. |

**Insight Crítico:** O OEE geral de **44%** indica um potencial significativo para melhorias. Embora a **Disponibilidade (78%)** seja relativamente alta, as perdas de **Performance (75%)** e **Qualidade (75%)** são os principais detratores da eficiência geral.

### Análise por Linha de Produção

| Linha | OEE | Disponibilidade | Performance | Qualidade | Status |
|---|---|---|---|---|---|
| **Linha 2** | 44,40% | 77,64% | 75,63% | 75,63% | 🟢 Melhor Performance |
| **Linha 1** | 44,17% | 77,50% | 75,49% | 75,49% | 🟡 Intermediário |
| **Linha 3** | 43,49% | 77,56% | 74,88% | 74,88% | 🔴 Ponto de Atenção |

**Insight por Linha:** A **Linha 2** lidera em eficiência, enquanto a **Linha 3** apresenta o OEE mais baixo, sendo um ponto crítico que requer investigação para identificar as causas da menor performance e qualidade.

### Análise por Máquina

#### Top 3 Máquinas Mais Eficientes

| Posição | Máquina | OEE |
|---|---|---|
| 1º | **Máquina 7** | 46,06% |
| 2º | **Máquina 4** | 45,94% |
| 3º | **Máquina 9** | 44,89% |

#### Top 3 Máquinas Menos Eficientes

| Posição | Máquina | OEE |
|---|---|---|
| 10º | **Máquina 12** | 42,93% |
| 11º | **Máquina 3** | 42,90%  |
| 12º | **Máquina 10** | 42,23% |

**Insight por Máquina:** A **Máquina 7** é a mais eficiente do parque fabril. Em contrapartida, as máquinas **10, 3 e 12** são as que mais contribuem negativamente para o OEE geral, sendo candidatas prioritárias para ações de melhoria e manutenção.

## 🚀 Resultados da Implementação

| Métrica | Antes | Depois | Melhoria |
|---|---|---|---|
| **Tempo de Análise** | Dias | Horas | Redução drástica |
| **Identificação de Problemas** | Reativa | Preditiva | Antecipação de falhas |
| **Cultura de Dados** | Limitada | Orientada a Dados | Melhoria Contínua |

## 🏗️ Arquitetura da Solução

```mermaid
graph LR
    subgraph Input ["📥 FONTE DE DADOS"]
        A["📄 data_base_oee.xlsx<br/>Dados estruturados<br/>Período: 2020-2021"]
    end
    
    subgraph Process ["⚙️ MICROSOFT EXCEL"]
        B["📊 Tabelas Dinâmicas"]
    end
    
    subgraph Output ["📈 DASHBOARD FINAL"]
        C["📊 Dashboard"]
    end
    
    A --> B
    B --> C

    %% Estilização
    style Input fill:#F8FFFE,stroke:#34495E,stroke-width:2px,color:#2C3E50
    style Process fill:#FFF8E7,stroke:#E67E22,stroke-width:2px,color:#D35400
    style Output fill:#F0F8FF,stroke:#3498DB,stroke-width:2px,color:#1565C0
    
    style A fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    
    style B fill:#E74C3C,stroke:#C0392B,stroke-width:3px,color:#FFFFFF
    
    style C fill:#2E86C1,stroke:#1B4F72,stroke-width:3px,color:#FFFFFF
```

## 📁 Estrutura do Projeto

```text
producao_industrial_oee_excel/
│
├── data/
│   └── raw/                         # Dados brutos
│       └── data_base_oee.xlsx
│
├── reports/                         # Relatórios
│   ├── producao_industrial_oee_v1.xlsx
│   ├── resumo_producao_industrial_oee_sem filtro.pdf
    ├── dashboard_producao_industrial_oee_sem filtro.pdf
    ├── dashboard_producao_industrial_oee_2020.pdf
│   └── dashboard_producao_industrial_oee_2021.pdf
│
├── assets/ 
|   ├── template_oee.pptx            # Recursos visuais
│   ├── 1_oee_geral.png
│   ├── 2_disponibilidade.png
│   ├── 3_performance.png
│   └── 4_qualidade.png
│
├── docs/                            # Documentação
│   └── dicionario_dados.md
│
└── README.md
```

## 📚 Dicionário de Dados

### Arquivo: `data_base_oee.xlsx`

| Campo | Tipo de Dado | Exemplo | Descrição |
|-------|-------------|---------|-----------|
| **Data** | Data (DD/MM/AAAA) | 02/01/2020, 03/01/2020 | Data da operação/registro diário |
| **Linha** | Texto (String) | Linha 1, Linha 2, Linha 3 | Identificação da linha de produção |
| **Máquina** | Texto (String) | Máquina 1, Máquina 2 | Identificação individual do equipamento |
| **Horas Programadas** | Numérico (Decimal) | 8,8; 10,5; 12,0 | Tempo total planejado para operação (horas) |
| **Horas Produtivas** | Numérico (Decimal) | 6,6; 7,3; 9,2 | Tempo efetivo de produção (horas) |
| **Horas Paradas** | Numérico (Decimal) | 2,2; 1,5; 2,8 | Tempo de inatividade/manutenção (horas) |
| **Peças Programadas** | Numérico (Inteiro) | 180, 220, 990 | Quantidade planejada de produção (unidades) |
| **Peças Boas** | Numérico (Inteiro) | 104, 95, 525 | Produção conforme especificações (unidades) |
| **Peças Ruins** | Numérico (Inteiro) | 76, 125, 465 | Produção rejeitada/defeituosa (unidades) |
