<html><head></head><body><h1>🚀 Instalação</h1>
<p>Guia completo para instalar o Athena Pay.</p>
<hr>
<h2>Pré-requisitos</h2>

Software | Versão | Obrigatório
-- | -- | --
Python | 3.11+ | ✅
Node.js | 18+ | ✅
Docker | 24+ | ✅
Docker Compose | 2.0+ | ✅
Git | 2.0+ | ✅
PostgreSQL | 15+ | ⚠️ (incluso no Docker)
Redis | 7+ | ⚠️ (incluso no Docker)


<h3>Subir Homologação</h3>
<pre><code class="language-bash">cp envs/hml/.env.hml .env
docker-compose -f docker-compose.hml.yml up -d --build
</code></pre>
<hr>
<h2>Estrutura de Diretórios</h2>
<pre><code>athena-pay/
├── apps/
│   ├── web-client/          # Frontend cliente (React)
│   ├── admin-web/           # Frontend admin (React)
│   └── mobile/              # App mobile (Expo/React Native)
├── services/
│   ├── accounts-service/    # Contas e saldos
│   ├── pix-service/         # PIX
│   ├── cards-service/       # Cartões
│   ├── payments-service/    # Pagamentos
│   ├── kyc-service/         # KYC
│   ├── compliance-service/  # Compliance
│   ├── audit-service/       # Auditoria
│   └── ... (23 serviços)
├── infra/
│   ├── k8s/                 # Kubernetes manifests
│   ├── keycloak/            # Tema e config
│   └── nginx/               # Nginx config
├── docs/
│   ├── api/                 # OpenAPI specs
│   └── architecture/        # Diagramas
├── .env.example
├── docker-compose.yml
├── docker-compose.dev.yml
└── docker-compose.hml.yml
</code></pre>
<hr>
<h2>Próximos Passos</h2>
<ul>
<li>[[Configuração|Configuration]] - Configurar variáveis de ambiente</li>
<li>[[Arquitetura|Architecture-Overview]] - Entender a estrutura</li>
<li>[[API|API-Documentation]] - Explorar os endpoints</li>
</ul>
<hr>
<h2>Problemas Comuns</h2>
<h3>Porta já em uso</h3>
<pre><code class="language-bash"># Verificar processo usando a porta
lsof -i :8080

# Matar processo
kill -9 &lt;PID&gt;
</code></pre>
<h3>Docker sem permissão</h3>
<pre><code class="language-bash">sudo usermod -aG docker $USER
# Faça logout e login novamente
</code></pre>
<h3>Keycloak não inicia</h3>
<p>Aguarde 1-2 minutos. O Keycloak demora para inicializar.</p>
<pre><code class="language-bash"># Verificar logs
docker-compose logs keycloak
</code></pre>
<hr>
<p><em>Precisa de ajuda?</em> Abra uma <a href="https://github.com/Jeffersonpl/athena-pay/discussions">Discussion</a></p></body></html># 🚀 Instalação

Guia completo para instalar o Athena Pay.

---

## Pré-requisitos

| Software | Versão | Obrigatório |
|----------|--------|-------------|
| Python | 3.11+ | ✅ |
| Node.js | 18+ | ✅ |
| Docker | 24+ | ✅ |
| Docker Compose | 2.0+ | ✅ |
| Git | 2.0+ | ✅ |
| PostgreSQL | 15+ | ⚠️ (incluso no Docker) |
| Redis | 7+ | ⚠️ (incluso no Docker) |

---

## Método 1: Docker Compose (Recomendado)

### 1. Clone o repositório

```bash
git clone https://github.com/Jeffersonpl/athena-pay.git
cd athena-pay
```

### 2. Configure o ambiente

```bash
cp .env.example .env
```

Edite o `.env` se necessário.

### 3. Suba os serviços

```bash
# Ambiente de desenvolvimento
docker-compose -f docker-compose.dev.yml up -d --build
```

### 4. Verifique os serviços

```bash
docker-compose ps
```

### 5. Acesse

| Serviço | URL |
|---------|-----|
| Web Client | http://localhost:5174 |
| Admin Panel | http://localhost:5173 |
| API Gateway | http://localhost:8080 |
| API Docs | http://localhost:8080/docs |
| Keycloak | http://localhost:8081 |

---

## Método 2: Instalação Manual

### Backend (cada microserviço)

```bash
cd services/accounts-service

# Criar ambiente virtual
python -m venv venv

# Ativar (Linux/Mac)
source venv/bin/activate

# Ativar (Windows)
venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt

# Rodar
uvicorn app.main:app --reload --port 8001
```

### Frontend

```bash
cd apps/web-client

# Instalar dependências
npm install

# Rodar em desenvolvimento
npm run dev
```

---

## Ambientes

| Arquivo | Ambiente | Uso |
|---------|----------|-----|
| docker-compose.dev.yml | Desenvolvimento | Local, hot reload |
| docker-compose.hml.yml | Homologação | Testes, KYC obrigatório |
| infra/k8s/ | Produção | Kubernetes |

### Subir Homologação

```bash
cp envs/hml/.env.hml .env
docker-compose -f docker-compose.hml.yml up -d --build
```

---

## Estrutura de Diretórios

```
athena-pay/
├── apps/
│   ├── web-client/          # Frontend cliente (React)
│   ├── admin-web/           # Frontend admin (React)
│   └── mobile/              # App mobile (Expo/React Native)
├── services/
│   ├── accounts-service/    # Contas e saldos
│   ├── pix-service/         # PIX
│   ├── cards-service/       # Cartões
│   ├── payments-service/    # Pagamentos
│   ├── kyc-service/         # KYC
│   ├── compliance-service/  # Compliance
│   ├── audit-service/       # Auditoria
│   └── ... (23 serviços)
├── infra/
│   ├── k8s/                 # Kubernetes manifests
│   ├── keycloak/            # Tema e config
│   └── nginx/               # Nginx config
├── docs/
│   ├── api/                 # OpenAPI specs
│   └── architecture/        # Diagramas
├── .env.example
├── docker-compose.yml
├── docker-compose.dev.yml
└── docker-compose.hml.yml
```

---

## Próximos Passos

- [[Configuração|Configuration]] - Configurar variáveis de ambiente
- [[Arquitetura|Architecture-Overview]] - Entender a estrutura
- [[API|API-Documentation]] - Explorar os endpoints

---

## Problemas Comuns

### Porta já em uso

```bash
# Verificar processo usando a porta
lsof -i :8080

# Matar processo
kill -9 <PID>
```

### Docker sem permissão

```bash
sudo usermod -aG docker $USER
# Faça logout e login novamente
```

### Keycloak não inicia

Aguarde 1-2 minutos. O Keycloak demora para inicializar.

```bash
# Verificar logs
docker-compose logs keycloak
```

---

*Precisa de ajuda?* Abra uma [[Discussion](https://github.com/Jeffersonpl/athena-pay/discussions)](https://github.com/Jeffersonpl/athena-pay/discussions)