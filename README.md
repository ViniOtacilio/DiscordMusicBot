> ## Projeto descontinuado
>
> Bot de música em `discord.js` 11 (2017) + `ytdl-core`, sem manutenção desde 2019.
>
> - **O token do bot não está mais no código.** `bot.js` passou a ler
>   `process.env.DISCORD_TOKEN`. Atenção: o token ficou hardcoded em repositório
>   **público** desde 2019 e continua no histórico do Git, então deve ser
>   considerado vazado. **Regenere em Discord Developer Portal → Applications →
>   Bot → Reset Token.** Trocar o código não invalida um token já exposto.
> - Dependências: 54 alertas abertos no Dependabot, 8 `critical`, e 5 sem correção
>   publicada (`decompress`, `request`). `npm audit fix` não resolve — os alertas
>   são transitivos da árvore fóssil do `discord.js` 11.
> - Para reativar, o caminho é reescrever para `discord.js` 14 (slash commands e
>   intents substituem o handler de `message`) e trocar `ytdl-core`, que está
>   abandonado. Não há caminho de atualização incremental.

# DiscordMusicBot
Um bot onde você coloca o link de suas músicas e ele roda no seu servidor do aplicativo Discord!
