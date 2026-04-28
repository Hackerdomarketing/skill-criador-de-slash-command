# Criador de Slash Command — Skill para Claude Code

> Skill que ensina o Claude a criar slash commands personalizados para você, do zero até funcionar — sem precisar saber programar.

**Autor:** Rafa Marks — Founder, [Hackers Do Marketing](https://github.com/Hackerdomarketing) & Advantage Marketing Strategy

---

## O que é isso?

No Claude Code, você pode criar comandos próprios que começam com `/`. Por exemplo:

- `/deploy` — sobe seu projeto pro servidor
- `/criar-post` — cria um post no formato certo
- `/resumir` — resume o arquivo aberto

Esta skill ensina o Claude a criar esses comandos **pra você**, fazendo as perguntas certas, criando o arquivo correto no lugar certo, e testando antes de entregar.

---

## Como instalar

**Passo 1:** Baixe a pasta deste repositório ou clone com git:

```bash
git clone https://github.com/Hackerdomarketing/skill-criador-de-slash-command.git ~/.claude/skills/criador-de-slash-command
```

**Passo 2:** Reinicie o Claude Code (feche e abra uma nova conversa).

Pronto. A skill está instalada.

---

## Como usar

Numa conversa com o Claude Code, diga qualquer coisa parecida com:

- `"Cria um slash command"`
- `"Quero um comando /deploy"`
- `"Como faço um /resumir?"`
- `"Cria um /nome-do-comando que faça X"`

O Claude vai ativar esta skill automaticamente e te guiar pelos passos de criação.

---

## O que a skill faz

1. Pergunta o nome do comando, o que ele deve fazer, se recebe texto depois, e se é pra todos os projetos ou só pra um
2. Cria a pasta e o arquivo `SKILL.md` no lugar certo
3. Preenche o arquivo com as informações corretas
4. Instrui como testar
5. Lista os erros mais comuns pra evitar

---

## Compatibilidade

| Plataforma | Funciona? |
|---|---|
| Claude Code (Terminal) | Sim |
| Claude Code no VS Code | Sim |
| Claude Desktop | Sim |
| Claude Cowork | Sim |
| Claude.ai (site) | Não |

---

## Estrutura do repositório

```
criador-de-slash-command/
├── SKILL.md          # A skill em si — carregada automaticamente pelo Claude Code
├── assets/           # Imagens e recursos auxiliares
├── references/       # Documentação de referência
└── scripts/          # Scripts auxiliares
```