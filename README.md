# OrçaPro — MVP inicial

Plataforma SaaS para criação e gestão de orçamentos, com estrutura de cliente, administrador e administrador plus.

## Stack
- Frontend: HTML, CSS e JavaScript separados.
- Backend: Node.js + Express.
- Banco: PostgreSQL/Supabase.
- Autenticação: Supabase Auth (JWT verificado no backend).

## Instalação
1. Instale Node.js 20 ou superior.
2. Crie um projeto no Supabase.
3. Execute `database/schema.sql` no SQL Editor.
4. Copie `.env.example` para `.env` e preencha as variáveis.
5. Edite `frontend/js/supabase-config.js` com a URL do projeto e a chave pública anon.
6. Execute `npm install`.
7. Execute `npm run check`.
8. Execute `npm start` e abra `http://localhost:3000`.

## Provisionamento inicial
O cadastro público não permite escolher funções administrativas. Após criar a conta do primeiro superadministrador no Supabase Auth, associe um registro em `profiles` e defina `role='admin_plus'` por procedimento controlado no SQL Editor. O perfil precisa existir para o middleware autorizar a sessão. Não use a service role no navegador.

Exemplo de provisionamento (substitua pelo UUID real do usuário):
```sql
insert into profiles(id, full_name, role, active)
values ('UUID-REAL-DO-USUARIO', 'Administrador principal', 'admin_plus', true)
on conflict (id) do update set role='admin_plus', active=true;
```

Para cliente, crie a empresa e o perfil com `role='client'` e `company_id` correspondente. O fluxo automatizado de onboarding ainda precisa ser implementado.

## O que já funciona nesta versão
- Site institucional responsivo.
- Páginas separadas para login e cadastro (Supabase Auth).
- Estrutura visual independente para cliente, administrador e administrador plus.
- Middleware de autenticação JWT e verificação de função no backend.
- Endpoint de listagem e criação de orçamentos para cliente autenticado.
- Cálculo de subtotal, desconto e total no backend.
- Dashboard do cliente alimentado pela API.
- Visão administrativa básica e listagem de administradores para admin_plus.
- Esquema SQL inicial e índices.

## Limitações importantes — não publicar como produto pronto
Esta entrega é um MVP de desenvolvimento, não um sistema pronto para produção nem uma auditoria de segurança.

Ainda pendente:
- Onboarding transacional para criar empresa/perfil após cadastro.
- CRUD completo de clientes e catálogo.
- Edição, envio, PDF, histórico de versões e página pública de orçamento com aprovação por token.
- RBAC granular com permissões customizadas.
- CRUD de administradores, convites seguros, redefinição de acesso e revogação de sessões.
- Auditoria administrativa completa e registro de eventos.
- Gestão real de assinaturas, cobrança e webhooks.
- Testes automatizados de integração, autorização e isolamento multiempresa.
- Política completa de RLS para todos os módulos.
- LGPD: política de privacidade, retenção, exportação e exclusão de dados.

O backend usa `SUPABASE_SERVICE_ROLE_KEY` depois de validar JWT e perfil. Isso ignora RLS durante as consultas do servidor; portanto, cada consulta precisa filtrar explicitamente por `company_id` e o código deve passar por revisão de segurança antes de produção. Não exponha essa chave.

## Segurança
- Nunca coloque `SUPABASE_SERVICE_ROLE_KEY` no frontend.
- Restrinja a origem CORS em produção.
- Configure HTTPS.
- Use logs protegidos e monitore falhas.
- Revise políticas RLS e execute testes negativos entre empresas e funções.
- Não permita cadastro público de administradores.
