# gcp-artifact-registry-cicd
# 🚀 CI/CD Pipeline: GitHub Actions + Google Cloud Artifact Registry

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)

Este repositório contém uma esteira automatizada de **Integração Contínua (CI/CD)** para a construção e publicação de imagens Docker no **Google Cloud Artifact Registry** a cada `git push` efetuado na branch principal (`main`).

---

## 📌 Visão Geral da Arquitetura

A pipeline foi projetada para garantir **rastreabilidade, velocidade e automação total** do processo de publicação de artefatos containerizados.

```text
[ Desenvolvedor ] ──( git push )──> [ GitHub Repositório ]
                                           │
                                           ▼
                                  [ GitHub Actions ]
                                           │
                                 ┌─────────┴─────────┐
                                 │  Docker Buildx    │
                                 │  Metadata & Tags  │
                                 │  Login & Auth     │
                                 └─────────┬─────────┘
                                           │
                                           ▼
                       [ Google Cloud Artifact Registry ]
                        └── <região>-docker.pkg.dev/...
```

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem & Framework:** Python 3.12 + Flask 3.0.3
- **Containerização:** Docker (Buildx / OCI)
- **CI/CD Orchestration:** GitHub Actions
- **Cloud Provider:** Google Cloud Platform (Artifact Registry)

---

## 📂 Estrutura do Projeto

```text
.
├── .github/
│   └── workflows/
│       └── publish.yml         # Workflow de automação do CI/CD
├── app.py                      # Aplicação Flask com endpoints / e /health
├── Dockerfile                  # Receita de build da imagem OCI/Docker
├── .dockerignore               # Arquivos ignorados no contexto de build
├── requirements.txt            # Dependências Python
└── README.md                   # Documentação do projeto
```

---

## ⚡ Como Funciona a Pipeline (`publish.yml`)

O workflow é disparado automaticamente a cada `push` na branch `main`. Ele executa as seguintes etapas:

1. **Checkout do Código:** Baixa a versão mais recente do repositório no runner `ubuntu-latest`.
2. **Definição de Endereço:** Monta o caminho dinâmico da imagem OCI no formato `REGISTRY/PROJECT_ID/REPOSITORY/IMAGE_NAME`.
3. **Configuração do Docker Buildx:** Habilita o construtor estendido do Docker para suporte a cache e tags eficientes.
4. **Geração de Metadados:** Gera tags automáticas como `latest` e o **Git SHA curto** (ex: `a1b2c3d`) para rastreabilidade de commits.
5. **Validação de Configurações e Credenciais:** Verifica se as `Variables` e o `Secret` obrigatórios estão configurados antes de prosseguir.
6. **Autenticação no Registry:** Autentica no Google Cloud Artifact Registry via `docker/login-action` usando `_json_key` e a chave JSON da Service Account (`GCP_SA_KEY`).
7. **Build & Push:** Compila a imagem Docker e envia o artefato para o Google Cloud Artifact Registry.
8. **Resumo da Execução:** Escreve no `GITHUB_STEP_SUMMARY` o endereço completo da imagem e o **Digest SHA256** imutável gerado.

---

## ☁️ Pré-requisitos no Google Cloud

Antes de executar a pipeline, certifique-se de configurar no seu projeto GCP:

1. **Ativar a API do Artifact Registry** (`artifactregistry.googleapis.com`).
2. **Criar um repositório Docker** no Artifact Registry na região desejada (ex.: `southamerica-east1`).
3. **Criar uma Service Account** dedicada ao CI/CD com o princípio do menor privilégio, atribuindo o papel **Artifact Registry Writer** (`roles/artifactregistry.writer`), e gerar a chave JSON correspondente.

> **Boa prática de segurança:** Em ambientes produtivos, considere migrar a autenticação por chave JSON estática para **Workload Identity Federation (WIF)**, eliminando a necessidade de armazenar chaves de Service Account no GitHub.

---

## 🔒 Configuração de Segredos (GitHub Secrets)

Para garantir a segurança das credenciais, cadastre o seguinte segredo em **Settings > Secrets and variables > Actions > Repository secrets**:

| Nome do Secret | Descrição |
| :--- | :--- |
| `GCP_SA_KEY` | Conteúdo JSON da chave da Service Account do Google Cloud com permissão `roles/artifactregistry.writer` |

---

## 🧩 Configuração de Variáveis (GitHub Variables)

Para evitar hardcode de informações de infraestrutura no código do workflow, configure as seguintes variáveis públicas em **Settings > Secrets and variables > Actions > Variables**:

| Nome da Variável | Valor de Exemplo | Descrição |
| :--- | :--- | :--- |
| `GCP_REGISTRY_ENDPOINT` | `southamerica-east1-docker.pkg.dev` | Endpoint regional do Google Cloud Artifact Registry |
| `GCP_PROJECT_ID` | `meu-projeto-gcp` | ID do projeto no Google Cloud |
| `GCP_REPOSITORY` | `meu-repositorio-docker` | Nome do repositório Docker no Artifact Registry |

---

## 🧪 Executando a Aplicação Localmente

Antes de enviar alterações para a esteira, você pode testar e validar o container na sua máquina local:

### 1. Construir a Imagem
```bash
docker build -t cicd-pipeline:1.0.0 .
```

### 2. Executar o Contêiner
```bash
docker run -d -p 5000:5000 --name app-local cicd-pipeline:1.0.0
```

### 3. Validar Endpoints
- **Aplicação:** `http://localhost:5000/`
- **Healthcheck:** `http://localhost:5000/health`

---

## 🏷️ Estratégia de Tags e Rastreabilidade

- **`latest`:** Aponta sempre para a versão mais recente publicada na branch principal.
- **`<sha-curto>`:** Identificador único do commit (ex: `e4f5a6b`), permitindo rastrear exatamente qual código gerou cada imagem.
- **`Digest (SHA256)`:** Assinatura digital imutável da imagem gerada no registry para auditoria de produção.

---

## 👨‍💻 Autor

Desenvolvido como parte do laboratório de **Integração Contínua com GitHub Actions e Google Cloud Artifact Registry**.
