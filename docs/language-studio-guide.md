# Guia Completo - Azure Language Studio

## 📝 Introdução

O Azure Language Studio é uma plataforma web que oferece ferramentas de processamento de linguagem natural (NLP), incluindo análise de sentimentos, extração de entidades, detecção de idiomas e muito mais.

## 🚀 Primeiros Passos

### 1. Configuração Inicial

#### Criando um Recurso Language
1. Acesse o [Portal do Azure](https://portal.azure.com)
2. Clique em "Criar um recurso"
3. Busque por "Language Service"
4. Configure:
   - **Grupo de Recursos**: Criar novo ou usar existente
   - **Região**: Brazil South (recomendado)
   - **Pricing Tier**: F0 (gratuito) ou S0 (pago)

#### Obtendo Credenciais
```bash
# Informações necessárias:
- Subscription Key (Chave)
- Endpoint URL
- Region (Região)
```

### 2. Acessando o Language Studio
- URL: https://language.cognitive.azure.com/
- Faça login com sua conta Azure
- Selecione seu recurso Language criado

## 😊 Análise de Sentimentos

### Funcionalidades
- **Sentimento Geral**: Positivo, Negativo, Neutro
- **Scores de Confiança**: 0.0 a 1.0
- **Sentimentos por Frase**: Análise granular
- **Aspectos**: Identificação de tópicos específicos

### Exemplo de Resposta
```json
{
  "documentSentiment": {
    "sentiment": "positive",
    "confidenceScores": {
      "positive": 0.89,
      "neutral": 0.08,
      "negative": 0.03
    }
  },
  "sentences": [
    {
      "text": "Adorei o produto!",
      "sentiment": "positive",
      "confidenceScores": {
        "positive": 0.95,
        "neutral": 0.03,
        "negative": 0.02
      }
    }
  ]
}
```

### Casos de Uso
- **Análise de Reviews**: Produtos e serviços
- **Monitoramento de Redes Sociais**: Brand monitoring
- **Feedback de Clientes**: Pesquisas de satisfação
- **Análise de Comentários**: Websites e apps

## 🔍 Extração de Entidades Nomeadas (NER)

### Tipos de Entidades

#### Pessoas
- **Person**: Nomes de pessoas
- **PersonType**: Profissões, títulos

#### Localização
- **Location**: Lugares geográficos
- **GPE**: Entidades geopolíticas (países, cidades)

#### Organizações
- **Organization**: Empresas, instituições
- **Event**: Eventos históricos, culturais

#### Temporal
- **DateTime**: Datas e horários
- **Age**: Idades
- **Duration**: Durações

### Exemplo Prático
```json
{
  "entities": [
    {
      "text": "Microsoft",
      "category": "Organization",
      "subcategory": "Company",
      "confidence": 0.99,
      "offset": 0,
      "length": 9
    },
    {
      "text": "São Paulo",
      "category": "Location",
      "subcategory": "GPE",
      "confidence": 0.97,
      "offset": 23,
      "length": 9
    }
  ]
}
```

## 🌍 Detecção de Idiomas

### Recursos
- **100+ Idiomas**: Suporte multilíngue
- **Scores de Confiança**: Precisão da detecção
- **Textos Mistos**: Múltiplos idiomas no mesmo texto
- **ISO 639-1**: Códigos padrão de idiomas

### Idiomas Mais Comuns
```json
{
  "pt": "Português",
  "en": "Inglês", 
  "es": "Espanhol",
  "fr": "Francês",
  "de": "Alemão",
  "it": "Italiano",
  "zh": "Chinês",
  "ja": "Japonês",
  "ko": "Coreano",
  "ar": "Árabe"
}
```

## 🔤 Extração de Frases-Chave

### Funcionalidades
- **Palavras Relevantes**: Termos mais importantes
- **Frases Compostas**: Expressões complexas
- **Ranking por Relevância**: Ordenação por importância
- **Filtros**: Remoção de stop words

### Exemplo de Uso
```json
{
  "keyPhrases": [
    "inteligência artificial",
    "machine learning",
    "processamento de linguagem natural",
    "Azure Cognitive Services",
    "análise de dados"
  ]
}
```

## 📚 Question Answering

### Características
- **Base de Conhecimento**: FAQ personalizada
- **Respostas Automáticas**: IA contextual
- **Múltiplas Fontes**: URLs, documentos, textos
- **Confidence Score**: Confiança da resposta

### Configuração
1. **Criar KB**: Base de conhecimento
2. **Adicionar QnAs**: Perguntas e respostas
3. **Treinar Modelo**: Machine learning
4. **Publicar**: Endpoint de produção

## 🔗 Vinculação de Entidades

### Tipos de Vinculação
- **Wikipedia**: Links para artigos
- **Bases de Dados**: Conectores externos
- **Knowledge Graphs**: Grafos de conhecimento
- **Disambiguation**: Desambiguação de termos

### Exemplo
```json
{
  "entities": [
    {
      "name": "Microsoft",
      "matches": [
        {
          "wikipediaScore": 0.97,
          "entityTypeScore": 0.95,
          "text": "Microsoft"
        }
      ],
      "wikipediaLanguage": "pt",
      "wikipediaId": "Microsoft",
      "wikipediaUrl": "https://pt.wikipedia.org/wiki/Microsoft"
    }
  ]
}
```

## 🏷️ Classificação de Texto Personalizada

### Cenários de Uso
- **Categorização de Emails**: Spam, importante, promocional
- **Classificação de Tickets**: Suporte, vendas, técnico
- **Análise de Conteúdo**: Tópicos, categorias
- **Triagem Automática**: Roteamento inteligente

### Processo de Treinamento
1. **Preparar Dados**: Textos rotulados
2. **Upload Dataset**: Formato correto
3. **Treinar Modelo**: Algoritmos ML
4. **Avaliar Performance**: Métricas de qualidade
5. **Deploy Modelo**: Produção

## 🎯 Reconhecimento de Entidades Customizadas

### Tipos Personalizados
- **Produtos Específicos**: Catálogo da empresa
- **Termos Técnicos**: Jargão do setor
- **Informações Sensíveis**: PII personalizado
- **Códigos Internos**: SKUs, IDs

### Configuração
```json
{
  "projectName": "EntidadesEmpresa",
  "entities": [
    {
      "category": "Produto",
      "list": ["Widget A", "Gadget B", "Tool C"]
    },
    {
      "category": "Departamento", 
      "list": ["RH", "TI", "Vendas", "Marketing"]
    }
  ]
}
```

## 🔧 APIs e Integração

### REST API - Análise de Sentimentos
```bash
POST https://brazilsouth.api.cognitive.microsoft.com/text/analytics/v3.1/sentiment

# Headers
Ocp-Apim-Subscription-Key: YOUR_KEY
Content-Type: application/json

# Body
{
  "documents": [
    {
      "id": "1",
      "language": "pt",
      "text": "Adorei o atendimento!"
    }
  ]
}
```

### SDK Python
```python
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

# Configuração
credential = AzureKeyCredential("YOUR_KEY")
endpoint = "https://brazilsouth.api.cognitive.microsoft.com/"
client = TextAnalyticsClient(endpoint=endpoint, credential=credential)

# Análise de sentimentos
documents = ["O produto é excelente!"]
response = client.analyze_sentiment(documents=documents)

for result in response:
    print(f"Sentimento: {result.sentiment}")
    print(f"Confiança: {result.confidence_scores}")
```

## 📊 Monitoramento e Métricas

### KPIs Importantes
- **Requests per Second**: Throughput
- **Response Time**: Latência
- **Error Rate**: Taxa de erro
- **Accuracy**: Precisão dos modelos

### Azure Monitor Integration
```json
{
  "metrics": [
    "TotalCalls",
    "SuccessfulCalls", 
    "TotalErrors",
    "TotalTokenTransactions"
  ],
  "dimensions": [
    "ApiName",
    "OperationName",
    "Region"
  ]
}
```

## 🛠️ Troubleshooting

### Erros Comuns

#### 401 Unauthorized
```bash
# Soluções:
- Verificar subscription key
- Confirmar endpoint correto
- Checar expiração da chave
```

#### 429 Rate Limit
```bash
# Soluções:
- Implementar retry logic
- Reduzir frequência de chamadas
- Upgrade do pricing tier
```

#### 400 Bad Request
```bash
# Soluções:
- Validar formato JSON
- Checar parâmetros obrigatórios
- Verificar encoding do texto
```

## 💡 Melhores Práticas

### Preparação de Dados
1. **Limpeza de Texto**
   - Remover caracteres especiais
   - Normalizar encoding (UTF-8)
   - Tratar textos muito longos

2. **Segmentação Inteligente**
   - Dividir textos grandes
   - Manter contexto semântico
   - Respeitar limites da API

### Otimização de Performance
1. **Batch Processing**
   - Agrupar múltiplos documentos
   - Reduzir número de chamadas
   - Melhorar throughput

2. **Caching Estratégico**
   - Cache de resultados frequentes
   - TTL apropriado
   - Invalidação inteligente

## 🔐 Considerações de Segurança

### Proteção de Dados
- **PII Detection**: Identificar dados pessoais
- **Data Masking**: Mascarar informações sensíveis
- **Audit Logs**: Rastreamento de acesso
- **RBAC**: Controle de acesso baseado em roles

### Compliance
- **GDPR**: Regulamento europeu
- **LGPD**: Lei brasileira de proteção
- **HIPAA**: Dados de saúde (EUA)
- **ISO 27001**: Padrão de segurança

## 📈 Otimização de Custos

### Pricing Models
```bash
# Standard Tier (S0)
- Text Analytics: $2 por 1000 transações
- Custom Models: $10 por 1000 transações
- Question Answering: $5 por 1000 queries
```

### Estratégias de Economia
1. **Monitoring Usage**
   - Alertas de consumo
   - Análise de padrões
   - Otimização de queries

2. **Efficient Processing**
   - Batch requests
   - Cache inteligente
   - Preprocessing local

---

> 💡 **Próximos Passos**: Explore modelos customizados e integre com outras ferramentas Azure para criar soluções completas de NLP.
