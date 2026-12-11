# 🏢 CompanyDossier

> Base de dados colaborativa de empresas de tecnologia com informações estruturadas sobre stack, produtos, cultura e dicas para entrevistas.

## Propósito

CompanyDossier centraliza informações sobre empresas tech para:
- 🤖 Ajudar IA a gerar recomendações e resumos
- 💼 Ajudar candidatos a se preparar para entrevistas  
- 📊 Mapear o stack e cultura de cada empresa
- 🌍 Conhecer empresas por região, stack e setor

## Estrutura

```
companies/
├── amazon/
│   └── profile.md
├── nubank/
│   └── profile.md
├── stripe/
│   └── profile.md
└── ... (100+ empresas)
```

Cada empresa tem um arquivo `profile.md` com:
- Informações gerais (país, site, GitHub, LinkedIn)
- Stack de tecnologia
- Descrição do produto
- Cultura e valores
- Dicas para candidatos

## Como Usar

### Com Python
```python
from pathlib import Path

def load_company(name):
    path = Path(f"companies/{name}/profile.md")
    return path.read_text() if path.exists() else None

profile = load_company("amazon")
```

### Manualmente
1. Abra a pasta `companies/`
2. Encontre a empresa
3. Leia o arquivo `profile.md`

## 📄 Licença

MIT
