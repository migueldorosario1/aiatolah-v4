---
layout: ../../../layouts/PostLayout.astro
title: "Boris Cherny diz que Claude já escreve 100% do código do Claude Code"
date: "2026-12-21"
category: "Agentes & Código"
lang: "pt-br"
excerpt: "Criador do Claude Code na Anthropic relata no podcast de Lex Fridman como agentes persistentes mudaram a engenharia e eliminaram entrevistas clássicas."
source: "https://www.ocafezinho.com/2026-12-21/boris-cherny-diz-que-claude-ja-escreve-100-do-codigo-do-claude-code/"
canonical_origin: "https://www.ocafezinho.com/2026-12-21/boris-cherny-diz-que-claude-ja-escreve-100-do-codigo-do-claude-code/"
origin_outlet: "O Cafezinho"
wp_origin_id: 329840
alt_en: "/en/posts/20261221-boris-cherny-says-claude-already-writes-100-percent-of-claude-code"
heroImage: "/hero/cz-329840-boris-cherny-diz-que-claude-ja-escreve-100.jpg"
hero_legenda: "Quadro do vídeo do canal Lex Fridman."
hero_credit: "Reprodução/Lex Fridman (YouTube)"
---

Boris Cherny, criador e líder do Claude Code na Anthropic, revelou no podcast de Lex Fridman que o Claude escreve integralmente o código do próprio Claude Code há cerca de um ano. A declaração foi feita durante a conversa com Katelyn Lesse, que lidera a engenharia da plataforma Claude na Anthropic.

Cherny explicou que a equipe vinha tentando atribuir os últimos 10% do código para poder afirmar com precisão que a automação era total. Segundo ele, a mudança decisiva ocorreu com o modelo Opus 4.5, quando percebeu que não abria mais a IDE havia um mês e que o código gerado pelo Claude era tão bom ou melhor que o seu.

Cherny descreveu que a experiência de multiplexar vários terminais com o Claude se tornou fragmentada e desconfortável, comparando-a a rolar um feed do TikTok. “Acho que projetamos acidentalmente essa experiência de produto que parece o TikTok ou algo assim. Sua atenção fica fragmentada. É como rolar por um feed”, afirmou.

Para reduzir essa fragmentação, a equipe criou os projetos, uma camada de abstração em que o Claude coordena outros Claudes e só solicita atenção humana quando necessário. Katelyn Lesse acrescentou que a interação com o Claude mudou de um modelo reativo para um modelo proativo, no qual agentes persistentes buscam o humano quando precisam de aprovação ou input.

Os ganhos de produtividade impressionam. Cherny afirmou que, hoje, um engenheiro na Anthropic faz o trabalho de dez ou cem engenheiros de alguns anos atrás, e que, para certas cargas de trabalho, o ganho é ainda maior.

Ele prevê que o software escrito por não engenheiros vai superar em muito o escrito por engenheiros, com qualquer pessoa capaz de criar aplicativos sob medida. Como exemplo, contou que sua esposa, sem saber programar, agora manda mensagens de voz para o Claude e recebe atualizações automáticas de um aplicativo que ele criou para controlar lâmpadas inteligentes.

Katelyn Lesse explicou que a inteligência em sistemas multiagente vem principalmente de gastar mais tokens de forma produtiva e de janelas de contexto separadas. A Anthropic está construindo topologias dinâmicas de agentes para resolver problemas grandes e paralelizáveis.

“Acho que as pessoas estão começando a dizer: você não deveria nem precisar pensar tanto sobre quais trabalhos está dando aos seus tokens, quais trabalhos está dando aos seus agentes. Você deveria poder simplesmente dizer ‘quero que isso seja feito’ e o Claude deveria ficar muito bom em projetar seus fluxos de trabalho”, disse. Cherny ponderou que, para a maioria dos problemas, jogar mais agentes não melhora o resultado, a menos que a tarefa seja realmente paralelizável, como migrar um código de COBOL para Java.

A dupla destacou a influência da Bitter Lesson, de Rich Sutton, que sustenta que métodos gerais que alavancam computação vencem a longo prazo. Cherny contou que a equipe tem um quadro emoldurado da Bitter Lesson pendurado onde o time do Claude Code se senta.

“Tem uma moldura de madeira dourada. Acho que é a coisa mais importante que qualquer pessoa que esteja construindo IA hoje deveria ler”, afirmou. Ele explicou que, a cada avanço do modelo, a equipe apaga partes do system prompt e das ferramentas do Claude Code, prevendo que um dia o próprio Claude Code pode ser dispensado em favor de uma interface mínima com a API.

Sobre contratação, os convidados contaram que a Anthropic eliminou as entrevistas de programação tradicionais. “Eliminamos as entrevistas de programação, que substituímos por apenas mostrar que, voltando ao ponto anterior, você tem pessoas que são ‘AGI-pilled’ e ficaram muito boas em trabalhar com modelos para resolver problemas. Agora testamos isso”, foi dito na conversa.

Cherny aconselhou os jovens a usar as ferramentas e a não ignorar a mudança tecnológica. Ele comparou a automação da programação à invenção da imprensa por Gutenberg, argumentando que a disseminação da capacidade de criar software pode desencadear uma nova Renascença e uma nova Revolução Industrial.

“O que estamos fazendo agora é o começo de um processo em que o mundo inteiro está começando a despertar porque as pessoas são capazes de construir software pela primeira vez. Não é mais um pequeno grupo de escribas, ou programadores, que constrói software”, afirmou. Cherny também detalhou as camadas de defesa contra prompt injection, incluindo alinhamento do modelo, classificadores de segurança em tempo real, isolamento de infraestrutura e monitoramento com kill switches.

Ele afirmou que, em testes de prompt injection contra os modelos, inclusive os da Anthropic, a taxa de sucesso é hoje praticamente zero. Katelyn Lesse destacou que a inteligência é cultivada, não projetada, e que problemas maiores sempre surgirão. Lex Fridman conduziu a conversa celebrando os engenheiros por trás dos sistemas de IA e explorando como a automação transforma a programação, o trabalho e o significado humano.
