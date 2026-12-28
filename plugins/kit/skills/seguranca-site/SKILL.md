---
name: seguranca-site
description: Checagem de segurança de site ou app web antes de publicar e ao testar. Confere senhas e chaves expostas, dados de cliente visíveis, login e contas, formulários, LGPD e o que o site publicado mostra. Use sozinha, sem o usuário pedir, sempre que for criar, testar, publicar ou mudar um site/app web com login, cadastro, formulário, pagamento ou dados de pessoas; e para "/seguranca-site", "revisa a segurança do site", "o site está seguro?". Não precisa para página só estática sem formulário nem para loja hospedada em plataforma pronta (Nuvemshop, Shopify), onde basta o item 7.
---

# Segurança de site

## Quando rodar

- **Ao criar** um site com login, cadastro, formulário, pagamento ou dados de pessoas:
  aplique os itens enquanto constrói, não só no fim.
- **Ao testar** ou **antes de publicar** (deploy, abrir para gente real): rode a lista
  inteira e mostre o resultado.
- Site em plataforma pronta (Nuvemshop, Shopify): só o item 7.
- Página estática sem formulário nem dados: só os itens 1 e 6.
- Servidor ou API exposto na internet, mesmo de uso pessoal (MCP, robô, webhook): 1, 6, 8 e 9.

## Lista

1. **Segredos expostos.** Procure chaves, tokens, senhas e `.env` no código, no histórico
   do git e no que vai para o navegador (bundle `dist/`, `NEXT_PUBLIC_*`, `VITE_*`).
   Chave de serviço (Supabase service_role, Stripe secret, OpenAI etc.) nunca no front.
   `.env` no `.gitignore`. Repositório público = cuidado redobrado.
2. **Dados de cliente.** Quem consegue ler o quê? Banco com regra de acesso por usuário
   (ex.: RLS do Supabase ligado em toda tabela). API não devolve campo a mais (senha, CPF,
   endereço de outro cliente). Teste: logado como A, tente ver/alterar dado de B
   trocando o id na URL ou na requisição.
3. **Login e contas.** Senha com hash (nunca em texto), login por provedor pronto quando
   der, sessão expira, recuperação de senha não revela se o e-mail existe, limite de
   tentativas. Rotas de admin protegidas no servidor, não só escondidas na tela.
4. **Formulários e entradas.** Validar no servidor (o navegador não conta). Nada de montar
   SQL ou HTML com texto do usuário (injeção, XSS). Upload: tipo e tamanho limitados.
   Formulário público com proteção contra spam.
5. **Pagamento.** Só pelo provedor (Stripe, Mercado Pago, Pix do provedor). O site nunca
   recebe nem guarda número de cartão. Preço conferido no servidor, não confiado do front.
6. **Site publicado.** HTTPS; sem página de erro com detalhes técnicos; sem arquivos
   esquecidos acessíveis (`.git/`, `.env`, backups, `/admin` aberto); cabeçalhos básicos
   (CSP quando der). Dependências sem falha conhecida (`npm audit` / equivalente).
   Sem source maps públicos (`*.js.map` abrindo no site publicado mostra o código-fonte
   inteiro): desligar no build de produção ou não subir os `.map`.
7. **LGPD e conta.** Política de privacidade se coleta dado pessoal; pedir só o dado que
   precisa; aviso de cookies se usa rastreamento. Na plataforma pronta: senha forte e
   verificação em duas etapas na conta de admin, poucos usuários com acesso, apps
   instalados revisados (cada app lê dados dos clientes).
8. **Limite de pedidos (rate limit).** Login, cadastro, recuperação de senha, formulário
   público e toda rota que gasta dinheiro (IA, e-mail, SMS) com limite por IP ou por conta.
   Sem isso, um robô gera custo, derruba o serviço ou testa senhas à vontade. Na Cloudflare
   ou Vercel dá para pôr regra na borda; no código, middleware. Worker em `*.workers.dev` não
   aceita regra no painel: usar o binding `[[ratelimits]]`. Ele conta com atraso e por região,
   então teste com fluxo contínuo (~10 pedidos/s por ~20 s) e espere ver 429 em algum momento;
   um laço lento ou uma rajada de 0,5 s não dispara e engana o teste.
9. **Registro de erros.** Erro no servidor fica gravado em algum lugar que alguém olha
   (log da hospedagem, Sentry ou equivalente), sem gravar senha, token ou dado pessoal no
   log. Para o usuário, mensagem simples; o detalhe técnico vai só para o registro.

## Como entregar

- Em código: use `/security-review` para a varredura e
  complete com os testes práticos dos itens 2, 3 e 6, de preferência no site rodando.
- Resultado em tabela curta: item · ok / problema / não conferido · o que fazer. Diga
  o que não deu para conferir.
- Problema grave (segredo exposto, dado de outro cliente visível) é bloqueante: avise
  antes de publicar e não publique sem o ok do usuário.
- Corrigir o que não depende dele; o que depende (trocar chave vazada, ligar 2FA na
  conta) vai em "precisa de você".
