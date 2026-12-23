# 🤝 Como Adicionar uma Empresa

## Padrão

Cada empresa tem:
- Pasta: `companies/[nome-lowercase]/`
- Arquivo: `profile.md` com as informações

## Estrutura do Profile.md

```markdown
# [Nome da Empresa]

## Informações Gerais

| Campo | Valor |
|-------|-------|
| **País** | [ex: Brasil, Estados Unidos] |
| **Localização** | [ex: São Paulo, São Paulo, BR] |
| **Site** | [https://www.example.com](https://www.example.com) |
| **GitHub** | [https://github.com/example](https://github.com/example) |
| **LinkedIn** | [empresa/example](https://linkedin.com/company/example) |

## Carreiras & Vagas

| Plataforma | URL |
|-----------|-----|
| **Portal Oficial** | [https://careers.example.com](https://careers.example.com) |
| **Gupy** | [empresa.gupy.io](https://empresa.gupy.io) |
| **LinkedIn** | [Vagas em company](https://linkedin.com/jobs/search/?company=company) |
| **Vagas.com.br** | [company no Vagas.com.br](https://www.vagas.com.br) |

## Stack de Tecnologia

- **Linguagens:** [Python, JavaScript, Java, etc]
- **Frameworks:** [React, Django, etc]
- **Infraestrutura:** [AWS, Kubernetes, Docker, etc]
- **Banco de Dados:** [PostgreSQL, MongoDB, etc]

## Sobre a Empresa

[2-3 parágrafos descrevendo o que a empresa faz]

## Produto Principal

[Descrever o produto/serviço principal]

## Contexto & História

[História breve da empresa, marcos importantes]

## Cultura & Valores

[Descrição de cultura, ambiente de trabalho]

## Dicas para Candidatos

[Processo de entrevista, como se preparar]
```

## Como Adicionar

### 1. Criar a pasta
```bash
mkdir -p companies/nome-da-empresa
```

### 2. Criar o arquivo
```bash
touch companies/nome-da-empresa/profile.md
```

### 3. Preencher com as informações
Edite o arquivo seguindo o padrão acima.

### 4. Fazer commit
```bash
git add companies/nome-da-empresa/profile.md
git commit -m "Add: Profile for [Company Name]"
git push
```

## Checklist

- [ ] Pasta em lowercase: `companies/nome-empresa/`
- [ ] Arquivo nomeado `profile.md`
- [ ] Todas as seções preenchidas
- [ ] Links verificados
- [ ] Sem erros de Markdown
- [ ] Escrita clara e profissional
