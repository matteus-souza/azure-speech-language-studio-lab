# 🚀 Guia de Inicialização do Repositório

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter:
- [ ] Conta no GitHub
- [ ] Git instalado localmente
- [ ] VS Code (opcional, mas recomendado)
- [ ] Conta Azure (gratuita disponível)

## 🛠️ Configuração Inicial

### 1. Inicializar Repositório Local
```bash
# Navegar para o diretório do projeto
cd "c:\Users\matte\Desktop\Azure Speech Studio e Language Studio"

# Inicializar Git
git init

# Adicionar arquivos
git add .

# Primeiro commit
git commit -m "feat: estrutura inicial do repositório Azure Speech e Language Studio"
```

### 2. Configurar .gitignore
Crie um arquivo `.gitignore` para excluir arquivos desnecessários:

```gitignore
# Azure Keys e Secrets
*.key
.env
secrets/
config/local.json

# Audio Files (muito grandes para Git)
*.wav
*.mp3
*.mp4
*.avi
*.mov
examples/speech-samples/*.wav
examples/speech-samples/*.mp3

# Screenshots grandes
assets/screenshots/*.png
assets/screenshots/*.jpg

# Logs
logs/
*.log
debug.log

# Dependências Python
venv/
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
pip-log.txt
pip-delete-this-directory.txt

# Dependências Node.js (se usar)
node_modules/
npm-debug.log*

# Arquivos temporários
temp/
tmp/
*.tmp
*.temp

# Resultados de testes privados
results/private/
results/sensitive/

# Backup files
*.bak
*.backup
*~

# OS specific
.DS_Store
Thumbs.db
desktop.ini

# IDE
.vscode/settings.json
.idea/
*.swp
*.swo

# Output directories
outputs/
generated/
builds/
```

### 3. Criar Repositório no GitHub

#### Via Interface Web:
1. Acesse [github.com](https://github.com)
2. Clique em "New repository"
3. Nome: `azure-speech-language-studio-lab`
4. Descrição: `Laboratório prático com Azure Speech Studio e Language Studio - Desafio DIO`
5. Marque como "Public"
6. **NÃO** inicialize com README (já temos um)
7. Clique "Create repository"

#### Via GitHub CLI (alternativa):
```bash
# Instalar GitHub CLI se não tiver
# https://cli.github.com/

# Criar repositório
gh repo create azure-speech-language-studio-lab --public --description "Laboratório prático com Azure Speech Studio e Language Studio - Desafio DIO"
```

### 4. Conectar Local com Remoto
```bash
# Adicionar origin remoto
git remote add origin https://github.com/SEU_USUARIO/azure-speech-language-studio-lab.git

# Verificar configuração
git remote -v

# Push inicial
git branch -M main
git push -u origin main
```

## 📝 Estrutura Final do Repositório

Após a configuração, sua estrutura deve estar assim:

```
📦 azure-speech-language-studio-lab/
├── 📄 README.md                          # ✅ Criado
├── 📄 LICENSE                            # ✅ Criado  
├── 📄 .gitignore                         # ⚠️ Criar
├── 📁 docs/                              # ✅ Criado
│   ├── 📄 speech-studio-guide.md         # ✅ Criado
│   ├── 📄 language-studio-guide.md       # ✅ Criado
│   └── 📄 best-practices.md              # ✅ Criado
├── 📁 examples/                          # ✅ Criado
│   ├── 📁 speech-samples/                # ✅ Criado
│   │   └── 📄 README.md                  # ✅ Criado
│   ├── 📁 text-samples/                  # ✅ Criado
│   │   └── 📄 sample-texts.md            # ✅ Criado
│   └── 📁 scripts/                       # ✅ Criado
│       └── 📄 automation-scripts.md      # ✅ Criado
├── 📁 results/                           # ✅ Criado
│   ├── 📄 speech-analysis-results.md     # ✅ Criado
│   └── 📄 language-analysis-results.md   # ✅ Criado
└── 📁 assets/                            # ✅ Criado
    ├── 📁 screenshots/                   # ✅ Criado
    │   └── 📄 README.md                  # ✅ Criado
    └── 📁 diagrams/                      # ✅ Criado
        └── 📄 README.md                  # ✅ Criado
```

## 🔧 Próximos Passos

### 1. Completar Documentação
- [ ] Adicionar screenshots reais das interfaces
- [ ] Criar diagramas explicativos
- [ ] Documentar experimentos práticos
- [ ] Adicionar código funcional

### 2. Configurar Azure
- [ ] Criar conta Azure (se não tiver)
- [ ] Configurar Speech Service
- [ ] Configurar Language Service
- [ ] Testar APIs

### 3. Realizar Experimentos
- [ ] Gravar amostras de áudio
- [ ] Testar Speech-to-Text
- [ ] Testar Text-to-Speech
- [ ] Analisar textos no Language Studio
- [ ] Documentar resultados

### 4. Melhorar Repositório
- [ ] Adicionar badges ao README
- [ ] Criar GitHub Actions (CI/CD)
- [ ] Adicionar contributing guidelines
- [ ] Configurar GitHub Pages (opcional)

## 🎯 Comandos Git Essenciais

### Workflow Básico:
```bash
# Verificar status
git status

# Adicionar arquivos modificados
git add .

# Commit com mensagem descritiva
git commit -m "docs: adicionar resultados dos experimentos com Speech Studio"

# Push para GitHub
git push origin main

# Pull das mudanças remotas
git pull origin main
```

### Branches para Organização:
```bash
# Criar branch para experimentos
git checkout -b experimentos-speech

# Trabalhar nos experimentos...
git add .
git commit -m "feat: adicionar experimentos com múltiplos falantes"

# Voltar para main e fazer merge
git checkout main
git merge experimentos-speech

# Deletar branch se não precisar mais
git branch -d experimentos-speech
```

## 📊 Badges Sugeridos para o README

Adicione estes badges ao topo do README.md:

```markdown
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Speech Services](https://img.shields.io/badge/Speech%20Services-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Language Services](https://img.shields.io/badge/Language%20Services-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![DIO](https://img.shields.io/badge/DIO-Challenge-orange?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/SEU_USUARIO/azure-speech-language-studio-lab?style=for-the-badge)
```

## 🌟 Dicas para Destaque

### 1. README Atrativo:
- Use emojis consistentemente
- Adicione screenshots
- Mantenha estrutura clara
- Inclua exemplos de código

### 2. Documentação Completa:
- Documente cada experimento
- Inclua resultados reais
- Adicione insights pessoais
- Compare diferentes cenários

### 3. Código Funcional:
- Scripts Python funcionais
- Exemplos práticos
- Configurações comentadas
- Error handling adequado

## 🎉 Finalização

Quando estiver satisfeito com o repositório:

1. **Revisar tudo**: Verifique links, código, documentação
2. **Testar**: Execute scripts, verifique exemplos
3. **Compartilhar**: Adicione link no portfólio da DIO
4. **Promover**: Share nas redes sociais com hashtags relevantes

### Hashtags Sugeridas:
```
#Azure #SpeechStudio #LanguageStudio #DIO #MachineLearning 
#AI #CognitiveServices #Microsoft #TechChallenge #PortfolioTech
```

---

> 🎯 **Objetivo**: Criar um repositório que demonstre claramente sua compreensão e aplicação prática dos conceitos de Azure Speech e Language Studios, servindo como uma referência valiosa para futuros projetos e recrutadores.
