# Monitorar Ofertas — skill para Codex

Skill em português para pesquisar fontes de promoções e montar um watcher de ofertas com alertas, deduplicação, lembretes e confirmação. Nasceu de um monitor de PS5 Slim que acompanhava perfis do X e canais do Telegram; a skill serve para outros produtos e destinos de alerta.

**Esta skill orienta o Codex a criar o monitor no ambiente da pessoa.** Ela não hospeda um serviço por conta própria nem vem com contas, tokens ou grupos fixos. Cada instalação exige pesquisa e configuração das fontes atuais.

## Instalar

Copie esta pasta `monitorar-ofertas` para `~/.codex/skills/monitorar-ofertas` ou instale-a a partir deste repositório com o gerenciador de skills da sua preferência. Reinicie a sessão do Codex se a skill não aparecer imediatamente.

## Usar

Exemplos de pedido:

> Use $monitorar-ofertas para acompanhar PS5 Slim no Brasil. Avise no Telegram quando aparecer por até R$ 3.000, verificando a cada 5 minutos.

> Quero monitorar passagens Recife–São Paulo para junho. Envie um alerta por e-mail se cair abaixo de R$ 700.

O Codex deverá pesquisar fontes acessíveis, implementar o monitor, testar a entrega e explicar os limites do ambiente escolhido. Para parar, peça para desligar o watcher; a skill orienta a desativar também o início automático.

## Privacidade

Nunca publique tokens de bot, IDs de chat, logs de mensagens, capturas com credenciais ou arquivos de configuração pessoais. Se um token foi exposto, revogue-o no serviço de origem e configure o novo token no monitor.

## Licença

MIT. Consulte [LICENSE](LICENSE).
