# 🚀 ALCAR ALPHA - Configuração OAuth e Migração de Domínio

## ✅ Status Atual

### Implementação Completada
- ✅ Google OAuth totalmente configurado
- ✅ Callbacks dinâmicos que se adaptam ao ambiente
- ✅ Interface de login/cadastro com botões do Google
- ✅ Variáveis de ambiente configuradas
- ✅ Documentação completa para migração

### URLs de Callback Configuradas
```
Desenvolvimento: https://b770bfd9-7697-4908-9a5c-1ef6cfcceefe-00-1jajg53jnfb1j.picard.replit.dev/api/auth/google/callback
Produção: https://SEU_DOMINIO.com/api/auth/google/callback
```

## 🔧 Configuração Google Cloud Console

**URL a ser adicionada nas "Authorized redirect URIs":**
```
https://b770bfd9-7697-4908-9a5c-1ef6cfcceefe-00-1jajg53jnfb1j.picard.replit.dev/api/auth/google/callback
```

**Passos:**
1. Acesse [console.cloud.google.com](https://console.cloud.google.com)
2. Vá em "APIs & Services" > "Credentials"  
3. Clique no seu OAuth 2.0 Client ID
4. **REMOVA** a URL antiga (workspace.almircamargosje.replit.app)
5. **ADICIONE** a nova URL: `https://b770bfd9-7697-4908-9a5c-1ef6cfcceefe-00-1jajg53jnfb1j.picard.replit.dev/api/auth/google/callback`
6. Clique "Save"

## 🌐 Migração para Domínio Personalizado

### Quando migrar para produção:

#### 1. Configurar variável de ambiente
```env
CALLBACK_BASE_URL=https://seudominio.com
```

#### 2. Atualizar Google Cloud Console
- Adicionar: `https://seudominio.com/api/auth/google/callback`
- Remover: URL do Replit (após confirmar funcionamento)

#### 3. O código se adapta automaticamente
O sistema detecta automaticamente qual ambiente usar:
- Se `CALLBACK_BASE_URL` existe → usa domínio personalizado
- Se não existe → usa Replit automaticamente
- Fallback local para desenvolvimento

## 📁 Arquivos Importantes

### Configuração OAuth
- `server/auth.ts` - Estratégias de autenticação
- `server/routes.ts` - Rotas OAuth  
- `client/src/pages/auth.tsx` - Interface de login

### Documentação
- `OAUTH_SETUP.md` - Guia completo OAuth
- `DOMAIN_MIGRATION.md` - Guia de migração detalhado
- `.env.example` - Template de variáveis

### Scripts Úteis  
- `scripts/test-oauth.js` - Teste de configuração OAuth

## 🧪 Teste de Configuração

Execute para verificar o status:
```bash
node scripts/test-oauth.js
```

## 🔒 Variáveis de Ambiente Necessárias

### Já Configuradas ✅
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`  
- `JWT_SECRET`
- `SESSION_SECRET`

### Para Produção (Futuro)
- `CALLBACK_BASE_URL` - URL base do domínio
- Manter todas as outras variáveis existentes

## 🚦 Como Testar OAuth

1. Acesse a página de login
2. Clique em "Continuar com Google"
3. Selecione sua conta Google
4. Deve retornar para a plataforma autenticado

**Se der erro**: Verificar se a URL está correta no Google Cloud Console

## 🎯 Próximos Passos

1. **Testar OAuth** - Verificar se login funciona
2. **Apple OAuth** - Implementar quando tiver credenciais Apple
3. **Migração Produção** - Quando definir domínio final

## 📞 Suporte

- **Google OAuth**: [support.google.com](https://support.google.com)
- **Documentação**: Consulte `OAUTH_SETUP.md` e `DOMAIN_MIGRATION.md`

---

**Projeto preparado para migração futura com zero downtime! 🎉**