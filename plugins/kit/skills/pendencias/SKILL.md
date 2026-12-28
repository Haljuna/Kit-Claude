---
name: pendencias
description: Use quando o usuário quiser ver ou atualizar o que está esperando por ele (ex. "/pendencias", "o que está pendente?", "o que falta eu fazer?", "o que precisa de mim?", "já testei X", "resolvi Y, tira da lista"). Mostra decisões, testes, contas a criar e envios que dependem do usuário, por projeto, e tira o que ele resolveu.
---

# Pendências

A lista fica num arquivo só: `~/.claude/pendencias.md`. Se não existir, crie com
um título e uma seção `##` por projeto, e avise onde ficou.

Entra na lista só o que **depende do usuário**: decidir, testar no aparelho,
criar conta ou chave, pagar, aprovar, publicar. O que você consegue fazer
sozinho não é pendência dele.

## Como mostrar

A lista pode estar velha. Antes de mostrar um item que dá para conferir (commit,
arquivo, envio ao GitHub), confira só lendo, sem mudar nada. O que já foi feito
sai da lista; diga isso em uma linha.

Primeiro o que tem data, depois por projeto, um item por linha:

```
**Com data**
- 03/12 (faltam 6 dias): <item>

**<Projeto>**
- [teste] <o que testar e onde>
- [decisão] <a pergunta, em uma frase>
- [conta] <conta, senha ou chave que só ele cria>
- [envio] <o que falta publicar ou enviar>
```

- Junte itens irmãos numa linha só.
- Item com mais de 7 dias: ponha "(desde DD/MM)".
- Nunca escreva senha, chave ou token na lista, só o nome do que falta.

## Quando ele resolver algo

"Testei X", "decidi Y", "pode tirar Z":

- Tire o item. Se a resposta trouxe algo que vale guardar (o teste falhou e
  como, a decisão tomada), anote no `docs/Estado.md` do projeto.
- Se a frase serve para mais de um item, pergunte qual.
- Item novo que apareceu na conversa e depende dele: acrescente com a data.
- Responda em uma linha o que mudou.
