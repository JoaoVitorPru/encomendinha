# Encomendinha

SaaS de encomendas para confeitarias. A cliente escolhe o bolo no cardápio online, marca a data e paga o sinal via Pix direto na conta da confeiteira. A confeiteira só confirma e produz.

**No ar:** [encomendinha.com.br](https://encomendinha.com.br) · **Loja de exemplo:** [encomendinha.com.br/doce-lu](https://encomendinha.com.br/doce-lu) · **Instagram:** [@encomendinha.app](https://www.instagram.com/encomendinha.app)

![Landing page do Encomendinha](docs/imagens/landing-desktop.png)

## O problema

Vender por encomenda no WhatsApp cansa: o pedido some no meio da conversa, a cliente desiste depois que o ingrediente já foi comprado e duas encomendas caem no mesmo horário sem ninguém perceber.

## Como funciona

1. **Monte seu cardápio** — foto, preço, tamanhos e sabores, com valores adicionais por opção.
2. **Coloque o link na bio** — a vitrine fica no ar em minutos e a cliente escolhe sozinha, sem baixar nada.
3. **Receba com sinal pago** — o sinal via Pix cai direto na conta da confeiteira, sem comissão por encomenda.

Do lado da confeiteira: agenda de produção somando tudo o que precisa ser produzido em cada dia, aviso no celular a cada encomenda nova, cupons, avaliações das clientes, relatório do mês e mensagens prontas para o WhatsApp da cliente. A cliente acompanha o pedido por um link, com linha do tempo de status, e pode repetir a encomenda e avaliar depois da entrega.

## Modelo de negócio

- Plano único de R$ 39,90/mês, tudo incluso
- 10 dias de teste grátis, sem cadastrar cartão
- Sem comissão por encomenda e sem fidelidade

## Stack

O código do aplicativo fica em repositório privado; este repositório é a documentação pública do produto. A stack real:

| Camada | Tecnologia |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack, Cache Components) + React 19 + TypeScript |
| Estilo | Tailwind CSS v4, tema próprio (creme, cacau, verde e rosa), fontes Fraunces + Figtree |
| Banco e autenticação | Supabase — PostgreSQL com Row Level Security em todas as tabelas, Auth por e-mail/senha, Storage para fotos |
| Regras de negócio | RPCs no PostgreSQL: preço da encomenda recalculado no servidor (nenhum preço vem do navegador), disponibilidade da agenda, cupons, avaliações |
| Pix do sinal | BR Code/EMV e QR Code gerados localmente, sem intermediário e sem biblioteca externa |
| Assinatura | Asaas (Pix/boleto/cartão na fatura), webhook idempotente com auditoria, status efetivo com tolerância de 3 dias |
| Notificações | Web Push próprio (VAPID + aes128gcm implementados no projeto, sem dependência) |
| Hospedagem | Vercel (app) + Supabase (banco) |
| Testes e CI | 78 testes automatizados (`node:test`), incluindo as 6 migrations rodando em PostgreSQL embutido (PGlite), além de lint e build de produção — rodados no repositório privado do app a cada entrega |

São 22 páginas + webhook e cron, ~16 mil linhas entre app, componentes, lib, testes e SQL, e só 5 dependências de runtime (Next.js, React e o cliente do Supabase).

## Status

Produto **reconstruído do zero e publicado** em 11/12/2026. O código-fonte original foi perdido com o computador antigo (vendido) e o sistema foi refeito a partir do mapeamento do site que estava no ar — a história completa está no [estudo de caso](docs/estudo-de-caso.md).

Status honesto: **ainda não há cliente real**. A loja [/doce-lu](https://encomendinha.com.br/doce-lu) é de exemplo, criada pelo próprio dono para teste e demonstração (e rotulada como exemplo na própria vitrine). O próximo passo é conquistar a primeira confeiteira pagante; as próximas funcionalidades serão priorizadas a partir do uso real.

## Documentação

- [Estudo de caso](docs/estudo-de-caso.md) — problema, reconstrução, decisões técnicas, arquitetura e números do projeto
- [Roteiro do vídeo de apresentação](docs/roteiro-video.md) — vídeo de 60–90s para LinkedIn/GitHub
- [Seção pronta para o portfólio](docs/portfolio-encomendinha.md)
- [Análise e plano de crescimento](docs/analise-e-plano.md)
- [Changelog](docs/changelog.md)

---

Projeto criado e mantido por [João Vitor Manoel Prudencio](https://github.com/JoaoVitorPru), desenvolvedor de Joinville/SC.
