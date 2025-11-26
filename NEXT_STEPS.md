# 🚀 Próximos Passos - ExecutiveAI Pro

## ✅ O que foi feito

1. **✅ Schema Local Atualizado** (`shared/db-schema.ts`):
   - Adicionados 10 novos campos à tabela `form_submissions`
   - Campos de endereço: CEP, Rua, Número, Complemento, Bairro, Cidade, Estado
   - Campos de perfil: Instagram, Data de Nascimento
   - tenant_id agora é nullable (compatível com dados existentes)

2. **✅ Migração SQL para Supabase** (`supabase-migration-add-fields.sql`):
   - Adiciona todos os campos faltantes
   - Corrige tipos de dados das tabelas workspace (BIGINT → TIMESTAMPTZ)
   - Migração segura com conversões condicionais
   - SEM backfill automático (evita corrupção de dados)

3. **✅ Documentação Completa**:
   - `MIGRATION_GUIDE.md` - Guia passo a passo
   - `SCHEMA_DOCUMENTATION.md` - Referência completa do schema
   - `NEXT_STEPS.md` (este arquivo) - Próximos passos

4. **✅ PostgreSQL Local Sincronizado**:
   - Executado `npm run db:push` com sucesso
   - Schema local atualizado

---

## ⚠️ Problemas Identificados (Necessitam Atenção)

### 1. **Backend não envia `tenant_id`** 🔴 CRÍTICO

**Problema:**
- O backend (`server/formularios/routes.ts`) não está enviando `tenant_id` nas submissions
- Novos registros vão ter `tenant_id = NULL`
- **Risco de segurança:** Isolamento multi-tenant não está funcionando!

**Solução Necessária:**
Atualizar o backend para enviar `tenant_id`. Exemplo:

```typescript
// server/formularios/routes.ts - linha ~346
const syncResult = await leadSyncService.syncSubmissionToLead(
  {
    id: parsedData.id,
    formId: parsedData.formId,
    tenantId: req.session?.tenantId || 'default-tenant',  // ✅ ADICIONAR ISTO!
    contactPhone: parsedData.contactPhone,
    contactName: parsedData.contactName,
    contactEmail: parsedData.contactEmail,
    contactCpf: parsedData.contactCpf,
    totalScore: parsedData.totalScore,
    passed: parsedData.passed,
  },
  supabaseUrl,
  supabaseKey
);
```

### 2. **Backfill de `tenant_id` em dados antigos** 🟡 IMPORTANTE

**Problema:**
- Dados antigos (antes da migração) não têm `tenant_id`
- Precisam ser preenchidos manualmente

**Solução:**
Execute a query apropriada no Supabase SQL Editor:

**Para projetos MULTI-TENANT:**
```sql
UPDATE form_submissions fs
SET tenant_id = ftm.tenant_id
FROM form_tenant_mapping ftm
WHERE fs.form_id = ftm.form_id
AND fs.tenant_id IS NULL;
```

**Para projetos SINGLE-TENANT:**
```sql
-- SUBSTITUA 'SEU_TENANT_ID' pelo ID correto
UPDATE form_submissions 
SET tenant_id = 'SEU_TENANT_ID' 
WHERE tenant_id IS NULL;
```

---

## 📋 Checklist de Implementação

### Passo 1: Aplicar Migração no Supabase ✅ FAÇA AGORA

1. Acesse o **SQL Editor** do Supabase
2. Abra o arquivo `supabase-migration-add-fields.sql`
3. Copie **todo o conteúdo**
4. Cole no SQL Editor
5. Clique em **Run**
6. Verifique se não há erros

### Passo 2: Backfill de tenant_id (Opcional mas Recomendado)

1. Identifique se seu projeto é **multi-tenant** ou **single-tenant**
2. Execute a query apropriada (veja seção acima)
3. Verifique os dados:
   ```sql
   SELECT COUNT(*) as total,
          COUNT(tenant_id) as com_tenant,
          COUNT(*) - COUNT(tenant_id) as sem_tenant
   FROM form_submissions;
   ```

### Passo 3: Atualizar Backend para Enviar tenant_id 🔴 CRÍTICO

1. Edite `server/formularios/routes.ts`
2. Adicione `tenantId` ao objeto enviado para `syncSubmissionToLead`
3. Teste criando uma nova submission
4. Verifique no Supabase se `tenant_id` foi salvo

### Passo 4: Tornar tenant_id Obrigatório (Futuro)

**Somente depois** de concluir os passos 2 e 3:

```sql
-- Tornar tenant_id NOT NULL (execute SOMENTE após backfill)
ALTER TABLE form_submissions 
ALTER COLUMN tenant_id SET NOT NULL;
```

---

## 🧪 Como Testar

### Teste 1: Criar Nova Submission

1. Acesse um formulário público
2. Preencha **todos os campos** (incluindo endereço completo)
3. Envie o formulário
4. Verifique no Supabase:

```sql
SELECT 
  contact_name,
  contact_email,
  contact_cpf,
  contact_phone,
  tenant_id,  -- ⚠️ Deve ter valor (não NULL) após fix do backend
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

### Teste 2: Verificar Workspace

1. Crie uma nova página no Workspace
2. Verifique no Supabase se não há erros de tipo:

```sql
SELECT 
  id, 
  title, 
  pg_typeof(created_at) as tipo_created,
  pg_typeof(updated_at) as tipo_updated,
  created_at,
  updated_at
FROM workspace_pages 
ORDER BY created_at DESC 
LIMIT 1;
```

**Resultado esperado:** tipo deve ser `timestamp with time zone`

---

## 📦 Arquivos de Referência

| Arquivo | Descrição |
|---------|-----------|
| `supabase-complete-schema.sql` | Schema completo (criar do zero) |
| `supabase-migration-add-fields.sql` | Migração incremental (adicionar campos) ✅ USE ESTE |
| `MIGRATION_GUIDE.md` | Guia completo de migração |
| `SCHEMA_DOCUMENTATION.md` | Referência completa do schema |
| `NEXT_STEPS.md` | Este arquivo - Próximos passos |
| `shared/db-schema.ts` | Schema local (PostgreSQL Replit) |

---

## 🎯 Prioridades

### 🔴 CRÍTICO (Faça Agora)
1. **Executar migração SQL no Supabase** (`supabase-migration-add-fields.sql`)
2. **Atualizar backend para enviar tenant_id**

### 🟡 IMPORTANTE (Faça em Seguida)
3. **Fazer backfill de tenant_id** em dados antigos
4. **Testar formulário completo** (verificar se todos os campos salvam)

### 🟢 MELHORIAS FUTURAS
5. Tornar tenant_id NOT NULL (após backfill)
6. Adicionar validações de CPF no backend
7. Adicionar campos Instagram e Data de Nascimento no formulário (se necessário)

---

## 📞 Dúvidas?

Consulte:
- `MIGRATION_GUIDE.md` - Soluções para problemas comuns
- `SCHEMA_DOCUMENTATION.md` - Estrutura completa das tabelas
- Logs do servidor: `npm run dev`
- Logs do Supabase: SQL Editor > Logs

---

**Última atualização:** 2025-11-25  
**Status:** Migração pronta para execução, backend precisa de atualização  
**Autor:** Replit Agent
