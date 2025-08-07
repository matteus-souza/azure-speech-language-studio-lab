# Scripts de Automação - Azure Speech e Language

## 🐍 Python Scripts

### 1. Script de Análise Completa de Texto

```python
#!/usr/bin/env python3
"""
Azure Language Studio - Análise Completa de Texto
Realiza análise de sentimentos, extração de entidades e frases-chave
"""

import os
import json
import asyncio
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

class LanguageAnalyzer:
    def __init__(self, endpoint, key):
        credential = AzureKeyCredential(key)
        self.client = TextAnalyticsClient(endpoint=endpoint, credential=credential)
    
    def analyze_sentiment(self, text):
        """Análise de sentimentos"""
        try:
            response = self.client.analyze_sentiment(documents=[text])
            result = response[0]
            
            return {
                'sentiment': result.sentiment,
                'confidence_scores': {
                    'positive': result.confidence_scores.positive,
                    'neutral': result.confidence_scores.neutral,
                    'negative': result.confidence_scores.negative
                },
                'sentences': [
                    {
                        'text': sentence.text,
                        'sentiment': sentence.sentiment,
                        'confidence_scores': {
                            'positive': sentence.confidence_scores.positive,
                            'neutral': sentence.confidence_scores.neutral,
                            'negative': sentence.confidence_scores.negative
                        }
                    } for sentence in result.sentences
                ]
            }
        except Exception as e:
            return {'error': str(e)}
    
    def extract_entities(self, text):
        """Extração de entidades nomeadas"""
        try:
            response = self.client.recognize_entities(documents=[text])
            result = response[0]
            
            return {
                'entities': [
                    {
                        'text': entity.text,
                        'category': entity.category,
                        'subcategory': entity.subcategory,
                        'confidence_score': entity.confidence_score,
                        'offset': entity.offset,
                        'length': entity.length
                    } for entity in result.entities
                ]
            }
        except Exception as e:
            return {'error': str(e)}
    
    def extract_key_phrases(self, text):
        """Extração de frases-chave"""
        try:
            response = self.client.extract_key_phrases(documents=[text])
            result = response[0]
            
            return {
                'key_phrases': result.key_phrases
            }
        except Exception as e:
            return {'error': str(e)}
    
    def detect_language(self, text):
        """Detecção de idioma"""
        try:
            response = self.client.detect_language(documents=[text])
            result = response[0]
            
            return {
                'primary_language': {
                    'name': result.primary_language.name,
                    'iso6391_name': result.primary_language.iso6391_name,
                    'confidence_score': result.primary_language.confidence_score
                }
            }
        except Exception as e:
            return {'error': str(e)}
    
    def complete_analysis(self, text):
        """Análise completa do texto"""
        print(f"Analisando texto: {text[:100]}...")
        
        results = {
            'original_text': text,
            'sentiment_analysis': self.analyze_sentiment(text),
            'entity_extraction': self.extract_entities(text),
            'key_phrases': self.extract_key_phrases(text),
            'language_detection': self.detect_language(text)
        }
        
        return results

def main():
    # Configuração (substitua pelos seus valores)
    ENDPOINT = "https://brazilsouth.api.cognitive.microsoft.com/"
    KEY = "YOUR_LANGUAGE_KEY_HERE"
    
    # Texto para análise
    sample_text = """
    Estou muito satisfeito com o atendimento da empresa Microsoft. 
    A equipe de João Silva em São Paulo foi excepcional e resolveu 
    meu problema rapidamente no dia 15 de dezembro de 2024.
    """
    
    # Inicializar analisador
    analyzer = LanguageAnalyzer(ENDPOINT, KEY)
    
    # Realizar análise completa
    results = analyzer.complete_analysis(sample_text)
    
    # Exibir resultados
    print(json.dumps(results, indent=2, ensure_ascii=False))
    
    # Salvar em arquivo
    with open('analysis_results.json', 'w', encoding='utf-8') as f:
        json.dump(results, f, indent=2, ensure_ascii=False)
    
    print("\nResultados salvos em 'analysis_results.json'")

if __name__ == "__main__":
    main()
```

### 2. Script de Conversão Speech-to-Text

```python
#!/usr/bin/env python3
"""
Azure Speech Studio - Conversão de Áudio para Texto
Converte arquivos de áudio em texto usando Speech SDK
"""

import azure.cognitiveservices.speech as speechsdk
import json
import time
from pathlib import Path

class SpeechToTextConverter:
    def __init__(self, subscription_key, region):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=subscription_key, 
            region=region
        )
        self.speech_config.speech_recognition_language = "pt-BR"
    
    def convert_file(self, audio_file_path):
        """Converte arquivo de áudio para texto"""
        try:
            # Configurar input de áudio
            audio_input = speechsdk.AudioConfig(filename=audio_file_path)
            
            # Criar reconhecedor
            speech_recognizer = speechsdk.SpeechRecognizer(
                speech_config=self.speech_config, 
                audio_config=audio_input
            )
            
            print(f"Convertendo arquivo: {audio_file_path}")
            
            # Realizar reconhecimento
            result = speech_recognizer.recognize_once_async().get()
            
            # Processar resultado
            if result.reason == speechsdk.ResultReason.RecognizedSpeech:
                return {
                    'success': True,
                    'text': result.text,
                    'reason': 'RecognizedSpeech',
                    'duration': result.duration.total_seconds() if result.duration else None
                }
            elif result.reason == speechsdk.ResultReason.NoMatch:
                return {
                    'success': False,
                    'error': 'Nenhuma fala detectada no áudio',
                    'reason': 'NoMatch'
                }
            elif result.reason == speechsdk.ResultReason.Canceled:
                cancellation_details = result.cancellation_details
                return {
                    'success': False,
                    'error': f"Operação cancelada: {cancellation_details.reason}",
                    'reason': 'Canceled',
                    'error_details': cancellation_details.error_details
                }
        
        except Exception as e:
            return {
                'success': False,
                'error': str(e),
                'reason': 'Exception'
            }
    
    def convert_from_microphone(self, duration_seconds=10):
        """Captura áudio do microfone e converte para texto"""
        try:
            # Configurar input de microfone
            audio_config = speechsdk.AudioConfig(use_default_microphone=True)
            
            # Criar reconhecedor
            speech_recognizer = speechsdk.SpeechRecognizer(
                speech_config=self.speech_config,
                audio_config=audio_config
            )
            
            print(f"Fale agora por {duration_seconds} segundos...")
            
            # Realizar reconhecimento
            result = speech_recognizer.recognize_once_async().get()
            
            if result.reason == speechsdk.ResultReason.RecognizedSpeech:
                return {
                    'success': True,
                    'text': result.text,
                    'confidence': getattr(result, 'confidence', None)
                }
            else:
                return {
                    'success': False,
                    'error': 'Não foi possível reconhecer a fala'
                }
        
        except Exception as e:
            return {
                'success': False,
                'error': str(e)
            }

def main():
    # Configuração (substitua pelos seus valores)
    SUBSCRIPTION_KEY = "YOUR_SPEECH_KEY_HERE"
    REGION = "brazilsouth"
    
    # Inicializar conversor
    converter = SpeechToTextConverter(SUBSCRIPTION_KEY, REGION)
    
    # Exemplo 1: Converter arquivo de áudio
    # audio_file = "path/to/your/audio/file.wav"
    # if Path(audio_file).exists():
    #     result = converter.convert_file(audio_file)
    #     print("Resultado da conversão:")
    #     print(json.dumps(result, indent=2, ensure_ascii=False))
    
    # Exemplo 2: Capturar do microfone
    print("Teste de captura do microfone:")
    mic_result = converter.convert_from_microphone(duration_seconds=5)
    print("Resultado do microfone:")
    print(json.dumps(mic_result, indent=2, ensure_ascii=False))

if __name__ == "__main__":
    main()
```

### 3. Script de Síntese de Voz (Text-to-Speech)

```python
#!/usr/bin/env python3
"""
Azure Speech Studio - Síntese de Voz
Converte texto em áudio usando Neural Voices
"""

import azure.cognitiveservices.speech as speechsdk
import json
from pathlib import Path

class TextToSpeechConverter:
    def __init__(self, subscription_key, region):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=subscription_key, 
            region=region
        )
        
        # Configurar voz neural brasileira
        self.speech_config.speech_synthesis_voice_name = "pt-BR-FranciscaNeural"
    
    def synthesize_to_file(self, text, output_file):
        """Converte texto para arquivo de áudio"""
        try:
            # Configurar output
            audio_config = speechsdk.audio.AudioOutputConfig(filename=output_file)
            
            # Criar sintetizador
            synthesizer = speechsdk.SpeechSynthesizer(
                speech_config=self.speech_config,
                audio_config=audio_config
            )
            
            print(f"Sintetizando texto para: {output_file}")
            
            # Realizar síntese
            result = synthesizer.speak_text_async(text).get()
            
            if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
                return {
                    'success': True,
                    'output_file': output_file,
                    'audio_length': len(result.audio_data),
                    'message': 'Síntese concluída com sucesso'
                }
            elif result.reason == speechsdk.ResultReason.Canceled:
                cancellation_details = result.cancellation_details
                return {
                    'success': False,
                    'error': f"Síntese cancelada: {cancellation_details.reason}",
                    'error_details': cancellation_details.error_details
                }
        
        except Exception as e:
            return {
                'success': False,
                'error': str(e)
            }
    
    def synthesize_with_ssml(self, ssml_text, output_file):
        """Converte SSML para arquivo de áudio"""
        try:
            audio_config = speechsdk.audio.AudioOutputConfig(filename=output_file)
            synthesizer = speechsdk.SpeechSynthesizer(
                speech_config=self.speech_config,
                audio_config=audio_config
            )
            
            print(f"Sintetizando SSML para: {output_file}")
            
            result = synthesizer.speak_ssml_async(ssml_text).get()
            
            if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
                return {
                    'success': True,
                    'output_file': output_file,
                    'audio_length': len(result.audio_data)
                }
            else:
                return {
                    'success': False,
                    'error': 'Falha na síntese SSML'
                }
        
        except Exception as e:
            return {
                'success': False,
                'error': str(e)
            }
    
    def list_available_voices(self):
        """Lista vozes disponíveis"""
        try:
            synthesizer = speechsdk.SpeechSynthesizer(speech_config=self.speech_config)
            result = synthesizer.get_voices_async().get()
            
            brazilian_voices = [
                {
                    'name': voice.name,
                    'display_name': voice.display_name,
                    'gender': voice.gender.name,
                    'locale': voice.locale
                }
                for voice in result.voices 
                if voice.locale.startswith('pt-BR')
            ]
            
            return {
                'success': True,
                'voices': brazilian_voices
            }
        
        except Exception as e:
            return {
                'success': False,
                'error': str(e)
            }

def main():
    # Configuração (substitua pelos seus valores)
    SUBSCRIPTION_KEY = "YOUR_SPEECH_KEY_HERE"
    REGION = "brazilsouth"
    
    # Inicializar conversor
    tts = TextToSpeechConverter(SUBSCRIPTION_KEY, REGION)
    
    # Exemplo 1: Listar vozes disponíveis
    print("Vozes brasileiras disponíveis:")
    voices_result = tts.list_available_voices()
    print(json.dumps(voices_result, indent=2, ensure_ascii=False))
    
    # Exemplo 2: Síntese simples
    simple_text = "Olá! Este é um teste de síntese de voz usando Azure Speech Services."
    result = tts.synthesize_to_file(simple_text, "output_simple.wav")
    print("\nResultado da síntese simples:")
    print(json.dumps(result, indent=2, ensure_ascii=False))
    
    # Exemplo 3: Síntese com SSML
    ssml_text = """
    <speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis" xml:lang="pt-BR">
        <voice name="pt-BR-FranciscaNeural">
            <prosody rate="0.9" pitch="+2Hz">
                Bem-vindos ao Azure Speech Studio!
                <break time="500ms"/>
                <emphasis level="strong">Este é um exemplo</emphasis> de síntese avançada
                usando <say-as interpret-as="spell-out">SSML</say-as>.
            </prosody>
        </voice>
    </speak>
    """
    
    ssml_result = tts.synthesize_with_ssml(ssml_text, "output_ssml.wav")
    print("\nResultado da síntese SSML:")
    print(json.dumps(ssml_result, indent=2, ensure_ascii=False))

if __name__ == "__main__":
    main()
```

## 🔧 Requirements.txt

```txt
azure-cognitiveservices-speech==1.32.1
azure-ai-textanalytics==5.3.0
azure-core==1.29.4
requests==2.31.0
python-dotenv==1.0.0
aiohttp==3.8.6
asyncio==3.4.3
```

## 📝 Configuração de Ambiente (.env)

```bash
# Azure Speech Services
SPEECH_SUBSCRIPTION_KEY=your_speech_key_here
SPEECH_REGION=brazilsouth
SPEECH_ENDPOINT=https://brazilsouth.tts.speech.microsoft.com/

# Azure Language Services  
LANGUAGE_SUBSCRIPTION_KEY=your_language_key_here
LANGUAGE_ENDPOINT=https://brazilsouth.api.cognitive.microsoft.com/

# Configurações opcionais
DEFAULT_LANGUAGE=pt-BR
OUTPUT_DIRECTORY=./outputs/
LOG_LEVEL=INFO
```

## 🚀 Como Usar

### 1. Instalação
```bash
pip install -r requirements.txt
```

### 2. Configuração
1. Copie o arquivo `.env` para o diretório do projeto
2. Substitua as chaves pelos valores reais do Azure
3. Configure as regiões apropriadas

### 3. Execução
```bash
# Análise de linguagem
python language_analyzer.py

# Conversão speech-to-text
python speech_to_text.py

# Síntese de voz
python text_to_speech.py
```

---

> 💡 **Nota**: Lembre-se de nunca compartilhar suas chaves de API em repositórios públicos. Use sempre variáveis de ambiente ou Azure Key Vault para produção.
