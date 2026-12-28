---
name: orquestrar-economico
description: Use para tarefas grandes que vão precisar de vários agentes ou várias fases e podem estourar o limite de uso do plano (ex. "/orquestrar-economico", "faz isso gastando pouco", "divide em fases com orçamento", "audita e corrige tudo"). Planeja com custo estimado, roda em ondas pequenas com ajudantes baratos, salva o progresso e para perto de 80% do limite, deixando o prompt de retomada. Não serve para pedido curto.
---

# Orquestrar gastando pouco

Regra de ouro: **é melhor parar no meio, com tudo salvo, do que estourar o limite.**

## 1. Planejar (sem agentes)

1. Quebre a tarefa em unidades independentes, cada uma com um "pronto" claro.
2. Para cada unidade, escolha o mais barato que dá conta:
   - fazer direto aqui (unidade pequena ou que precisa do contexto desta conversa);
   - os ajudantes deste kit (podem aparecer com `kit:` na frente): `leitor`
     (busca e leitura curta), `analista` (leitura longa com relatório),
     `pesquisador-web` e `navegador`.
   - Agentes gerais (`general-purpose`, `Explore`) só se o usuário pedir: carregam
     muito mais contexto e custam bem mais.
3. Estime o custo de cada unidade (pequena / média / grande) e o total.
4. Mostre o plano no chat: unidades, quem faz, custo estimado, ondas. **Espere o ok.**

## 2. Arquivo de estado

Antes da primeira onda, crie `docs/estado-<tarefa>.md` no projeto:

```
# <tarefa>
Pedido original: <uma frase>
## Feito
## Pendente
## Decisões
## Arquivos alterados
## Prompt de retomada
```

Atualize ao fim de **cada** unidade, não só no fim da onda.

## 3. Executar em ondas

- No máximo **2 agentes por onda** (mais só se o usuário disser o número).
- Antes de cada onda, veja o uso do plano. Se você não tem como ver, peça ao
  usuário para olhar com `/usage`. Se a próxima onda pode passar de 80% do limite
  de 5 h ou do semanal, **não lance**: vá para o passo 4.
- Mande a cada agente só o que ele precisa (caminhos, o "pronto"), nunca a conversa inteira.
- Revisão: **um** revisor `analista`, com escopo curto (só o que mudou), no fim.

## 4. Parar

Para pelo limite, por pedido do usuário ("para") ou por terminar:
- Pedido do usuário: pare **na hora**, inclusive agentes rodando.
- Escreva no arquivo de estado o prompt de retomada: curto, mandando ler só esse
  arquivo e seguir do primeiro item pendente.
- Responda: o que ficou feito, onde está o estado, o prompt de retomada e o que
  falta, separado em "não precisa de você" e "precisa de você".
