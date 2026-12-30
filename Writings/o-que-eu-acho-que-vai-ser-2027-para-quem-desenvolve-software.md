---
title: O que eu acho que vai ser 2027 para quem desenvolve software
author:
  - Guilherme Saliba
description: Sete previsões para 2027 sobre desenvolvedores, FDEs, QA, produto e agilidade no Brasil, com os dados de 2026 que sustentam cada uma.
tags:
  - AI
  - economy
lang: pt-BR
status: draft
reading_time: 11
created: 2026-12-30
---
## TL;DR

Em 2027, a maioria dos desenvolvedores no Brasil vai ter menos poder de barganha do que teve em 2026. Escrever código deixou de ser a parte escassa do trabalho. O que as empresas vão pagar é alguém que entenda o que os agentes fizeram e responda quando der errado, e elas precisam de menos gente para isso. Desenvolvedores vão virar *product engineers*, consultores vão virar FDEs, QA vai perder espaço, produto vai sair na frente e o Scrum Master vai deixar de ser contratado em empresa nova.

---

## As sete previsões

1. A maioria dos desenvolvedores vai ter menos poder de barganha.
2. O valor vai estar em entender e responder pelo que os agentes fazem.
3. O desenvolvedor vai virar *product engineer*.
4. 2027 vai ser o ano do FDE no Brasil.
5. O cargo de QA vai encolher, mesmo com mais coisa para verificar.
6. Produto vai ser a área mais forte do ano.
7. Scrum Master vai deixar de ser vaga em empresa nova.

São opiniões minhas, e estou falando do Brasil, que é o mercado que eu conheço. Quando for dado, tem link. Sempre que deu, coloquei também um número para você me cobrar em dezembro de 2027.

## De onde eu tiro isso

Tenho 24 anos, sou desenvolvedor pleno, estudo Sistemas de Informação e trabalho construindo uma plataforma de agentes. Não me chamo de engenheiro porque não tenho o diploma, e no Brasil [esse título é reservado por lei](https://legis.senado.leg.br/norma/547056/publicacao/15758786).

Minha carreira começou em abril de 2023 e cabe inteira dentro dessa mudança:

- **2023:** no primeiro estágio, usei o Copilot, que completava linhas, e o ChatGPT, que tomou o lugar do Stack Overflow para mim. Problemas de dias passaram a levar horas, mas eu ainda precisava saber muita coisa. Para juntar vários microsserviços .NET num monolito modular, tive que aprender sobre compilador, empacotamento, rotas e segurança.
- **2024:** a IA entrou no editor, e o trabalho virou copiar, colar, compilar e seguir. Depois, num segundo estágio sem ferramentas de IA, voltei a escrever tudo à mão.
- **Fim de 2025:** os agentes passaram a resolver tarefas inteiras. Comecei a usar o Claude Code em dezembro, meses depois do [lançamento oficial](https://www.anthropic.com/news/claude-4). Outros desenvolvedores apontam [a mesma virada de ano](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html), e um deles trocou de computador e [nem instalou uma IDE](https://pauldambra.dev/2026/10/machinists-not-tailors.html).
- **2026:** passei por três empregos. No atual, agentes escrevem o código, abrem o merge request e às vezes fazem o merge.

Também uso muito um [estudo do Sam Vignoli](https://imasters.com.br/carreira-dev/ia-e-carreira-dev-2026-bate-recorde-de-demissoes-de-desenvolvedores-no-brasil), CEO do Cifra Club, que processou 70 meses de dados do Novo CAGED ([PDF completo](https://static.imasters.com.br/wp-content/uploads/2026/12/14100229/EstudoSamVignoli-CarreiraDev-CAGED.pdf)). Ele tem dois limites. Só cobre CLT, então PJ e trabalho para fora ficam de fora. E ele mostra que as coisas aconteceram juntas, sem provar que a IA foi a causa.

## 1. A maioria dos desenvolvedores vai ter menos poder de barganha

Poder de barganha é poder sair, e a empresa saber disso. Eu tive esse poder. Pulei de estagiário direto para pleno porque me substituir custaria tempo e treinamento.

Esse poder já caiu em 2026. Em 2021, quase quatro desenvolvedores pediam demissão para cada um demitido sem justa causa. De janeiro a outubro de 2026, foram 43.572 demitidos, um recorde, contra 39.399 que pediram para sair. As demissões subiram 13,7% em relação a 2025, enquanto no Brasil como um todo e no suporte de TI ficaram estáveis.

Acho que 2027 continua nessa direção, por dois motivos.

O primeiro é que contratar de fora ficou menos necessário. A empresa pode ensinar quem já está lá a trabalhar com agentes. Isso vale para mim: não me vejo trocando de emprego em 2027 como troquei em 2026, a não ser que eu prove que sou uma exceção.

O segundo é que a pressão vem dos dois lados da carreira. As contratações de desenvolvedores de até 24 anos, fora aprendizes, caíram 31,3% desde 2022. Já as demissões cresceram 13,5% entre 25 e 34 anos e 18,6% de 35 para cima. O júnior tem dificuldade para entrar, e o experiente, que costuma custar mais, está sendo mais cortado.

Isso não significa o fim da profissão. O total de desenvolvedores empregados [ainda cresceu em 2025](https://www.plural.jor.br/o-fim-do-sonho-de-ti-acabou-o-boom-de-vagas-e-salarios-do-setor/), e empresas pequenas, que não conseguem bancar uma conta alta de tokens, vão continuar dependendo de gente. Nos Estados Unidos, as vagas de software [subiram quase 15%](https://www.cnbc.com/2026/10/11/ai-software-developer-jobs.html) desde fevereiro de 2025. Só que, segundo o Indeed, 71% do aumento entre maio de 2025 e maio de 2026 veio de vagas sênior. Se a demanda voltar aqui do mesmo jeito, volta para poucos.

**Para conferir:** entre janeiro e outubro de 2027, mais de 43.572 demissões sem justa causa e menos de 39.399 pedidos de demissão, no mesmo recorte do estudo.

## 2. O valor vai estar em entender e responder pelo que os agentes fazem

No meu trabalho, quando algo que um agente fez quebra em produção, quem responde é a pessoa que mandou fazer. Muitas vezes sou eu. Meu diferencial é conseguir ler o código, achar a causa e dar ao agente uma instrução precisa, em vez de um "descobre por que isso quebrou, urgente".

Em 2027 isso vai ficar mais comum e mais difícil. Acho que logo vamos coordenar um agente orquestrador, que por sua vez comanda os outros. Quanto mais camadas entre a pessoa e o código, mais raro vai ser quem ainda entende o que aconteceu. É por isso que concordo com [quem diz](https://fawziyahcodes.com/essays/ai-dead/) que, com código barato, o que fica escasso é ter um dono.

A maioria não está preparada. Numa [pesquisa com 377 profissionais](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it) dos Estados Unidos e da Europa, patrocinada por uma empresa que vende revisão de código com IA, 82% disseram que a maior parte do código de IA ainda é revisada à mão. Só 26% têm muita confiança de que entendem esse código tão bem quanto o de uma pessoa. Ou seja, muita gente aprova o que não entende.

Quem fizer isso em 2027 vai carregar a culpa sem ter o controle. A pesquisadora Madeleine Clare Elish chama essa posição de [*moral crumple zone*](https://papers.ssrn.com/abstract=2757236): como a parte do carro feita para amassar, a pessoa absorve o impacto da falha de um sistema automatizado.

E responder por mais coisa não garante salário maior. Este ano, uma troca de emprego aumentou o meu salário. A outra não mudou nada, e eu só saí porque estava perto de um burnout. No emprego atual, meu nível mudou e meu salário não.

No mercado, a diferença aparece entre cargos. Descontada a inflação, o salário médio de contratação do programador de sistemas caiu 10,5% entre 2022 e 2026, e o do arquiteto de soluções subiu 7,4%. O estudo avisa que o registro de arquiteto era pouco usado antes de 2023, então trato essa comparação como um indício. O salário também não protege o arquiteto de demissão: elas subiram 17,3% em 2026.

**Para conferir:** em 2026, um arquiteto era contratado ganhando, em média, R$ 10.302 a mais por mês do que um programador de sistemas. Em 2027, essa diferença aumenta.

## 3. O desenvolvedor vai virar *product engineer*

Código sempre foi um meio. As empresas pagam por problema resolvido, e pagavam desenvolvedores porque só a gente sabia fazer a parte do código. Com agentes fazendo essa parte, sobra o resto: decidir o que construir, colocar no ar, medir e manter. Esse trabalho já tem nome, *product engineer*, e acho que a maioria dos desenvolvedores vai acabar nele.

Eu achava que manter sistema antigo seria nossa última segurança, porque um agente teria dificuldade com anos de história de um produto. Mudei de opinião. Um time de umas dez pessoas, numa empresa com mais de quinze anos, contou que atualizações de meses [agora levam semanas](https://medium.com/@theengineeringcriterion/what-a-small-team-with-old-code-can-do-with-ai-and-what-it-cant-yet-23a273537fb7). O que continua valendo é conhecer o produto a ponto de saber o que não pode quebrar.

**Para conferir:** esta é difícil de medir, porque o CAGED não tem esse cargo. Vou olhar se as vagas de desenvolvedor passam a pedir decisão de produto e contato com o cliente.

## 4. 2027 vai ser o ano do FDE no Brasil

*Forward deployed engineer*, ou FDE, é quem trabalha dentro do cliente até a tecnologia funcionar lá. A Revelio Labs escolheu a função como o [emprego do ano de 2026](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary), com as novas vagas crescendo mais de 60 vezes desde o começo de 2025.

Aqui está começando. Meta, McKinsey e Barte [abriram vagas em São Paulo](https://www.guairanews.com/2026/11/13/forward-deployed-engineer-sao-paulo/) em 2026. E existe espaço: em 2025, só [17% das empresas brasileiras](https://www.cgi.br/noticia/releases/uso-de-inteligencia-artificial-por-empresas-brasileiras-avanca-e-atinge-17-aponta-pesquisa-do-cetic-br/) com dez ou mais pessoas usavam IA, e 60% delas contrataram fornecedores de fora para isso.

Acho que os FDEs brasileiros vão sair principalmente das consultorias. O consultor já está dentro do cliente, já aconselha e já constrói. Quem fizer essa passagem vai ter um ano muito bom, e quem continuar vendendo só hora de desenvolvimento está em perigo.

No longo prazo, tenho dúvida. O FDE monta a estrutura de agentes e, se fizer direito, o cliente passa a precisar menos dele. Raphael Dyxklay, cofundador e presidente da Barte, discorda: para ele, o que se repete entre clientes vira produto. Mesmo que ele esteja certo, isso garante o futuro do produto, e não necessariamente o de quem foi até o cliente.

**Para conferir:** o cargo ainda não aparece nos guias salariais brasileiros. Até dezembro de 2027, aparece.

## 5. O cargo de QA vai encolher

Verificação vai ser mais importante em 2027 do que foi em 2026. Se ninguém consegue ler tudo o que os agentes escrevem, alguém precisa construir testes ponta a ponta, *evals* e ferramentas que provem que o sistema funciona.

Mesmo assim, acho que esse trabalho vai para os desenvolvedores. As demissões de analistas de teste subiram 32,2% em 2026, mais que o dobro do aumento entre desenvolvedores. Para mim, QA está mais ameaçado do que a gente.

Quem é de QA e constrói essas ferramentas tem um caminho. Quem só testa à mão vai ter um ano muito difícil.

**Para conferir:** mais de 1.843 demissões sem justa causa de analistas de teste entre janeiro e outubro de 2027, que foi o número de 2026.

## 6. Produto vai ser a área mais forte do ano

POs, PMs e PMOs já sabem o que os desenvolvedores vão ter que aprender: como decidir o que um produto precisa ser. Nas empresas de tecnologia que a TrueUp acompanha pelo mundo, as vagas de PM [cresceram 56% desde o começo de 2023](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late), contra 43% das de engenharia. Não achei um dado brasileiro confiável, então aqui a previsão se apoia mais na minha opinião.

Essa vantagem depende de aprender IA de verdade. Boa parte do trabalho deles em 2027 vai ser redesenhar processos feitos para pessoas, que agora vão ser executados por agentes.

Ao mesmo tempo, os dois cargos estão se aproximando. Já existe empresa em que PM escreve código e desenvolvedor atua como ["mini-PM"](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036). Em 2027, isso ainda funciona como colaboração. Em 2028, acho que produto e *product engineers* começam a disputar o mesmo espaço.

## 7. Scrum Master vai deixar de ser vaga em empresa nova

O Scrum Master que só conduz cerimônia vai perder a função. Agentes baratos já conseguem organizar quadro, cobrar atualização e resumir reunião. Empresas grandes, tradicionais e com sistema legado devem manter o cargo por mais tempo. Empresas novas não vão criar a vaga.

Quem trabalha com agilidade ainda pode mudar de função. O texto do "mini-PM" é de um Agile Coach que hoje ajuda uma empresa de cerca de 100 engenheiros a descobrir como trabalhar com IA, e que construiu alguns apps para os times.

**Para conferir:** também é difícil de medir, porque não achei nenhuma série de vagas de Scrum Master no Brasil. Mesmo sem esse dado, é uma das previsões em que tenho mais confiança.

## Depois de 2027

Um texto do blog naivefoal, ["Why is everyone excited to be unemployed?"](https://foal.neocities.org/post/llm_programming), influenciou bastante o que eu penso. Ele diz que, quando os desenvolvedores terminarem de automatizar uns aos outros, só vai restar automatizar o trabalho de todo mundo.

Concordo. A gente tem prática com essas ferramentas e já está dentro das empresas. Depois do nosso trabalho, vem o das outras áreas.

Discordo do texto em outro ponto: ele defende rejeitar a IA generativa por completo. Eu uso todo dia e trabalho construindo uma plataforma de agentes, então faço parte do que estou descrevendo.

%% GUILHERME: se quiser, complete aqui com um parágrafo seu. O que você acha de construir a ferramenta que enfraquece o seu próprio poder de barganha? O texto já funciona sem isso. %%

Acho que o resultado é ruim para a classe trabalhadora inteira, e não só para quem desenvolve software. Não tenho a solução.

Em dezembro de 2027 eu volto aqui para conferir o que acertei e o que errei. Nas demissões, espero ter errado.
