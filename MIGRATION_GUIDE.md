# 📘 Guia de Migração do ExecutiveAI Pro

## ⚠️ IMPORTANTE: Leia antes de exportar sem histórico!

Este documento garante que você não perca **nenhum dado** ao exportar o projeto sem histórico ou migrar para outro ambiente.

---

## 🎯 Objetivo

Este guia documenta **todas as alterações** feitas no schema do banco de dados para garantir que:
1. ✅ Você possa recriar o ambiente exato em qualquer lugar
2. ✅ Não perca dados ao exportar sem histórico do Replit
3. ✅ Supabase e PostgreSQL local estejam sempre sincronizados
4. ✅ Todos os campos do formulário sejam salvos corretamente

---

## 📊 Alterações Críticas Realizadas

### 1. **Tabela `form_submissions`** - Campos Adicionados

#### ❌ Problema Original
O formulário coletava dados de endereço mas **não salvava** no banco de dados!

**Frontend enviava:**
- ✅ Nome, Email, CPF, Telefone
- ❌ CEP, Rua, Número, Complemento, Bairro, Cidade, Estado (eram perdidos!)

#### ✅ Solução Implementada
Adicionamos **10 novos campos** à tabela `form_submissions`:

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `tenant_id` | TEXT | ✅ Sim | **CRÍTICO** - Isolamento multi-tenant |
| `instagram_handle` | TEXT | ❌ Não | Instagram (futuro) |
| `birth_date` | DATE | ❌ Não | Data de nascimento (futuro) |
| `address_cep` | TEXT | ❌ Não | CEP |
| `address_street` | TEXT | ❌ Não | Rua/Logradouro |
| `address_number` | TEXT | ❌ Não | Número |
| `address_complement` | TEXT | ❌ Não | Complemento |
| `address_neighborhood` | TEXT | ❌ Não | Bairro |
| `address_city` | TEXT | ❌ Não | Cidade |
| `address_state` | TEXT | ❌ Não | Estado (UF) |

### 2. **Tabelas Workspace** - Correção de Tipos

#### ❌ Problema Original
```
ERRO: invalid input syntax for type bigint: "2025-11-09T11:30:07.060Z"
```

**Causa:** Tabelas `workspace_pages`, `workspace_databases`, `workspace_boards` tinham:
- ❌ Supabase: `created_at BIGINT` (número)
- ✅ Código: envia timestamps ISO (string de data)

#### ✅ Solução Implementada
Convertemos os campos de **BIGINT → TIMESTAMPTZ** nas 3 tabelas:
- `workspace_pages`: created_at, updated_at
- `workspace_databases`: created_at, updated_at
- `workspace_boards`: created_at, updated_at

---

## 🚀 Como Aplicar as Migrações

### **Passo 1: PostgreSQL Local (Replit)**

```bash
# Sincronizar schema local com as alterações
npm run db:push
```

### **Passo 2: Supabase (Banco de Dados Remoto)**

1. Acesse o **SQL Editor** do Supabase
2. Abra o arquivo `supabase-migration-add-fields.sql`
3. **Copie todo o conteúdo** e cole no SQL Editor
4. Clique em **Run** para executar

**Arquivo:** `supabase-migration-add-fields.sql`

---

## 📦 Arquivos Importantes (NUNCA DELETE!)

### 1. **supabase-complete-schema.sql**
Schema completo do Supabase (criar do zero)

### 2. **supabase-migration-add-fields.sql**
Migração incremental (adicionar campos faltantes)

### 3. **shared/db-schema.ts**
Schema local do PostgreSQL (Drizzle ORM)

### 4. **MIGRATION_GUIDE.md** (este arquivo)
Documentação completa das alterações

### 5. **SCHEMA_BACKUP.sql** (próximo arquivo)
Backup completo do schema atual

---

## 🔒 Checklist de Segurança ao Exportar

Antes de exportar o projeto sem histórico:

- [ ] ✅ Copiar `supabase-complete-schema.sql`
- [ ] ✅ Copiar `supabase-migration-add-fields.sql`
- [ ] ✅ Copiar `shared/db-schema.ts`
- [ ] ✅ Copiar este arquivo (`MIGRATION_GUIDE.md`)
- [ ] ✅ Copiar `SCHEMA_BACKUP.sql`
- [ ] ✅ Fazer backup das variáveis de ambiente (.env)
- [ ] ✅ Documentar credenciais do Supabase (URL e Anon Key)
- [ ] ✅ Testar import em ambiente limpo

---

## 🧪 Como Testar Após Migração

### 1. Testar Formulário Público

1. Acesse um formulário público
2. Preencha todos os campos (incluindo endereço completo)
3. Envie o formulário
4. Verifique no Supabase se os dados foram salvos:

```sql
SELECT 
  contact_name,
  contact_email,
  contact_cpf,
  contact_phone,
  address_cep,
  address_street,
  address_number,
  address_complement,
  address_neighborhood,
  address_city,
  address_state
FROM form_submissions 
ORDER BY created_at DESC 
LIMIT 1;
```

### 2. Testar Workspace

1. Crie uma nova página no Workspace
2. Verifique no Supabase se não há erros de tipo:

```sql
SELECT 
  id, 
  title, 
  created_at::text, 
  updated_at::text 
FROM workspace_pages 
ORDER BY created_at DESC 
LIMIT 1;
```

---

## ⚙️ Configuração Multi-Tenant

### Isolamento de Dados

Cada tenant (cliente) tem suas próprias credenciais do Supabase:

```typescript
// Tabela: supabase_config
{
  tenant_id: "dev-daviemericko_gmail_com",
  supabase_url: "https://axrvyrpefpntacuibyds.supabase.co",
  supabase_anon_key: "eyJhbGci...",
  supabase_bucket: "receipts"
}
```

**IMPORTANTE:** Sempre inclua `tenant_id` em todas as queries do Supabase!

---

## 🐛 Problemas Comuns e Soluções

### Problema 1: "Campos de endereço não aparecem no Supabase"

**Solução:**
```bash
# Execute a migração SQL no Supabase
# Arquivo: supabase-migration-add-fields.sql
```

### Problema 2: "Error: invalid input syntax for type bigint"

**Solução:**
```sql
-- Converter colunas BIGINT para TIMESTAMPTZ
-- Já incluído no arquivo supabase-migration-add-fields.sql
```

### Problema 3: "tenant_id is null em form_submissions"

**⚠️ ATENÇÃO: Backfill manual necessário!**

**Para projetos MULTI-TENANT** (vários tenants diferentes):
```sql
-- Backfill baseado no mapeamento form_tenant_mapping
-- Esta query é SEGURA e preserva isolamento multi-tenant
UPDATE form_submissions fs
SET tenant_id = ftm.tenant_id
FROM form_tenant_mapping ftm
WHERE fs.form_id = ftm.form_id
AND fs.tenant_id IS NULL;
```

**Para projetos SINGLE-TENANT** (apenas um tenant):
```sql
-- SUBSTITUA 'SEU_TENANT_ID' pelo ID correto do seu único tenant
-- Exemplo: 'dev-daviemericko_gmail_com'
UPDATE form_submissions 
SET tenant_id = 'SEU_TENANT_ID' 
WHERE tenant_id IS NULL;
```

**IMPORTANTE:** Sempre verifique seus dados antes de executar qualquer UPDATE!

---

## 📞 Suporte

Se você encontrar problemas:

1. Verifique os logs do servidor: `npm run dev`
2. Verifique os logs do Supabase (SQL Editor > Logs)
3. Consulte este documento (`MIGRATION_GUIDE.md`)
4. Verifique o schema local (`shared/db-schema.ts`)

---

## 🎉 Conclusão

Com estes arquivos e procedimentos, você pode:
- ✅ Exportar o projeto sem medo de perder dados
- ✅ Recriar o ambiente em qualquer lugar
- ✅ Manter Supabase e PostgreSQL sincronizados
- ✅ Garantir que todos os campos do formulário sejam salvos

**Última atualização:** 2025-11-25  
**Versão:** 1.0  
**Autor:** Replit Agent
