# Roteiro — vídeo de apresentação do Encomendinha (60–90s)

Vídeo curto para LinkedIn e GitHub. Formato vertical (9:16) para LinkedIn/Instagram; se for só para o GitHub/portfólio, gravar também em 16:9 com o mesmo roteiro. Tom direto, sem exagero: mostrar o produto funcionando vale mais que adjetivo.

**Antes de gravar:** celular com a loja de exemplo aberta (encomendinha.com.br/doce-lu), painel logado em outra aba, notificações ligadas. Gravar a tela do celular (ou espelhar no computador) e a fala por cima — ou falar para a câmera e cortar para a tela nas cenas indicadas. Legenda queimada no vídeo (muita gente assiste sem som).

---

## Roteiro cena a cena

### Cena 1 — Gancho (0–8s)
- **Tela:** você falando para a câmera, ou a landing page abrindo no celular.
- **Fala:** "Eu perdi o código-fonte do meu SaaS quando vendi meu computador antigo. Em um dia, eu reconstruí o sistema inteiro do zero. Deixa eu te mostrar."
- **Legenda:** "Perdi o código. Reconstruí tudo em um dia."

### Cena 2 — O problema (8–20s)
- **Tela:** conversa de WhatsApp genérica (montada, sem dados reais) rolando, ou a seção "Só no WhatsApp x Link na bio" da landing.
- **Fala:** "O Encomendinha é um link de encomendas para confeitarias. Hoje elas vendem pelo WhatsApp: o pedido some na conversa, a cliente desiste depois que o ingrediente já foi comprado e duas encomendas caem no mesmo sábado sem ninguém perceber."
- **Legenda:** "Vender bolo pelo WhatsApp cansa: pedido perdido, desistência sem sinal, agenda no caderno."

### Cena 3 — A vitrine (20–38s)
- **Tela:** vitrine da loja de exemplo no celular — rolar o cardápio, abrir um bolo, escolher tamanho e sabor (preço atualizando), adicionar ao carrinho, escolher a data.
- **Fala:** "Com o link na bio, a cliente escolhe sozinha: o bolo, o tamanho, o sabor, a data — já respeitando a antecedência e os dias que a confeiteira bloqueou. Sem baixar aplicativo e sem criar conta."
- **Legenda:** "A cliente monta o pedido sozinha, pelo link da bio."

### Cena 4 — O sinal no Pix (38–52s)
- **Tela:** tela do pedido com QR Code e Pix copia e cola; zoom no valor do sinal.
- **Fala:** "Para confirmar, ela paga o sinal no Pix — direto na conta da confeiteira, sem comissão e sem intermediário. O QR Code é gerado pelo próprio sistema, no padrão do Banco Central. E o preço é recalculado no servidor: ninguém encomenda bolo de 300 reais por 1 real mexendo na requisição."
- **Legenda:** "Sinal no Pix direto na conta dela. Sem comissão. Preço recalculado no servidor."

### Cena 5 — O painel (52–68s)
- **Tela:** notificação push de encomenda nova chegando; painel com a encomenda, agenda de produção e botão de mensagem pronta no WhatsApp.
- **Fala:** "A encomenda cai organizada no painel, com aviso no celular, agenda de produção do dia e mensagem pronta para responder a cliente. A confeiteira só confirma o sinal e produz."
- **Legenda:** "Ela só confirma e produz. O resto o sistema organiza."

### Cena 6 — Bastidores técnicos (68–82s)
- **Tela:** GitHub do projeto / editor com o código (sem mostrar chaves), ou os testes rodando no terminal — 78 passando.
- **Fala:** "Por baixo: Next.js, TypeScript e Supabase com segurança em todas as tabelas. Pix, QR Code e notificação push implementados no próprio projeto, sem biblioteca externa. São 78 testes automatizados, incluindo as migrations rodando num PostgreSQL de verdade."
- **Legenda:** "Next.js + TypeScript + Supabase · 78 testes · Pix e QR próprios"

### Cena 7 — Fechamento e CTA (82–90s)
- **Tela:** você de novo, ou a landing com o botão "Criar minha loja".
- **Fala:** "O produto está no ar em encomendinha.com.br, com 10 dias grátis. Ainda estou buscando a primeira confeiteira cliente — se você conhece uma, manda esse vídeo para ela. E se você é de tecnologia, o estudo de caso completo está no meu GitHub."
- **Legenda:** "encomendinha.com.br · 10 dias grátis · Estudo de caso no GitHub"

---

## Legenda do post (LinkedIn)

> Perdi o código-fonte do meu SaaS quando vendi meu computador antigo. O site continuava no ar, mas eu não tinha como corrigir um bug nem evoluir o produto.
>
> Em 11/12/2026 eu reconstruí o Encomendinha inteiro do zero: link de encomendas para confeitarias, com cardápio online, data validada pela agenda, sinal no Pix direto na conta da confeiteira (sem comissão) e painel com agenda de produção.
>
> Por baixo: Next.js 16 + TypeScript + Supabase (PostgreSQL com RLS), preço recalculado no servidor dentro do banco, Pix BR Code e QR Code gerados localmente sem biblioteca externa, assinatura via Asaas com tolerância de 3 dias e 78 testes automatizados — incluindo as migrations rodando num PostgreSQL embutido.
>
> Status honesto: produto no ar, ainda sem cliente real (a loja do vídeo é de exemplo). Próximo passo é a primeira confeiteira pagante.
>
> Estudo de caso completo no GitHub: github.com/JoaoVitorPru/encomendinha
> Produto: encomendinha.com.br

## Checklist de gravação

- [ ] Usar só a loja de exemplo `/doce-lu` (nenhum dado real de cliente — nem existe ainda)
- [ ] Esconder notificações pessoais e qualquer chave/token da tela
- [ ] Legenda queimada em todas as cenas
- [ ] Áudio limpo (fone com microfone já resolve); fala no ritmo natural, sem ler correndo
- [ ] Testar o fluxo antes: vitrine → pedido → Pix → painel, para não travar no meio da gravação
- [ ] Capa do vídeo: print da vitrine no celular com o texto "Reconstruí meu SaaS em um dia"
