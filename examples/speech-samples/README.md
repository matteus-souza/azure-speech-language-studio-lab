# 🎵 Amostras de Áudio para Testes

## 📝 Instruções para Coleta de Áudio

Este diretório deve conter arquivos de áudio para testar as funcionalidades do Azure Speech Studio. 

> ⚠️ **Importante**: Arquivos de áudio não são incluídos no repositório Git devido ao tamanho. Use este guia para criar suas próprias amostras.

## 📊 Especificações Técnicas Recomendadas

### Formato Ideal:
- **Formato**: WAV (sem compressão)
- **Taxa de Amostragem**: 16kHz (mínimo) / 44.1kHz (ideal)
- **Profundidade de Bits**: 16-bit ou 24-bit
- **Canais**: Mono (mais eficiente) / Estéreo (quando necessário)
- **Duração**: 10-60 segundos por amostra

### Formatos Suportados:
- **Principais**: WAV, MP3, OGG, FLAC
- **Vídeo**: MP4, AVI, MOV (extração de áudio)

## 🎤 Amostras Sugeridas para Criar

### 1. Qualidade de Áudio

#### `01-audio-crystal-clear.wav`
**Descrição**: Áudio de alta qualidade em ambiente controlado
**Conteúdo Sugerido**:
```
"Olá, meu nome é [Seu Nome] e este é um teste de transcrição 
com áudio de alta qualidade. Estou falando claramente, 
em um ambiente silencioso, usando um microfone profissional."
```
**Configurações**:
- Ambiente: Sala silenciosa
- Microfone: Condensador ou dinâmico de qualidade
- Distância: 15-20cm do microfone
- Velocidade: Normal, articulação clara

#### `02-audio-with-background-noise.wav`
**Descrição**: Áudio com ruído de fundo controlado
**Conteúdo Sugerido**:
```
"Este é um teste com ruído de fundo. Você pode ouvir 
sons de escritório ao fundo, como conversas distantes, 
teclado digitando e ar-condicionado funcionando."
```
**Configurações**:
- Ambiente: Escritório típico
- Ruído de fundo: Baixo a moderado
- Teste de robustez do algoritmo

#### `03-audio-mobile-phone.wav`
**Descrição**: Áudio capturado por celular
**Conteúdo Sugerido**:
```
"Esta gravação foi feita usando o microfone de um 
smartphone em condições normais de uso, simulando 
uma chamada ou nota de voz típica."
```

### 2. Variações de Fala

#### `04-audio-fast-speech.wav`
**Descrição**: Fala rápida
**Conteúdo Sugerido**:
```
"Este teste avalia como o Azure Speech Studio lida com 
velocidade de fala acelerada quando falamos mais rapidamente 
do que o normal em situações de pressa ou nervosismo."
```
**Configurações**:
- Velocidade: 1.5x mais rápida que o normal
- Articulação: Manter clareza mesmo com velocidade

#### `05-audio-slow-speech.wav`
**Descrição**: Fala lenta e pausada
**Conteúdo Sugerido**:
```
"Agora... vamos... testar... como... o... sistema... 
processa... fala... muito... lenta... com... pausas... 
longas... entre... as... palavras."
```

#### `06-audio-different-emotions.wav`
**Descrição**: Variações emocionais
**Conteúdo Sugerido**:
```
"Estou muito animado com este projeto! [alegre]
Infelizmente, alguns testes falharam. [triste]
Preciso urgentemente resolver este problema! [ansioso]
Finalmente conseguimos o resultado esperado. [satisfeito]"
```

### 3. Múltiplos Falantes

#### `07-audio-two-speakers.wav`
**Descrição**: Conversa entre duas pessoas
**Conteúdo Sugerido**:
```
Pessoa A: "Boa tarde, como você está?"
Pessoa B: "Estou bem, obrigado. E você?"
Pessoa A: "Também estou bem. Vamos começar a reunião?"
Pessoa B: "Sim, vamos. Qual é o primeiro item da pauta?"
```
**Configurações**:
- Vozes distintas (masculina/feminina ou timbres diferentes)
- Alternar falantes claramente
- Evitar sobreposição de vozes

#### `08-audio-meeting-simulation.wav`
**Descrição**: Simulação de reunião com 3-4 pessoas
**Configurações**:
- Diferentes timbres de voz
- Alternância natural de falantes
- Alguns momentos de sobreposição controlada

### 4. Conteúdo Específico

#### `09-audio-technical-terms.wav`
**Descrição**: Terminologia técnica
**Conteúdo Sugerido**:
```
"Vamos discutir machine learning, inteligência artificial, 
processamento de linguagem natural, APIs REST, 
Azure Cognitive Services e Microsoft Azure."
```

#### `10-audio-numbers-dates.wav`
**Descrição**: Números e datas
**Conteúdo Sugerido**:
```
"Hoje é quinze de dezembro de dois mil e vinte e quatro. 
O evento custou mil duzentos e cinquenta reais. 
Meu telefone é onze nove nove nove nove nove nove nove nove."
```

#### `11-audio-brands-companies.wav`
**Descrição**: Nomes de empresas e marcas
**Conteúdo Sugerido**:
```
"Trabalho na Microsoft, uso Google Chrome, tenho iPhone 
da Apple, compro na Amazon e uso LinkedIn para networking."
```

## 🌍 Amostras Multilíngues

### `12-audio-multilingual.wav`
**Descrição**: Múltiplos idiomas no mesmo arquivo
**Conteúdo Sugerido**:
```
"Olá, meu nome é João. Hello, my name is John. 
Hola, me llamo Juan. Bonjour, je m'appelle Jean."
```

### `13-audio-portuguese-accents.wav`
**Descrição**: Diferentes sotaques do português
**Conteúdo Sugerido**:
- Sotaque paulista
- Sotaque carioca  
- Sotaque nordestino
- Sotaque gaúcho

## 🛠️ Ferramentas para Gravação

### Software Gratuito:
- **Audacity** (Windows/Mac/Linux)
- **GarageBand** (Mac)
- **Voice Recorder** (Windows)
- **Android/iOS** (apps nativos)

### Software Profissional:
- **Adobe Audition**
- **Pro Tools**
- **Reaper**
- **Logic Pro**

## 📋 Checklist para Gravação

### Preparação:
- [ ] Ambiente silencioso
- [ ] Microfone testado e configurado
- [ ] Script preparado
- [ ] Teste de níveis de áudio

### Durante a Gravação:
- [ ] Posicionamento adequado do microfone
- [ ] Evitar ruídos de respiração excessivos
- [ ] Manter consistência de volume
- [ ] Fazer pausas apropriadas

### Pós-produção:
- [ ] Normalizar volume
- [ ] Remover ruídos excessivos (se necessário)
- [ ] Cortar silêncios longos
- [ ] Exportar no formato adequado

## 📊 Métricas para Avaliação

Para cada amostra, documente:

```markdown
### Amostra: [nome-do-arquivo.wav]
- **Duração**: X segundos
- **Qualidade Subjetiva**: 1-5 estrelas
- **Ambiente**: Descrição
- **Equipamento**: Microfone usado
- **Observações**: Problemas ou sucessos notados
```

## 🚫 O Que Evitar

- ❌ Música de fundo com direitos autorais
- ❌ Informações pessoais sensíveis
- ❌ Conteúdo ofensivo ou inadequado
- ❌ Arquivos muito grandes (>25MB)
- ❌ Qualidade de áudio muito baixa

## 📝 Template para Documentação

```markdown
# Resultados de Teste - [nome-arquivo.wav]

## Configurações do Teste
- **Arquivo**: [nome-arquivo.wav]
- **Duração**: [X] segundos
- **Qualidade**: [WAV 16kHz 16-bit Mono]
- **Ambiente**: [Descrição]

## Texto Original
```
[Texto falado no áudio]
```

## Resultado da Transcrição
```
[Texto retornado pelo Azure Speech Studio]
```

## Métricas
- **Precisão**: [X]%
- **Confidence Score**: [0.XX]
- **Tempo de Processamento**: [X.X] segundos
- **Problemas Identificados**: [Lista]
```

---

> 💡 **Dica**: Crie amostras variadas para testar diferentes cenários reais que você pode encontrar na implementação do serviço.
