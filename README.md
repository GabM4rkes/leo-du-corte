# Barbearia Leo Du Corte — prévia (site + agendamento)

Prévia premium para o Gabriel avaliar antes de mostrar ao Leo. **Não publicada.**

## Rodar localmente
```bash
npm install
OWNER_PIN=123456 npm start   # http://localhost:3000  ·  painel em /painel
```
Troque o PIN pelo que quiser; sem `OWNER_PIN` o padrão de demo é `1234` (não usar em produção).

## O que tem
- Site premium: hero tela cheia, serviços em cards, galeria, sobre (freestyle + curso), horários, CTA, botão flutuante de WhatsApp.
- Agendamento em 4 passos: serviço → dia → horário → dados (+ campo de observação, ex.: "quero nevou").
- Pedido pendente reserva o horário por 2h; dono confirma/recusa em `/painel` (PIN); confirmado bloqueia pra todo mundo; recusado libera.
- Cliente consulta status pelo código do pedido; painel tem botão pra avisar no WhatsApp.
- Horários com pausa de almoço respeitada nos slots e no status aberto/fechado (America/Sao_Paulo):
  seg–qui 9h–11h30 e 13h30–20h30; sex 8h30–11h30 e 13h30–21h; sáb 8h30–11h30 e 13h30–18h30; dom fechado.

## Dados
- Verificados da página atual dele: Rua Stella, 130, São Sebastião do Paraíso/MG; WhatsApp (35) 98706-4360; Instagram @leoducorte_barbearia; horários acima.
- **Preços são de exemplo** (marcados na página) — trocar pelos reais com o Leo.
- **Fotos são de banco de imagem** (Unsplash) — trocar pelas fotos reais do Instagram dele ao fechar.

## Limitações (igual à demo da Freitas)
- Banco em arquivo JSON local (`data/db.json`): em hospedagem gratuita que reinicia, agendamentos podem se perder. Na entrega: banco de verdade (ex.: Supabase/Cloudflare D1) + hospedagem que não dorme.
- Notificação ao dono é pelo painel + links `wa.me` com mensagem pronta (sem API oficial do WhatsApp).
