<html><head></head><body><h1>🏗️ Arquitetura</h1>
<p>Visão geral da arquitetura do Athena Pay.</p>
<hr>
<h2>Diagrama Geral</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────────┐
│                              CLIENTS                                     │
│                                                                          │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐             │
│   │  Web Client  │    │ Admin Panel  │    │    Mobile    │             │
│   │   (React)    │    │   (React)    │    │    (Expo)    │             │
│   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘             │
│          │                   │                   │                      │
└──────────┼───────────────────┼───────────────────┼──────────────────────┘
           │                   │                   │
           └───────────────────┼───────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          API GATEWAY                                     │
│                  (FastAPI + Rate Limiting + CORS)                       │
│                         :8080                                           │
└─────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           KEYCLOAK                                       │
│                    (OAuth2 / OIDC / JWT)                                │
│                          :8081                                          │
└─────────────────────────────┬───────────────────────────────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────────────┐
│                        MICROSERVICES                                     │
│                                                                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │accounts │ │   pix   │ │  cards  │ │payments │ │  loans  │          │
│  │  :8001  │ │  :8002  │ │  :8003  │ │  :8004  │ │  :8007  │          │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │ boleto  │ │   kyc   │ │complianc│ │  lgpd   │ │  audit  │          │
│  │  :8005  │ │  :8010  │ │  :8011  │ │  :8012  │ │  :8013  │          │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │ rewards │ │fx-crypto│ │customer │ │statement│ │whatsapp │          │
│  │  :8023  │ │  :8024  │ │  :8020  │ │  :8021  │ │  :8025  │          │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                                          │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────────────┐
│                         DATA LAYER                                       │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │  PostgreSQL  │  │    Redis     │  │    Kafka     │                  │
│  │    :5432     │  │    :6379     │  │    :9092     │                  │
│  └──────────────┘  └──────────────┘  └──────────────┘                  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Padrões Utilizados</h2>
<h3>Microserviços</h3>
<p>Cada serviço é:</p>
<ul>
<li><strong>Independente</strong> - Deploy separado</li>
<li><strong>Stateless</strong> - Sem estado local</li>
<li><strong>Containerizado</strong> - Docker</li>
<li><strong>Escalável</strong> - Horizontal</li>
</ul>
<h3>Comunicação</h3>

Tipo | Uso | Tecnologia
-- | -- | --
Síncrona | API REST | HTTP/JSON
Assíncrona | Eventos | Kafka
Background | Tarefas | RabbitMQ


<hr>
<h2>Design System</h2>
<h3>Cores</h3>
<pre><code class="language-css">/* Background */
--bg-primary: #0D0D0D;
--bg-secondary: #1A1A1A;
--bg-tertiary: #262626;

/* Gold (Athena brand) */
--gold-primary: #C9A227;
--gold-light: #E5B82A;
--gold-dark: #A68B1F;

/* Text */
--text-primary: #FFFFFF;
--text-secondary: #A3A3A3;

/* Status */
--success: #22C55E;
--error: #EF4444;
--warning: #F59E0B;
</code></pre>
<h3>Tipografia</h3>
<pre><code class="language-css">font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
</code></pre>
<hr>
<h2>Próximas Páginas</h2>
<ul>
<li>[[Microserviços em Detalhe|Microservices]]</li>
<li>[[Banco de Dados|Database]]</li>
<li>[[Segurança|Security-Auth]]</li>
</ul></body></html>