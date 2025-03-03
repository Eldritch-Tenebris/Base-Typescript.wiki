# Documentação Base TypeScript

## 📁 Estrutura de Pastas
A estrutura de pastas do projeto é organizada da seguinte forma:
```
.
├── .vscode/                  # Configurações do VS Code
│   ├── extensions.json      # Extensões recomendadas
│   ├── settings.json        # Configurações do editor
│   └── snippets.json        # Snippets personalizados
│
├── src/                     # Código fonte
│   ├── database/           # Configuração do banco de dados
│   │   ├── schemas/        # Schemas do MongoDB
│   │   └── index.ts        # Conexão com o banco
│   │
│   ├── discord/            # Módulos do bot
│   │   ├── base/          # Classes e utilitários base
│   │   ├── commands/      # Comandos do bot
│   │   ├── events/        # Eventos do Discord
│   │   └── responders/    # Handlers de interações
│   │
│   ├── functions/         # Funções utilitárias
│   ├── settings/          # Configurações do projeto
│   └── index.ts           # Ponto de entrada
│
├── .env                    # Variáveis de ambiente
├── .env.example           # Exemplo de variáveis
├── package.json           # Dependências e scripts
├── settings.json          # Configurações globais
└── tsconfig.json          # Configuração TypeScript
```

---

## 📦 Principais Diretórios
- `commands/` - Comandos slash e de contexto
- `events/` - Listeners de eventos do Discord
- `responders/` - Handlers de botões e menus
- `database/` - Configuração e schemas do MongoDB
- `settings/` - Configurações globais e ambiente

---

## 🔧 Arquivos de Configuração
- `.env` - Variáveis de ambiente (tokens, URLs)
- `settings.json` - Configurações globais (cores, emojis)
- `tsconfig.json` - Configuração do TypeScript
- `package.json` - Dependências e scripts NPM

---

## ⚡ Scripts Disponíveis
```bash
# Desenvolvimento
npm run dev         # Inicia com .env
npm run dev:dev    # Inicia com .env.dev

# Produção
npm run build      # Compila TypeScript
npm start         # Inicia versão compilada
```

---

## 🔗 Imports Personalizados
```ts
import { ... } from "#base";      // Base do Discord
import { ... } from "#database";  // Banco de dados
import { ... } from "#settings";  // Configurações
import { ... } from "#functions"; // Utilitários
```

---

## 🚀 Inicialização e Desenvolvimento

### Desenvolvimento
Para iniciar o projeto em modo desenvolvimento:
```bash
# Instalar dependências
npm install

# Iniciar com .env
npm run dev

# Ou iniciar com .env.dev
npm run dev:dev
```

### Compilação
Para compilar o projeto para produção:
```bash
# Compilar TypeScript para JavaScript
npm run build
```
O código compilado será gerado na pasta `build/`.

### Produção
Para iniciar o projeto compilado:
```bash
# Iniciar versão compilada
npm start

# Ou iniciar com variáveis de desenvolvimento
npm run start:dev
```

### Estrutura após compilação
```
build/
├── database/
├── discord/
├── functions/
├── settings/
└── index.js
```
> **Nota**: Certifique-se de ter todas as variáveis de ambiente configuradas no arquivo `.env` antes de iniciar o projeto.

---

## 💾 Banco de Dados (MongoDB)
Configure a URI no arquivo `.env`:
```env
MONGO_URI=mongodb+srv://<user>:<password>@<database>.mongodb.net
```

---

## 🛠️ Criando Recursos

### Comandos
```ts
import { createCommand } from "#base";
import { ApplicationCommandType } from "discord.js";

createCommand({
    name: "ping",
    description: "Responde com pong",
    type: ApplicationCommandType.ChatInput,
    async run(interaction) {
        interaction.reply({ content: "Pong!" });
    },
});
```

### Eventos
```ts
import { createEvent } from "#base";

createEvent({
    name: "Message Logger", 
    event: "messageCreate",
    run(message) {
        console.log(`Nova mensagem: ${message.content}`);
    },
});
```

### Responders
```ts
import { createResponder, ResponderType } from "#base";

createResponder({
    customId: "button_id",
    types: [ResponderType.Button],
    cache: "cached",
    async run(interaction) {
        interaction.reply({ content: "Botão clicado!" });
    },
});
```

---

## ⚙️ Configurações
As configurações principais ficam nos seguintes arquivos:
- `.env` - Variáveis de ambiente
- `settings/` - Configurações globais
- `tsconfig.json` - Configuração do TypeScript

---

## 📚 Recursos Avançados
- Parametrização de CustomIDs
- Sistema de cache para responders
- Tipagem automática de eventos
- Middleware para comandos
- Wildcards para rotas
- Transformação de parâmetros

---

## 🔗 Links Úteis
- [Discord.js Docs](https://discord.js.org/)
- [TypeScript Docs](https://www.typescriptlang.org/)
- [MongoDB Docs](https://www.mongodb.com/docs/)

# Instalação

## Opção 1 (Windows - Desenvolvimento): <a href="https://www.microsoft.com/en-us/windows" target="_blank">
  <img src="https://img.shields.io/badge/Windows%2010-%230078D4?style=flat-square" alt="Windows 10" />
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a2/Windows_logo_%28black%29.svg/1024px-Windows_logo_%28black%29.svg.png" alt="Windows Logo" style="height:20px;vertical-align:middle;"/>
</a>


> Clique <a href="https://raw.githubusercontent.com/Eldritch-Tenebris/Base-Typescript/main/installation/option1/setup.bat" download>aqui</a> para baixar o arquivo .bat para instalar.
