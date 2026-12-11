# Encomendinha — seção pronta para o portfólio

> Copiar e colar. Ajustar só o tamanho conforme o espaço (versão curta no fim).

---

## Encomendinha — SaaS de encomendas para confeitarias

Link de encomendas para a bio do Instagram da confeiteira: a cliente monta o pedido, escolhe a data e paga o sinal no Pix direto na conta dela, sem comissão. Produto reconstruído do zero em um dia após a perda do código-fonte original — e já de volta no ar.

**Destaques técnicos**

- **Preço recalculado no servidor, dentro do banco:** o checkout público envia só ids e quantidades; uma RPC no PostgreSQL recalcula preço, taxa de entrega, cupom e sinal, valida agenda (antecedência, dias bloqueados, limite por dia) e aplica rate limit — nem chamada direta à API cria encomenda com preço adulterado.
- **PostgreSQL com Row Level Security em todas as tabelas:** a confeiteira só acessa os próprios dados; leitura pública mínima para a vitrine; a assinatura é somente-leitura para a dona (quem escreve é o webhook), fechando a fraude de "virar ativa" via API.
- **Pix BR Code e QR Code próprios, sem intermediário e sem biblioteca externa:** o sinal cai direto na conta da confeiteira; o QR é validado nos testes por um decodificador independente com verificação Reed-Solomon.
- **Assinatura Asaas com status efetivo único** (trial de 10 dias, ativa, tolerância de 3 dias, vencida, encerrando, cancelada) espelhado em SQL e TypeScript, e webhook idempotente com auditoria de eventos.
- **Web Push implementado no projeto** (VAPID + aes128gcm, sem dependência), com proteção contra SSRF nas inscrições.
- **78 testes automatizados** (`node:test`), incluindo as 6 migrations aplicadas num PostgreSQL embutido (PGlite) simulando os papéis do Supabase.
- **Só 5 dependências de runtime** (Next.js, React e cliente Supabase); ~16 mil linhas entre app, componentes, lib, testes e SQL; 22 páginas + webhook e cron.

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Supabase (PostgreSQL + RLS + Auth + Storage) · Asaas · Vercel

**Links:** [Produto no ar](https://encomendinha.com.br) · [Loja de exemplo](https://encomendinha.com.br/doce-lu) · [Estudo de caso](https://github.com/JoaoVitorPru/encomendinha/blob/main/docs/estudo-de-caso.md) · [GitHub](https://github.com/JoaoVitorPru/encomendinha) · [Instagram](https://www.instagram.com/encomendinha.app)

*Status: produto publicado e buscando a primeira cliente real (a loja `/doce-lu` é de exemplo, criada pelo próprio dono). Plano de R$ 39,90/mês, 10 dias grátis, sem comissão por encomenda.*

---

## Versão curta (card do portfólio)

**Encomendinha — SaaS de encomendas para confeitarias**
A cliente monta o pedido pelo link da bio, escolhe a data e paga o sinal no Pix direto na conta da confeiteira, sem comissão. Reconstruído do zero em um dia após a perda do código original.
Next.js 16 · TypeScript · Supabase (PostgreSQL + RLS) · Asaas · 78 testes automatizados
[encomendinha.com.br](https://encomendinha.com.br) · [Estudo de caso](https://github.com/JoaoVitorPru/encomendinha/blob/main/docs/estudo-de-caso.md)
