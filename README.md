# 🏢 CompanyDossier

> Base de dados colaborativa de 180+ empresas de tecnologia com informações estruturadas sobre stack, produtos, cultura, carreiras e dicas para entrevistas.

## Propósito

CompanyDossier centraliza informações sobre empresas tech para:
- 🤖 Ajudar IA a gerar recomendações e resumos
- 💼 Ajudar candidatos a se preparar para entrevistas  
- 📊 Mapear o stack e cultura de cada empresa
- 🌍 Conhecer empresas por região, stack e setor
- 🔗 Encontrar portais de vagas e oportunidades abertas

## Estrutura

```
.
├── companies/
│   ├── amazon/
│   │   └── profile.md
│   ├── nubank/
│   │   └── profile.md
│   ├── stripe/
│   │   └── profile.md
│   └── ... (180+ empresas)
├── sites-de-vagas.json        # 📋 Base de dados com 34+ plataformas de recrutamento
├── SITES-DE-VAGAS.md          # 📖 Guia completo de sites de vagas por categoria
├── CONTRIBUTING.md             # 🤝 Como adicionar novas empresas
└── README.md                   # 📄 Este arquivo
```

## Arquivos Especiais

### `sites-de-vagas.json`
Catalogação completa de **34+ plataformas de recrutamento**:
- Brasil (LinkedIn, Gupy, Indeed, InfoJobs, etc)
- Tech Especializado (Revelo, Coodesh, GeekHunter, etc)
- Internacional (We Work Remotely, Remote OK, Toptal, etc)
- Freelance e Estágio

### `SITES-DE-VAGAS.md`
Guia com descrições, URLs, custos e estratégias de busca por perfil de profissional.

## Conteúdo de cada Empresa

Cada `profile.md` contém:
- **Informações Gerais**: País, site, GitHub, LinkedIn
- **Carreiras & Vagas** ⭐: Links diretos para portais (Gupy, LinkedIn, carreiras)
- **Stack de Tecnologia**: Linguagens, frameworks, infraestrutura
- **Sobre a Empresa**: Descrição e contexto
- **Produto Principal**: O que a empresa oferece
- **Contexto & História**: Fundação e evolução
- **Cultura & Valores**: Ambiente e paixões
- **Dicas para Candidatos**: Como se preparar para entrevistas

## Como Usar

### Encontrar Vagas em uma Empresa

#### No Profile.md
Cada profile contém a seção **Carreiras & Vagas**:
```markdown
## Carreiras & Vagas

| Plataforma | Link |
|-----------|------|
| **Gupy** | https://amazon.gupy.io |
| **LinkedIn** | https://linkedin.com/company/amazon/jobs |
```

#### No sites-de-vagas.json
```json
{
  "jobBoards": [
    {
      "name": "Gupy",
      "url": "https://gupy.io",
      "focus": "Grandes empresas",
      "volume": "80K+ vagas/mês"
    }
  ]
}
```

### Consultar Empresas por Python

#### Buscar empresa
```python
from pathlib import Path

def load_company(name):
    path = Path(f"companies/{name}/profile.md")
    return path.read_text() if path.exists() else None

profile = load_company("amazon")
```

#### Listar todas as empresas
```python
from pathlib import Path

companies = [d.name for d in Path("companies").iterdir() if d.is_dir()]
print(f"Total: {len(companies)} empresas")
```

#### Buscar por stack
```python
import json
from pathlib import Path

with open("companies.json") as f:
    companies = json.load(f)["companies"]

python_companies = [c for c in companies if "Python" in c.get("stack", [])]
print(f"Empresas com Python: {len(python_companies)}")
```

### Consultar Sites de Vagas

```python
import json

with open("sites-de-vagas.json") as f:
    sites = json.load(f)

# Listar todos os sites
for site in sites["jobBoards"]:
    print(f"{site['name']}: {site['url']}")

# Filtrar por categoria
tech_sites = [s for s in sites["jobBoards"] if s["category"] == "brasil-tech"]
```

### Manualmente
1. Abra a pasta `companies/`
2. Encontre a empresa
3. Leia o arquivo `profile.md` e procure a seção **Carreiras & Vagas**
4. Consulte `SITES-DE-VAGAS.md` para descobrir novas plataformas

## 📊 Estatísticas

- **Total de Empresas**: 180+
- **Profiles Completos**: 195
- **Plataformas de Vagas**: 34+
- **Categorias**: Brasil, Tech, Internacional, Freelance, Estágio
- **Tamanho do Repositório**: ~4.3 MB

## 🤝 Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md) para saber como adicionar novas empresas.

## 📚 Referências

- [SITES-DE-VAGAS.md](SITES-DE-VAGAS.md) - Guia completo de plataformas de recrutamento
- [companies.json](companies.json) - Metadados estruturados de 180 empresas
- [sites-de-vagas.json](sites-de-vagas.json) - Metadados de 34+ plataformas de vagas

## 📄 Licença

MIT
