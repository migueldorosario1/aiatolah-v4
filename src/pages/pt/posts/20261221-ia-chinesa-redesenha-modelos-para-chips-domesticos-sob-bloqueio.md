---
layout: ../../../layouts/PostLayout.astro
title: "IA chinesa redesenha modelos para chips domésticos sob o bloqueio americano"
date: "2026-12-21"
category: "Guerra dos Chips"
lang: "pt-br"
excerpt: "MiniMax e DeepSeek abrem o código de ferramentas para extrair desempenho dos chips Ascend da Huawei e reduzir a dependência da Nvidia."
source: "https://www.ocafezinho.com/2026-12-21/ia-chinesa-redesenha-modelos-para-chips-domesticos-sob-o-bloqueio-americano/"
canonical_origin: "https://www.ocafezinho.com/2026-12-21/ia-chinesa-redesenha-modelos-para-chips-domesticos-sob-o-bloqueio-americano/"
origin_outlet: "O Cafezinho"
wp_origin_id: 329871
alt_en: "/en/posts/20261221-chinese-ai-redesigns-models-for-domestic-chips-under-us-blockade"
heroImage: "/hero/cz-329871-ia-chinesa-redesenha-modelos-para-chips-do.jpg"
hero_legenda: "Super nó de computação Atlas 900 A3 SuperPoD, da Huawei, em exposição na Conferência Mundial de Inteligência Artificial (WAIC) de 2025, em Xangai."
hero_credit: "Xuthoria/Wikimedia Commons (CC BY-SA 4.0)"
---

No início de dezembro, a MiniMax anunciou que seu novo modelo, o M4, foi construído para otimizar a inferência nos processadores Ascend 950DT da Huawei. A inferência é a etapa em que um sistema de inteligência artificial já treinado gera respostas aos usuários.

Com sede em Xangai, a MiniMax abriu o código do mecanismo de atenção MSA2 e do sistema de gestão de memória MFlashKV. Segundo a empresa, as duas ferramentas reduzem a necessidade de memória de alta largura de banda, componente crítico que está sob os controles de exportação dos Estados Unidos.

Esses ajustes permitiram ao M4 rodar com eficiência, embora o chip Ascend ofereça metade da capacidade e da largura de banda dessa memória em comparação com o GB300 da Nvidia, afirmou a companhia.

A MiniMax também revelou adaptações do modelo ao processador Zhenwu M890, desenvolvido pela Alibaba. Dias antes desse anúncio, a DeepSeek, de Hangzhou, tinha aberto o código do DeepInfer, sistema de inferência otimizado para extrair o máximo desempenho do hardware Ascend da Huawei.

As duas empresas chinesas passaram a ajustar por dentro o modo como seus modelos usam a memória e processam os dados, respeitando os limites dos semicondutores nacionais. O trabalho vai além de fazer o software funcionar no processador local, porque redesenha o próprio modelo em função dele.

O bloqueio de Washington acelerou a soberania digital chinesa e aproximou laboratórios e fabricantes em torno de arquiteturas próprias.

Para analistas, os lançamentos seguidos mostram uma mudança na forma como o setor chinês de inteligência artificial responde ao aperto das sanções de Washington. As restrições americanas atingem os processadores de ponta da Nvidia e da AMD, a memória de alta largura de banda e os equipamentos avançados de fabricação de chips.

Zhang Yi, fundador e analista-chefe da consultoria iiMedia Research, avaliou que os desenvolvedores já superaram a fase de apenas garantir o funcionamento dos modelos em processadores domésticos. Segundo ele, as empresas passaram a desenhar cada vez mais as arquiteturas dos modelos e as funções de inferência em torno das características específicas dos chips nacionais.

Na avaliação de Zhang, esse alinhamento mais estreito entre software e hardware é essencial, porque o acesso à infraestrutura de computação de ponta continua sendo o principal gargalo da China na competição com rivais americanos.

A Huawei tem empurrado essa colaboração. Em um fórum da companhia realizado em dezembro, o vice-presidente Zhang Xiwei afirmou que, ao longo do último ano, a empresa trabalhou de perto com os principais desenvolvedores de inteligência artificial e empresas de tecnologia para adaptar seus modelos aos chips Ascend.

Entre os parceiros citados por Zhang Xiwei estão a DeepSeek, a MiniMax, a Moonshot AI, a Z.ai e a China Telecom. A lista reúne laboratórios de modelos de linguagem e uma grande operadora de telecomunicações, sinal de que a adaptação ao hardware nacional já alcança setores diferentes da economia chinesa.

O suporte ao hardware doméstico se amplia em todo o setor. Em agosto, a Z.ai lançou o modelo GLM-5.3-Flash e afirmou que ele foi atendido inteiramente por um agrupamento de 100.000 chips domésticos, de fabricante não divulgado, durante testes em larga escala antes do lançamento.

Várias versões dos modelos de código aberto Qwen, da Alibaba, contam com suporte do vLLM-Ascend, adaptação especializada da popular ferramenta vLLM criada para otimizar a inferência de grandes modelos de linguagem nos chips da Huawei, conforme a documentação do projeto.

O Step-5-Preview, da StepFun, e os modelos Hy4 da Tencent, incluindo a versão Flash, também surgiram recentemente nas listas de compatibilidade do Ascend da Huawei. Aparecer nessas listas confirma apenas que uma pilha de software consegue suportar a arquitetura de um modelo, sem provar que ele esteja implantado em escala comercial ou que iguale o desempenho obtido com a Nvidia.

Olhando adiante, Zhang Yi espera que os vínculos entre fabricantes chineses de chips e laboratórios de inteligência artificial fiquem mais estreitos no prazo de um a dois anos. Para ele, isso pode criar um ciclo de retorno em que as exigências técnicas dos desenvolvedores de IA passem a orientar diretamente o desenho dos processadores da geração seguinte.

Zhang advertiu, contudo, que uma ruptura completa com o ecossistema da Nvidia continua irrealista no curto prazo. Segundo ele, os processadores domésticos devem ganhar terreno mais rápido na inferência e no pós-treinamento, tarefas mais tolerantes aos limites de memória e de interconexão.

Ainda de acordo com Zhang, substituir o hardware estrangeiro nas rodadas de pré-treinamento, que exigem enorme poder de computação, segue como obstáculo bem mais difícil. A ressalva é do analista e convive com o avanço já visível na etapa em que os modelos atendem os usuários.

A abertura de código feita por MiniMax e DeepSeek amplia o alcance desse esforço. Ao publicar as ferramentas que adaptam seus modelos aos chips Ascend, as duas empresas deixam essas adaptações disponíveis para outros desenvolvedores que usam o hardware nacional. O código aberto transforma o ajuste técnico de cada laboratório em base comum para a indústria chinesa.

Na leitura do Cafezinho, Washington apostou que cortar o acesso da China aos chips mais avançados frearia a inteligência artificial chinesa. O resultado vai no sentido oposto, porque o bloqueio empurrou laboratórios e fabricantes chineses a desenvolver juntos software e hardware, num caminho que reduz a dependência da Nvidia e fortalece a soberania tecnológica do país.

Com informações do [South China Morning Post](https://www.scmp.com/tech/tech-war/article/3378811/chinese-ai-developers-tailor-models-domestic-chips-us-curbs-tighten).
