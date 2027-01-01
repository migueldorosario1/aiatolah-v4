---
layout: ../../../layouts/PostLayout.astro
title: "Agentes de IA acham falha de 26 anos que dá acesso de administrador a máquinas Linux"
date: "2027-01-01"
category: "Segurança Digital"
lang: "pt-br"
excerpt: "A falha foi corrigida em 8 de dezembro, e o ataque só funciona se o agressor já executar comandos na máquina; não há acesso remoto."
source: "https://www.ocafezinho.com/2027-01-01/agentes-de-ia-acham-falha-de-26-anos-que-da-acesso-de-administrador-a-maquinas-linux/"
canonical_origin: "https://www.ocafezinho.com/2027-01-01/agentes-de-ia-acham-falha-de-26-anos-que-da-acesso-de-administrador-a-maquinas-linux/"
origin_outlet: "O Cafezinho"
wp_origin_id: 339709
alt_en: "/en/posts/20270101-ai-agents-find-26-year-old-glibc-flaw-granting-linux-root-access"
heroImage: "/hero/cz-339709-agentes-de-ia-acham-falha-de-26-anos-que-da.jpg"
hero_legenda: "Capa e CD do Ubuntu 4.10; foto de arquivo de 2014."
hero_credit: "Mgerard/Wikimedia Commons, 2014 (CC BY-SA 3.0)"
---

Agentes de inteligência artificial da startup Wakefield, especializada em corrigir vulnerabilidades, obtiveram os direitos de administrador de uma máquina com Debian 12 ao explorar uma falha adormecida há 26 anos na glibc, a biblioteca no coração do Linux à qual quase todos os programas recorrem para tarefas básicas. A tomada de controle levou cerca de duas horas, e a empresa diz ter repetido o ataque no Ubuntu, no Red Hat, no Fedora, no Amazon Linux e no Arch.

A resposta prática é rodar as atualizações habituais do sistema nas distribuições afetadas. Nos servidores compartilhados entre vários usuários, uma única conta comprometida pode entregar o controle da máquina inteira.

O golpe tem limites claros. A brecha não permite entrar na máquina à distância, exige que o agressor já execute comandos nela.

A equipe da glibc recebeu o alerta em 11 de novembro e divulgou o corretivo em 8 de dezembro para a vulnerabilidade, registrada como CVE-2026-136270. Para aproveitar a correção, basta instalar as atualizações de sempre, desde que a versão do sistema ainda receba suporte, porque edições mais antigas permanecem sem corretivo.

A origem da brecha remonta a agosto de 1999, quando a glibc ganhou um ajuste chamado OUTPUT_CHARSET, que define a codificação das mensagens, a forma como o computador representa as letras. Como o comando “su”, usado para trocar de usuário, funciona com poderes de administrador mesmo quando um usuário comum o executa, deveria ignorar parâmetros arriscados desse tipo.

Em setembro de 2000, os mantenedores listaram as variáveis a remover antes de rodar programas com poderes elevados, e o OUTPUT_CHARSET ficou de fora. A primeira versão afetada chegou em novembro de 2000.

Por duas décadas, essa omissão se manteve difícil de converter em ataque. Em 2020, duas mudanças levaram a glibc a guardar temporariamente em memória uma cópia do nome da codificação pedida pelo usuário, e um atacante passou a ter onde encaixar instruções próprias, às vezes logo depois do erro exibido.

Ao prosseguir a leitura, o “su” executa essas instruções com os privilégios de root, e a técnica não funciona nas versões anteriores a essas mudanças, mesmo com a omissão original presente.

A descoberta saiu de um teste de rotina sobre o modo como a glibc trata mensagens de erro. Os agentes submeteram ao comando “su” uma opção inexistente e pediram a resposta em alemão, numa codificação de texto antiga chamada UTF-7.

Em vez de um erro limpo, o texto devolvido trazia caracteres que não tinham nada a fazer ali.

O “su” não é a única porta de entrada. Dependendo da distribuição, o mesmo golpe pode passar por outros programas com privilégios equivalentes, como o “sudo”, o que multiplica as frestas por onde a invasão entra.

A Wakefield não divulgou o código do ataque, mas suas explicações são precisas o bastante para ajudar outros a reconstruí-lo.

A Wakefield diz que seus agentes escreveram o ataque por alguns centavos.

Mais de três semanas após o corretivo, a maior parte dos sistemas segue exposta, segundo a Wakefield, porque a correção só chega às máquinas quando alguém a instala.
