---
layout: ../../../layouts/PostLayout.astro
title: "Mistral AI avisou clientes 50 dias após invasão em assistente de IA"
date: "2026-12-29"
category: "Segurança & IA"
lang: "pt-br"
excerpt: "Mistral AI notificou clientes na véspera de Natal sobre invasão ocorrida em 3 e 4 de novembro nas sandboxes do Vibe (ex-Le Chat), admitindo não saber quais chaves de API ou códigos foram copiados."
source: "https://www.ocafezinho.com/2026-12-29/mistral-ai-avisou-clientes-50-dias-apos-invasao-em-assistente-de-ia/"
canonical_origin: "https://www.ocafezinho.com/2026-12-29/mistral-ai-avisou-clientes-50-dias-apos-invasao-em-assistente-de-ia/"
origin_outlet: "O Cafezinho"
wp_origin_id: 337034
alt_en: "/en/posts/20261229-mistral-ai-notified-customers-50-days-after-vibe-ai-assistant-breach"
heroImage: "/hero/cz-337034-mistral-ai-avisou-clientes-50-dias-apos-inva.jpg"
hero_legenda: "Ilustração retratando aviso tardio entregue a programador diante de computador."
hero_credit: "O Cafezinho (ilustração gerada por IA)"
---

A Mistral AI avisou na quinta-feira, 24 de dezembro de 2026, que um terceiro não identificado teve acesso a ambientes de trabalho do Vibe, seu assistente de inteligência artificial que se chamava Le Chat até maio de 2026. A notificação por e-mail chegou aos clientes afetados na véspera do Natal, 50 dias depois da invasão, ocorrida em 3 e 4 de novembro de 2026.

O intervalo entre o ataque e o aviso passou a fazer parte do problema. Durante essas semanas, segredos obtidos na invasão continuaram potencialmente válidos sem que os donos soubessem, e a janela para reconstruir os passos do intruso foi se fechando.

Os alvos são as sandboxes, máquinas provisórias que a Mistral AI abre na nuvem quando o Vibe precisa corrigir um programa ou tratar documentos, e que são destruídas ao fim da tarefa. A destruição leva junto os arquivos da sessão, mas não desativa uma senha ou chave de API que o intruso tenha copiado da máquina enquanto ela existia.

A Mistral AI descreve o episódio como de alcance reduzido. A notificação fala em “número limitado” de ambientes atingidos, que seriam “uma parcela muito minoritária da nossa infraestrutura”, e afirma que o acesso não autorizado “foi contido em poucas horas”.

Segundo a empresa, os identificadores de sistema roubados já foram revogados, os ambientes afetados foram desativados e uma investigação independente foi conduzida com as autoridades competentes.

Pelo relato da empresa, apenas as sandboxes ativas durante o ataque podiam ser alcançadas. As criadas antes ou depois de 3 e 4 de novembro estariam fora de perigo, assim como as informações compartilhadas com o assistente depois do dia 4.

A dimensão real do episódio permanece desconhecida. A Mistral AI não informa o número de vítimas, nem quem é o intruso, nem como ele entrou.

No e-mail, a empresa admite não conseguir determinar o que cada ambiente continha, nem “o que foi efetivamente copiado”.

A lista do que pode ter ficado exposto depende do que cada cliente pedia ao Vibe. Entram nela o código de projetos hospedados no GitHub, os arquivos e documentos depositados no assistente, o conteúdo e o histórico das sessões, além de senhas, chaves de API e tokens, os códigos que permitem a um programa se conectar a um serviço.

Os ambientes invadidos serviam ao Vibe Code, versão do assistente voltada à programação, e ao Vibe Work, segundo a Mistral AI.

O elo com o GitHub merece atenção especial. Pela documentação do Vibe Code, cada sandbox acessa, em modo de leitura e escrita, os repositórios que o usuário selecionou, por meio do token de acesso dele.

Nada público indica que o intruso tenha se apossado desses tokens, mas a possibilidade basta para colocar os projetos conectados sob suspeita.

A confirmação pública do incidente só veio no domingo, 27 de dezembro de 2026, três dias após o envio dos primeiros e-mails direcionados aos clientes atingidos. A Mistral AI não informa quando descobriu a invasão, nem explica o atraso até o alerta geral.

A data da descoberta é a que dispara o relógio legal. Quando dados pessoais são atingidos e as pessoas correm risco, o regulamento europeu de proteção de dados dá a uma empresa, em princípio, 72 horas para avisar a CNIL, a autoridade francesa do setor, contadas do momento em que ela fica razoavelmente certa da violação. O regulamento também manda informar as vítimas sem demora quando o risco é alto.

A Mistral AI afirma ter contatado diretamente todos os clientes envolvidos. No e-mail, recomenda, “por precaução”, “revogar e substituir qualquer identificador ou segredo que possa ter sido armazenado no ambiente afetado”, e ficar atento a qualquer atividade incomum na conta.

Na prática, as chaves de API são a prioridade, por serem as mais cobiçadas por hackers, e quem compartilhou documentos profissionais no assistente deve avisar o setor de tecnologia da própria empresa.

Usuários da versão web do Vibe Code precisam reler as modificações feitas em seus projetos desde 3 de novembro. O registro de segurança do GitHub, que guarda apenas 90 dias de histórico, é a fonte dessa conferência.

Duas salvaguardas custam pouco. Nas configurações do GitHub, na seção de aplicativos, o usuário pode retirar a autorização concedida à Mistral AI, e a empresa aconselha substituir códigos de acesso reais por identificadores de teste com direitos reduzidos.

As primeiras pistas úteis do registro começam a sumir no início de fevereiro.
