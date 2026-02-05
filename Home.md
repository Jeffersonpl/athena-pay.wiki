Welcome to the athena-pay wiki!
<html><head></head><body><h1>🏦 Athena Pay - Wiki</h1>
<p>Bem-vindo à documentação oficial do Athena Pay!</p>
<hr>
<h2>📚 Índice</h2>
<h3>Primeiros Passos</h3>
<ul>
<li>[[Instalação|Installation]]</li>
<li>[[Configuração Inicial|Configuration]]</li>
<li>[[Rodando com Docker|Docker]]</li>
</ul>
<h3>Arquitetura</h3>
<ul>
<li>[[Visão Geral|Architecture-Overview]]</li>
<li>[[Microserviços|Microservices]]</li>
<li>[[Banco de Dados|Database]]</li>
</ul>
<h3>Módulos</h3>
<ul>
<li>[[Accounts (Contas)|Module-Accounts]]</li>
<li>[[PIX|Module-PIX]]</li>
<li>[[Cartões|Module-Cards]]</li>
<li>[[Pagamentos|Module-Payments]]</li>
<li>[[KYC/Compliance|Module-KYC]]</li>
</ul>
<h3>Segurança</h3>
<ul>
<li>[[Autenticação (Keycloak)|Security-Auth]]</li>
<li>[[LGPD|Security-LGPD]]</li>
<li>[[Boas Práticas|Security-Best-Practices]]</li>
</ul>
<h3>API</h3>
<ul>
<li>[[Documentação da API|API-Documentation]]</li>
<li>[[Autenticação|API-Authentication]]</li>
<li>[[Endpoints|API-Endpoints]]</li>
</ul>
<h3>Contribuição</h3>
<ul>
<li>[[Como Contribuir|Contributing]]</li>
<li>[[Code Style|Code-Style]]</li>
<li>[[Pull Requests|Pull-Requests]]</li>
</ul>
<h3>FAQ</h3>
<ul>
<li>[[Perguntas Frequentes|FAQ]]</li>
<li>[[Troubleshooting|Troubleshooting]]</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<pre><code class="language-bash"># Clone
git clone https://github.com/Jeffersonpl/athena-pay.git
cd athena-pay

# Configure
cp .env.example .env

# Rode
docker-compose -f docker-compose.dev.yml up -d --build
</code></pre>
<p><strong>Acesse:</strong></p>
<ul>
<li>🌐 Web: http://localhost:5174</li>
<li>🔧 Admin: http://localhost:5173</li>
<li>🔑 Keycloak: http://localhost:8081</li>
<li>📡 API: http://localhost:8080</li>
</ul>
<p><strong>Usuários de teste:</strong></p>

Usuário | Senha | Perfil
-- | -- | --
admin1 | Passw0rd! | CTO, User
user1 | Passw0rd! | User


<hr>
<h2>📞 Suporte</h2>
<ul>
<li>💬 <a href="https://github.com/Jeffersonpl/athena-pay/discussions">Discussions</a> - Dúvidas e sugestões</li>
<li>🐛 <a href="https://github.com/Jeffersonpl/athena-pay/issues">Issues</a> - Bugs e problemas</li>
<li>📧 Email: [seu-email]</li>
</ul>
<hr>
<h2>📄 Licença</h2>
<ul>
<li><strong>Open Source:</strong> AGPL v3</li>
<li><strong>Comercial:</strong> Disponível para empresas</li>
</ul>
<hr>
<p><em>Última atualização: Fevereiro 2025</em></p></body></html># 🏦 Athena Pay - Wiki

Bem-vindo à documentação oficial do Athena Pay!

---

## 📚 Índice

### Primeiros Passos
- [[Instalação|Installation]]
- [[Configuração Inicial|Configuration]]
- [[Rodando com Docker|Docker]]

### Arquitetura
- [[Visão Geral|Architecture-Overview]]
- [[Microserviços|Microservices]]
- [[Banco de Dados|Database]]

### Módulos
- [[Accounts (Contas)|Module-Accounts]]
- [[PIX|Module-PIX]]
- [[Cartões|Module-Cards]]
- [[Pagamentos|Module-Payments]]
- [[KYC/Compliance|Module-KYC]]

### Segurança
- [[Autenticação (Keycloak)|Security-Auth]]
- [[LGPD|Security-LGPD]]
- [[Boas Práticas|Security-Best-Practices]]

### API
- [[Documentação da API|API-Documentation]]
- [[Autenticação|API-Authentication]]
- [[Endpoints|API-Endpoints]]

### Contribuição
- [[Como Contribuir|Contributing]]
- [[Code Style|Code-Style]]
- [[Pull Requests|Pull-Requests]]

### FAQ
- [[Perguntas Frequentes|FAQ]]
- [[Troubleshooting|Troubleshooting]]

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Jeffersonpl/athena-pay.git
cd athena-pay

# Configure
cp .env.example .env

# Rode
docker-compose -f docker-compose.dev.yml up -d --build
```

**Acesse:**
- 🌐 Web: http://localhost:5174
- 🔧 Admin: http://localhost:5173
- 🔑 Keycloak: http://localhost:8081
- 📡 API: http://localhost:8080

**Usuários de teste:**
| Usuário | Senha | Perfil |
|---------|-------|--------|
| admin1 | Passw0rd! | CTO, User |
| user1 | Passw0rd! | User |

---

## 🛠️ Tech Stack

| Camada | Tecnologia |
|--------|------------|
| Backend | Python 3.11+ / FastAPI |
| Frontend | React 18 / TypeScript / Vite |
| Auth | Keycloak 26.x / OAuth2 / JWT |
| Database | PostgreSQL 15 / Redis 7 |
| Mensageria | Kafka / RabbitMQ |
| Infra | Docker / Kubernetes |

---

## 📞 Suporte

- 💬 [[Discussions](https://github.com/Jeffersonpl/athena-pay/discussions)](https://github.com/Jeffersonpl/athena-pay/discussions) - Dúvidas e sugestões
- 🐛 [[Issues](https://github.com/Jeffersonpl/athena-pay/issues)](https://github.com/Jeffersonpl/athena-pay/issues) - Bugs e problemas
- 📧 Email: [seu-email]

---

## 📄 Licença

- **Open Source:** AGPL v3
- **Comercial:** Disponível para empresas

---

*Última atualização: Fevereiro 2025*