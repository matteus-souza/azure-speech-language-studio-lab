# Azure Speech Studio e Language Studio - Laboratório Prático

> 📚 **Desafio DIO**: Explorando ferramentas de IA para análise de fala e linguagem natural

## 🎯 Objetivo do Projeto

Este repositório documenta minha experiência prática com as ferramentas **Azure Speech Studio** e **Language Studio**, explorando recursos de inteligência artificial voltados para processamento de voz e linguagem natural.

## 📋 Objetivos de Aprendizagem

- ✅ Aplicar conceitos de IA em ambiente prático
- ✅ Documentar processos técnicos de forma estruturada
- ✅ Utilizar GitHub para compartilhamento de documentação técnica

## 🛠️ Ferramentas Utilizadas

### Azure Speech Studio
- **Speech to Text**: Conversão de áudio em texto
- **Text to Speech**: Síntese de voz a partir de texto
- **Speech Translation**: Tradução de fala em tempo real
- **Voice Tuning**: Personalização de vozes sintéticas

### Azure Language Studio
- **Sentiment Analysis**: Análise de sentimentos em textos
- **Key Phrase Extraction**: Extração de frases-chave
- **Language Detection**: Detecção automática de idiomas
- **Named Entity Recognition**: Reconhecimento de entidades nomeadas

## 📁 Estrutura do Repositório

```
📦 Azure Speech Studio e Language Studio
├── 📄 README.md                          # Documentação principal
├── 📁 docs/                              # Documentação detalhada
│   ├── 📄 speech-studio-guide.md         # Guia do Speech Studio
│   ├── 📄 language-studio-guide.md       # Guia do Language Studio
│   └── 📄 best-practices.md              # Melhores práticas
├── 📁 examples/                          # Exemplos práticos
│   ├── 📁 speech-samples/                # Amostras de áudio
│   ├── 📁 text-samples/                  # Textos para análise
│   └── 📁 scripts/                       # Scripts de automação
├── 📁 results/                           # Resultados dos testes
│   ├── 📄 speech-analysis-results.md     # Resultados Speech Studio
│   └── 📄 language-analysis-results.md   # Resultados Language Studio
└── 📁 assets/                            # Imagens e recursos
    ├── 📁 screenshots/                   # Screenshots das ferramentas
    └── 📁 diagrams/                      # Diagramas explicativos
```

## 🚀 Como Começar

### Pré-requisitos
- Conta no Azure (gratuita disponível)
- Acesso ao Azure Speech Studio
- Acesso ao Azure Language Studio
- Conhecimentos básicos de IA e processamento de linguagem

### Configuração Inicial
1. Criar conta no Azure Portal
2. Ativar os serviços Speech e Language
3. Configurar chaves de API
4. Acessar os Studios online

## 📖 Guias de Uso

### [Speech Studio - Guia Completo](docs/speech-studio-guide.md)
Documentação detalhada sobre:
- Configuração inicial
- Speech to Text
- Text to Speech
- Tradução de voz
- Casos de uso práticos

### [Language Studio - Guia Completo](docs/language-studio-guide.md)
Documentação detalhada sobre:
- Análise de sentimentos
- Extração de entidades
- Detecção de idiomas
- Processamento de texto

## 🔬 Experimentos Realizados

### Experimento 1: Análise de Sentimentos
- **Objetivo**: Analisar sentimentos em textos diversos
- **Ferramenta**: Language Studio - Sentiment Analysis
- **Resultados**: [Ver resultados detalhados](results/language-analysis-results.md#sentimentos)

### Experimento 2: Conversão Speech-to-Text
- **Objetivo**: Testar precisão da transcrição de áudio
- **Ferramenta**: Speech Studio - Speech to Text
- **Resultados**: [Ver resultados detalhados](results/speech-analysis-results.md#transcricao)

### Experimento 3: Síntese de Voz
- **Objetivo**: Criar vozes sintéticas personalizadas
- **Ferramenta**: Speech Studio - Text to Speech
- **Resultados**: [Ver resultados detalhados](results/speech-analysis-results.md#sintese)

## 📊 Principais Insights

### Speech Studio
- **Precisão**: Alta precisão em português brasileiro
- **Latência**: Resposta rápida para arquivos pequenos
- **Personalização**: Amplas opções de personalização de voz

### Language Studio
- **Análise de Sentimentos**: Boa detecção de nuances emocionais
- **Entidades**: Reconhecimento eficaz de pessoas, lugares e organizações
- **Multilíngue**: Suporte robusto para múltiplos idiomas

## 🎯 Casos de Uso Identificados

### Empresariais
- **Atendimento ao Cliente**: Chatbots com processamento de voz
- **Análise de Feedback**: Automatização da análise de sentimentos
- **Acessibilidade**: Conversão de texto para pessoas com deficiência visual

### Educacionais
- **Ensino de Idiomas**: Pronúncia e correção automática
- **Transcrição de Aulas**: Conversão automática de palestras
- **Análise de Textos**: Processamento de redações e trabalhos

## 🔧 Configurações e APIs

### Endpoints Utilizados
```bash
# Speech to Text
https://brazilsouth.stt.speech.microsoft.com/

# Text to Speech
https://brazilsouth.tts.speech.microsoft.com/

# Language Understanding
https://brazilsouth.api.cognitive.microsoft.com/
```

### Códigos de Região
- **Brasil Sul**: `brazilsouth`
- **EUA Leste**: `eastus`
- **Europa Ocidental**: `westeurope`

## 📈 Métricas e Resultados

### Performance Speech Studio
- **Tempo médio de resposta**: 2-5 segundos
- **Precisão de transcrição**: 95%+ em português
- **Qualidade de síntese**: Muito natural

### Performance Language Studio
- **Análise de sentimentos**: 90%+ de precisão
- **Detecção de entidades**: 85%+ de recall
- **Detecção de idioma**: 99%+ de precisão

## 🛡️ Considerações de Segurança

- **Chaves de API**: Nunca expor em repositórios públicos
- **Dados Sensíveis**: Cuidado com informações pessoais
- **Compliance**: Verificar regulamentações locais (LGPD)

## 🔄 Próximos Passos

- [ ] Implementar integração via API REST
- [ ] Criar aplicação demo com as funcionalidades
- [ ] Explorar modelos customizados
- [ ] Implementar pipeline automatizado
- [ ] Adicionar monitoramento e logs

## 📚 Recursos Adicionais

### Documentação Oficial
- [Azure Speech Services](https://docs.microsoft.com/azure/cognitive-services/speech-service/)
- [Azure Language Services](https://docs.microsoft.com/azure/cognitive-services/language-service/)

### Tutoriais Complementares
- [Quickstart Speech SDK](https://docs.microsoft.com/azure/cognitive-services/speech-service/quickstarts/)
- [Language Studio Samples](https://github.com/Azure-Samples/cognitive-services-language-sdk)

## 🤝 Contribuições

Este projeto é parte do desafio da DIO. Sugestões e melhorias são bem-vindas através de:
- Issues no GitHub
- Pull Requests com documentação adicional
- Compartilhamento de casos de uso

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

**Desenvolvido por**: Mateus de Souza Paula
**Curso**: Bootcamp DIO - Randstad - Análise de Dados
**Data**: Agosto 2025

---

> 💡 **Dica**: Este repositório serve como referência para implementações futuras e estudos continuados em IA aplicada a voz e linguagem.
