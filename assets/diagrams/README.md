# 📊 Diagramas e Visualizações

## 🎯 Objetivo

Este diretório contém diagramas explicativos, fluxogramas e visualizações que ajudam a compreender a arquitetura e funcionamento dos Azure Speech e Language Studios.

## 📁 Estrutura Recomendada

```
diagrams/
├── architecture/           # Diagramas de arquitetura
├── workflows/             # Fluxogramas de processos
├── comparisons/           # Comparações visuais
├── performance/           # Gráficos de performance
└── integration/           # Diagramas de integração
```

## 🏗️ Diagramas de Arquitetura

### 1. Arquitetura Geral dos Serviços
**Arquivo**: `architecture/azure-cognitive-services-overview.png`
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Application   │    │   Azure Portal   │    │   VS Code      │
│                 │    │                 │    │                │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          │                      │                      │
┌─────────▼──────────────────────▼──────────────────────▼───────┐
│                    Azure Cloud                                │
│  ┌─────────────────┐              ┌─────────────────────────┐  │
│  │  Speech Studio  │              │   Language Studio      │  │
│  │                 │              │                        │  │
│  │ • Speech-to-Text│              │ • Sentiment Analysis   │  │
│  │ • Text-to-Speech│              │ • Entity Extraction    │  │
│  │ • Translation   │              │ • Key Phrases         │  │
│  │ • Custom Models │              │ • Language Detection   │  │
│  └─────────────────┘              └─────────────────────────┘  │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    Storage & Analytics                  │  │
│  │  • Blob Storage  • Log Analytics  • Application Insights│  │
│  └─────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### 2. Fluxo de Dados Speech-to-Text
**Arquivo**: `workflows/speech-to-text-flow.png`
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Áudio    │───▶│   Upload/   │───▶│   Speech    │───▶│   Texto     │
│   Entrada   │    │  Streaming  │    │  Processing │    │  Resultado  │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │                  │
       ▼                  ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│• Microfone  │    │• Validação  │    │• Modelo     │    │• Texto      │
│• Arquivo WAV│    │• Conversão  │    │• Algoritmos │    │• Timestamps │
│• Stream     │    │• Buffer     │    │• Neural Net │    │• Confidence │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### 3. Pipeline de Análise de Linguagem
**Arquivo**: `workflows/language-analysis-pipeline.png`
```
┌─────────────┐
│   Texto     │
│   Entrada   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Pré-processamento │
│ • Limpeza        │
│ • Tokenização    │
│ • Normalização   │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────────────┐
│                  Análise Paralela                      │
├─────────────┬─────────────┬─────────────┬─────────────┤
│ Sentimentos │ Entidades   │ Frases-Chave│ Idioma      │
│             │             │             │             │
│ • Positivo  │ • Pessoas   │ • Relevância│ • Detecção  │
│ • Negativo  │ • Lugares   │ • Ranking   │ • Confiança │
│ • Neutro    │ • Organizações│ • Contexto │ • ISO Code  │
└─────────────┴─────────────┴─────────────┴─────────────┘
       │
       ▼
┌─────────────┐
│ Agregação   │
│ Resultados  │
│ • JSON      │
│ • Métricas  │
│ • Insights  │
└─────────────┘
```

## 📊 Gráficos de Performance

### 4. Comparação de Precisão
**Arquivo**: `performance/accuracy-comparison.png`
```
Precisão por Funcionalidade (%)
100 ┤
 95 ┤ ████████
 90 ┤ ████████ ██████
 85 ┤ ████████ ██████ ████████
 80 ┤ ████████ ██████ ████████ ██████
 75 ┤ ████████ ██████ ████████ ██████
    └─────────┬─────────┬─────────┬────────
           Speech   Entities  Sentiment  KeyPhrase
           to Text             Analysis   Extraction
```

### 5. Latência por Tamanho de Input
**Arquivo**: `performance/latency-analysis.png`
```
Tempo de Resposta (segundos)
 6 ┤
 5 ┤                           ●
 4 ┤                     ●
 3 ┤               ●
 2 ┤         ●
 1 ┤   ●
 0 └─────┬─────┬─────┬─────┬─────
       Small Medium Large  XLarge
       (<1KB) (1-5KB)(5-20KB)(>20KB)
```

## 🔄 Diagramas de Integração

### 6. Integração com Aplicações
**Arquivo**: `integration/application-integration.png`
```
┌─────────────────────────────────────────────────────────────┐
│                    Aplicação Cliente                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Web App   │  │ Mobile App  │  │   Desktop App       │  │
│  │             │  │             │  │                     │  │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────────────┘  │
│         │                │                │                 │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ • Authentication  • Rate Limiting  • Load Balancing    ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
│   Speech    │ │  Language   │ │   Custom Logic  │
│  Services   │ │  Services   │ │   & Storage     │
│             │ │             │ │                 │
└─────────────┘ └─────────────┘ └─────────────────┘
```

## 🛠️ Ferramentas Recomendadas

### Para Criação de Diagramas:
1. **Draw.io** (gratuito, online)
2. **Lucidchart** (profissional)
3. **Visio** (Microsoft)
4. **PlantUML** (código)
5. **Mermaid** (markdown)

### Para Gráficos:
1. **Excel/Google Sheets**
2. **Python + Matplotlib**
3. **Power BI**
4. **Tableau**

## 📝 Exemplos de Código para Diagramas

### Mermaid (Markdown)
```mermaid
graph TD
    A[Texto Input] --> B{Pré-processamento}
    B --> C[Análise de Sentimento]
    B --> D[Extração de Entidades]
    B --> E[Frases-Chave]
    C --> F[Resultado Final]
    D --> F
    E --> F
```

### PlantUML
```plantuml
@startuml
participant Client
participant "API Gateway" as Gateway
participant "Speech Service" as Speech
participant "Language Service" as Language

Client -> Gateway: HTTP Request
Gateway -> Speech: Process Audio
Speech -> Gateway: Transcription
Gateway -> Language: Analyze Text
Language -> Gateway: Analysis Results
Gateway -> Client: Complete Response
@enduml
```

## 📋 Checklist para Diagramas

### Antes de Criar:
- [ ] Definir objetivo do diagrama
- [ ] Identificar audiência alvo
- [ ] Escolher ferramenta apropriada
- [ ] Coletar informações necessárias

### Durante a Criação:
- [ ] Usar cores consistentes
- [ ] Manter simplicidade visual
- [ ] Incluir legendas quando necessário
- [ ] Validar fluxos e conexões

### Após Criação:
- [ ] Revisar precisão técnica
- [ ] Testar compreensibilidade
- [ ] Exportar em alta resolução
- [ ] Documentar no README

## 🎨 Paleta de Cores Sugerida

```
Azure Blue:    #0078D4
Success Green: #107C10
Warning Orange:#FF8C00
Error Red:     #D13438
Neutral Gray:  #605E5C
Light Gray:    #F3F2F1
```

---

> 💡 **Dica**: Diagramas bem elaborados são fundamentais para demonstrar compreensão técnica e podem ser reutilizados em apresentações e documentação futura.
