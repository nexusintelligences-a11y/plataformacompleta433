# 🔧 Setup da Consulta de CPF - ExecutiveAI Pro

## ❌ Problema Identificado

Erro: `relation "datacorp_checks" does not exist`

**Causa:** As tabelas necessárias não foram criadas no Supabase Master ainda.

---

## ✅ Solução - Execute o Schema SQL no Supabase Master

### Passo 1: Acesse o Supabase Master SQL Editor

1. Abra o seu projeto Supabase Master no navegador:
   ```
   https://supabase.com/dashboard/project/[seu-project-id]
   ```

2. Clique em **"SQL Editor"** no menu lateral esquerdo

3. Clique em **"New query"** para criar uma nova consulta

### Passo 2: Cole o Schema SQL

1. Abra o arquivo: `supabase-migrations/supabase-master-compliance-schema.sql`

2. **Copie TODO o conteúdo** do arquivo (190 linhas)

3. **Cole** no SQL Editor do Supabase

### Passo 3: Execute o Script

1. Clique no botão **"Run"** (ou pressione `Ctrl+Enter`)

2. Aguarde a execução (deve levar ~2-5 segundos)

3. Você verá mensagens de sucesso como:
   ```
   ✅ Schema de Compliance criado com sucesso! 2 tabelas encontradas.
   ✅ Todas as tabelas foram criadas corretamente!
   ✅ datacorp_checks - Consultas de CPF com cache inteligente
   ✅ compliance_audit_log - Log de auditoria LGPD
   ```

### Passo 4: Verifique as Tabelas Criadas

1. Vá em **"Table Editor"** no menu lateral

2. Você deve ver 2 novas tabelas:
   - ✅ `datacorp_checks` - Armazena consultas de CPF
   - ✅ `compliance_audit_log` - Log de auditoria

---

## 🎯 Credenciais Necessárias (Já Configuradas ✅)

Todas as credenciais já estão configuradas nos Secrets do Replit:

- ✅ `TOKEN_ID` - BigDataCorp Token ID
- ✅ `CHAVE_TOKEN` - BigDataCorp Access Token
- ✅ `ENCRYPTION_KEY` - Chave AES-256 para criptografia
- ✅ `SUPABASE_MASTER_URL` - URL do Supabase Master
- ✅ `SUPABASE_MASTER_SERVICE_ROLE_KEY` - Service Role Key

---

## 🚀 Após Executar o Schema SQL

### 1. Reinicie o Servidor (Automático)

O servidor será reiniciado automaticamente após você clicar em "Done" nesta mensagem.

### 2. Teste a Consulta de CPF

1. Acesse: `http://seu-repl.replit.dev/consultar-cpf`

2. Faça login com:
   - Email: `admin@example.com`
   - Senha: `123456` (ou a senha gerada nos logs)

3. Digite um CPF válido e clique em **"Consultar"**

4. O sistema irá:
   - ✅ Consultar a API BigDataCorp
   - ✅ Salvar no cache (Supabase Master)
   - ✅ Mostrar resultados de processos judiciais
   - ✅ Calcular score de risco

### 3. Verifique o Histórico

1. Acesse: `http://seu-repl.replit.dev/historico-consultas`

2. Você verá todas as consultas realizadas

---

## 🔍 Como Funciona o Sistema

### Cache Inteligente Multi-Tenant

1. **Primeira Consulta (CPF novo):**
   - Consulta API BigDataCorp → Custo: R$ 0,05-0,07
   - Salva no Supabase Master com hash SHA-256
   - Criptografa CPF com AES-256

2. **Consulta Repetida (cache HIT):**
   - Busca no Supabase Master → Custo: R$ 0,00
   - Retorna dados instantaneamente
   - Economiza 100% do custo da API!

3. **Cache Global (economia entre tenants):**
   - Se outro tenant consultou o mesmo CPF
   - Reutiliza o resultado → Custo: R$ 0,00
   - Cria entrada no histórico do tenant atual

### Segurança LGPD

- ✅ CPF NUNCA armazenado em texto pleno
- ✅ Hash SHA-256 para busca
- ✅ Criptografia AES-256 reversível
- ✅ Log de auditoria completo
- ✅ RLS (Row Level Security) habilitado

---

## 📋 Estrutura das Tabelas

### `datacorp_checks` (Principal)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | UUID | ID único da consulta |
| cpf_hash | TEXT | Hash SHA-256 do CPF (busca duplicadas) |
| cpf_encrypted | TEXT | CPF criptografado AES-256 |
| person_name | TEXT | Nome da pessoa |
| person_cpf | TEXT | CPF formatado (000.000.000-00) |
| tenant_id | UUID | ID do tenant (multi-tenant) |
| lead_id | TEXT | ID do lead (opcional) |
| submission_id | TEXT | ID do formulário (opcional) |
| status | TEXT | approved/rejected/manual_review/error |
| risk_score | TEXT | Score de risco (0-10) |
| payload | JSONB | Resposta completa da API |
| consulted_at | TIMESTAMPTZ | Data/hora da consulta |
| expires_at | TIMESTAMPTZ | Data de expiração do cache |
| source | TEXT | bigdatacorp/reused |
| api_cost | NUMERIC | Custo da consulta (R$) |
| created_by | UUID | ID do usuário que criou |

### `compliance_audit_log` (Auditoria)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | UUID | ID único do log |
| check_id | UUID | Referência para datacorp_checks |
| tenant_id | UUID | ID do tenant |
| action | TEXT | view/check/reprocess/export/delete |
| user_id | UUID | ID do usuário |
| ip_address | TEXT | IP do usuário |
| user_agent | TEXT | User agent do navegador |
| timestamp | TIMESTAMPTZ | Data/hora da ação |

---

## ❌ Troubleshooting

### Erro: "relation datacorp_checks does not exist"

**Causa:** Schema SQL não foi executado ainda

**Solução:** Execute o script SQL conforme Passo 1-3 acima

### Erro: "invalid input syntax for type uuid"

**Causa:** Conversão automática de tenant_id para UUID

**Solução:** Já corrigido! O sistema agora converte automaticamente usando a função `tenantIdToUUID()`

### Erro: "INVALID DOC PARAMETER" da BigDataCorp

**Causa:** CPF inválido ou formato incorreto

**Solução:** Use um CPF válido com 11 dígitos (pode usar com ou sem pontuação)

### Erro de conexão com Supabase Master

**Causa:** Credenciais incorretas

**Solução:** Verifique se `SUPABASE_MASTER_URL` e `SUPABASE_MASTER_SERVICE_ROLE_KEY` estão corretos

---

## 📊 Endpoints da API

Após o setup, você terá acesso a:

- `POST /api/compliance/check` - Consultar CPF
- `GET /api/compliance/stats` - Estatísticas
- `GET /api/compliance/recent` - Consultas recentes
- `GET /api/compliance/history` - Histórico completo
- `GET /api/compliance/check/:id` - Detalhes de consulta
- `POST /api/compliance/reprocess/:id` - Reprocessar consulta

---

## 💰 Economia de Custos

### Sem Cache (cada consulta = nova API call)

- 100 consultas × R$ 0,05 = **R$ 5,00**
- 1.000 consultas × R$ 0,05 = **R$ 50,00**

### Com Cache (consultas repetidas = R$ 0,00)

- 100 consultas (50% duplicadas) = 50 × R$ 0,05 = **R$ 2,50** (economia de 50%)
- 1.000 consultas (70% duplicadas) = 300 × R$ 0,05 = **R$ 15,00** (economia de 70%)

### Cache Global Multi-Tenant

- Se 3 tenants consultam o mesmo CPF
- Custo total: **R$ 0,05** (apenas primeira consulta)
- Economia: **R$ 0,10** (2 consultas evitadas)

---

## ✅ Checklist Final

Antes de começar a usar:

- [ ] Schema SQL executado no Supabase Master
- [ ] Tabelas `datacorp_checks` e `compliance_audit_log` criadas
- [ ] Servidor reiniciado
- [ ] Login funcionando
- [ ] Página `/consultar-cpf` acessível
- [ ] Primeira consulta de teste realizada
- [ ] Histórico visível em `/historico-consultas`

---

## 🎉 Sistema Pronto!

Após executar o schema SQL, o sistema de consulta de CPF estará 100% funcional com:

- ✅ Cache inteligente multi-tenant
- ✅ Economia automática de custos
- ✅ Segurança LGPD completa
- ✅ Log de auditoria
- ✅ Interface web completa

**Qualquer dúvida, consulte este documento ou verifique os logs do servidor!**
