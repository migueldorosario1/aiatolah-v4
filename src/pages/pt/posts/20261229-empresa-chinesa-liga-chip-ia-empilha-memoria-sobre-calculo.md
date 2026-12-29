---
layout: ../../../layouts/PostLayout.astro
title: "Empresa chinesa liga chip de IA que empilha memória sobre o cálculo"
date: "2026-12-29"
category: "Guerra dos Chips"
lang: "pt-br"
excerpt: "Subsidiária da New Unigroup liga em Tianjin o processador Tiansheng-1, que usa integração 3.5D para empilhar até seis camadas de DRAM sobre duas de lógica e contornar a dependência de memória HBM — ainda sem testes independentes."
source: "https://www.ocafezinho.com/2026-12-29/empresa-chinesa-liga-chip-de-ia-que-empilha-memoria-sobre-o-calculo/"
canonical_origin: "https://www.ocafezinho.com/2026-12-29/empresa-chinesa-liga-chip-de-ia-que-empilha-memoria-sobre-o-calculo/"
origin_outlet: "O Cafezinho"
wp_origin_id: 336801
alt_en: "/en/posts/20261229-chinese-firm-powers-on-3-5d-ai-chip-stacking-dram-directly-over-logic"
heroImage: "/hero/cz-336801-empresa-chinesa-liga-chip-de-ia-que-empilha.jpg"
hero_legenda: "Ilustração representando o empilhamento vertical de camadas de memória sobre um processador de IA."
hero_credit: "O Cafezinho (ilustração gerada por IA)"
---

A New Unigroup anunciou que sua subsidiária de semicondutores, a Zhiaotong, ligou com sucesso em Tianjin um processador gráfico de propósito geral batizado de Tiansheng-1, que empilha camadas de memória diretamente sobre os circuitos de cálculo. Segundo a empresa, o exemplar foi energizado na quarta-feira (23) e todos os itens de teste atenderam às expectativas.

O grupo divulgou o resultado no sábado (26) e diz atacar o gargalo que chama de muro de memória, em vez de apenas multiplicar unidades de cálculo.

Quando um grande modelo gera texto, ele lê repetidamente os pesos do modelo e os dados guardados em cache. Se a largura de banda da memória não acompanha, as unidades de cálculo do chip ficam paradas esperando pelos dados, e acrescentar poder de processamento não resolve o gargalo.

Os processadores gráficos de ponta para IA, as GPUs, enfrentam o problema com empacotamento 2.5D, que posiciona o circuito de cálculo e as pilhas de memória de alta largura de banda, as HBM3 e HBM4, lado a lado sobre o mesmo interpositor. O Tiansheng-1 toma o caminho oposto ao colocar a memória na vertical, rente à lógica.

Segundo a empresa, o projeto roda cargas de IA com eficiência sem depender da HBM.

O exemplar testado combina duas camadas de circuitos lógicos com quatro camadas de memória DRAM, a memória de acesso aleatório dinâmico. A arquitetura aceita até seis camadas de DRAM sobre duas de lógica, oito no total.

Em um único chip, o projeto prevê espaço para até 120 GB de memória. Esse é o teto da arquitetura completa, e a capacidade do exemplar que passou pelos testes não foi divulgada.

A empresa descreve uma integração que chama de 3.5D, com quatro tipos de mini-chips heterogêneos reunidos em uma única unidade, os de cálculo, controle de memória, memória e interconexão de alta velocidade. A lógica de cálculo e a de controle de memória conversam por conexões verticais de alta densidade, e várias unidades empilhadas podem ser ligadas na horizontal para ampliar a escala de computação.

Segundo a New Unigroup, a área equivalente de circuito lógico ultrapassa 2.500 milímetros quadrados e o desenho pode ser fabricado com processos industriais relativamente maduros. A combinação aponta uma rota de avanço em IA que passa longe da memória restrita e das etapas de fabricação mais avançadas.

A empresa também se diz a primeira do setor a integrar verticalmente duas camadas de lógica com até seis de DRAM e a primeira a trazer computação próxima à memória em 3D para uma GPU de propósito geral. Rótulos de prioridade desse tipo são alegação corporativa, não conclusão estabelecida da indústria.

No software, o modo de memória unificada e o modo de computação próxima à memória compartilham uma única pilha. Desenvolvedores podem migrar modelos com os métodos habituais de programação de GPU e reservar a otimização aos operadores que leem e escrevem dados com frequência, o que reduz o movimento de dados na inferência de grandes modelos.

Tudo o que se sabe até agora vem do anúncio da empresa e da repercussão na imprensa chinesa, sem testes independentes, sem preço e sem data de produção em massa.

A New Unigroup afirma que o próximo passo é acelerar a validação em nível de sistema e a adaptação do chip aos modelos mais usados. O processador ainda não chegou ao uso comercial.
