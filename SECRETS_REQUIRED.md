# Secrets Necessários - ExecutiveAI Pro

Este documento lista TODOS os secrets necessários para o funcionamento completo da aplicação.
Configure-os de uma vez para economizar créditos!

## Como Configurar

1. No Replit, clique em "Secrets" (icone de cadeado 🔒) no painel esquerdo
2. Adicione cada secret listado abaixo
3. Reinicie a aplicação com `npm run dev`

---

## 1. JWT_SECRET (Obrigatório)

**Finalidade:** Autenticação de usuários via tokens JWT

**Como obter:**
```bash
# Gere um valor aleatório com:
openssl rand -base64 32
```

**Exemplo de valor:** `CWs8TKa+chAmOGDxfDDYHBJyZbZQeHXqLql9E2uH3dU=`

---

## 2. BigDataCorp (Consulta de CPF)

### TOKEN_ID
**Finalidade:** Identificador do token na API BigDataCorp

**Como obter:**
1. Acesse https://plataforma.bigdatacorp.com.br
2. Faça login na sua conta
3. Vá em "Minha Conta" → "Tokens de API"
4. Copie o "Token ID"

### CHAVE_TOKEN
**Finalidade:** Chave de acesso (AccessToken) para a API BigDataCorp

**Como obter:**
1. Na mesma página de Tokens
2. Copie a "Chave de Acesso" ou "AccessToken"

---

## 3. Supabase Master (Cache Global de Consultas CPF)

O Supabase Master é usado para cachear consultas de CPF entre todos os tenants,
economizando chamadas à API BigDataCorp.

### SUPABASE_MASTER_URL
**Finalidade:** URL do projeto Supabase

**Como obter:**
1. Acesse https://app.supabase.com
2. Selecione seu projeto (ou crie um novo)
3. Vá em Settings → API
4. Copie o "Project URL"

**Exemplo:** `https://abc123xyz.supabase.co`

### SUPABASE_MASTER_SERVICE_ROLE_KEY
**Finalidade:** Chave de serviço para acesso total ao Supabase

**Como obter:**
1. Na mesma página Settings → API
2. Copie a "service_role" key (NÃO a anon key)

**IMPORTANTE:** Use a service_role key, não a anon key!

---

## 4. Secrets Opcionais (Performance)

### REDIS_URL e REDIS_TOKEN
**Finalidade:** Cache em memória para melhor performance

**Como obter:**
1. Crie conta grátis em https://upstash.com
2. Crie um Redis database
3. Copie as credenciais

**Free tier:** 500K comandos/mês

---

## Resumo de Secrets

| Secret | Obrigatório | Descrição |
|--------|-------------|-----------|
| `JWT_SECRET` | ✅ Sim | Autenticação JWT |
| `TOKEN_ID` | ✅ Sim | BigDataCorp - ID do token |
| `CHAVE_TOKEN` | ✅ Sim | BigDataCorp - Chave de acesso |
| `SUPABASE_MASTER_URL` | ✅ Sim | Supabase - URL do projeto |
| `SUPABASE_MASTER_SERVICE_ROLE_KEY` | ✅ Sim | Supabase - Service Role Key |
| `REDIS_URL` | ❌ Não | Redis - URL (opcional) |
| `REDIS_TOKEN` | ❌ Não | Redis - Token (opcional) |

---

## Tabelas Necessárias no Supabase Master

Após configurar o Supabase, execute o SQL abaixo para criar as tabelas:

```sql
-- Tabela de cache de consultas CPF
CREATE TABLE IF NOT EXISTS datacorp_checks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  cpf_hash TEXT NOT NULL,
  cpf_encrypted TEXT NOT NULL,
  tenant_id TEXT NOT NULL,
  lead_id TEXT,
  submission_id TEXT,
  status TEXT NOT NULL DEFAULT 'pending',
  risk_score INTEGER DEFAULT 0,
  payload JSONB,
  consulted_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ,
  source TEXT DEFAULT 'api',
  api_cost DECIMAL(10,4) DEFAULT 0,
  created_by TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices para performance
CREATE INDEX IF NOT EXISTS idx_datacorp_checks_cpf_hash ON datacorp_checks(cpf_hash);
CREATE INDEX IF NOT EXISTS idx_datacorp_checks_tenant_id ON datacorp_checks(tenant_id);
CREATE INDEX IF NOT EXISTS idx_datacorp_checks_expires_at ON datacorp_checks(expires_at);

-- Tabela de auditoria
CREATE TABLE IF NOT EXISTS compliance_audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  check_id UUID REFERENCES datacorp_checks(id),
  tenant_id TEXT NOT NULL,
  action TEXT NOT NULL,
  user_id TEXT,
  ip_address TEXT,
  user_agent TEXT,
  timestamp TIMESTAMPTZ DEFAULT NOW()
);

-- Índice de auditoria
CREATE INDEX IF NOT EXISTS idx_audit_log_tenant_id ON compliance_audit_log(tenant_id);

-- Habilitar RLS (Row Level Security) para segurança
ALTER TABLE datacorp_checks ENABLE ROW LEVEL SECURITY;
ALTER TABLE compliance_audit_log ENABLE ROW LEVEL SECURITY;

-- Política para permitir service role (backend) acessar tudo
CREATE POLICY "Service role access" ON datacorp_checks
  FOR ALL USING (true);

CREATE POLICY "Service role access" ON compliance_audit_log
  FOR ALL USING (true);
```

---

## Verificação

Após configurar todos os secrets, reinicie a aplicação:

```bash
npm run dev
```

Você deve ver a mensagem:
```
╔════════════════════════════════════════════════════════════════╗
║  ✅ TODAS AS CREDENCIAIS CONFIGURADAS!                        ║
╚════════════════════════════════════════════════════════════════╝
```

Se algum secret estiver faltando, você verá uma lista do que precisa configurar.
