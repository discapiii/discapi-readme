# DiscAPI — Visão Geral e Funcionamento

> Este repositório existe **apenas para apresentar como a plataforma DiscAPI funciona**. Ele contém somente este arquivo de documentação: **nenhum código-fonte, script, configuração ou arquivo do sistema é publicado aqui**.

A **DiscAPI** é uma plataforma de dados do Discord em formato JSON e de **cards de perfil em SVG** (imagens dinâmicas prontas para colocar em sites, READMEs e aplicações).

## Links oficiais

- **Site e painel:** [https://www.discapi.site](https://www.discapi.site)
- **Documentação interativa (guia passo a passo e exemplos de uso):** [https://www.discapi.site/docs](https://www.discapi.site/docs)
- **Referência técnica OpenAPI / Scalar:** [https://www.discapi.site/api-docs.html](https://www.discapi.site/api-docs.html)
- **Status da plataforma em tempo real:** [https://www.discapi.site/status](https://www.discapi.site/status)
- **Comunidade e suporte no Discord:** [https://discord.gg/nxhHUJSsEF](https://discord.gg/nxhHUJSsEF)

---

## O que a DiscAPI faz

- **Perfil completo de usuários do Discord:** nome de exibição, nome de usuário, avatar, banner, cores de perfil, biografia, pronomes e data de criação da conta.
- **Badges avançadas:** lista completa de emblemas do usuário (incluindo badges de bots, conquistas e desenvolvedor), com imagens, raridade, histórico de conquistas e catálogo oficial.
- **Nitro e Boost:** identificação de assinatura Nitro ativa e de impulsionamento de servidor, incluindo imagens dos itens na wishlist (lista de desejos).
- **Contas conectadas:** redes e contas externas vinculadas ao perfil do Discord.
- **Histórico de mudanças:** registro de alterações de nome de usuário, avatar e banner ao longo do tempo.
- **Presença e atividades em tempo real:** status online, ausente, não perturbe ou offline, dispositivo conectado, jogos e atividades em execução, incluindo o que a pessoa está ouvindo no **Spotify**.
- **Consulta em lote:** permite buscar dados de até 10 usuários diferentes em uma única chamada.
- **Card de perfil em SVG:** imagem dinâmica de perfil com avatar, informações do usuário, status e badges, personalizável por cores.

---

## Como funciona na prática (passo a passo)

1. **Entre no site com sua conta do Discord.** O acesso ao painel usa o login oficial do Discord (OAuth). Você **não precisa informar o token do seu bot** para entrar no painel.
2. **Abra a página "Minhas Chaves".** Nela você cria sua chave de API, que sempre começa com o prefixo `dc_live_`. Por segurança, a chave completa aparece **uma única vez**, na hora da criação; depois disso o painel mostra apenas uma versão resumida dela.
3. **Configure as proteções da chave (opcional).** Você pode escolher escopos de permissão, limitar quais endereços de IP ou domínios podem usar a chave, definir data de expiração, rotacionar a chave (gerar uma nova invalidando a anterior sem perder seu plano) ou desativá-la.
4. **Use da forma que combina com o seu projeto:**
   - Se quiser apenas **exibir perfis ou cards em um site**, muitas rotas são públicas e nem precisam de chave nem de token de bot.
   - Se precisar consultar dados completos de membros em um servidor específico ou presença em tempo real, utilize sua chave de API nas requisições conforme explicado na [documentação oficial](https://www.discapi.site/docs).

---

## O token do seu bot é opcional

Existe uma dúvida comum sobre token, então deixamos claro aqui:

- **Para usar apenas em site, aplicativo ou card de perfil:** **não precisa adicionar token de bot nenhum.** Suas chaves de API já funcionam normalmente sem isso.
- **Para conectar e vincular o seu próprio bot ao painel:** aí sim você pode adicionar o token do seu bot na página **Minhas Chaves**. Quando o token é salvo (de forma criptografada), o painel passa a mostrar o **avatar do seu bot**, o status online dele e os cards de **quantidade de servidores** e **quantidade de usuários**. Sem esse token, esses itens do bot ficam ocultos no painel — e isso não impede o uso das chaves em sites ou cards.

**Observação importante sobre consultas a servidores e presença:** nas rotas protegidas de informações em servidor e presença, quem consulta os dados no Discord é o **bot oficial da DiscAPI** (e não o bot pessoal do usuário). Por isso, o **bot oficial da DiscAPI precisa estar presente no servidor** que está sendo consultado.

---

## Tipos de acesso e autenticação

| Tipo de acesso | Como funciona | Onde é usado |
| --- | --- | --- |
| **Chave de API (`dc_live_...`)** | A chave é enviada no cabeçalho de autorização da requisição (padrão Bearer). | Rotas protegidas de perfil em servidor, presença em tempo real e consulta de consumo da chave. |
| **Acesso público** | Não exige chave de API nem token de bot. | Consultas públicas de perfil, badges, histórico, catálogo de badges, card SVG de perfil, página de status e verificação de saúde da API. |

**Base oficial da API:** `https://api.discapi.site`

---

## Escopos e segurança da chave

Os escopos servem para limitar o que cada chave pode acessar:

| Escopo | O que permite acessar |
| --- | --- |
| `user.read` | Informações públicas de usuário |
| `badges.read` | Emblemas e catálogo de badges |
| `guild.read` | Dados de usuário dentro de um servidor (guild) |
| `presence.read` | Status, presença e atividades em tempo real |
| `usage.read` | Consulta do consumo e dos limites da própria chave |

Além dos escopos, cada chave conta com:

- **Lista permitida de IPs e domínios** (até 50 de cada) para que a chave só funcione nos lugares que você autorizar.
- **Data de expiração** opcional.
- **Rotação de chave** (troca da chave mantendo plano e regras).
- **Histórico de uso e logs** na página Minhas Chaves (quando foi usada, qual rota foi chamada e se houve sucesso ou erro).
- **Armazenamento seguro:** a DiscAPI guarda apenas uma assinatura criptográfica da chave, nunca o texto puro dela.

---

## Principais rotas (endpoints)

| Método | Caminho | Acesso | O que retorna |
| --- | --- | --- | --- |
| GET | `/v1/guild/:guildId/user/:userId` | Chave de API (`guild.read`) | Perfil completo de um usuário dentro de um servidor: badges, Nitro, Boost, presença e dados do card. |
| GET | `/v1/user/:userId` | Público | Dados do usuário em JSON (avatar, banners e informações básicas/avançadas). |
| GET | `/v1/user?ids=ID1,ID2` | Público | Busca em lote de até 10 IDs de usuários por chamada. |
| GET | `/v1/user/:userId/profile` | Público | Perfil detalhado: avatar, banner, cores, bio, pronomes, contas conectadas e badges. |
| GET | `/v1/user/:userId/badges` | Público | Badges detalhadas com imagens, raridade, histórico e indicação das badges possuídas no catálogo. |
| GET | `/v1/user/:userId/history` | Público | Histórico de alterações de nome de usuário, avatar e banner. |
| GET | `/v1/user/badges/catalog` | Público | Catálogo oficial com as badges públicas suportadas. |
| GET | `/v1/presence/:userId` | Chave de API (`presence.read`) | Status atual, dispositivo, atividades em execução e Spotify. |
| GET | `/v1/card/:userId` | Público | Card SVG dinâmico de perfil (495×195 pixels), pronto para uso como imagem. |
| GET | `/v1/me/usage` | Chave de API (`usage.read`) | Plano atual, consumo do ciclo, limites e informações da chave usada. |
| GET | `/api/status` | Público | Estado de funcionamento da API, banco de dados, bots do Discord e pagamentos. |
| GET | `/health` | Público | Verificação rápida de que a API está no ar. |

Para parâmetros extras (tamanho e formato de imagem, filtros, exemplos de resposta JSON e exemplos prontos de integração em JavaScript e Python), consulte a [documentação pública](https://www.discapi.site/docs).

---

## Card de perfil em imagem (SVG)

O card de perfil da DiscAPI é uma imagem dinâmica que pode ser colocada em **qualquer site** usando uma tag de imagem comum, sem precisar de chave de API e sem token de bot.

Ele pode ser personalizado pelos parâmetros do próprio endereço web (URL):

- **`bg`**: cor de fundo do card.
- **`text`**: cor do texto.
- **`nitro`**: cor do destaque de Nitro.
- **`status`**: indicador de status (`online`, `idle`, `dnd` ou `offline`).

Exemplo de endereço do card (basta trocar o final pelo ID do usuário do Discord):

https://api.discapi.site/v1/card/123456789012345678

---

## Planos e limites

| Plano | Limite de requisições por chave (ciclo) | Chaves ativas | Preço |
| --- | --- | --- | --- |
| **Free** | 1.000 | 1 chave | Grátis |
| **Pro** | 10.000 | 5 chaves | R$ 10,99 a cada 30 dias (via Pix) |
| **Enterprise** | 1.000.000 | 100 chaves | Sob consulta |

**Como funcionam os limites:**

- A **cota de requisições da chave** vale apenas para as rotas protegidas que exigem chave (principalmente a consulta completa de usuário em servidor). As **rotas públicas** (como perfil público e card SVG) **não descontam** dessa cota da chave.
- A cota **não zera automaticamente a cada mês no calendário**. Ela é renovada/zerada quando um pagamento Pix de plano pago é confirmado (o que também ativa ou estende o plano por mais 30 dias) ou mediante ajuste administrativo.
- Apagar uma chave e criar outra **não serve para burlar o limite**: o consumo anterior é somado na próxima chave criada.
- Existe também um **limite de segurança por minuto** (60 requisições por minuto) para evitar abuso. Quando esse ritmo é ultrapassado, a API responde pedindo para aguardar alguns segundos antes de tentar de novo.
- As formas de pagamento e ativação de plano são feitas dentro do próprio painel em **Faturamento**, com confirmação automática via Pix.

---

## Erros mais comuns e o que significam

| Código | Nome / Situação | O que fazer |
| --- | --- | --- |
| 401 | Chave ausente, inválida, inativa ou expirada | Verifique se a chave está correta, ativa e dentro da validade; gere ou rotacione em Minhas Chaves se necessário. |
| 402 | Plano expirado | Renove seu plano pelo painel em Faturamento. |
| 403 | Escopo insuficiente, IP ou domínio não autorizado | Revise os escopos, IPs e domínios permitidos nas configurações da sua chave. |
| 404 | Usuário não encontrado ou bot oficial fora do servidor | Confira se o ID do Discord está correto e se o bot oficial da DiscAPI está no servidor consultado (nas rotas de servidor). |
| 429 | Limite por minuto ou cota do ciclo atingida | Se for limite por minuto, aguarde alguns segundos indicados no cabeçalho da resposta. Se for cota do ciclo no Free, faça upgrade ou aguarde a renovação do plano. |

---

## Direitos autorais e uso deste material

**© 2026 DiscAPI — Todos os direitos reservados.**

- Este documento é disponibilizado **exclusivamente para apresentação, consulta e explicação do funcionamento da plataforma DiscAPI**.

<img width="797" height="911" alt="image" src="https://github.com/user-attachments/assets/e2f5f69f-f669-40ac-9657-844fbf897484" />
<img width="627" height="449" alt="image" src="https://github.com/user-attachments/assets/230d419e-eb97-460e-99ce-97b06e8f1e97" />
<img width="577" height="911" alt="image" src="https://github.com/user-attachments/assets/b7cdd437-13d5-411f-871b-570e9b032c8f" />

<img width="577" height="911" alt="image" src="https://github.com/user-attachments/assets/0a13ef8f-941a-42d8-a1df-bf3d313f7d3d" />


- **Nenhum código-fonte da DiscAPI é distribuído neste repositório.** Todo o software (frontend, backend, banco de dados, integrações e design) é proprietário e fechado.
- O acesso a este documento **não concede licença, permissão ou direito** de copiar, reproduzir, modificar, redistribuir, vender, sublicenciar ou utilizar comercialmente qualquer parte do software, da marca, do layout ou da documentação da DiscAPI sem **autorização prévia, expressa e por escrito** dos titulares.
- Caso queira integrar, divulgar ou usar a DiscAPI oficial em seu projeto ou comunidade, utilize os canais oficiais listados no topo desta página.
