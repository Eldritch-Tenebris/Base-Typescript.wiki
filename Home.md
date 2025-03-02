# Base Typescript Wiki

## Introdução
Este projeto utiliza a **Base Typescript**, uma estrutura modular para desenvolvimento de bots no Discord. Aqui você encontrará a documentação completa para estruturar, configurar e utilizar a base.

---

## Estrutura de Pastas
A estrutura de diretórios segue um padrão organizado para facilitar a manutenção e a escalabilidade do projeto:
```
.vscode/
src/
├── discord/
│   ├── base/
│   ├── commands/
│   ├── events/
│   ├── responders/
├── database/
│   ├── schemas/
├── settings/
│   ├── env.ts
│   ├── global.ts
│   ├── index.ts
.gitignore
package.json
tsconfig.json
README.md
```
Cada pasta tem um propósito específico, como `discord/` para comandos e eventos, `database/` para modelos de dados, e `settings/` para configurações globais.

---

## Configuração do Banco de Dados
O projeto usa **MongoDB** com a biblioteca `mongoose`. Para configurar:
1. Defina a variável de ambiente `MONGO_URI` no arquivo `.env`:
   ```env
   MONGO_URI=mongodb+srv://<user>:<password>@<database>.subdomain.mongodb.net
   ```
2. A conexão com o banco ocorre no arquivo `src/database/index.ts`.

### Estrutura de Banco de Dados
O projeto utiliza **mongoose schemas** para modelagem de dados. Exemplo:
```ts
import { Schema } from "mongoose";
import { t } from "../utils.js";

export const memberSchema = new Schema(
    {
        id: t.string,
        guildId: t.string,
        wallet: {
            coins: { type: Number, default: 0 },
        }
    },
    {
        statics: {
            async get(member: { id: string, guild: { id: string } }) {
                const query = { id: member.id, guildId: member.guild.id };
                return await this.findOne(query) ?? this.create(query);
            }
        }
    }
);
```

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

### Comandos com Opções
Os comandos podem ter opções e subcomandos:
```ts
import { createCommand } from "#base";
import { ApplicationCommandOptionType, ApplicationCommandType } from "discord.js";

createCommand({
    name: "gerenciar",
    description: "Gerenciar usuários",
    type: ApplicationCommandType.ChatInput,
    options: [
        {
            name: "usuário",
            description: "Selecione o usuário",
            type: ApplicationCommandOptionType.User,
            required: true
        }
    ],
    async run(interaction) {
        const user = interaction.options.getUser("usuário", true);
        interaction.reply({ content: `${user} gerenciado!`, ephemeral: true });
    },
});
```

---

## Eventos e Responders
### Criando um Evento
Os eventos são configurados na pasta `src/discord/events/`.
```ts
import { createEvent } from "#base";

createEvent({
    name: "Message Logger",
    event: "messageCreate",
    run(message) {
        console.log(`Mensagem recebida: ${message.content}`);
    },
});
```

### Criando um Responder
Responders são utilizados para interações com botões e menus.
```ts
import { createResponder, ResponderType } from "#base";

createResponder({
    customId: "ping/button",
    types: [ResponderType.Button],
    async run(interaction) {
        interaction.reply({ content: "Botão clicado!", ephemeral: true });
    },
});
```

---

## Ambiente e Configurações
O projeto usa `zod` para validar variáveis de ambiente. Exemplo de esquema de validação:
```ts
import { z } from "zod";

const envSchema = z.object({
    BOT_TOKEN: z.string().min(1),
    MONGO_URI: z.string().url(),
});

type EnvSchema = z.infer<typeof envSchema>;
export { envSchema, EnvSchema };
```

---

## Inicializando o Bot
O bot é inicializado pelo `bootstrap` no arquivo `src/index.ts`:
```ts
import { bootstrap } from "#base";
await bootstrap({ meta: import.meta });
```
Para rodar o bot em desenvolvimento:
```sh
npm run dev
```

---

## Outras Funcionalidades

### Intents do Discord
Os intents são necessários para capturar eventos específicos do Discord:
```ts
import { Client } from "discord.js";

const client = new Client({
    intents: ["Guilds", "GuildMembers", "MessageContent"]
});
```

---

## Conclusão
Essa é a estrutura inicial da **Base Typescript**.