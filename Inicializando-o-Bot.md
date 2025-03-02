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