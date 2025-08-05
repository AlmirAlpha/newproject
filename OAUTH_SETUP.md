# Configuração OAuth - ALCAR ALPHA

Este documento detalha como configurar a autenticação OAuth (Google e Apple) para a plataforma ALCAR ALPHA.

## URLs de Callback Atuais

### Replit (Desenvolvimento)
```
https://workspace.almircamargosje.replit.app/api/auth/google/callback
```

### Produção (quando disponível)
```
https://SEU_DOMINIO.com/api/auth/google/callback
```

## Configuração Google OAuth

### 1. Google Cloud Console Setup
1. Acesse [console.cloud.google.com](https://console.cloud.google.com)
2. Crie um novo projeto ou selecione existente
3. Vá em "APIs & Services" > "Credentials"
4. Clique em "Create Credentials" > "OAuth 2.0 Client IDs"
5. Configure como "Web application"
6. Adicione as URLs de callback autorizadas:
   - Para desenvolvimento: `https://workspace.almircamargosje.replit.app/api/auth/google/callback`
   - Para produção: `https://SEU_DOMINIO.com/api/auth/google/callback`

### 2. Variáveis de Ambiente Necessárias
```env
GOOGLE_CLIENT_ID=seu_client_id_aqui
GOOGLE_CLIENT_SECRET=sua_client_secret_aqui
```

### 3. Scopes Utilizados
- `profile` - Acesso ao perfil básico
- `email` - Acesso ao email do usuário

## Configuração Apple OAuth (Futuro)

### 1. Apple Developer Setup
1. Acesse [developer.apple.com](https://developer.apple.com)
2. Vá em "Certificates, Identifiers & Profiles"
3. Crie um novo "Services ID"
4. Configure as URLs de callback
5. Gere as chaves necessárias

### 2. Variáveis de Ambiente Necessárias
```env
APPLE_CLIENT_ID=seu_service_id_aqui
APPLE_TEAM_ID=seu_team_id_aqui
APPLE_KEY_ID=seu_key_id_aqui
APPLE_PRIVATE_KEY=sua_chave_privada_aqui
```

## Mudança de Domínio - Checklist

### 1. Atualizar URLs de Callback
- [ ] Atualizar variável `CALLBACK_BASE_URL` no arquivo de configuração
- [ ] Configurar nova URL no Google Cloud Console
- [ ] Configurar nova URL no Apple Developer (quando implementado)

### 2. Variáveis de Ambiente
- [ ] `CALLBACK_BASE_URL` - Nova URL base para callbacks
- [ ] Manter `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET`
- [ ] Configurar SSL/HTTPS no novo domínio

### 3. Configuração de Domínio
- [ ] Certificado SSL configurado
- [ ] DNS apontando corretamente
- [ ] Firewall/proxy configurado para permitir callbacks OAuth

## Arquivos de Código Relacionados

### Backend
- `server/auth.ts` - Configuração das estratégias OAuth
- `server/routes.ts` - Rotas de autenticação OAuth
- `server/storage.ts` - Persistência de dados do usuário

### Frontend  
- `client/src/pages/auth.tsx` - Interface de login/cadastro
- `client/src/hooks/useAuth.tsx` - Hook de autenticação

## Fluxo de Autenticação

### Google OAuth
1. Usuário clica em "Continuar com Google"
2. Redirecionamento para `/api/auth/google`
3. Google autentica e redireciona para callback
4. Backend processa dados do perfil
5. Cria/atualiza usuário no banco
6. Gera token JWT e define cookie
7. Redireciona para home ou página de plano selecionado

### Estrutura de Dados do Usuário OAuth
```typescript
{
  email: string,
  firstName: string,
  lastName: string,
  profileImageUrl: string,
  emailVerified: true, // OAuth accounts são pré-verificados
  userType: "free", // Padrão para novos usuários
}
```

## Troubleshooting

### Erro: redirect_uri_mismatch
- Verificar se a URL no Google Cloud Console está idêntica
- Certificar que usa HTTPS em produção
- Confirmar que não há barras extras no final da URL

### Erro: DNS_PROBE_FINISHED_NXDOMAIN
- Verificar se o domínio está configurado corretamente
- Confirmar DNS propagation
- Testar acesso direto ao domínio

### Erro: OAuth callback não funciona
- Verificar logs do servidor para erros detalhados
- Confirmar que as variáveis de ambiente estão corretas
- Testar com curl se a rota callback está respondendo

## Scripts Úteis

### Testar Callback URL
```bash
curl -I https://SEU_DOMINIO.com/api/auth/google/callback
```

### Verificar Variáveis de Ambiente
```bash
echo $GOOGLE_CLIENT_ID
echo $GOOGLE_CLIENT_SECRET
```

## Notas de Segurança

1. **HTTPS Obrigatório**: OAuth só funciona com HTTPS em produção
2. **Secrets Seguros**: Nunca commitar chaves no código
3. **Callback URLs**: Manter lista restrita de URLs autorizadas
4. **Token Expiration**: Configurar expiração adequada dos tokens JWT
5. **CORS**: Configurar CORS adequadamente para domínio de produção

## Contatos e Suporte

- Google OAuth: [support.google.com](https://support.google.com)
- Apple Developer: [developer.apple.com/support](https://developer.apple.com/support)
- Replit Support: [replit.com/support](https://replit.com/support)