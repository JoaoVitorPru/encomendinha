# Segurança — resumo público

Como o Encomendinha protege os dados das confeiteiras e das clientes delas.
(Resumo para o repositório público; o documento interno de auditoria fica no
repositório privado.)

- **Banco com Row Level Security em todas as tabelas.** Cada confeiteira só
  acessa as próprias lojas, produtos e encomendas — mesmo chamando a API
  direto. A ajudante convidada só lê encomendas/agenda e avança status.
- **Preço nunca vem do navegador.** A encomenda é criada por uma função no
  banco que recalcula itens, opções, cupom, taxa de entrega e sinal a partir
  do cardápio, com limite de encomendas por dia e rate limit contra abuso.
- **Assinatura não é editável pela usuária.** Só o webhook de pagamento no
  servidor muda o status, de forma idempotente (reentrega não duplica).
- **Segredos só no servidor**, comparados em tempo constante nos webhooks e
  no cron; a chave de serviço do banco nunca vai para o navegador.
- **Headers de segurança** em todas as rotas: Content-Security-Policy,
  anti-clickjacking (`frame-ancestors`), `nosniff`, HSTS em produção e
  `Referrer-Policy` restrita — a página do pedido não vaza o link em
  `Referer` e é `noindex`.
- **Fotos** sobem comprimidas do aparelho (sem metadados de localização)
  para um bucket com limite de tamanho/tipo e escrita só na pasta da dona.
- **O Pix do sinal vai direto para a chave da confeiteira** — a plataforma
  não recebe nem guarda esse dinheiro.
- **Backup com manifesto e checksum**, e restauração testada
  automaticamente (exporta de um banco, restaura em outro e confere as
  contagens).
- Logs estruturados com mascaramento de dados pessoais e segredos;
  monitoramento de erro opcional via Sentry.

Achou um problema de segurança? Fale com a gente pelo WhatsApp do site antes
de divulgar — a gente corrige e agradece.
