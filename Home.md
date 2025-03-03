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

## <img src="https://img.shields.io/badge/Windows-Desenvolvimento-0078D6?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+CiAgPHBhdGggZmlsbD0iIzAwNzhENiIgZD0iTTEgM3Y4aDEwVjJMMSAzem0xMi0xdjloMTBWMWwtMTAgMXpNMSAxM3Y4bDEwIDF2LTlIMXptMTIgMHY5bDEwIDF2LTEwSDEzeiIvPgo8L3N2Zz4= " alt="Base-Typescript"> Opção 1 (Windows):


### Requisitos: 

- GitHub instalado;
- Node.js instalado;
- NPM instalado;
- Sistema Windows-10+ .

### Passo a passo:

> Abra seu cmd e execute o seguinte comando. 

```bash
cd %userprofile%\Desktop && mkdir Base-Typescript-Development && cd Base-Typescript-Development
``` 
( Continue com o CMD aberto! )

> Após fazer isso e obter sucesso, clique <a href="https://raw.githack.com/lipedevv/BaseTS-IR/main/development.js" download>aqui</a> para fazer o download do script de IR (Instalação Rápida), salve o na pasta que criamos em sua Área De Trabalho, logo execute o resto dos comandos.

```bash
node development.js
```

> Pronto agora use as setas ↑ ↓  para navegar entre as opções dispostas no script!


## <img src="https://img.shields.io/badge/Windows-Desenvolvimento-0078D6?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+CiAgPHBhdGggZmlsbD0iIzAwNzhENiIgZD0iTTEgM3Y4aDEwVjJMMSAzem0xMi0xdjloMTBWMWwtMTAgMXpNMSAxM3Y4bDEwIDF2LTlIMXptMTIgMHY5bDEwIDF2LTEwSDEzeiIvPgo8L3N2Zz4= " alt="Base-Typescript"> Opção 1 (Linux):


### Requisitos: 

- GitHub instalado;
- Node.js instalado;
- NPM instalado;
- Sistema Linux .

### Passo a passo:

> Abra seu acesso ssh e execute o seguinte comando. 

```bash
cd /root && mkdir Base-Typescript-Development && cd Base-Typescript-Development
``` 
( Continue com o acesso SSH aberto aberto! )

> Após fazer isso e obter sucesso, abra seu acesso SMTP e clique <a href="https://raw.githack.com/lipedevv/BaseTS-IR/main/development.js" download>aqui</a> para fazer o download do script de IR (Instalação Rápida), salve o na pasta que criamos no root, logo execute o resto dos comandos.

```bash
node development.js
```

> Pronto agora use as setas ↑ ↓  para navegar entre as opções dispostas no script!

