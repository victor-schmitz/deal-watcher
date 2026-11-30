# Notas de implementação

## Fontes

- Canais públicos do Telegram costumam expor posts em `https://t.me/s/<canal>`. Verifique se a página retorna mensagens recentes e se o parser captura texto, links e ID (`data-post`). A página geralmente mostra apenas uma janela das mensagens mais recentes; canais muito ativos podem exigir consultas mais frequentes ou outro método.
- O X pode exigir acesso à API. Espelhos RSS públicos podem funcionar, mas são serviços de terceiros: podem atrasar, bloquear acesso ou desaparecer. Teste o feed real e monitore erros. Não use resultado de busca como substituto de feed em produção.
- Prefira fontes especializadas no produto e com links de compra utilizáveis. Verifique localização, moeda e vendedor. Evite alertas de acessórios ou jogos quando o pedido é pelo console.

## Telegram

- `sendMessage` precisa do token do bot e do ID do chat. O usuário deve enviar `/start` ao bot primeiro.
- Tokens são senhas do bot. Solicite entrada local ou armazenamento seguro, com acesso restrito. Não inclua tokens, chat IDs ou logs pessoais no pacote compartilhado.
- Para parar lembretes mediante resposta, leia `getUpdates` com offset persistido e associe mensagens ao chat correto. `getUpdates` e webhook são mutuamente exclusivos; um bot já operado por outro serviço pode consumir as mensagens. Nesse caso, use um bot dedicado, sem alterar a integração existente.
- Envie o alerta inicial assim que detectar a oferta. Grave o estado somente após confirmação de envio; se falhar, tente de novo. Lembretes podem reunir ofertas pendentes em uma mensagem por intervalo para evitar excesso. Resposta ao bot encerra os lembretes pendentes.
- Heartbeat de ausência de ofertas deve ter intervalo próprio e não substituir o alerta. Se houver uma oferta pendente com lembretes ativos, o heartbeat é redundante.

## Execução e encerramento

- No macOS, `launchd` com `StartInterval` pode executar verificações periódicas na sessão do usuário. O computador precisa estar acordado e conectado. Para alertas 24 horas por dia, use um ambiente sempre ligado escolhido pelo usuário.
- Na primeira execução, registre os IDs atuais sem alertar. Em execuções futuras, compare IDs e mantenha um histórico limitado. Salve o estado de forma atômica para evitar perda ou duplicação após falha.
- Ao encerrar, descarregue o job e remova ou desative o arquivo em `~/Library/LaunchAgents`, para que ele não volte após login. Preserve código e histórico se o usuário não pedir exclusão.
