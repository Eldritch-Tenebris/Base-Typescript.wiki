## Configuração do Banco de Dados
O projeto usa **MongoDB** com a biblioteca `mongoose`. Para configurar:
1. Defina a variável de ambiente `MONGO_URI` no arquivo `.env`:
   ```env
   MONGO_URI=mongodb+srv://<user>:<password>@<database>.subdomain.mongodb.net
   ```
2. A conexão com o banco ocorre no arquivo `src/database/index.ts`.

---

## Criando Comandos
Os comandos são criados no diretório `src/discord/commands/`. Exemplo de um comando básico:
```ts
import { createCommand } from "#base";
import { ApplicationCommandType } from "discord.js";

createCommand({
    name: "ping",
    description: "Retorna Pong!",
    type: ApplicationCommandType.ChatInput,
    async run(interaction) {
        interaction.reply({ content: "Pong!", ephemeral: true });
    },
});
```