---
layout: default
title: Política de Privacidade
lang: pt-PT
---

[English version](en.html)

# Política de Privacidade da UNSIDR

*Última atualização: 13 de dezembro de 2026*

A UNSIDR é uma app que lê o código de barras de um alimento e mostra os ingredientes, os aditivos, os alergénios e o semáforo do açúcar, da gordura e do sal. Esta política explica, em linguagem simples, que dados a app usa, para quê e com quem.

**Resumo**
- **Conta:** é opcional. A leitura grátis funciona sem conta. Se criar uma, guardamos só o seu e-mail e os dados da conta (nunca o nome nem uma palavra-passe), e pode apagá-la na app quando quiser.
- **Novidades por e-mail:** só se marcar a caixa (vem desmarcada). Pode desligar na app.
- **Telemóvel:** não guardamos nada de forma permanente, a não ser a sessão da conta, se entrar.
- **Fotos:** só saem do telemóvel quando escolhe fotografar um rótulo (são enviadas à Anthropic para serem lidas por IA) ou enviar a foto de um produto (fica guardada e é mostrada a quem ler o mesmo produto).
- **Publicidade e estatísticas:** não vendemos dados, não mostramos publicidade e não usamos ferramentas de estatística nem de seguimento.

### 1. Quem é o responsável

**Israel Jesus** é o responsável pelo tratamento dos dados.
Contacto: **unsidr.food@gmail.com**

### 2. Que dados usamos e para quê

**a) Código de barras**
- **O que acontece:** quando lê um produto, a app envia o código de barras ao **Open Food Facts**, uma base de dados pública e sem fins lucrativos de França, para obter os ingredientes e os valores nutricionais. O pedido sai diretamente do seu telemóvel, por isso o Open Food Facts também recebe o endereço IP.
- **Base legal:** prestar o serviço que pediu.

**b) Fotos do rótulo (só se as tirar)**
- **Quando:** se o produto não estiver no Open Food Facts, ou estiver incompleto, pode fotografar a lista de ingredientes e a tabela nutricional.
- **Para onde vão:** as fotos passam pelo nosso servidor (**Supabase**) e são enviadas à **Anthropic**, a empresa que faz o modelo de IA Claude, para a IA ler o texto do rótulo.
- **O que guardamos:** o nosso servidor **não guarda as fotos**. Guarda só o resultado da leitura (nome do produto, ingredientes e valores nutricionais), associado ao código de barras, para que a próxima pessoa que ler o mesmo produto não precise de fotografar.
- **Base legal:** prestar o serviço que pediu.

> **Importante:** fotografe só o rótulo. Não fotografe pessoas, documentos, receitas médicas nem nada pessoal.

**c) Código do aparelho**
- **O que é:** para que ninguém abuse da leitura por IA, que tem custos, a app envia ao nosso servidor um código do aparelho. É o identificador que o iPhone ou o Android dá a esta app.
- **O que não é:** não é o seu nome, o seu número de telefone nem o seu e-mail, e não serve para o seguir noutras apps.
- **Para que serve:** guardamo-lo junto com o código de barras e a data de cada leitura por IA, e com a data de cada pedido de explicação de um ingrediente. Assim aplicamos os limites de uso (por exemplo, 3 leituras por foto por semana, que voltam todas as segundas-feiras).
- **Se entrar numa conta:** o código deste aparelho fica ligado à conta, para que o que o aparelho já tinha (por exemplo, as leituras por foto desta semana) passe a contar para a conta. A ligação é apagada quando apaga a conta.
- **Base legal:** o nosso interesse legítimo em evitar abusos e manter o serviço gratuito.

**d) Nomes de ingredientes**
- **O que acontece:** quando abre a ficha de um ingrediente que ainda não conhecemos, a app envia o nome desse ingrediente (por exemplo, "farinha de arroz") ao nosso servidor, que pede à Anthropic uma explicação curta.
- **O que guardamos:** a explicação fica guardada para a próxima vez.
- **Base legal:** prestar o serviço que pediu.

**e) Endereço IP e registos técnicos**
- **Quem o recebe:** como em qualquer ligação à internet, o nosso servidor (Supabase) e o Open Food Facts recebem o endereço IP do seu telemóvel.
- **O que fazemos com ele:** não o usamos para mais nada.
- **Prazo:** os registos técnicos do servidor são apagados ao fim de pouco tempo.

**f) Foto da frente de um produto (só se a enviar)**
- **Quando:** se um produto não tiver foto, pode tirar uma foto da frente da embalagem e enviá-la.
- **O que guardamos:** a foto, no nosso servidor (**Supabase**), associada ao código de barras e sem prazo. **A foto é pública:** quem ler o mesmo produto na app vê-a. No futuro, poderemos enviá-la ao **Open Food Facts**, que publica as fotos dos produtos com uma licença livre.
- **Código do aparelho:** fica junto da foto só para o limite diário de envios, e é apagado ao fim de 30 dias. Depois disso, a foto já não está ligada ao seu aparelho.
- **Sem dados escondidos:** antes de a enviar, a app grava a foto de novo, por isso não vão dados como a localização onde foi tirada.
- **Base legal:** o seu consentimento, ao tocar em "Tirar foto e enviar".

> **Importante:** fotografe só a embalagem. Não fotografe pessoas nem nada pessoal.

**g) Conta (opcional)**
- **Como funciona:** para criar uma conta, ou entrar nela, escreve o seu e-mail e recebe um **código de 6 dígitos** por e-mail (sem palavra-passe). O e-mail com o código é enviado pelo **Resend**.
- **O que guardamos:** o seu e-mail, a data em que criou a conta e em que entrou pela última vez, os códigos dos aparelhos ligados à conta e a sua escolha sobre as novidades. Quando a app tiver histórico e alertas, ficam guardados na sua conta. Não pedimos o nome nem nenhuma palavra-passe.
- **Quem vê:** só a própria pessoa vê os dados da sua conta na app. Cada conta está separada das outras.
- **Base legal:** prestar o serviço que pediu ao criar a conta (contrato).

**h) Novidades por e-mail (só se aceitar)**
- **Quando:** ao pedir o código, pode marcar a caixa "Quero receber novidades por e-mail". A caixa vem **desmarcada** e é independente da conta: pode criar conta sem aceitar.
- **O que guardamos:** a sua escolha e a data em que aceitou (como prova do consentimento).
- **Como desligar:** em **A sua conta → Receber novidades por e-mail**, a qualquer momento, ou escrevendo-nos. Retirar o consentimento não afeta o que foi feito antes.
- **Base legal:** o seu consentimento.

**i) Se nos escrever**
- **O que acontece:** se nos enviar um e-mail, usamos o seu endereço e a sua mensagem só para lhe responder.

### 3. Com quem partilhamos

Não vendemos nem alugamos dados a ninguém. Só os enviamos a:

| Quem | O quê | Onde |
|---|---|---|
| **Open Food Facts** (associação sem fins lucrativos) | Código de barras e endereço IP, para obter os dados do produto | França (UE) |
| **Supabase** (o nosso servidor e a nossa base de dados) | Fotos do rótulo (só de passagem), fotos da frente dos produtos (guardadas), código do aparelho, códigos de barras, nomes de ingredientes, endereço IP e, se tiver conta, o seu e-mail e os dados da conta | Base de dados na Irlanda (UE) |
| **Anthropic** (inteligência artificial Claude) | Fotos do rótulo e nomes de ingredientes, sem o código do aparelho e sem o endereço IP | Estados Unidos |
| **Resend** (envio de e-mails) | O seu e-mail e o código de 6 dígitos para entrar; as novidades, se as aceitar | Envio na região da Irlanda (UE); empresa dos Estados Unidos |

A **Anthropic** trata estes dados por nossa conta:
- não os usa para treinar os seus modelos;
- apaga-os em até 30 dias.

A transferência para os Estados Unidos está protegida pelo acordo de tratamento de dados da Anthropic, com as Cláusulas Contratuais-Tipo aprovadas pela Comissão Europeia.

O **Resend** envia os e-mails a partir da região da Irlanda (UE), por nossa conta e só para esse fim. Como é uma empresa dos Estados Unidos, qualquer acesso a partir de lá está protegido pelo acordo de tratamento de dados do Resend, com as Cláusulas Contratuais-Tipo aprovadas pela Comissão Europeia.

### 4. Quanto tempo guardamos

| Dado | Prazo |
|---|---|
| Fotos do rótulo | Não as guardamos. A Anthropic apaga-as em até 30 dias. No telemóvel, ficam só como ficheiros temporários da app |
| Código do aparelho e registo das leituras e das fotos enviadas (código de barras e data) | 30 dias |
| Foto da frente de um produto | Sem prazo. É pública e fica associada ao produto, não a si (o código do aparelho é apagado aos 30 dias). Se quiser que a apaguemos, escreva-nos com o código de barras |
| Resultado da leitura por IA de um produto e explicações de ingredientes | Sem prazo. É informação sobre o produto, não sobre si, e não está associada ao seu aparelho |
| Conta: e-mail, datas, aparelhos ligados, escolha das novidades (e, no futuro, histórico e alertas) | Até apagar a conta. Ao tocar em **Apagar conta**, tudo isto é apagado de imediato |
| Data do consentimento das novidades | Enquanto a conta existir |
| Registo do envio dos e-mails no Resend (endereço e data) | Poucos dias, segundo os prazos do Resend |
| Registos técnicos do servidor | Poucos dias |

No telemóvel, a app não guarda histórico nem dados pessoais. Se entrar numa conta, guarda só a sessão (para não ter de pedir um código sempre), que é apagada ao terminar a sessão ou apagar a conta.

### 5. Os seus direitos

Pelo RGPD, tem direito a:
- **aceder** aos dados que temos sobre si;
- **corrigi-los**;
- **apagá-los**;
- **opor-se** ao seu tratamento;
- **limitar** o seu tratamento.

Para pedir, escreva para **unsidr.food@gmail.com**.

**Apagar a conta:** pode fazê-lo sozinho, a qualquer momento, em **A sua conta → Apagar conta** (o ícone de pessoa no ecrã inicial). A conta e os dados dela são apagados de imediato e de vez.

Se tiver conta, escreva-nos a partir do e-mail da conta. Sem conta, só conseguimos encontrar os seus dados com o **código do aparelho**, que a app mostra em **Ajuda → Sobre a UNSIDR**. Envie-o no e-mail. Respondemos no prazo de um mês.

Também pode apresentar uma reclamação à **Comissão Nacional de Proteção de Dados (CNPD)**, em www.cnpd.pt.

### 6. Publicidade e seguimento

A UNSIDR:
- não mostra publicidade;
- não vende dados;
- não usa ferramentas de estatística, de publicidade nem de seguimento entre apps e sites;
- não usa registos automáticos de erros.

### 7. Crianças

A UNSIDR não se destina a crianças com menos de 13 anos e não recolhe intencionalmente dados de crianças. Para criar uma conta, deve ter pelo menos 13 anos.

### 8. Alterações

Se esta política mudar, atualizamos a data no topo. Se a mudança for importante, avisamos na app.
