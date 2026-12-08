# Sistema de ingressos — GitHub Pages + Supabase

## O que está incluído
- `index.html`: página pública do evento e solicitação de ingresso.
- `admin.html`: painel básico para listar ingressos e confirmar pagamento manual.
- `scanner.html`: leitor de QR Code pela câmera do celular.
- `config.js`: URL e chave pública (anon) do Supabase.
- `supabase/schema.sql`: tabelas, RLS e políticas iniciais.
- `supabase/functions/issue-ticket/index.ts`: emissão segura de ingresso.
- `supabase/functions/validate-ticket/index.ts`: validação e consumo atômico do ingresso.

## Configuração
1. Crie um projeto no Supabase.
2. No SQL Editor, execute `supabase/schema.sql`.
3. Em Project Settings > API, copie Project URL e anon/public key para `config.js`.
4. Faça deploy das Edge Functions:
   - `supabase functions deploy issue-ticket`
   - `supabase functions deploy validate-ticket`
5. Configure os secrets das Edge Functions:
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `TICKET_HMAC_SECRET` (segredo aleatório forte, no mínimo 32 bytes)
6. Publique os arquivos HTML e `config.js` no GitHub Pages.

## Importante sobre o fluxo de pagamento
Este pacote usa confirmação manual pelo administrador como ponto de partida. Não marque pagamentos como confirmados no navegador do comprador. Para PIX/cartão automático, integre um provedor por webhook no servidor/Edge Function, verificando assinatura e valor pago antes de chamar a emissão.

## Segurança
- Nunca coloque `service_role` ou `TICKET_HMAC_SECRET` no GitHub.
- A chave `anon` pode estar no frontend; proteja os dados com RLS.
- O MAC `0017ad00252c` é apenas um identificador de projeto, não é segredo criptográfico.
- QR Code é um token aleatório; a autorização depende da consulta ao servidor.
- A validação consome o ingresso com UPDATE condicional, impedindo reutilização concorrente.
- Exija HTTPS e autenticação Supabase para o painel administrativo.

## Limitações deste starter
Antes de usar em evento real, crie usuários no Supabase Auth e atribua o papel `admin` ou `door` na tabela `profiles`. Ajuste os preços, identidade visual, regras de lotes, emissão de PDF e integração de pagamento para sua operação. O painel demonstra a confirmação manual e não substitui um webhook financeiro.

## Primeiro administrador
Depois de criar um usuário em Authentication > Users, descubra o UUID dele e execute:
```sql
insert into public.profiles (id, role) values ('UUID-DO-USUARIO', 'admin');
```
Para cada operador da portaria, crie usuário no Auth e insira o UUID com papel `door`.

## Entrega do QR
Após a confirmação manual, o painel apresenta os QR Codes recém-emitidos e permite imprimir cada um. Guarde/entregue os ingressos com cuidado: o token não é recuperável a partir do hash salvo no banco. Se a tela for fechada antes de copiar/imprimir, será necessário implementar uma rotina administrativa segura de reemissão/cancelamento.
