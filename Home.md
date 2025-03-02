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