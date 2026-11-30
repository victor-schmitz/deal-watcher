---
name: monitorar-ofertas
description: Pesquisa fontes de promoções e cria ou ajusta um monitor contínuo de ofertas com alertas, filtros e confirmação. Use quando a pessoa quiser acompanhar um produto ou preço e ser avisada quando surgir uma oferta; não use para uma busca pontual de preço.
---

# Monitorar ofertas

Transforme o pedido em um monitor que realmente rode no ambiente disponível. Defina com a pessoa apenas o que não puder inferir: produto e variações aceitas, condição de alerta, destino das mensagens e frequência. Respeite os valores e canais que ela já indicou.

1. Pesquise fontes atuais relevantes ao produto e à região. Confirme a atividade recente e teste o acesso programático de cada fonte antes de incluí-la. Uma página encontrada por busca não prova que o watcher conseguirá lê-la continuamente.
2. Escolha uma forma de execução que atenda à rapidez pedida. Um processo local depende de o computador estar ligado e acordado; explique essa limitação. Para serviços de terceiros e espelhos de redes sociais, registre falhas e deixe clara a dependência.
3. Implemente filtro do produto, deduplicação por ID de publicação, estado persistente e linha de base inicial para não alertar sobre posts antigos. Inclua preço, cupom, condição de pagamento e link quando a fonte os trouxer. Não apresente o valor anunciado como preço confirmado no carrinho.
4. Configure a entrega escolhida e teste uma mensagem real. Guarde credenciais fora do código e do repositório. Para receber respostas via Telegram Bot API, use um bot dedicado ou uma integração que entregue essas respostas ao watcher; outro consumidor de `getUpdates` pode impedir o reconhecimento da resposta.
5. Se pedidos, implemente lembretes até confirmação e mensagens periódicas de funcionamento. Confirme que a resposta encerra os lembretes e que ausência de ofertas não gera alertas falsos.
6. Ative o agendamento, confira ao menos uma execução completa e entregue instruções para pausar ou desligar. Se a pessoa disser que comprou ou pedir para parar, desative o processo e a inicialização automática.

Para escolhas técnicas e erros observados no fluxo com Telegram, X e macOS, consulte [references/implementacao.md](references/implementacao.md) somente quando forem relevantes ao caso.
