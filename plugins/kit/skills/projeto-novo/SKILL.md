---
name: projeto-novo
description: Use quando o usuário for começar um projeto novo de código, app, site ou automação (ex. "/projeto-novo", "vamos criar um app X", "começa um projeto novo", "cria a pasta do projeto", "quero fazer um site/jogo/ferramenta do zero"). Monta a pasta, o git, o CLAUDE.md e a nota de estado do projeto, e lembra do repositório privado no GitHub. Não serve para projeto que já existe nem para uma função nova dentro de um projeto.
---

# Projeto novo

Esta skill só monta o lugar do projeto. Se a ideia ainda não está clara,
converse antes: para que serve, quem usa e o que é "pronto" na primeira versão.

## 1. Nome, tipo e lugar

- O nome vem do usuário. Sem nome, sugira 2 ou 3 e espere ele escolher.
- Saiba o tipo: site, app, programa de PC, automação ou conteúdo. Se ele não
  disse, pergunte só isso. O tipo define o `.gitignore` e se a
  `seguranca-site` entra.
- Pasta dos projetos: use a que estiver no `CLAUDE.md` do usuário. Se não
  houver, pergunte uma vez onde ele quer guardar os projetos e ofereça anotar a
  resposta no `~/.claude/CLAUDE.md`.
- Se já existe uma pasta com esse nome, pare e pergunte: pode ser projeto antigo.

## 2. Criar

- `<pasta>/<Projeto>/docs` e `git init -b main`.
- `.gitignore` desde o início, com `.env`, `node_modules/`, `.venv/`, `dist/` e
  `__pycache__/`.
- `CLAUDE.md` na raiz do projeto, com até 30 linhas:

```markdown
# <Projeto>

<uma ou duas frases: o que é e para quem>

## Regras
- <o que nunca fazer neste projeto>
- Chaves e senhas só no `.env`, nunca no código nem no chat.

## Como rodar e testar
<comando, quando existir>

## Estado
Leia `docs/Estado.md` no começo e atualize no fim.
```

- `docs/Estado.md`:

```markdown
# Estado de <Projeto>
Atualizado em <AAAA-MM-DD>

## Feito
## Próxima etapa
## Decisões (e por quê)
## Precisa do usuário
```

## 3. Fechamento

Responda em poucas linhas o que foi criado e onde. Termine lembrando de criar um
repositório **privado** no GitHub: quando existir, você liga o remoto e envia.
Não crie o repositório sem ele pedir, e nunca público por conta própria.

Se o projeto tiver login, cadastro, formulário, pagamento ou dados de pessoas,
avise que a `seguranca-site` entra desde o começo.
