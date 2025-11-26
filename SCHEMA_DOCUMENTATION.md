# 📚 Documentação Completa do Schema - ExecutiveAI Pro

## 🎯 Schema da Tabela `form_submissions`

### Estrutura Completa (Atualizada em 2025-11-25)

```sql
CREATE TABLE form_submissions (
  -- Identificação
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT NOT NULL,  -- CRÍTICO: Isolamento multi-tenant
  form_id UUID NOT NULL REFERENCES forms(id) ON DELETE CASCADE,
  
  -- Respostas e Pontuação
  answers JSONB NOT NULL,
  total_score INTEGER NOT NULL,
  passed BOOLEAN NOT NULL,
  
  -- Dados de Contato (4 campos)
  contact_name TEXT,
  contact_email TEXT,
  contact_phone TEXT,
  contact_cpf TEXT,
  
  -- Dados de Perfil Opcionais (2 campos) - NOVOS!
  instagram_handle TEXT,
  birth_date DATE,
  
  -- Dados de Endereço (7 campos) - NOVOS!
  address_cep TEXT,
  address_street TEXT,
  address_number TEXT,
  address_complement TEXT,
  address_neighborhood TEXT,
  address_city TEXT,
  address_state TEXT,
  
  -- Timestamp
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_form_submissions_form_id ON form_submissions(form_id);
CREATE INDEX idx_form_submissions_created_at ON form_submissions(created_at DESC);
CREATE INDEX idx_form_submissions_tenant_id ON form_submissions(tenant_id);
CREATE INDEX idx_form_submissions_cpf ON form_submissions(contact_cpf);
CREATE INDEX idx_form_submissions_phone ON form_submissions(contact_phone);
CREATE INDEX idx_form_submissions_address_city ON form_submissions(address_city);
CREATE INDEX idx_form_submissions_address_state ON form_submissions(address_state);
```

### Campos Detalhados

| Campo | Tipo | Obrigatório | Índice | Descrição |
|-------|------|-------------|--------|-----------|
| `id` | UUID | ✅ Sim (PK) | ✅ | ID único da submission |
| `tenant_id` | TEXT | ✅ Sim | ✅ | ID do tenant (multi-tenant) |
| `form_id` | UUID | ✅ Sim | ✅ | ID do formulário |
| `answers` | JSONB | ✅ Sim | ❌ | Respostas do formulário |
| `total_score` | INTEGER | ✅ Sim | ❌ | Pontuação total |
| `passed` | BOOLEAN | ✅ Sim | ❌ | Passou no formulário? |
| **CONTATO** | | | | |
| `contact_name` | TEXT | ❌ Não | ❌ | Nome completo |
| `contact_email` | TEXT | ❌ Não | ❌ | Email |
| `contact_phone` | TEXT | ❌ Não | ✅ | Telefone |
| `contact_cpf` | TEXT | ❌ Não | ✅ | CPF |
| **PERFIL** | | | | |
| `instagram_handle` | TEXT | ❌ Não | ❌ | @ do Instagram |
| `birth_date` | DATE | ❌ Não | ❌ | Data de nascimento |
| **ENDEREÇO** | | | | |
| `address_cep` | TEXT | ❌ Não | ❌ | CEP |
| `address_street` | TEXT | ❌ Não | ❌ | Rua/Logradouro |
| `address_number` | TEXT | ❌ Não | ❌ | Número |
| `address_complement` | TEXT | ❌ Não | ❌ | Complemento (apto, sala) |
| `address_neighborhood` | TEXT | ❌ Não | ❌ | Bairro |
| `address_city` | TEXT | ❌ Não | ✅ | Cidade |
| `address_state` | TEXT | ❌ Não | ✅ | Estado (UF) |
| **TIMESTAMP** | | | | |
| `created_at` | TIMESTAMPTZ | ✅ Sim (default) | ✅ | Data/hora de criação |

---

## 🔧 Schema das Tabelas Workspace (Corrigido)

### workspace_pages

```sql
CREATE TABLE workspace_pages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  icon TEXT,
  parent_id UUID,
  blocks JSONB DEFAULT '[]'::jsonb,
  databases JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  tenant_id TEXT,
  client_id TEXT
);
```

### workspace_databases

```sql
CREATE TABLE workspace_databases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  properties JSONB DEFAULT '{}'::jsonb,
  items JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  tenant_id TEXT,
  client_id TEXT
);
```

### workspace_boards

```sql
CREATE TABLE workspace_boards (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  columns JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- ✅ CORRIGIDO (era BIGINT)
  tenant_id TEXT,
  client_id TEXT
);
```

---

## 📊 Fluxo de Dados do Formulário

### Frontend → Backend → Database

```
┌─────────────────────────────────────────────────────────────┐
│ 1. FRONTEND (FormularioPublico.tsx)                        │
│    Coleta dados em 4 páginas:                               │
│    • Boas-vindas                                             │
│    • Dados Pessoais (nome, email, cpf, telefone)            │
│    • Endereço (cep, rua, número, complemento, bairro,      │
│      cidade, estado)                                         │
│    • Perguntas do formulário                                 │
│    • Conclusão                                               │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. API REQUEST (POST /api/submissions)                     │
│    Body:                                                     │
│    {                                                         │
│      formId,                                                 │
│      answers: [...],                                         │
│      totalScore, passed,                                     │
│      contactName, contactEmail, contactCpf, contactPhone,   │
│      addressCep, addressStreet, addressNumber,              │
│      addressComplement, addressNeighborhood,                │
│      addressCity, addressState                              │
│    }                                                         │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. BACKEND (server/formularios/routes.ts)                  │
│    • Converte camelCase → snake_case                        │
│    • Stringifica campos JSONB                               │
│    • Salva no PostgreSQL Local E Supabase                   │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. DATABASES (PostgreSQL + Supabase)                       │
│    • PostgreSQL Local: Replit Database                      │
│    • Supabase: Multi-tenant (cada tenant tem suas creds)   │
│    • Sincronização automática                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚨 Campos Críticos que NÃO PODEM Faltar

### 1. tenant_id (CRÍTICO!)
```sql
-- SEM tenant_id: TODOS os tenants veem os dados uns dos outros! 🔴
-- COM tenant_id: Cada tenant vê apenas seus dados! ✅

-- Query CORRETA:
SELECT * FROM form_submissions WHERE tenant_id = 'dev-daviemericko_gmail_com';

-- Query ERRADA (vaza dados!):
SELECT * FROM form_submissions; -- ❌ Retorna dados de TODOS os tenants
```

### 2. Campos de Endereço
Sem estes campos, o formulário coleta mas **NÃO SALVA** os dados!

---

## 🔄 Como Manter Sincronizado

### PostgreSQL Local (Replit)
```bash
# Sempre que alterar shared/db-schema.ts:
npm run db:push
```

### Supabase (Remoto)
```bash
# Execute no SQL Editor do Supabase:
# 1. supabase-complete-schema.sql (criar do zero)
# OU
# 2. supabase-migration-add-fields.sql (adicionar campos)
```

---

## 📝 Exemplo de Dados Salvos

```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "tenant_id": "dev-daviemericko_gmail_com",
  "form_id": "456e7890-e89b-12d3-a456-426614174111",
  "answers": {
    "q1": "Resposta 1",
    "q2": "Resposta 2"
  },
  "total_score": 85,
  "passed": true,
  "contact_name": "João Silva",
  "contact_email": "joao@example.com",
  "contact_cpf": "123.456.789-00",
  "contact_phone": "+55 11 98765-4321",
  "instagram_handle": "@joaosilva",
  "birth_date": "1990-05-15",
  "address_cep": "01234-567",
  "address_street": "Rua das Flores",
  "address_number": "123",
  "address_complement": "Apto 45",
  "address_neighborhood": "Centro",
  "address_city": "São Paulo",
  "address_state": "SP",
  "created_at": "2025-11-25T10:30:00.000Z"
}
```

---

## ✅ Checklist de Validação

Após aplicar as migrações, verifique:

- [ ] ✅ Tabela `form_submissions` tem 20 colunas
- [ ] ✅ Campo `tenant_id` existe e é NOT NULL
- [ ] ✅ 7 campos de endereço existem
- [ ] ✅ 2 campos de perfil (instagram, birth_date) existem
- [ ] ✅ Tabelas workspace têm `created_at` como TIMESTAMPTZ
- [ ] ✅ Índices foram criados corretamente
- [ ] ✅ Formulário salva TODOS os campos (testar!)

---

**Última atualização:** 2025-11-25  
**Versão do Schema:** 2.0  
**Autor:** Replit Agent
