---
title: Ninguém mais me paga para escrever código
author:
  - Guilherme Saliba
description: O que 2026 fez com quem trabalha com software no Brasil, e o que eu acho que 2027 vai fazer com o resto.
tags:
  - AI
  - economy
lang: pt-BR
status: draft
reading_time: 14
created: 2026-12-30
---
## TL;DR

Por muito tempo, desenvolvedores foram pagos porque só eles sabiam escrever código. Em 2026 isso acabou. Hoje a gente é pago para responder por código que não escreveu, e responder só vale alguma coisa para quem entende o que está assinando. No Brasil, a conta já chegou: as demissões de desenvolvedores bateram recorde, os pedidos de demissão despencaram e a porta de entrada está fechando. Eu acho que em 2027 esse poder de barganha vai ficar com cada vez menos gente. E não tenho certeza de que vou ser uma delas.

---

## O merge tem o meu nome

No meu trabalho, um agente de IA pode escrever o código, abrir o merge request e até fazer o merge. Mas se aquilo quebrar produção, ninguém vai cobrar o agente. Vão cobrar quem mandou ele fazer. Muitas vezes, esse alguém sou eu.

E faz sentido que seja. Quando alguma coisa quebra, eu consigo ler o código, entender o que o agente fez e levar ele para o lugar certo. Alguém de produto ou de qualidade talvez também chegasse lá, mas demoraria mais, e provavelmente começaria com um "descobre por que isso quebrou, urgente, tem cliente reclamando".

Com essa responsabilidade, o meu nível mudou. O meu salário não.

Passei por três empregos só em 2026. Uma das mudanças aumentou o meu salário. A outra não mudou nada, eu só saí porque estava perto de um burnout. Ou seja: trocar de empresa já me pagou mais. Responder por mais coisa, ainda não.

É sobre essa diferença que eu quero falar.

## De onde eu estou falando

Tenho 24 anos, faço Sistemas de Informação numa faculdade particular e sou desenvolvedor pleno. Não me chamo de engenheiro porque não tenho o diploma, e aqui no Brasil [esse título é reservado por lei](https://www2.camara.leg.br/legin/fed/lei/1960-1969/lei-5194-24-dezembro-1966-364675-norma-pl.html). O mercado chama todo mundo de engenheiro de software e eu não vejo problema nisso, só não acho que se aplica a mim.

Também trabalho construindo uma plataforma de agentes. Guarda essa informação, porque ela me complica mais para frente.

Comecei em abril de 2023, como estagiário. Dois ou três meses depois eu já usava o Copilot, que na época só completava a linha que você estava escrevendo. O que mudou o jogo mesmo foi o ChatGPT. Ele errava bastante, mas às vezes acertava, e quando acertava, um problema de dias virava um problema de horas.

Só que eu ainda precisava saber das coisas. Naquele estágio, caiu na minha mão juntar vários microsserviços .NET num monolito modular. Tive que aprender como o compilador se comportava, como empacotar tudo, como proteger as rotas. Eu não era arquiteto de nada. Aprendi porque, se não aprendesse, não entregava.

Em 2024, a IA foi morar dentro do editor, e muita gente passou a copiar, colar, compilar e seguir para o próximo problema. No fim de 2025 veio a virada de verdade. Comecei a usar o Claude Code em dezembro, meses depois do [lançamento oficial](https://www.anthropic.com/news/claude-4), e pelo visto não fui só eu: vários desenvolvedores contam que foi [naquela virada de ano](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html) que pararam de digitar código. Teve quem trocasse de computador e [nem instalasse uma IDE](https://pauldambra.dev/2026/10/machinists-not-tailors.html).

De "completa essa linha para mim" até "resolve isso e me avisa", passaram menos de três anos. É a minha carreira inteira.

## O acordo antigo

Código sempre foi um meio. O que paga a conta é o problema resolvido, e software é o que resolve. Mas entre o problema e o software tinha uma etapa que quase ninguém sabia fazer, e o acordo era esse: a empresa tinha o problema, a gente tinha o código.

Isso dava poder. Eu senti na pele quando pulei de estagiário direto para pleno. Percebi que me pagavam para fazer algo que custaria muito tempo e esforço para outra pessoa aprender. Então eu podia pedir mais. Ou podia sair.

E um ponto importante: poder de barganha é isso, poder sair. Não é ser querido pelo chefe, é o chefe saber que você tem para onde ir.

Um texto que saiu na véspera de Natal, ["Why is everyone excited to be unemployed?"](https://foal.neocities.org/post/llm_programming), do blog naivefoal, coloca isso melhor do que eu conseguiria. Segundo o texto, a promessa de acabar com o poder de barganha dos desenvolvedores é a maior cenoura que já balançaram na frente de quem é dono de empresa. Muito do que eu penso hoje sobre o assunto passou por esse texto. Não concordo com tudo, e já chego lá.

## O Brasil já fez essa conta

Eu poderia ficar só na sensação, mas dá para medir. O Sam Vignoli, CEO do Cifra Club, processou [70 meses de microdados do Novo CAGED](https://imasters.com.br/carreira-dev/ia-e-carreira-dev-2026-bate-recorde-de-demissoes-de-desenvolvedores-no-brasil), de janeiro de 2021 a outubro de 2026, e separou só quem desenvolve software com carteira assinada. O [estudo completo](https://static.imasters.com.br/wp-content/uploads/2026/12/14100229/EstudoSamVignoli-CarreiraDev-CAGED.pdf) está aberto, e recomendo a leitura.

Em 2021, para cada desenvolvedor demitido, quase quatro pediam demissão. Em 2026, foram 43.572 demitidos sem justa causa até outubro, um recorde, contra 39.399 pedidos de demissão. Menos de um para um. A última vez que isso tinha acontecido foi em 2023, na ressaca dos juros altos.

É a melhor foto do poder de barganha que eu já vi. Para mim, muita gente parou de sair porque parou de acreditar que tinha para onde ir.

"Ah, mas é a economia." De 2025 para 2026, as demissões no Brasil inteiro ficaram paradas. No suporte de TI também. Entre desenvolvedores, subiram 13,7%.

Com o salário, a história é mais torta. Já descontada a inflação, um desenvolvedor contratado em 2026 ganha em média só 1,1% a mais do que em 2022, enquanto o trabalhador brasileiro médio ganhou 5,7%. E essa média esconde uma separação: o salário de entrada do programador de sistemas caiu 10,5%. O do arquiteto de soluções subiu 7,4%.

Olha o que separa um do outro. Quanto mais perto de só escrever código, pior. Quanto mais perto de decidir o que vai ser construído e responder por isso, melhor. Pelo menos no salário, porque as demissões de arquitetos também subiram (17,3%).

Só tem um cuidado: o próprio estudo diz que não dá para provar que foi a IA. E o CAGED só enxerga CLT. Quem virou PJ ou foi trabalhar para fora some da conta. E pode não ser pouca gente: um [levantamento do Plural](https://www.plural.jor.br/o-fim-do-sonho-de-ti-acabou-o-boom-de-vagas-e-salarios-do-setor/) mostra que o Brasil abriu 22.848 CNPJs de desenvolvimento de software em 2025, contra 8.424 em 2020, embora não dê para saber quantos desses saíram da CLT. O mesmo levantamento mostra que o total de desenvolvedores empregados ainda cresceu em 2025. A profissão não sumiu. Quem perdeu força foi quem trabalha nela.

## A porta por onde eu entrei

Se eu estivesse começando agora, não sei se eu entrava.

Segundo o mesmo estudo, as contratações de desenvolvedores de até 24 anos, sem contar aprendizes, caíram 31,3% desde 2022. Essa é a minha faixa de idade. Eu entrei em 2023, com a porta já fechando, e passei.

A parte que me surpreendeu foi outra. Quem já está dentro e é novo não está sendo mais demitido do que antes. As demissões até 24 anos ficaram estáveis em 2026. Subiram 13,5% entre 25 e 34 anos, e 18,6% de 35 para cima.

Então não é "a IA vai acabar com o júnior e o sênior está salvo". O júnior não entra, e o experiente, que custa mais, sai. Em 2027 eu faço 25 e mudo de faixa.

Tem quem olhe para fora e veja melhora. Nos Estados Unidos, as vagas de desenvolvimento de software [subiram quase 15%](https://www.cnbc.com/2026/10/11/ai-software-developer-jobs.html) desde fevereiro de 2025, o mês em que saiu a primeira versão do Claude Code. O argumento é bom: se software fica mais barato, as empresas querem mais software, e alguém precisa cuidar dele. Pode acontecer aqui também. Mas até lá, 71% do aumento mais recente veio de vagas sênior. A demanda volta, só que não volta para todo mundo.

## O acordo novo

Se escrever não é mais o que nos pagam para fazer, o que é?

Eu acho que é responder. Alguém precisa colocar o nome naquilo, saber o que aquilo toca, e ser acordado quando cair. Li um texto de alguém com cinco anos de carreira dizendo que, quando o código fica barato, o que fica escasso é [ter um dono](https://fawziyahcodes.com/essays/ai-dead/). Concordo.

O problema é que responder só tem valor quando você entende. E a gente está entendendo cada vez menos. Numa [pesquisa com 377 pessoas](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it) da área nos Estados Unidos e na Europa, patrocinada por uma empresa que vende revisão de código com IA, 82% disseram que os desenvolvedores ainda revisam à mão a maior parte ou todo o código que a IA escreve. Só 26% disseram ter muita confiança de que entendem esse código tão bem quanto entenderiam o de uma pessoa.

Junta as duas coisas: a gente aprova, e não entende.

Existe um nome para onde isso vai dar. Madeleine Clare Elish, que pesquisa a relação entre pessoas e máquinas, chama de [*moral crumple zone*](https://papers.ssrn.com/abstract=2757236), algo como "zona de deformação moral". Todo carro tem uma parte feita para amassar e proteger o resto na batida. Em sistemas automatizados, essa parte costuma ser uma pessoa: ela leva a culpa por uma falha que quase não tinha como controlar.

Hoje eu não me sinto aí. Eu ainda leio o código, ainda sei dizer quando o agente está errado. Mas acho que muita gente vai entrar nessa zona em 2027 sem perceber. Vai fazer merge de mais coisa do que consegue ler, porque o time ao lado faz, porque a entrega é para sexta. E quando quebrar, o nome no merge vai ser o dela.

Quem consegue entender o que os seus agentes estão fazendo, e pode ser cobrado por isso, ainda tem poder. Só que uma empresa não precisa de muita gente assim. Por que ela contrataria alguém de fora, se pode ensinar quem já está lá a usar agentes? Por que contrataria a mim? Eu passei por três empregos em 2026. Não me vejo fazendo isso de novo em 2027, a não ser que eu consiga mostrar que sou uma exceção. E, por definição, quase ninguém é.

## O que sobra para cada um

### Desenvolvedores

Acho que a maioria vai virar o que já se chama de *product engineer*. O nome não é meu, tem empresa contratando com ele. A ideia é que você deixa de entregar código e passa a entregar produto: decide, constrói, coloca no ar, mede e cuida depois.

Eu achava que manter sistema antigo seria o nosso último refúgio, porque entender anos de história de um produto é difícil para um agente. Hoje acho isso mais fraco. Um time de umas dez pessoas, com código de mais de quinze anos, contou que atualizações que levavam meses [agora levam semanas](https://medium.com/@theengineeringcriterion/what-a-small-team-with-old-code-can-do-with-ai-and-what-it-cant-yet-23a273537fb7). O refúgio não é a manutenção. É ser a pessoa que sabe o que não pode quebrar.

### FDEs e consultores

*Forward deployed engineer*, ou FDE, é quem trabalha dentro da empresa do cliente até a tecnologia funcionar lá. A Revelio Labs elegeu a função como o [emprego do ano de 2026](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary): as vagas novas cresceram mais de 60 vezes desde o começo de 2025. A Deloitte sozinha foi de 8 anúncios por mês para mais de 400.

No Brasil, está só começando. Meta e McKinsey [abriram vagas em São Paulo](https://www.guairanews.com/2026/11/13/forward-deployed-engineer-sao-paulo/) este ano, assim como a brasileira Barte, que diz aprovar um candidato a cada 75. E tem espaço: em 2025, só [17% das empresas brasileiras](https://www.cgi.br/noticia/releases/uso-de-inteligencia-artificial-por-empresas-brasileiras-avanca-e-atinge-17-aponta-pesquisa-do-cetic-br/) com dez ou mais pessoas usavam IA, e 60% delas contrataram alguém de fora para desenvolver ou adaptar a solução.

Por isso acho que 2027 é o ano do FDE por aqui, e que ele vai sair das consultorias. O consultor já está dentro do cliente, já dá conselho, já constrói. Quem fizer essa passagem vai ter um ano muito bom. Quem continuar vendendo só hora de desenvolvimento está em perigo.

Mas eu não apostaria a carreira inteira nisso. Se o FDE faz o trabalho direito, o cliente passa a precisar menos dele. É um cargo que trabalha para deixar de existir. O presidente da Barte discorda: para ele, o que se repete entre os clientes vira produto. Pode ser. Só que aí quem fica é o produto.

### QA

Aqui eu queria estar errado. Se ninguém consegue ler tudo o que a IA escreve, provar que aquilo funciona deveria valer mais do que nunca. Testes ponta a ponta, *evals*, verificação: alguém precisa construir isso, e faria sentido que fosse o pessoal de qualidade.

Os números dizem outra coisa. As demissões de analistas de teste subiram 32,2% em 2026, mais que o dobro da média dos desenvolvedores. O trabalho de verificar cresce, e o cargo encolhe. O meu palpite é que as empresas vão entregar essa parte para os desenvolvedores, que estão com menos força para dizer não. Quem é de QA e já constrói ferramenta tem chance. Quem testa na mão, acho que não.

### Produto

POs, PMs e PMOs são, para mim, quem entra melhor em 2027. Eles já sabem o que todo desenvolvedor vai ter que aprender: o que é um produto. Não achei um número brasileiro confiável, mas nas empresas de tecnologia que a TrueUp acompanha pelo mundo, as vagas de PM [cresceram 56% desde o começo de 2023](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late), contra 43% das de engenharia.

Eles vão ter que correr atrás de como agentes funcionam, e vão gastar boa parte do tempo refazendo processos que foram pensados para pessoas e agora vão ser executados por IA.

Só que os dois lados estão andando um em direção ao outro. Tem empresa em que o PM já escreve código e o desenvolvedor já faz papel de ["mini-PM"](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036). Em 2027 isso ainda parece colaboração. Em 2028, acho que vira disputa.

### Agilidade

O cargo de Scrum Master, aquele em que a pessoa só conduz a cerimônia, acaba. Essa é a minha previsão mais seca. Um agente barato já organiza quadro, cobra atualização e resume reunião, e daqui a pouco vai conduzir a reunião também. Empresa grande, tradicional, com sistema legado, ainda segura esse cargo por um tempo. Empresa nova não vai abrir a vaga.

A pessoa não precisa acabar junto. O texto do "mini-PM" ali de cima foi escrito por um Agile Coach, que hoje ajuda uma empresa de uns 100 engenheiros a descobrir como trabalhar com IA e já construiu alguns apps internos. O cargo no crachá é o mesmo. O trabalho é outro.

## E depois que a gente se automatizar?

A parte do texto do naivefoal que mais ficou na minha cabeça é o que vem depois. Quando os desenvolvedores terminarem de automatizar uns aos outros, só vai sobrar automatizar o trabalho do resto.

Eu acho que é isso mesmo. Ninguém tem mais prática em usar essas ferramentas do que a gente, e a gente já está dentro das empresas. Quando não tiver mais o que automatizar do nosso lado, a mesa ao lado é a próxima.

Lembra que eu disse que construo uma plataforma de agentes? Então. Quando o texto fala de gente apaixonada pela ferramenta que vai acabar com ela mesma, está falando de mim também.

%% GUILHERME: falta a sua resposta aqui, e eu não quis inventar. Você ajuda a construir a ferramenta que enfraquece o seu próprio poder de barganha. O que você acha disso, com sinceridade? Dois ou três parágrafos seus, do jeito que você falaria. É o coração do texto. %%

É aqui que eu me separo do texto. Quem escreveu não usa LLMs, acha que IA generativa é antiética em qualquer uso e que a saída é rejeitar tudo. Eu uso todo dia. Mas com uma coisa eu concordo: ninguém negocia sozinho contra isso. Se cada um só tentar ser a exceção, quase todo mundo perde, porque não cabe todo mundo na exceção.

Eu não sei como se resolve. Sei que, enquanto a gente comemorar cada entrega que ficou dez vezes mais rápida sem perguntar quem ficou com a diferença, a resposta vai continuar sendo a mesma.

## Para conferir em dezembro de 2027

Previsão boa é a que dá para cobrar. Então aqui estão as minhas, para o Brasil:

1. **As demissões batem recorde de novo.** Mais de 43.572 desenvolvedores demitidos sem justa causa entre janeiro e outubro de 2027, no mesmo recorte do CAGED.
2. **Os pedidos de demissão continuam caindo.** Menos de 39.399 no mesmo período.
3. **A distância aumenta.** O salário real de entrada do arquiteto se afasta ainda mais do salário do programador.
4. **FDE vira cargo de verdade por aqui.** Ele ainda não aparece nos guias salariais brasileiros. Até o fim de 2027, aparece.
5. **Scrum Master deixa de ser vaga em empresa nova.** Essa é a mais difícil de medir, e a que eu mais aposto.

Se eu errar as duas primeiras, vou ficar feliz de ter errado.

Quando comecei, em 2023, me pagavam para escrever código. Hoje eu quase não escrevo, e nunca respondi por tanto. Não sei se em 2027 isso vai valer mais ou menos do que vale agora.

Só sei que, quando quebrar, o merge ainda vai ter o meu nome.
