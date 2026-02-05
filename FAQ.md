<html><head></head><body><h1>❓ FAQ - Perguntas Frequentes</h1>
<p>Respostas para as dúvidas mais comuns.</p>
<hr>
<h2>📋 Geral</h2>
<h3>O Athena Pay é gratuito?</h3>
<p><strong>Sim!</strong> O código é open source sob licença <strong>AGPL v3</strong>. Você pode:</p>
<ul>
<li>✅ Usar para projetos pessoais</li>
<li>✅ Usar comercialmente</li>
<li>✅ Modificar o código</li>
<li>⚠️ Se modificar, deve abrir seu código também</li>
</ul>
<p><strong>Licença comercial</strong> disponível para quem não quer abrir o código.</p>
<hr>
<h3>Posso usar em produção?</h3>
<p><strong>Sim</strong>, mas você é responsável por:</p>
<ul>
<li>[ ] Obter licenças do Banco Central (se necessário)</li>
<li>[ ] Compliance regulatório (LGPD, PCI-DSS)</li>
<li>[ ] Auditorias de segurança</li>
<li>[ ] Integrações reais (PIX, boleto, etc.)</li>
<li>[ ] Infraestrutura e backups</li>
</ul>
<hr>
<h3>Preciso de autorização do Banco Central?</h3>
<p><strong>Depende do seu modelo de negócio:</strong></p>

Atividade | Precisa de BACEN?
-- | --
Conta de pagamento | ✅ Sim (Instituição de Pagamento)
Banco digital | ✅ Sim (Banco ou Sociedade de Crédito)
Marketplace (split) | ⚠️ Depende
Wallet interna (sem saque) | ❌ Geralmente não


<p>Pode ser menor com DigitalOcean, Hetzner, ou on-premise.</p>
<hr>
<h2>📞 Ainda com dúvidas?</h2>
<ul>
<li>💬 <a href="https://github.com/Jeffersonpl/athena-pay/discussions">Discussions</a> - Pergunte à comunidade</li>
<li>🐛 <a href="https://github.com/Jeffersonpl/athena-pay/issues">Issues</a> - Reporte bugs</li>
<li>📧 Email: [seu-email]</li>
</ul>
<hr>
<p><em>Sua pergunta não está aqui? Sugira uma adição via Discussion!</em></p></body></html># ❓ FAQ - Perguntas Frequentes

Respostas para as dúvidas mais comuns.

---

## 📋 Geral

### O Athena Pay é gratuito?

**Sim!** O código é open source sob licença **AGPL v3**. Você pode:
- ✅ Usar para projetos pessoais
- ✅ Usar comercialmente
- ✅ Modificar o código
- ⚠️ Se modificar, deve abrir seu código também

**Licença comercial** disponível para quem não quer abrir o código.

---

### Posso usar em produção?

**Sim**, mas você é responsável por:

- [ ] Obter licenças do Banco Central (se necessário)
- [ ] Compliance regulatório (LGPD, PCI-DSS)
- [ ] Auditorias de segurança
- [ ] Integrações reais (PIX, boleto, etc.)
- [ ] Infraestrutura e backups

---

### Preciso de autorização do Banco Central?

**Depende do seu modelo de negócio:**

| Atividade | Precisa de BACEN? |
|-----------|-------------------|
| Conta de pagamento | ✅ Sim (Instituição de Pagamento) |
| Banco digital | ✅ Sim (Banco ou Sociedade de Crédito) |
| Marketplace (split) | ⚠️ Depende |
| Wallet interna (sem saque) | ❌ Geralmente não |

Consulte um advogado especializado em fintechs.

---

### Qual a diferença para o Nubank/C6?

O Athena Pay é a **infraestrutura tecnológica** (código). 

Nubank e C6 são **instituições financeiras** que:
- Têm licença do BACEN
- Têm capital regulatório
- Têm equipe de compliance
- Construíram sua própria tecnologia

Com o Athena Pay você tem a tecnologia. O resto é sua responsabilidade.

---

## 🔧 Técnico

### Como adicionar um novo microserviço?

```bash
# 1. Crie a estrutura
mkdir -p services/novo-service/app
cd services/novo-service

# 2. Copie template de outro serviço
cp -r ../accounts-service/app/* app/

# 3. Ajuste o código

# 4. Crie requirements.txt
echo "fastapi==0.109.0
uvicorn==0.27.0
sqlalchemy==2.0.25
pydantic==2.5.3" > requirements.txt

# 5. Crie Dockerfile
# 6. Adicione ao docker-compose.yml
```

---

### Como integrar com PIX real?

O projeto inclui **simulador PIX** para desenvolvimento.

Para produção:

1. **PSP Direto** - Conecte-se diretamente ao BACEN (requer homologação)
2. **PSP Indireto** - Use um parceiro (Banco do Brasil, Bradesco, etc.)

```python
# services/pix-service/adapters/bacen_adapter.py

class BacenAdapter:
    def __init__(self, cert_path, key_path):
        # Certificado mTLS do BACEN
        self.session = requests.Session()
        self.session.cert = (cert_path, key_path)
    
    def create_pix(self, data):
        return self.session.post(
            "https://spi.bcb.gov.br/api/v1/pix",
            json=data
        )
```

---

### Como mudar o banco de dados?

O projeto usa **PostgreSQL** com **SQLAlchemy**.

Para MySQL:
```python
# Altere DATABASE_URL
DATABASE_URL=mysql+pymysql://user:pass@localhost/athena
```

⚠️ Algumas queries usam features específicas do PostgreSQL. Teste bem.

---

### Como escalar horizontalmente?

1. **Kubernetes** com HPA (Horizontal Pod Autoscaler)
2. **Load Balancer** na frente dos serviços
3. **PostgreSQL** com read replicas
4. **Redis Cluster** para cache distribuído

```yaml
# Exemplo HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pix-service
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pix-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

### Como adicionar autenticação 2FA?

O Keycloak já suporta 2FA:

1. Acesse Keycloak Admin Console
2. Realm Settings → Authentication
3. Configure OTP Policy
4. Habilite "Configure OTP" como Required Action

---

## 🐛 Problemas Comuns

### Keycloak não inicia

**Causa:** Keycloak demora 1-2 minutos para inicializar.

```bash
# Verifique os logs
docker-compose logs -f keycloak

# Aguarde a mensagem
# "Running the server in development mode"
```

---

### Erro de CORS

**Causa:** Frontend tentando acessar API de origem diferente.

**Solução:**
```env
# .env
CORS_ORIGINS=http://localhost:5174,http://localhost:5173
```

---

### "Connection refused" no PostgreSQL

**Causa:** Banco não iniciou ainda.

```bash
# Verifique
docker-compose logs postgres

# Reinicie
docker-compose restart postgres

# Aguarde e tente novamente
```

---

### Token JWT inválido

**Causas:**
1. Token expirado (refresh necessário)
2. Keycloak reiniciou (secrets mudaram)
3. Clock desincronizado

**Solução:**
```bash
# Faça logout e login novamente
# Ou force refresh do token
```

---

### Migrations não rodam

```bash
# Execute manualmente
docker-compose exec accounts-service alembic upgrade head

# Se der erro, verifique conexão com banco
docker-compose exec accounts-service python -c "
from app.database import engine
print(engine.url)
"
```

---

### Porta já em uso

```bash
# Descubra o processo
lsof -i :8080

# Mate o processo
kill -9 <PID>

# Ou mude a porta no docker-compose
```

---

## 💰 Custos

### Quanto custa rodar em produção?

**Estimativa para baixo volume (até 10k usuários):**

| Recurso | Provedor | Custo/mês |
|---------|----------|-----------|
| Kubernetes | AWS EKS | ~$75 |
| Nodes (3x t3.medium) | AWS EC2 | ~$90 |
| PostgreSQL | AWS RDS | ~$50 |
| Redis | AWS ElastiCache | ~$30 |
| Load Balancer | AWS ALB | ~$20 |
| **Total** | | **~$265/mês** |

Pode ser menor com DigitalOcean, Hetzner, ou on-premise.

---

## 📞 Ainda com dúvidas?

- 💬 [[Discussions](https://github.com/Jeffersonpl/athena-pay/discussions)](https://github.com/Jeffersonpl/athena-pay/discussions) - Pergunte à comunidade
- 🐛 [[Issues](https://github.com/Jeffersonpl/athena-pay/issues)](https://github.com/Jeffersonpl/athena-pay/issues) - Reporte bugs
- 📧 Email: [seu-email]

---

*Sua pergunta não está aqui? Sugira uma adição via Discussion!*