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