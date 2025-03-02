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