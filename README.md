# Kit Claude

Skills e ajudantes em português para começar bem no Claude Code. Funciona no
terminal e na aba **Code** do aplicativo do Claude.

## O que vem

| Skill | Para quê |
|---|---|
| `instalar-seguro` | Lê o código de skills e plugins de terceiros antes de instalar |
| `projeto-novo` | Cria a pasta, o git, o `CLAUDE.md` e a nota de estado de um projeto |
| `seguranca-site` | Confere a segurança de site ou app antes de publicar |
| `pendencias` | Guarda e mostra o que está esperando por você |
| `orquestrar-economico` | Divide tarefa grande em fases sem estourar o limite do plano |

Ajudantes (agentes) baratos, que o Claude chama sozinho: `leitor`, `analista`,
`pesquisador-web` e `navegador` (este só no aplicativo).

## Instalar

Na aba **Code** do aplicativo (sessão local) ou no terminal, cole no Claude:

> Instale as skills deste repositório: https://github.com/Haljuna/Kit-Claude.
> Leia os arquivos antes e me diga se tem algo perigoso. Depois copie a pasta
> plugins/kit para ~/.claude/skills/kit. Se já existir uma pasta kit lá, me avise
> antes de trocar.

Permita quando ele pedir para gravar na pasta. Depois abra uma sessão nova, digite
`/` e procure por `kit:`.

Para atualizar, peça: "atualize o kit pelo repositório
https://github.com/Haljuna/Kit-Claude".

## Usar

Abra uma sessão nova. Peça normalmente ("começa um projeto novo") ou chame pelo
nome: `/kit:projeto-novo`.
