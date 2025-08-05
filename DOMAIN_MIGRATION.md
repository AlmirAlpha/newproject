# Guia de Migração de Domínio - ALCAR ALPHA

Este documento detalha os passos necessários para migrar a plataforma ALCAR ALPHA de desenvolvimento (Replit) para um domínio de produção personalizado.

## Pré-requisitos

### 1. Domínio e Hospedagem
- [ ] Domínio registrado (ex: alcaralpha.com)
- [ ] Servidor/hospedagem configurada
- [ ] Certificado SSL instalado
- [ ] DNS configurado corretamente

### 2. Banco de Dados
- [ ] PostgreSQL configurado em produção
- [ ] Migração de dados realizada
- [ ] Backup de segurança criado

## Checklist de Migração

### Fase 1: Preparação

#### Variáveis de Ambiente
Configurar no servidor de produção:

```env
# Domínio Base
CALLBACK_BASE_URL=https://seudominio.com

# Database
DATABASE_URL=postgresql://user:password@host:5432/alcar_alpha

# OAuth
GOOGLE_CLIENT_ID=seu_client_id
GOOGLE_CLIENT_SECRET=sua_client_secret

# JWT
JWT_SECRET=uma_chave_muito_segura_e_aleatoria

# Email (SendGrid)
SENDGRID_API_KEY=sua_chave_sendgrid

# MercadoPago
MERCADOPAGO_ACCESS_TOKEN=seu_token_mercadopago

# Session
SESSION_SECRET=uma_chave_de_sessao_muito_segura
```

#### Configurações OAuth

##### Google Cloud Console
1. Acesse [console.cloud.google.com](https://console.cloud.google.com)
2. Vá em "APIs & Services" > "Credentials"
3. Edite seu OAuth 2.0 Client ID
4. Adicione nova URL autorizada: `https://seudominio.com/api/auth/google/callback`
5. Remova URL do Replit após migração bem-sucedida

##### Apple Developer (quando implementado)
1. Acesse [developer.apple.com](https://developer.apple.com)
2. Configure nova URL de callback
3. Atualize configurações do Service ID

### Fase 2: Deploy e Configuração

#### Arquivos de Configuração
- [ ] `package.json` - dependências atualizadas
- [ ] `drizzle.config.ts` - conexão banco produção
- [ ] Variáveis de ambiente configuradas
- [ ] Scripts de build funcionando

#### Deploy
- [ ] Código buildado para produção
- [ ] Servidor web configurado (Nginx/Apache)
- [ ] Process manager configurado (PM2/systemd)
- [ ] Logs configurados
- [ ] Monitoramento ativo

### Fase 3: Validação

#### Testes Funcionais
- [ ] Login com email/senha funciona
- [ ] Login com Google funciona
- [ ] Registro de novos usuários
- [ ] Recuperação de senha
- [ ] Posts e comentários
- [ ] Sistema de pagamentos PIX/Cartão
- [ ] WebSocket notifications
- [ ] Upload de arquivos
- [ ] Sistema de administração

#### Testes de Performance
- [ ] Tempo de carregamento < 3s
- [ ] Database queries otimizadas
- [ ] Cache configurado adequadamente
- [ ] CDN para assets estáticos

#### Testes de Segurança
- [ ] HTTPS funcionando
- [ ] Headers de segurança configurados
- [ ] Rate limiting ativo
- [ ] Cookies secure configurados
- [ ] Validation de inputs

### Fase 4: Go-Live

#### DNS e Domínio
- [ ] Registros A/CNAME apontando corretamente
- [ ] TTL reduzido antes da mudança
- [ ] Certificado SSL válido
- [ ] Redirecionamentos configurados

#### Monitoramento
- [ ] Uptime monitoring ativo
- [ ] Error tracking configurado
- [ ] Logs centralizados
- [ ] Alertas configurados

#### Backup e Rollback
- [ ] Backup completo antes da migração
- [ ] Plano de rollback documentado
- [ ] Scripts de restore testados

## Configurações Específicas por Provedor

### Vercel
```json
{
  "builds": [
    {
      "src": "server/index.ts",
      "use": "@vercel/node"
    },
    {
      "src": "client/dist/**",  
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/server/index.ts"
    },
    {
      "src": "/(.*)",
      "dest": "/client/dist/$1"
    }
  ]
}
```

### Netlify
```toml
[build]
  command = "npm run build"
  publish = "client/dist"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/server/:splat"
  status = 200

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### VPS/Servidor Próprio

#### Nginx Configuration
```nginx
server {
    listen 80;
    server_name seudominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name seudominio.com;

    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;

    location /api/ {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    location / {
        root /var/www/alcar-alpha/client/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

#### PM2 Configuration
```json
{
  "name": "alcar-alpha",
  "script": "server/index.js",
  "instances": "max",
  "exec_mode": "cluster",
  "env": {
    "NODE_ENV": "production",
    "PORT": 5000
  },
  "error_file": "/var/log/pm2/alcar-alpha-error.log",
  "out_file": "/var/log/pm2/alcar-alpha-out.log",
  "log_file": "/var/log/pm2/alcar-alpha.log"
}
```

## Scripts Úteis

### Build para Produção
```bash
#!/bin/bash
echo "Building ALCAR ALPHA for production..."

# Install dependencies
npm ci

# Build client
npm run build:client

# Build server  
npm run build:server

# Run database migrations
npm run db:push

echo "Build completed!"
```

### Deploy Script
```bash
#!/bin/bash
echo "Deploying ALCAR ALPHA..."

# Pull latest code
git pull origin main

# Install dependencies
npm ci

# Build application
npm run build

# Restart services
pm2 restart alcar-alpha

# Run health check
curl -f https://seudominio.com/api/health || exit 1

echo "Deploy completed successfully!"
```

## Troubleshooting

### Problemas Comuns

#### OAuth não funciona
- Verificar CALLBACK_BASE_URL está correto
- Confirmar URLs no Google Cloud Console
- Testar HTTPS está funcionando
- Verificar cookies estão sendo definidos

#### Banco de dados
- Verificar string de conexão DATABASE_URL
- Confirmar migrations executadas
- Testar conectividade de rede
- Verificar credenciais de acesso

#### WebSocket
- Confirmar proxy configurado para WebSocket
- Verificar path /ws está funcionando
- Testar upgrade de conexão HTTP

### Logs Importantes
```bash
# Application logs
tail -f /var/log/pm2/alcar-alpha.log

# Nginx logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# System logs
journalctl -f -u alcar-alpha
```

## Rollback Plan

### Em caso de problemas críticos:

1. **Reverter DNS** - Apontar de volta para Replit
2. **Restaurar Banco** - A partir do backup
3. **Comunicar Usuários** - Sobre manutenção temporária
4. **Investigar Problemas** - Em ambiente de teste
5. **Reagendar Deploy** - Após correções

### Comandos de Rollback
```bash
# Restore database
pg_restore --clean --if-exists -d alcar_alpha backup_before_migration.sql

# Revert code
git revert <commit-hash>
pm2 restart alcar-alpha

# Update DNS (se necessário)
# Contactar provedor DNS para reverter mudanças
```

## Contatos de Emergência

- **Desenvolvedor**: [seu-email]
- **Provedor DNS**: [contato-dns]  
- **Provedor Hospedagem**: [contato-hosting]
- **Suporte Banco**: [contato-database]

---

**Importante**: Sempre fazer migração em horário de menor tráfego e ter plano de rollback pronto!