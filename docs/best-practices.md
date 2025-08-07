# Melhores Práticas - Azure Speech e Language Studio

## 🎯 Visão Geral

Este documento compila as melhores práticas para maximizar o valor e eficiência ao trabalhar com Azure Speech Studio e Language Studio, baseado em experiências práticas e recomendações oficiais da Microsoft.

## 🎤 Speech Studio - Melhores Práticas

### 📊 Qualidade de Áudio

#### Gravação Ideal
```bash
# Especificações Recomendadas:
- Formato: WAV (sem compressão)
- Taxa de Amostragem: 16kHz (mínimo) | 44.1kHz (ideal)
- Bits: 16-bit ou superior
- Canais: Mono (mais eficiente) | Estéreo (quando necessário)
- Duração: < 60 segundos por chamada (melhor performance)
```

#### Ambiente de Gravação
- **Redução de Ruído**: Use ambientes silenciosos
- **Distância do Microfone**: 15-20cm da fonte
- **Posicionamento**: Evite obstruções físicas
- **Qualidade do Microfone**: Investir em equipamento adequado

### 🔧 Configurações Otimizadas

#### Speech to Text
```json
{
  "config": {
    "language": "pt-BR",
    "profanityFilter": "Masked",
    "punctuation": "DictatedAndAutomatic",
    "diarization": {
      "enabled": true,
      "minSpeakers": 1,
      "maxSpeakers": 10
    },
    "wordLevelTimestamps": true
  }
}
```

#### Text to Speech
```xml
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis" xml:lang="pt-BR">
    <voice name="pt-BR-FranciscaNeural">
        <prosody rate="0.9" pitch="+2Hz">
            <emphasis level="moderate">Texto importante</emphasis>
            <break time="500ms"/>
            Continuação natural.
        </prosody>
    </voice>
</speak>
```

### 📈 Performance e Escalabilidade

#### Estratégias de Batching
- **Agrupamento Inteligente**: 5-10 arquivos por batch
- **Tamanho Otimizado**: < 25MB por batch
- **Processamento Assíncrono**: Para grandes volumes
- **Retry Logic**: Implementar tentativas automáticas

#### Caching Eficiente
```python
# Exemplo de implementação
import hashlib
import pickle
from functools import lru_cache

class SpeechCache:
    def __init__(self, max_size=1000):
        self.cache = {}
        self.max_size = max_size
    
    def get_cache_key(self, audio_data):
        return hashlib.md5(audio_data).hexdigest()
    
    def get(self, audio_data):
        key = self.get_cache_key(audio_data)
        return self.cache.get(key)
    
    def set(self, audio_data, result):
        if len(self.cache) >= self.max_size:
            # Remove oldest entry
            oldest_key = next(iter(self.cache))
            del self.cache[oldest_key]
        
        key = self.get_cache_key(audio_data)
        self.cache[key] = result
```

## 📝 Language Studio - Melhores Práticas

### 🔍 Preparação de Dados

#### Limpeza de Texto
```python
import re
import unicodedata

def clean_text(text):
    # Normalizar Unicode
    text = unicodedata.normalize('NFKD', text)
    
    # Remover caracteres de controle
    text = re.sub(r'[\x00-\x1f\x7f-\x9f]', '', text)
    
    # Normalizar espaços
    text = re.sub(r'\s+', ' ', text).strip()
    
    # Remover URLs (opcional)
    text = re.sub(r'http[s]?://(?:[a-zA-Z]|[0-9]|[$-_@.&+]|[!*\\(\\),]|(?:%[0-9a-fA-F][0-9a-fA-F]))+', '', text)
    
    return text

# Validação de tamanho
def validate_text_length(text, max_chars=5120):
    if len(text) > max_chars:
        return text[:max_chars]
    return text
```

#### Segmentação Inteligente
```python
def smart_split_text(text, max_length=5000):
    """
    Divide texto mantendo contexto semântico
    """
    if len(text) <= max_length:
        return [text]
    
    # Pontos de divisão preferenciais
    split_points = ['. ', '! ', '? ', '\n\n', '\n']
    
    chunks = []
    current_text = text
    
    while len(current_text) > max_length:
        best_split = -1
        
        # Encontrar melhor ponto de divisão
        for point in split_points:
            last_occurrence = current_text.rfind(point, 0, max_length)
            if last_occurrence > best_split:
                best_split = last_occurrence + len(point)
        
        if best_split == -1:
            # Divisão forçada se não encontrar ponto ideal
            best_split = max_length
        
        chunks.append(current_text[:best_split].strip())
        current_text = current_text[best_split:].strip()
    
    if current_text:
        chunks.append(current_text)
    
    return chunks
```

### 🎯 Otimização de Modelos

#### Configuração para Análise de Sentimentos
```json
{
  "opinionMining": true,
  "stringIndexType": "Utf16CodeUnit",
  "documents": [
    {
      "id": "1",
      "language": "pt",
      "text": "O produto é bom, mas o atendimento foi péssimo."
    }
  ]
}
```

#### Extração de Entidades Customizadas
```python
# Configuração de treinamento
training_config = {
    "trainingConfigVersion": "2022-05-01",
    "evaluationOptions": {
        "kind": "percentage",
        "trainingSplitPercentage": 80,
        "testingSplitPercentage": 20
    },
    "modelExpirationDate": "2024-12-31T23:59:59Z"
}
```

## 🔄 Integração e Automação

### 📡 Pipeline de Processamento

#### Arquitetura Recomendada
```python
from azure.servicebus import ServiceBusClient, ServiceBusMessage
from azure.storage.blob import BlobServiceClient
import asyncio

class MediaProcessingPipeline:
    def __init__(self):
        self.speech_client = None
        self.language_client = None
        self.servicebus_client = None
        self.blob_client = None
    
    async def process_audio_file(self, blob_url):
        """
        Pipeline completo de processamento
        """
        # 1. Download do arquivo
        audio_data = await self.download_from_blob(blob_url)
        
        # 2. Conversão Speech-to-Text
        transcript = await self.speech_to_text(audio_data)
        
        # 3. Análise de linguagem
        analysis = await self.analyze_language(transcript)
        
        # 4. Armazenamento de resultados
        await self.store_results(analysis)
        
        return analysis
    
    async def analyze_language(self, text):
        """
        Análise completa de linguagem
        """
        tasks = [
            self.analyze_sentiment(text),
            self.extract_entities(text),
            self.extract_key_phrases(text),
            self.detect_language(text)
        ]
        
        results = await asyncio.gather(*tasks)
        
        return {
            'sentiment': results[0],
            'entities': results[1],
            'key_phrases': results[2],
            'language': results[3]
        }
```

### 🔄 Error Handling e Retry Logic

```python
import time
import random
from functools import wraps

def retry_with_backoff(max_retries=3, base_delay=1, max_delay=60):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise e
                    
                    # Exponential backoff with jitter
                    delay = min(base_delay * (2 ** attempt) + random.uniform(0, 1), max_delay)
                    await asyncio.sleep(delay)
            
        return wrapper
    return decorator

@retry_with_backoff(max_retries=3)
async def call_speech_api(audio_data):
    # Implementação da chamada API
    pass
```

## 🔐 Segurança e Compliance

### 🛡️ Proteção de Dados Sensíveis

#### PII Detection e Masking
```python
def mask_pii_entities(text, entities):
    """
    Mascarar entidades PII identificadas
    """
    masked_text = text
    
    # Ordenar entidades por posição (reversa para não afetar índices)
    sorted_entities = sorted(entities, key=lambda x: x['offset'], reverse=True)
    
    for entity in sorted_entities:
        if entity['category'] in ['Person', 'PhoneNumber', 'Email', 'CreditCardNumber']:
            start = entity['offset']
            end = start + entity['length']
            mask = '*' * entity['length']
            masked_text = masked_text[:start] + mask + masked_text[end:]
    
    return masked_text

# Exemplo de uso
entities = [
    {'category': 'Person', 'offset': 0, 'length': 12, 'text': 'João da Silva'},
    {'category': 'PhoneNumber', 'offset': 25, 'length': 14, 'text': '(11) 99999-9999'}
]

original_text = "João da Silva ligou no (11) 99999-9999 para reclamar."
masked_text = mask_pii_entities(original_text, entities)
# Resultado: "************ ligou no ************** para reclamar."
```

### 🔑 Gerenciamento de Chaves

```python
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential

class SecureConfigManager:
    def __init__(self, vault_url):
        credential = DefaultAzureCredential()
        self.client = SecretClient(vault_url=vault_url, credential=credential)
        self._cache = {}
    
    def get_speech_key(self):
        if 'speech_key' not in self._cache:
            self._cache['speech_key'] = self.client.get_secret("speech-service-key").value
        return self._cache['speech_key']
    
    def get_language_key(self):
        if 'language_key' not in self._cache:
            self._cache['language_key'] = self.client.get_secret("language-service-key").value
        return self._cache['language_key']
```

## 📊 Monitoramento e Observabilidade

### 📈 Métricas Customizadas

```python
from azure.monitor.opentelemetry import configure_azure_monitor
from opentelemetry import trace, metrics
import time

# Configurar telemetria
configure_azure_monitor()

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)

# Métricas customizadas
request_duration = meter.create_histogram(
    name="speech_request_duration",
    description="Duration of speech API requests",
    unit="ms"
)

success_counter = meter.create_counter(
    name="speech_requests_success",
    description="Number of successful speech requests"
)

error_counter = meter.create_counter(
    name="speech_requests_error", 
    description="Number of failed speech requests"
)

def monitor_speech_request(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start_time = time.time()
        
        with tracer.start_as_current_span("speech_request") as span:
            try:
                result = await func(*args, **kwargs)
                success_counter.add(1)
                span.set_attribute("success", True)
                return result
            except Exception as e:
                error_counter.add(1)
                span.set_attribute("success", False)
                span.set_attribute("error", str(e))
                raise
            finally:
                duration = (time.time() - start_time) * 1000
                request_duration.record(duration)
                span.set_attribute("duration_ms", duration)
    
    return wrapper
```

## 💰 Otimização de Custos

### 📊 Análise de Uso

```python
class CostOptimizer:
    def __init__(self):
        self.usage_stats = {}
    
    def track_usage(self, service, operation, cost):
        key = f"{service}_{operation}"
        if key not in self.usage_stats:
            self.usage_stats[key] = {
                'calls': 0,
                'total_cost': 0.0,
                'avg_cost': 0.0
            }
        
        stats = self.usage_stats[key]
        stats['calls'] += 1
        stats['total_cost'] += cost
        stats['avg_cost'] = stats['total_cost'] / stats['calls']
    
    def get_recommendations(self):
        recommendations = []
        
        for key, stats in self.usage_stats.items():
            if stats['avg_cost'] > 0.01:  # Threshold para análise
                recommendations.append({
                    'service': key,
                    'suggestion': 'Considere implementar cache',
                    'potential_savings': stats['total_cost'] * 0.3
                })
        
        return recommendations
```

### 🎯 Estratégias de Economia

1. **Caching Inteligente**
   - Cache de resultados por hash do conteúdo
   - TTL baseado no tipo de conteúdo
   - Invalidação seletiva

2. **Batch Processing**
   - Agrupar requisições similares
   - Processamento em horários de menor custo
   - Compressão de dados quando possível

3. **Tier Management**
   - Monitoramento automático de usage
   - Alertas de limite de consumo
   - Upgrade/downgrade automático quando apropriado

## 🚀 Performance Tuning

### ⚡ Otimizações de Latência

```python
import asyncio
import aiohttp
from concurrent.futures import ThreadPoolExecutor

class PerformanceOptimizer:
    def __init__(self, max_concurrent=10):
        self.semaphore = asyncio.Semaphore(max_concurrent)
        self.session = None
        self.executor = ThreadPoolExecutor(max_workers=5)
    
    async def __aenter__(self):
        self.session = aiohttp.ClientSession(
            timeout=aiohttp.ClientTimeout(total=30),
            connector=aiohttp.TCPConnector(limit=100, limit_per_host=20)
        )
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.session.close()
        self.executor.shutdown(wait=True)
    
    async def parallel_process(self, tasks):
        async def bounded_task(task):
            async with self.semaphore:
                return await task
        
        bounded_tasks = [bounded_task(task) for task in tasks]
        results = await asyncio.gather(*bounded_tasks, return_exceptions=True)
        
        return results
```

---

> 💡 **Lembre-se**: Essas práticas devem ser adaptadas às necessidades específicas do seu projeto. Sempre teste em ambiente de desenvolvimento antes de implementar em produção.
