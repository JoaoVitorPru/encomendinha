# Changelog

## 2026-12-11
- Repositório público de documentação criado.
- Análise completa do perfil @encomendinha.app, do site e do GitHub, com plano de crescimento (ver `analise-e-plano.md`).
- Instagram @encomendinha.app conectado à Central de Contas para retomada das postagens.
- Descoberto que o código-fonte original foi perdido com o computador antigo (vendido); o site segue no ar na Vercel, sem repositório conectado. Decisão: reconstruir o sistema.
- Mapeamento completo do site atual (rotas, textos, identidade visual, regras de negócio) como base da reconstrução.
- **Reconstrução iniciada — etapa 1 entregue:** fundação em Next.js (App Router, TypeScript, Tailwind), landing page fiel à atual com a identidade visual original, autenticação por e-mail/senha com Supabase preparada via variáveis de ambiente, páginas de termos e privacidade, robots/sitemap. Código em repositório privado, build de produção passando. Próximas etapas: banco de dados e loja, cardápio, vitrine pública, encomendas e agenda, assinatura via Asaas, admin e publicação no domínio.
- **Reconstrução — etapa 2 entregue:** schema completo do banco (lojas, produtos, grupos de opções, opções, encomendas, itens e assinaturas) com Row Level Security e trial de 10 dias criado automaticamente; onboarding guiado de criação da loja (slug com verificação de disponibilidade, WhatsApp, chave Pix, sinal e antecedência); painel da confeiteira com visão geral, cardápio completo (produtos e opções com preço adicional), lista de encomendas e configurações com pausa da vitrine. Migration testada em Postgres local, build de produção passando, código no repositório privado. Próxima etapa: vitrine pública `/[slug]` e fluxo de encomenda com sinal Pix.
