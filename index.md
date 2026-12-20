---
layout: default
title: Política de Privacidade
lang: pt-PT
---

[English version](en.html)

# Política de Privacidade da UNSIDR

*Última atualização: 20 de dezembro de 2026*

A UNSIDR é uma app que lê o código de barras de um alimento e mostra os ingredientes, os aditivos, os alergénios e o semáforo do açúcar, da gordura e do sal. Esta política explica, em linguagem simples, que dados a app usa, para quê e com quem.

**Resumo**

- **Conta:** é opcional. Ler produtos e assinar o UNSIDR Plus funcionam sem conta.
- **Telemóvel:** a app guarda no telemóvel só o necessário para manter a sessão aberta e saber se a assinatura está ativa.
- **Fotos:** só saem do telemóvel quando escolhe fotografar um rótulo ou enviar a foto de um produto.
- **Pagamentos:** são feitos pela loja: a Apple no iPhone, a Google Play no Android. Nunca vemos o seu cartão nem os seus dados de pagamento.
- **Publicidade e estatísticas:** não vendemos dados, não mostramos publicidade e não fazemos estatísticas nem seguimento. No Android, o leitor de códigos de barras da Google envia-lhe alguns dados técnicos (ver ponto 2, alínea j).

### 1. Quem é o responsável

**Israel Jesus** é o responsável pelo tratamento dos dados. Contacto: **unsidr.food@gmail.com**

### 2. Que dados usamos e para quê

**a) Código de barras**

- Quando lê um produto, a app envia o código de barras ao **Open Food Facts**, uma base de dados pública e sem fins lucrativos de França, para obter os ingredientes e os valores nutricionais. O pedido sai do seu telemóvel, por isso o Open Food Facts também recebe o endereço IP.
- Base legal: prestar o serviço que pediu.

**b) Fotos do rótulo (só se as tirar)**

- Se o produto não estiver no Open Food Facts, ou estiver incompleto, pode fotografar a lista de ingredientes e a tabela nutricional.
- As fotos passam pelo nosso servidor (**Supabase**) e são enviadas à **Anthropic**, a empresa do modelo de IA Claude, para a IA ler o texto do rótulo.
- O nosso servidor **não guarda as fotos**. Guarda só o resultado (nome do produto, ingredientes e valores nutricionais), associado ao código de barras, para a próxima pessoa que ler o mesmo produto.
- Base legal: prestar o serviço que pediu.

> **Importante:** fotografe só o rótulo. Não fotografe pessoas, documentos, receitas médicas nem nada pessoal.

**c) Código do aparelho e registo das leituras**

- Para evitar abusos da leitura por IA, que tem custos, a app envia ao nosso servidor um código do aparelho: o identificador que o iPhone ou o Android dá a esta app. Não é o seu nome, o seu número de telefone nem o seu e-mail, e não serve para o seguir noutras apps.
- Em cada leitura por IA guardamos o código do aparelho, o código de barras e a data. Se tiver conta, guardamos também o identificador da conta; se assinar sem conta, o identificador anónimo da compra (ver alínea g). Isto serve para contar os limites: 3 leituras por semana grátis, ou 20 por dia e 200 por mês com o UNSIDR Plus.
- Base legal: o nosso interesse legítimo em evitar abusos e manter a leitura grátis.

**d) Nomes de ingredientes**

- Quando abre a ficha de um ingrediente que ainda não conhecemos, a app envia o nome desse ingrediente ao nosso servidor, que pede à Anthropic uma explicação curta. A explicação fica guardada para a próxima vez. Para o limite de explicações por dia, guardamos também o código do aparelho e a data, durante 30 dias.
- Base legal: prestar o serviço que pediu.

**e) Foto da frente de um produto (só se a enviar)**

- Se um produto não tiver foto, pode fotografar a frente da embalagem e enviá-la.
- A foto fica no nosso servidor, associada ao código de barras. **Antes de ficar visível para outras pessoas, a foto é revista por nós.** Enquanto espera pela revisão, só a vê no seu aparelho.
- **Se for aprovada, fica pública e sem prazo:** quem ler o mesmo produto na app vê-a. **Se for rejeitada, é apagada.**
- Para a revisão, recebemos a foto e o código de barras por e-mail (enviado pela **Resend**), sem o código do aparelho.
- O código do aparelho fica junto da foto só para o limite diário de envios, e é apagado ao fim de 30 dias.
- Antes de enviar, a app grava a foto de novo, sem dados escondidos como a localização.
- Base legal: o seu consentimento, ao tocar em «Tirar foto e enviar».

**f) Conta (opcional)**

- Pode criar conta para usar o UNSIDR Plus noutros aparelhos. Há duas formas:
  - **Email:** enviamos um código de 6 dígitos, sem palavra-passe. O email é enviado pela **Resend**.
  - **Continuar com Apple:** a Apple dá-nos um identificador da sua conta Apple e um email. Pode escolher esconder o seu email: nesse caso recebemos um endereço de reencaminhamento da Apple. Não pedimos o seu nome.
- Guardamos o email, as datas da conta, os aparelhos ligados à conta e a sua escolha sobre as novidades.
- **Novidades por email:** só se marcar a caixa, que vem desmarcada. Pode desligá-las a qualquer momento em Conta.
- Base legal: o contrato (prestar a conta que pediu); para as novidades, o seu consentimento.

**g) Assinatura UNSIDR Plus**

- O pagamento é feito pela loja: no iPhone, pela **Apple**, com a sua conta Apple; no Android, pela **Google Play**, com a sua conta Google. Não recebemos o cartão nem os dados de pagamento.
- Para saber se a assinatura está ativa, usamos a **RevenueCat**, um serviço que confirma as compras junto da Apple ou da Google. A RevenueCat recebe os dados da compra (produto, preço, datas, estado da renovação) e um identificador: o da sua conta, se tiver conta, ou um identificador anónimo criado pela app, se não tiver. Este identificador anónimo não tem nome nem email.
- No nosso servidor guardamos só: o produto, a data de fim, se renova e se é uma compra de teste.
- Base legal: o contrato (prestar a assinatura que comprou).

**h) Endereço IP e registos técnicos**

- Como em qualquer ligação à internet, o nosso servidor, o Open Food Facts e a RevenueCat recebem o endereço IP do seu telemóvel. Não o usamos para mais nada. Os registos técnicos são apagados ao fim de poucos dias.

**i) Se nos escrever**

- Usamos o seu endereço e a sua mensagem só para lhe responder.

**j) Leitor de códigos de barras no Android (ML Kit, da Google)**

- No Android, a app lê os códigos de barras com o **ML Kit**, uma ferramenta da Google. A imagem da câmara é analisada no telemóvel e não é enviada à Google.
- O ML Kit envia à Google dados técnicos: modelo do telemóvel e versão do Android, nome e versão da app, um identificador desta instalação (que não serve para o identificar a si), tempos de resposta e códigos de erro. A Google usa-os para diagnóstico e estatísticas de utilização do ML Kit. Nós não os recebemos.
- No iPhone, a app não usa o ML Kit.
- Base legal: o nosso interesse legítimo em ter um leitor de códigos que funcione bem.

### 3. Com quem partilhamos

Não vendemos nem alugamos dados a ninguém. Só os enviamos a estes prestadores, que os tratam por nossa conta:

| Quem | O quê | Onde |
|---|---|---|
| **Open Food Facts** (associação sem fins lucrativos) | Código de barras e endereço IP | França (UE) |
| **Supabase** (o nosso servidor) | Fotos do rótulo (só de passagem), fotos da frente, código do aparelho, conta, assinatura, endereço IP | Base de dados na Irlanda (UE); empresa dos EUA |
| **Anthropic** (IA Claude) | Fotos do rótulo e nomes de ingredientes, sem o código do aparelho, sem a conta e sem o endereço IP | EUA |
| **Resend** (envio de emails) | Email e o código de entrada; fotos da frente enviadas, para as revermos | Envio a partir da Irlanda; empresa dos EUA |
| **RevenueCat** (confirmação das compras) | Identificador da conta ou anónimo, dados da compra, endereço IP | EUA |
| **Apple** (iPhone) | Pagamento da assinatura e login com Apple, segundo a política da Apple | — |
| **Google** (Android) | Pagamento da assinatura na Google Play e dados técnicos do ML Kit, segundo a política da Google | — |

A Anthropic não usa estes dados para treinar modelos e apaga-os em até 30 dias. As transferências para os EUA estão protegidas pelos acordos de tratamento de dados destes prestadores, com as Cláusulas Contratuais-Tipo aprovadas pela Comissão Europeia.

### 4. Quanto tempo guardamos

| Dado | Prazo |
|---|---|
| Fotos do rótulo | Não as guardamos. A Anthropic apaga-as em até 30 dias |
| Registo das leituras, das fotos enviadas e dos pedidos de explicação (código do aparelho, código de barras, data, conta ou identificador anónimo) | 30 dias |
| Foto da frente de um produto | Por rever: até ser revista. Aprovada: sem prazo, é pública e fica associada ao produto (para a apagarmos, escreva-nos com o código de barras). Rejeitada: apagada |
| Resultado das leituras por IA e explicações de ingredientes | Sem prazo. É informação sobre o produto, não sobre si |
| Conta (email, datas, aparelhos ligados, novidades) e estado da assinatura | Até apagar a conta. Apagar a conta é imediato |
| Estado de uma assinatura feita sem conta | Até 30 dias depois de a assinatura acabar |
| Registos técnicos do servidor e registos de envio da Resend | Poucos dias |

A Apple, a Google e a RevenueCat guardam os registos das compras, e a Google guarda os dados técnicos do ML Kit, segundo as suas próprias políticas e obrigações legais (por exemplo, fiscais).

### 5. Os seus direitos

Pelo RGPD, tem direito a aceder aos seus dados, corrigi-los, apagá-los, opor-se ao tratamento e limitá-lo, e à portabilidade dos dados da conta.

- **Apagar a conta:** na app, em Conta → Apagar conta. Apaga a conta, os aparelhos ligados, o estado da assinatura e o identificador anónimo ligado à conta. Se entrou com a Apple, cortamos também a ligação à sua conta Apple. Se já não tem a app, veja como pedir por email em [Apagar a conta](apagar-conta/).
- **Apagar a conta não cancela a assinatura.** Para a cancelar: no iPhone, Definições → o seu nome → Assinaturas; no Android, Google Play → ícone do seu perfil → Pagamentos e subscrições → Subscrições.
- Para os outros pedidos, escreva para **unsidr.food@gmail.com**. Sem conta, só o encontramos pelo **código do aparelho**, que está em Ajuda → Sobre a UNSIDR. Respondemos no prazo de um mês.
- Pode reclamar à **Comissão Nacional de Proteção de Dados (CNPD)**, em www.cnpd.pt.

### 6. Publicidade e seguimento

A UNSIDR não mostra publicidade, não vende dados, não usa ferramentas de publicidade nem de seguimento entre apps e sites, e não recolhe estatísticas de utilização nem registos automáticos de erros para nós. A única exceção são os dados técnicos que o ML Kit envia à Google no Android (ver ponto 2, alínea j).

### 7. Crianças

A UNSIDR não se destina a menores de 13 anos e não recolhe intencionalmente dados de crianças. Para criar conta, é preciso ter 13 anos ou mais.

### 8. Alterações

Se esta política mudar, atualizamos a data no topo. Se a mudança for importante, avisamos na app.
