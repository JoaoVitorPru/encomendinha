# Encomendinha — estudo de caso

> SaaS de encomendas para confeitarias, criado por **João Vitor Manoel Prudencio** (Joinville/SC).
> No ar em [encomendinha.com.br](https://encomendinha.com.br) · Instagram [@encomendinha.app](https://www.instagram.com/encomendinha.app) · Loja de exemplo: [encomendinha.com.br/doce-lu](https://encomendinha.com.br/doce-lu)
>
> **Status honesto (11/12/2026):** produto reconstruído do zero e publicado, ainda **sem cliente real** — a loja `/doce-lu` é de exemplo, criada pelo próprio dono para teste e demonstração. O próximo passo do projeto é conquistar a primeira confeiteira pagante.

![Landing page do Encomendinha no desktop](imagens/landing-desktop.png)

## 1. O problema

Quem vende bolo por encomenda geralmente vende pelo WhatsApp. Funciona até certo ponto, mas cobra caro no dia a dia:

- **O pedido some na conversa.** Sabor, tamanho, data e endereço ficam espalhados em dezenas de mensagens; na hora de produzir, a confeiteira precisa reler tudo — e é fácil errar um detalhe.
- **Desistência depois do ingrediente comprado.** Sem sinal, a cliente pode simplesmente sumir. Quem fica com o prejuízo é a confeiteira.
- **Agenda no caderno (ou na cabeça).** Duas encomendas grandes caem no mesmo sábado e ninguém percebe até ser tarde. Também não há limite de quantos pedidos cabem num dia.
- **Atendimento repetitivo.** Preço, opções, "você entrega?", "tem vaga para sábado?" — as mesmas perguntas, todos os dias, tirando tempo da produção.

Marketplaces de delivery não resolvem: eles são feitos para comida pronta, cobram comissão por pedido e não lidam com antecedência, sinal nem agenda de produção. O Encomendinha nasceu para esse buraco específico: **encomenda com data marcada e sinal pago**.

## 2. A solução

Um link de encomendas para a bio do Instagram da confeiteira:

1. **Ela monta o cardápio** — produtos com foto e preço, grupos de opções (tamanho, sabor, recheio) com valor adicional por escolha, antecedência mínima, limite de encomendas por dia, taxa de entrega e dias bloqueados (feriado, férias, agenda lotada).
2. **A cliente escolhe sozinha** — abre a vitrine pública (`encomendinha.com.br/nome-da-loja`), monta o pedido com as opções, escolhe a data (já respeitando antecedência, dias bloqueados e vagas do dia), informa nome, WhatsApp e retirada ou entrega. Sem baixar aplicativo e sem criar conta.
3. **O sinal cai direto na conta dela** — a tela final mostra QR Code e Pix copia e cola do valor do sinal (percentual configurável), gerados localmente para a chave Pix da própria confeiteira. **O dinheiro não passa pela plataforma e não há comissão por encomenda.**
4. **Ela só confirma e produz** — a encomenda cai no painel com tudo organizado; um aviso push chega no celular dela; mensagens prontas de WhatsApp (confirmar sinal, avisar que ficou pronta, lembrar da entrega, pedir avaliação) saem com um toque.
5. **A cliente acompanha pelo link** — página do pedido com linha do tempo de status (aguardando sinal → confirmada → em produção → pronta → entregue), Pix do sinal enquanto aguarda, opção de repetir a encomenda e avaliação pós-entrega que aparece na vitrine.

Do lado da confeiteira, o painel ainda tem agenda de produção (o que entregar hoje e amanhã), relatório do mês (vendido, ticket médio, a receber), cupons de desconto, produto em destaque e selo "mais pedido" calculado das encomendas reais.

**Modelo de negócio:** plano único de **R$ 39,90/mês**, tudo incluso, com **10 dias de teste grátis sem cadastrar cartão**, sem comissão por encomenda e sem fidelidade. A assinatura é cobrada via Asaas (Pix, boleto ou cartão na fatura).

| Vitrine pública (celular) | Landing page (celular) |
|---|---|
| ![Vitrine da loja de exemplo no celular](imagens/vitrine-mobile.png) | ![Landing page no celular](imagens/landing-mobile.png) |

## 3. A reconstrução: perder o código e refazer do zero

A parte mais incomum deste projeto: **o código-fonte original foi perdido**. O Encomendinha já existia e estava no ar na Vercel, mas o computador onde ele foi desenvolvido foi vendido — e o repositório não tinha sido enviado para o GitHub. Restou o site publicado, sem como corrigir um bug, mudar um preço ou evoluir o produto.

Em 11/12/2026, a decisão foi reconstruir o sistema inteiro em um dia de trabalho intenso, a partir do que ainda existia: o site no ar.

### Como foi refeito

1. **Mapeamento do site publicado.** Antes de escrever código, o site atual foi percorrido por completo: rotas, textos, identidade visual (cores, fontes, tom), regras de negócio (trial, sinal, antecedência), preço e páginas legais. Esse mapa virou a especificação da reconstrução — o objetivo era o produto novo ser reconhecível como o mesmo Encomendinha, só que com o código de volta nas mãos do dono.
2. **Reconstrução em etapas entregáveis.** Em vez de um "big bang", o sistema foi refeito em camadas, cada uma com build e testes passando antes da próxima:
   - *Etapa 1:* fundação em Next.js, landing fiel à original, autenticação e páginas legais.
   - *Etapa 2:* schema do banco com Row Level Security, onboarding da loja e painel (cardápio, encomendas, configurações).
   - *Etapa 3:* vitrine pública, fluxo de encomenda com preço recalculado no servidor, Pix/QR gerados localmente e fluxo de status no painel.
   - *Etapa 4:* assinatura via Asaas com webhook idempotente, status efetivo com tolerância, Web Push e mensagens prontas de WhatsApp.
   - *Etapa 5:* Supabase real religado, loja de exemplo funcionando, redesign premium da landing e da vitrine com prints reais do produto em molduras de celular.
3. **Melhorias no mesmo dia.** Com a base de volta, entraram no mesmo dia: upload de foto pelo celular com compressão no aparelho, agenda de produção hoje/amanhã, lembrete push na véspera, compartilhamento bonito (OpenGraph), catálogo de exemplo no cadastro, tutorial de primeiros passos, demonstração animada e comparativo na landing, taxa de entrega configurável, bloqueio de datas, relatório do mês, acompanhamento do pedido por link, repetir encomenda, avaliações pós-entrega, cupons de desconto, produto em destaque, selo "mais pedido", aviso de vagas restantes e painel administrativo do dono.
4. **Troca em produção.** A versão reconstruída assumiu o domínio `encomendinha.com.br`; o projeto antigo da Vercel foi mantido (não apagado) como referência.

### O que a perda ensinou (e mudou no processo)

- **Código fora do GitHub é código em risco.** Hoje o app vive em repositório privado com commits frequentes, e este repositório público documenta o produto, as decisões e o changelog.
- **O site no ar é uma especificação viva.** Mapear o comportamento publicado antes de codar evitou reinventar regras que já estavam decididas (trial de 10 dias, sinal percentual, tom dos textos).
- **Reconstruir é uma chance de corrigir a arquitetura.** A versão nova nasceu com preço recalculado no servidor, RLS em todas as tabelas e testes automatizados — coisas que um MVP apressado costuma deixar para depois.

## 4. Arquitetura

```mermaid
flowchart TB
    subgraph Cliente["Cliente da confeiteira (sem login)"]
        VIT["Vitrine pública /[slug]<br/>cardápio, opções, carrinho, checkout"]
        PED["Página do pedido /pedido/[id]<br/>status, Pix do sinal, avaliação"]
    end

    subgraph Confeiteira["Confeiteira (login e-mail/senha)"]
        PAINEL["Painel /painel<br/>cardápio, encomendas, agenda,<br/>cupons, avaliações, relatório, assinatura"]
    end

    subgraph App["Next.js 16 (App Router) na Vercel"]
        LAND["Landing page + SEO"]
        ACTIONS["Server Actions<br/>revalidação de entrada"]
        WH["Webhook /api/webhooks/asaas"]
        CRON["Cron /api/cron/lembretes"]
        PIX["Pix BR Code + QR Code<br/>gerados localmente"]
        PUSH["Web Push próprio<br/>(VAPID + aes128gcm)"]
    end

    subgraph Supabase["Supabase (PostgreSQL)"]
        AUTH["Auth (e-mail/senha)"]
        DB[("Tabelas com RLS<br/>lojas, produtos, opções,<br/>encomendas, itens, assinaturas,<br/>cupons, avaliações…")]
        RPC["RPCs seguras<br/>criar_encomenda (recalcula preço),<br/>vitrine_disponibilidade,<br/>encomenda_pagamento, avaliar…"]
        STORAGE["Storage bucket fotos<br/>escrita só da dona"]
    end

    ASAAS["Asaas<br/>assinatura R$ 39,90/mês<br/>(Pix/boleto/cartão)"]
    BANCO["Banco da confeiteira<br/>sinal via Pix direto,<br/>sem intermediário"]

    VIT --> ACTIONS --> RPC
    PED --> RPC
    PAINEL --> ACTIONS
    ACTIONS --> DB
    AUTH --- PAINEL
    RPC --- DB
    PAINEL --> STORAGE
    ACTIONS --> PIX --> PED
    PED -. "paga o sinal" .-> BANCO
    PAINEL --> ASAAS
    ASAAS --> WH --> RPC
    CRON --> PUSH --> PAINEL
    ACTIONS --> PUSH
```

**Stack real:**

| Camada | Tecnologia |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack, Cache Components) + React 19 + TypeScript |
| Estilo | Tailwind CSS v4 (tema próprio: creme, cacau, verde e rosa; fontes Fraunces + Figtree) |
| Banco e autenticação | Supabase — PostgreSQL com Row Level Security, Auth por e-mail/senha (`@supabase/ssr`), Storage para fotos |
| Assinatura | Asaas (fatura Pix/boleto/cartão) + webhook idempotente com auditoria |
| Pix do sinal | BR Code/EMV e QR Code gerados localmente, sem intermediário e sem biblioteca externa |
| Notificações | Web Push próprio (VAPID + aes128gcm implementados no projeto, sem dependência) |
| Hospedagem | Vercel (app) + Supabase (banco) |
| Testes | `node:test` — 78 testes, incluindo migrations rodando em PostgreSQL embutido (PGlite) |

Detalhe importante de desenho: **as únicas dependências de runtime são Next.js, React e o cliente do Supabase**. Pix, QR Code e Web Push — que muita gente resolveria instalando pacotes ou contratando serviço — foram implementados no próprio projeto e são cobertos por testes. Isso reduz superfície de falha e custo, e o sinal da cliente nunca depende de um terceiro estar no ar.

## 5. Decisões técnicas e porquês

### Preço nunca vem do navegador — recalculado no servidor, dentro do banco

O checkout envia apenas `produto_id`, quantidade e ids das opções escolhidas. **Nenhum preço sai do navegador.** A encomenda é criada por uma RPC no PostgreSQL (`criar_encomenda`) que recalcula tudo: preço base + adicionais das opções, subtotal, taxa de entrega, desconto de cupom, total e o sinal pela porcentagem da loja. A mesma RPC valida produto ativo *daquela* loja, opções pertencentes ao produto, mínimo/máximo por grupo, data respeitando antecedência e dias bloqueados, limite de encomendas por dia e rate limit por WhatsApp/loja — com lock por loja para pedidos simultâneos não furarem o limite do dia nem o teto de usos de um cupom.

*Por quê:* a vitrine é pública e sem login. Se o preço viesse do cliente, bastaria adulterar a requisição para encomendar um bolo de R$ 300 por R$ 1. Colocar a regra no banco (e não só no servidor Next.js) significa que nem uma chamada direta à API do Supabase consegue criar encomenda com preço errado.

### RLS em todas as tabelas — e assinatura que a dona só lê

Row Level Security está ligada em todas as tabelas. A confeiteira só enxerga e altera a própria loja, produtos e encomendas (`auth.uid() = dona_id`). A leitura pública é mínima e deliberada: só o que a vitrine precisa mostrar (loja, produtos ativos e opções). Encomendas, itens, cupons e assinaturas **não têm leitura pública** — a cliente acessa o próprio pedido por RPC que devolve só os dados mínimos da tela de pagamento, sem expor WhatsApp, endereço ou observações.

Um detalhe que fecha uma porta óbvia: **a dona só lê a própria assinatura; quem escreve é o trigger que cria o trial e o webhook do Asaas no servidor.** Sem isso, bastaria um `PATCH` na API para a conta virar "ativa" para sempre.

### Pix sem intermediário, QR Code próprio

O sinal é um Pix estático no padrão BR Code/EMV do Banco Central, montado localmente: chave da confeiteira, valor do sinal, nome do recebedor e cidade normalizados (sem acento, nos limites da norma), txid derivado do id da encomenda e CRC16-CCITT. O QR Code também é gerado no projeto (modo byte, correção de erro nível M, versões 1–40, máscara escolhida pela penalidade da norma) e renderizado como SVG no servidor.

*Por quê:* intermediar o pagamento exigiria conta em gateway, taxa por transação e responsabilidade sobre dinheiro de terceiros — tudo contra a proposta de "sem comissão". Gerar o código localmente é grátis, funciona offline de terceiros e o dinheiro cai direto na conta da confeiteira. O preço dessa escolha é assumido e comunicado: a plataforma não confirma o pagamento automaticamente; a confeiteira confere no banco dela e clica em "Recebi o sinal" (a cliente envia o comprovante pelo botão de WhatsApp da tela do pedido).

A correção do QR não é "confia": os testes incluem um **decodificador independente** que lê o QR gerado, desfaz a máscara, exige síndromes Reed-Solomon zeradas e compara o texto decodificado com o payload Pix original. O CRC do Pix é testado contra os valores de referência do manual do BCB.

### Status efetivo da assinatura, com tolerância de 3 dias

Em vez de espalhar `if (vencida)` pelo código, existe **uma única função** que decide o que a assinatura vale agora — espelhada em SQL (`privado.calcular_status_assinatura()`) e TypeScript: `trial` (10 dias), `ativa`, `tolerancia` (3 dias depois do vencimento), `vencida`, `encerrando` (cancelada, mas dentro do período já pago) e `cancelada`. Vitrine e criação de encomenda consultam essa mesma verdade: trial, ativa, tolerância e encerrando aceitam pedidos; vencida e cancelada mostram aviso e recusam.

*Por quê:* confeiteira não pode perder encomenda de sábado porque a fatura venceu na sexta. A tolerância transforma um corte seco em respiro — e, como a regra vive num lugar só (banco + espelho tipado, ambos testados), painel, vitrine e RPC nunca discordam sobre se a loja está no ar.

O webhook do Asaas segue o mesmo espírito defensivo: valida o token, registra cada evento numa tabela de auditoria e é **idempotente** — reentrega do mesmo evento retorna "duplicado" e não muda nada. Pagamento confirmado ativa e estende o período; vencido marca inadimplente (quem decide o corte é a tolerância); estorno/chargeback encerra; cancelamento mantém o acesso até o fim do período pago.

### Testes com PostgreSQL embutido (PGlite)

As migrations não são testadas "na fé": a suíte aplica todas as 6 migrations num PostgreSQL real embutido (PGlite), simulando `auth.uid()` e os papéis do Supabase, e confere trial automático, status efetivo, webhook idempotente, vitrine recusando com assinatura vencida, cupom sem corrida, avaliação única por encomenda e policies do Storage. Somando Pix, QR, cálculo de preço, assinatura e parsing do webhook: **78 testes passando**, além de lint e build de produção.

*Por quê:* as regras mais críticas do produto (preço, RLS, assinatura) vivem no banco. Testar só o TypeScript deixaria justamente a parte que protege o dinheiro sem cobertura. PGlite dá um Postgres de verdade no teste, sem precisar de Docker nem de um projeto Supabase descartável.

### Outras decisões que valem menção

- **Snapshot nos itens da encomenda.** Nome, preço e opções são gravados como estavam no momento do pedido. Se a confeiteira mudar o preço do bolo amanhã, a encomenda de ontem continua mostrando o valor combinado.
- **Transição de status validada no banco.** Um trigger recusa qualquer salto fora do fluxo (aguardando sinal → confirmada → em produção → pronta → entregue, ou cancelada), mesmo que a chamada venha direto da API.
- **Link do pedido não enumerável.** A página `/pedido/[id]` usa o UUID da encomenda (122 bits aleatórios), tem `noindex` e `referrer: no-referrer` — a cliente acompanha sem login, sem expor o pedido para buscadores ou curiosos.
- **Push sem virar SSRF.** As inscrições de Web Push só aceitam endpoints de serviços conhecidos (FCM, Mozilla, Apple, Windows); o servidor não faz requisição para URL arbitrária cadastrada por terceiros.
- **Sem urgência inventada.** O aviso "só mais 1 vaga para sábado" só aparece quando o limite real da agenda está perto de fechar — quem decide é o banco, não um contador falso de marketing.
- **Funciona sem as integrações ligadas.** Sem chaves do Asaas/VAPID, nada é cobrado, nada quebra e o painel avisa. Isso permitiu reconstruir e testar tudo antes de religar as contas reais.

## 6. Funcionalidades (o que está no ar)

**Para a cliente da confeiteira (sem login, sem aplicativo):**
vitrine pública com cardápio, fotos, opções com preço adicional e avaliações; carrinho e checkout com data validada (antecedência, dias bloqueados, vagas restantes); cupom de desconto; taxa de entrega ou retirada; tela de Pix do sinal com QR Code e copia e cola; acompanhamento do pedido por link com linha do tempo; repetir encomenda; avaliação pós-entrega.

**Para a confeiteira (painel):**
onboarding guiado com catálogo de exemplo e tutorial de primeiros passos; cardápio completo com upload de foto pelo celular (compressão no aparelho); encomendas com detalhe, avanço de status e mensagens prontas de WhatsApp; agenda de produção de hoje e amanhã; bloqueio de datas e limite por dia; cupons; avaliações com opção de ocultar; relatório do mês; compartilhamento da loja (Web Share, copiar link, WhatsApp); aviso push de encomenda nova e lembrete na véspera; assinatura com status, dias restantes e regularização.

**Para o dono do Encomendinha:**
painel admin somente leitura (lojas, trials, vencimentos próximos, receita de assinaturas, encomendas recentes), restrito ao e-mail configurado.

![Vitrine da loja de exemplo no desktop](imagens/vitrine-desktop.png)

## 7. Números do projeto

Medidos no repositório do app em 11/12/2026:

| Métrica | Valor |
|---|---|
| Rotas | 22 páginas + 4 route handlers (webhook Asaas, cron de lembretes, confirmação de e-mail, logout) |
| Testes automatizados | **78 passando** (8 arquivos: Pix, QR Code, cálculo, assinatura, webhook, acompanhamento e migrations em PGlite) |
| Migrations | 6 versionadas (~2.700 linhas de SQL, incluindo RLS, RPCs e triggers) |
| Código | ~16 mil linhas no total (app, componentes, lib, testes e SQL) |
| Dependências de runtime | 5 (Next.js, React, React DOM, cliente Supabase e `server-only`) |
| Tabelas | 13+ (lojas, produtos, grupos/opções, encomendas, itens, assinaturas, cupons, avaliações, datas bloqueadas, eventos de cobrança, inscrições push, lembretes…) |
| Preço | R$ 39,90/mês · trial de 10 dias · 0% de comissão |
| Clientes reais | **0 ainda** — loja `/doce-lu` é de exemplo, do próprio dono |

## 8. Aprendizados

1. **Backup não é opcional, nem para projeto solo.** Perder o código-fonte custou uma reconstrução inteira. A lição virou processo: repositório desde o primeiro commit, documentação pública e changelog a cada melhoria.
2. **Regra de dinheiro mora no servidor — de preferência no banco.** Preço recalculado em RPC + RLS + assinatura somente-leitura para a dona fecham as três fraudes mais óbvias de um SaaS público sem login no checkout.
3. **Não intermediar pagamento é uma decisão de produto, não só técnica.** Pix direto significa zero comissão e zero burocracia de gateway — em troca, a confirmação do sinal é manual. Para o tamanho atual do produto, a troca vale a pena e é comunicada com clareza.
4. **Teste bom é o que roda a regra de verdade.** Postgres embutido e decodificador de QR independente pegam o tipo de erro que mock nenhum pega.
5. **Honestidade sobre o estágio do produto.** Não há cliente real ainda, e este documento diz isso em vez de enfeitar. A loja de exemplo é rotulada como exemplo na própria vitrine. Confiança, para uma confeiteira que vai colocar o link na bio dela, vale mais que prova social inventada.

## 9. Próximos passos

- **Primeira cliente real:** prospecção de confeitarias de Joinville/SC e retomada das postagens do @encomendinha.app com demonstração do fluxo.
- **Ligar a cobrança de verdade:** conta Asaas de produção conectada (hoje a integração está pronta e testada, aguardando as credenciais reais) e teste ponta a ponta do webhook em sandbox.
- **Operação:** backup agendado do banco, monitoramento de erros e rotina de suporte.
- **Produto, a partir do uso real:** as próximas funcionalidades serão priorizadas pelo que a primeira confeiteira pedir — não por achismo.

---

*Documentação viva: o histórico completo de entregas está no [changelog](changelog.md). Roteiro do vídeo de apresentação em [roteiro-video.md](roteiro-video.md).*
