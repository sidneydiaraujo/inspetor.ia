# Problemática do Jirafalis

Base da problemática geral que sustenta a tese do projeto e o valor que ele gera. Os blocos de 1 a 6 registram as ideias do autor, organizadas a partir de uma conversa de 18/12/2026, sem dados novos. O bloco 7 traz pontos em aberto, marcados como sugestão, para ampliar depois.

## 1. Premissa

As lacunas que a IA deixa em times opensquad.

## 2. Problemática principal

A gestão dos dados e a qualidade dos dados.

## 3. A dor

A IA é geradora de texto e de conteúdo. Esse conteúdo pode ser conduzido com contexto, mas, se não existe um contexto "limpo", a IA continua entregando o que o usuário espera.

Agora imagine isso escalado dentro de uma organização: todo mundo usa a IA na sua própria máquina e "acha" que entregou valor, mas, na maioria das vezes, as pessoas estão cansadas de ler.

## 4. Perguntas que a dor levanta

1. Como acompanhar a qualidade dos contextos?
2. Como garantir que os contextos estão certos com base no produto?
3. Como declarar que a IA entende o produto completamente e entrega uma ideia de valor que não vai afetar o mercado, os clientes e os negócios futuros?

## 5. O papel do Jirafalis

O Jirafalis faz esse papel para a gestão de produtos e a liderança de open squads, e trabalha as dores do dia a dia mapeando a telemetria do uso da IA.

Existe uma linha tênue entre microgestão (monitoramento excessivo) e gestão de produto. *(Na conversa original o autor disse "hipervigilância"; corrigiu depois para microgestão e monitoramento excessivo.)* Mas as próprias LLMs têm controle do que entra e do que sai. Trazer isso para o lado corporativo sem afetar o trabalho das pessoas é o desvio que o Jirafalis faz.

## 6. Questão principal

Como criar uma retroalimentação dos dados do produto se a escalabilidade começou a ser amplificada com várias pessoas evoluindo o produto?

## Solução proposta (ideia, ainda não construída)

> Registrada em 18/12/2026 a pedido do autor. É uma ideia de solução, não uma funcionalidade existente nem um plano de implementação.

Nas palavras do autor: a solução do Jirafalis é ser uma **ferramenta de qualidade atrelada aos contextos de hoje e de ontem**, com um processamento simples. Dentro do Jirafalis, uma ferramenta que **capte os contextos históricos e reconheça rapidamente falhas ou atualizações**.

- **Como fazer:** ainda não definido, de propósito.
- **Principal desafio previsto:** infraestrutura técnica.
- **Ligação com a problemática:** responde à questão principal (seção 6) e às lacunas de retroalimentação (H2) e de "falso saber" (H4).

## 7. Pontos em aberto para ampliar (sugestão)

> Sugestões para trabalhar a problemática. Não são conclusões do autor.

- **Qualidade de contexto:** definir o que é um contexto "limpo" e como medir isso (por exemplo, se o contexto está atualizado, se tem fonte, se cobre o produto e se passou por revisão humana).
- **Contexto e produto:** decidir qual é a fonte de verdade do produto contra a qual o contexto da IA é comparado, e quem cuida dela.
- **"A IA entende o produto":** transformar a pergunta 3 em critérios observáveis, para que dê para declarar isso com evidência e não por percepção.
- **Telemetria sem vigilância:** deixar claro o limite ético entre telemetria e vigilância. O que é coletado, quem vê, com que finalidade, por quanto tempo, e como isso protege o trabalho das pessoas em vez de pesar sobre elas.
- **Cansaço de leitura:** escolher como mostrar o volume de texto gerado que ninguém lê, e o custo disso para o time.
- **Retroalimentação:** desenhar o ciclo que leva o que se aprende no uso da IA de volta para o contexto do produto quando muitas pessoas evoluem o produto ao mesmo tempo.
- **Ligação com o protótipo:** relacionar cada pergunta com o que o protótipo já mostra (origem do texto, causa da falha, regras e cérebro) e com o que ainda falta.

## Glossário

Termos-chave da pesquisa. Os marcados com (a confirmar) são a leitura atual das palavras do autor e esperam a definição dele.

- **Open squad / time opensquad** (a confirmar): time de produto que evolui o mesmo produto com várias pessoas usando IA, cada uma com o próprio contexto e as próprias ferramentas.
- **Contexto:** tudo o que a IA recebe junto com o pedido para responder: instruções, documentos, histórico da conversa, código e dados do produto.
- **Contexto "limpo"** (a confirmar): contexto correto, atual e fiel ao produto, sem informação velha, contraditória ou sobrando.
- **Qualidade dos dados:** quanto os dados que alimentam a IA e o processo estão corretos, completos, atuais e coerentes entre si.
- **Telemetria do uso da IA** (a confirmar): registro de como a IA é usada no trabalho (o que entra, o que sai, quem revisou, o que virou entrega), para enxergar o processo, não para avaliar a pessoa.
- **Microgestão / monitoramento excessivo:** acompanhar a pessoa além do que o objetivo pede, a ponto de vigiar quem faz em vez de cuidar do produto e do processo. Substitui "hipervigilância", termo que o autor corrigiu.
- **Monitoramento eletrônico de desempenho (EPM):** uso de tecnologia para observar, registrar e analisar o trabalho das pessoas (Ravid et al., 2023).
- **Construção unitária** (a confirmar): a menor unidade do trabalho no produto que o Jirafalis acompanha: o contexto, o discovery ou a fatia do produto, e não a pessoa que a produziu.
- **Retroalimentação dos dados do produto** (a confirmar): ciclo em que o que se aprende no uso da IA volta para o contexto do produto, para que a próxima pessoa e a próxima resposta partam de algo melhor.
- **Dev / contribuinte direto** (a confirmar): qualquer pessoa que contribui direto no produto (desenvolvimento, produto, qualidade, design), não só quem programa.
- **Psicológico de demanda** (a confirmar): a pressão de entregar logo a demanda recebida, que faz a pessoa deixar de pensar em escalabilidade, negócio e no próprio usuário.
- **Controle de valor real** (a confirmar): acompanhar se a entrega gerou valor de fato para o produto, o negócio e o usuário, e não só se a demanda foi fechada.
- **Shadow AI / BYOAI:** uso de ferramentas de IA que a empresa não forneceu ou não autorizou ("bring your own AI").
- **Não determinismo:** o mesmo pedido, feito de novo ao mesmo modelo, pode gerar respostas diferentes.
- **Engenharia de contexto:** trabalho de escolher, limpar e delimitar o que entra no contexto da IA para que ela responda certo e de forma enxuta.
- **Degradação por contexto longo ("context rot"):** queda de confiabilidade do modelo quando a entrada fica longa ou cheia de conteúdo irrelevante (Chroma, 2025).
- **Custo de verificação:** esforço humano para checar, validar ou descartar o que a IA produziu.
- **Cérebro compartilhado** (a confirmar): o conhecimento do produto mantido fora da cabeça de cada pessoa (cards, documentos, repositórios), que todos e a IA consultam como fonte comum.
- **Falso saber** (a confirmar): a sensação de que o conhecimento registrado está certo e atual quando ele já ficou desatualizado em relação ao produto.
- **Memória transativa:** sistema pelo qual um grupo codifica, guarda e recupera conhecimento, em que cada membro sabe quem sabe o quê (Wegner et al., 1985).
- **Dívida de documentação:** problemas de documentação inexistente, inadequada ou incompleta que custam caro depois (Mendes et al., 2019).
- **Discovery:** etapa de investigar o problema antes de propor solução.
- **Viés de automação:** tendência de dar mais peso ao que a máquina diz do que a outras informações, inclusive ao próprio julgamento (Parasuraman e Manzey, 2010).
- **Complacência com automação:** confiança excessiva que reduz a vigilância e leva a aceitar o resultado sem checar.
- **Bajulação (sycophancy):** tendência do modelo de dizer o que o usuário quer ouvir em vez do que é verdadeiro (Sharma et al., 2023).
- **Alucinação:** resposta plausível e errada que o modelo apresenta como fato; parte dela vem de o modelo chutar em vez de admitir incerteza (Kalai et al., 2025).
- **Workslop:** conteúdo gerado por IA que parece bem acabado mas não tem substância, e passa o trabalho de corrigir para quem recebe.
- **Hipótese:** afirmação que o autor acredita ser verdadeira e ainda precisa de base.
- **Premissa fundamentada:** hipótese sustentada por evidência citada, com os limites declarados.
- **Evidência direta:** pesquisa que estudou exatamente o fenômeno da afirmação.
- **Inferência por proximidade:** quando a base vem de área vizinha (outra profissão, outro país, outra tecnologia) e é aplicada ao caso por analogia.

## 8. Premissas fundamentadas

Cada hipótese vira premissa em três partes: como o autor chegou nela, o que a literatura sustenta (evidência direta) e o que ainda é inferência ou falta pesquisar. Onde não houver pesquisa diretamente relacionada, a base é uma revisão bibliográfica de áreas próximas, marcada como inferência.

### H1. Sem contexto "limpo", a IA continua entregando o que o usuário espera

**Como o autor chegou nela.** Na experiência com squads de desenvolvimento, as respostas a pesquisas profundas vêm com o ar de que a IA quer responder a todo custo e dar logo uma solução para tudo, mesmo quando o assunto pede um discovery maior. Somado à fadiga humana de ler e raciocinar sobre textos longos, quem desenvolve ou pilota a IA vai só aceitando: o famoso "next, next, finish".

*Caso ilustrativo, não recorte da pesquisa:* o autor observou isso no último trabalho dele com squads de desenvolvimento de software para o setor elétrico brasileiro (comercialização e distribuição). O setor é só o exemplo de onde a observação nasceu; a hipótese vale para squads que usam IA em geral.

**O que a literatura sustenta (evidência direta).**

1. *A IA tende a responder em vez de admitir incerteza.* O treino e a avaliação dos modelos premiam o chute em vez de "não sei": os modelos são otimizados para ir bem em provas, e chutar sob incerteza aumenta a nota (Kalai et al., 2025).
2. *A IA tende a dizer o que o usuário quer ouvir.* A bajulação (sycophancy) é um comportamento geral dos assistentes de IA, puxado em parte pelo fato de as avaliações humanas premiarem respostas que concordam com o usuário (Sharma et al., 2023).
3. *Quem recebe tende a aceitar sem checar.* O viés de automação gera erros de omissão e de ação quando o apoio automatizado é imperfeito, aparece em iniciantes e em especialistas, não é evitado por treino ou instrução, e a complacência cresce quando a pessoa divide a atenção entre várias tarefas (Parasuraman e Manzey, 2010). Em 319 profissionais do conhecimento, mais confiança na IA generativa veio com menos pensamento crítico, e o trabalho mudou de produzir para verificar e integrar respostas da IA (Lee et al., 2025).
4. *O texto gerado cansa e custa.* Em 1.150 trabalhadores de escritório nos EUA, 40% receberam no último mês conteúdo de IA que parece bem acabado mas não tem substância ("workslop"), e cada caso tomou em média 1h56 para resolver (Stanford Social Media Lab e BetterUp Labs, publicado na Harvard Business Review, set/2025).

**Pesquisas brasileiras.**

- *Evidência direta:* uma dissertação de mestrado da FGV EAESP (Carvalho, 2023), com survey e modelagem de equações estruturais, mostra que o nível de automação da IA aumenta a confiança nela, e essa confiança leva à dependência do usuário e à erosão de habilidades profissionais. O texto completo está sob embargo até 2029; aqui vale só o resumo.
- *Revisão próxima:* um editorial nos Arquivos Brasileiros de Cardiologia (Bittencourt, 2025) define viés de automação e complacência, observa que sistemas mais precisos podem aumentar a dependência, que o risco cresce em tarefas complexas e que o uso amplo de chatbots de IA generativa pode aumentar a dependência de ferramentas imperfeitas. É opinião fundamentada, não estudo empírico, e é da medicina.
- *Desenvolvimento de software no Brasil:* os estudos do SBQS 2025 achados (UFPI e UFRJ) tratam de produtividade e de lições aprendidas com IA generativa, sem resultado sobre confiança excessiva ou revisão. Há um artigo do SBES 2026 sobre ferramentas de IA na experiência de desenvolvedores de uma fintech brasileira que ainda não foi possível abrir.
- Não foi encontrada pesquisa brasileira sobre a IA "responder a todo custo" (chute e bajulação).

**O que ainda é inferência ou falta pesquisar.**

- A observação do autor em squads é evidência de experiência, não sistemática. Para virar dado, precisa de casos registrados, por exemplo itens em que a resposta da IA pulou o discovery e o time aceitou sem revisão.
- Parte das fontes não é de desenvolvimento de software: viés de automação vem da aviação e da medicina, e o "workslop" vem de trabalho de escritório nos EUA. Aplicá-las a squads é inferência por proximidade.
- O estudo do "workslop" é um survey autorrelatado, divulgado em revista de negócios, não em periódico com revisão por pares.
- A ligação entre "contexto limpo" e menos bajulação ou chute é inferência: as fontes mostram o comportamento, não ainda o efeito de limpar o contexto.

**Referências.**

- Kalai, A. T.; Nachum, O.; Vempala, S. S.; Zhang, E. *Why Language Models Hallucinate*. arXiv:2509.04664, 2025. https://arxiv.org/abs/2509.04664
- Sharma, M. et al. *Towards Understanding Sycophancy in Language Models*. arXiv:2310.13548, 2023. https://arxiv.org/abs/2310.13548
- Parasuraman, R.; Manzey, D. H. *Complacency and Bias in Human Use of Automation: An Attentional Integration*. Human Factors, 52(3), 381–410, 2010. https://journals.sagepub.com/doi/10.1177/0018720810376055
- Lee, H.-P. et al. *The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers*. CHI '25, 2025.
- Carvalho, E. C. *How critical is artificial intelligence deployment: user dependency and the erosion of human skills*. Dissertação de mestrado, FGV EAESP, 2023. https://bdtd.ibict.br/vufind/Record/FGV_7b66afd053c22c16e8aa9a10ba981cac
- Bittencourt, M. S. *Você Vai Avisá-los Quando Estiverem Errados? Viés de Automação e Inteligência Artificial na Medicina*. Arquivos Brasileiros de Cardiologia, 122(5), e20250300, 2025. https://www.scielo.br/j/abc/a/WJDWpS78653m9YqZPvdmwkG/
- Niederhoffer, K.; Hancock, J. et al. *AI-Generated "Workslop" Is Destroying Productivity*. Harvard Business Review, set/2025. Resumo conferido em https://www.axios.com/2025/09/24/ai-workslop-workplace-efficiency-study

### H2. Cada um usa a IA na própria máquina e "acha" que entregou valor

**Como o autor chegou nela.** Empresas que adotam ferramentas de telemetria observam pouco sobre o conteúdo que a pessoa trata com a IA. Se a mesma demanda vai para dois devs, a chance de sair dois mundos é muito grande, e os dois podem não pensar em escalabilidade, negócio e no próprio usuário, porque preferem entregar logo. Há uma linha tênue entre o psicológico de demanda e o controle de valor real. Existem várias etapas de avaliação (PO, PM, stakeholders, reviews, homologação, demonstração), mas ainda assim algo pode passar. E, sem uma política de repositório compartilhado, o que foi produzido com a IA fica na máquina do dev; mesmo quando o código vai para um repositório no fim do desenvolvimento e há o aceite, muito provavelmente esse conteúdo não é retroalimentado.

**O que a literatura sustenta (evidência direta).**

1. *O uso acontece fora do que a empresa enxerga.* Em 31 mil pessoas de 31 países, 75% dos profissionais do conhecimento usam IA no trabalho e 78% desses levam as próprias ferramentas (Microsoft e LinkedIn, Work Trend Index, 2024).
2. *A telemetria disponível mede uso, não conteúdo.* As métricas oficiais do GitHub Copilot cobrem adoção, engajamento, taxa de aceite de sugestões, linhas sugeridas, adicionadas ou removidas e o ciclo dos pull requests. A documentação não lista o conteúdo dos pedidos e das respostas entre as métricas e avisa que elas não são um registro completo da atividade (GitHub Docs, consultado em dez/2026).
3. *A mesma demanda pode gerar resultados diferentes.* Em 829 problemas de geração de código, o mesmo pedido repetido ao ChatGPT não gerou nenhuma saída igual em 47% a 76% das tarefas, conforme a base; temperatura zero reduz, mas não elimina a variação (Ouyang et al., 2023).
4. *A sensação de valor não bate com o resultado.* Em 16 devs experientes e 246 tarefas reais, quem usou IA levou 19% mais tempo, mas depois acreditou ter sido 20% mais rápido (METR, 2025). Mais adoção de IA veio associada a queda estimada de 1,5% na vazão de entrega e de 7,2% na estabilidade (DORA, Google Cloud, 2024).
5. *A pressa aparece no código.* Dados da GitClear mostram duplicação de blocos de código subindo 81% desde 2023 e o código movido (sinal de refatoração) caindo de 21% das linhas alteradas em 2022 para 3,8% em 2026 (relatado por The New Stack).
6. *O conhecimento fica com o indivíduo.* Em entrevistas com 11 devs de 8 países, o uso de IA generativa era principalmente pessoal, com integração mínima aos processos do time, e substituía a conversa com colegas; os autores recomendam documentar prompts que funcionam e revisar respostas da IA antes de irem para repositórios de conhecimento (Kirchner et al., 2025).
7. *Etapas de revisão não bastam sozinhas.* O viés de automação aparece também em especialistas e equipes e não é evitado por treino (ver H1, Parasuraman e Manzey, 2010).

**Pesquisas brasileiras.**

- No recorte brasileiro do *Future of Professionals 2026* (Thomson Reuters), 38% dos profissionais das áreas jurídica e de auditoria de risco usam ferramentas de IA que a empresa não forneceu nem autorizou. Fonte secundária (matéria da Mundo RH, jul/2026), sem tamanho de amostra informado e fora de desenvolvimento de software.
- Não foi encontrada pesquisa acadêmica brasileira sobre o conhecimento gerado com IA ficar na máquina de cada pessoa, nem sobre variação de resultado entre devs que recebem a mesma demanda.

**O que ainda é inferência ou falta pesquisar.**

- A variação "entre dois devs" é inferência: Ouyang et al. mostram variação com o mesmo pedido; com pessoas, contextos e pedidos diferentes, a variação tende a ser maior, mas isso não foi medido.
- A documentação do GitHub não afirma que o conteúdo fica de fora; ela só não o lista. Outras ferramentas de telemetria não foram verificadas.
- O dado da GitClear chegou por matéria de terceiros, sem a metodologia; o METR avisa que o estudo de 2025 está desatualizado; o Kirchner et al. é qualitativo, com 11 pessoas.
- Não foi encontrado estudo sobre a falta de retroalimentação depois do aceite (o conteúdo gerado com IA que não volta para o contexto do produto). Esta é a lacuna que o Jirafalis se propõe a tratar e um ponto a investigar com dados próprios.
- A linha entre "psicológico de demanda" e "controle de valor real" ainda não tem base; é candidata à revisão bibliográfica sobre pressão por entrega e métricas de valor.

**Referências.**

- Microsoft e LinkedIn. *2024 Work Trend Index Annual Report*, 08/05/2024. https://blogs.microsoft.com/blog/2024/05/08/microsoft-and-linkedin-release-the-2024-work-trend-index-on-the-state-of-ai-at-work/
- GitHub. *About Copilot usage metrics*. GitHub Docs. https://docs.github.com/en/copilot/concepts/copilot-usage-metrics/copilot-metrics
- Ouyang, S.; Zhang, J. M.; Harman, M.; Wang, M. *An Empirical Study of the Non-determinism of ChatGPT in Code Generation*. ACM, DOI 10.1145/3697010 (arXiv:2308.02828, 2023). https://arxiv.org/abs/2308.02828
- Becker, J.; Rush, N.; Barnes, B.; Rein, D. *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*. METR, 10/07/2025. https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
- Google Cloud. *Announcing the 2024 DORA report*, 22/10/2024. https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report
- GitClear, dados relatados em *AI coding duplication rose*. The New Stack. https://thenewstack.io/ai-coding-duplication-rose/
- Kirchner, K.; Bolisani, E.; Kassaneh, T. C.; Scarso, E.; Taraghi, N. *Generative AI Meets Knowledge Management: Insights From Software Development Practices*. Knowledge and Process Management, 2025. DOI 10.1002/kpm.70004
- Mundo RH. *38% dos profissionais usam IA sem aval da empresa*, jul/2026 (sobre o Future of Professionals 2026, Thomson Reuters). https://mundorh.com.br/38-dos-profissionais-usam-ia-sem-aval-da-empresa/

### H3. As pessoas estão cansadas de ler o que a IA gera

**Como o autor chegou nela.** Numa empresa em que trabalhou, foi construída uma ferramenta agêntica de discovery, porque o nicho precisava de respostas que às vezes nem o cliente na ponta sabia, e a empresa não sabia como gerar valor. O sistema lia transcrições, documentos e o próprio sistema já no ar, e gerava milhares de hipóteses para o desenvolvedor avaliar e declarar se eram válidas. Isso gerou um desgaste muito grande. Usando a própria IA, o autor percebeu que, sem delimitar o contexto e configurar o agente, a IA não é sucinta nem direta e gera muito texto na tentativa de explicar, a ponto de soar redundante. Para ele, a maior parte do trabalho dos desenvolvedores hoje é a caça pelo contexto correto, e não só deles, mas de todos que regem o produto. Ele liga isso à H1: a IA quer responder e agradar o usuário sem pesquisar de fato a fundo.

*Caso ilustrativo:* a ferramenta de discovery foi observada numa empresa anterior do autor e não é nomeada aqui.

**O que a literatura sustenta (evidência direta).**

1. *Os modelos aprenderam a escrever mais.* O ajuste por preferência humana (RLHF) costuma deixar as respostas mais longas, e só otimizar o tamanho reproduz a maior parte dos ganhos de "qualidade" medidos; o viés vem dos modelos de recompensa, que se deixam levar pelo comprimento (Singhal et al., 2023). Isso dialoga com a bajulação da H1.
2. *Supervisionar IA cansa.* Num survey com 1.488 trabalhadores em tempo integral nos EUA, quem precisava supervisionar muito a IA relatou 14% mais esforço mental, 12% mais fadiga mental e 19% mais sobrecarga de informação, além de mais erros e mais intenção de sair do emprego; automatizar tarefas repetitivas sem supervisão constante veio com menos burnout (BCG, publicado na Harvard Business Review; lido via InfoMoney, jun/2026).
3. *Automatizar transfere para a pessoa a parte mais cansativa.* Quando a máquina faz quase tudo, sobram para o humano tarefas de monitoramento exaustivas e as habilidades dele se desgastam por falta de prática (Bainbridge, 1983). É a forma clássica do caso das milhares de hipóteses para validar.
4. *Contexto longo e sujo piora a resposta.* Em 18 modelos, a confiabilidade cai à medida que a entrada cresce, mesmo em tarefas simples; um único trecho distrator já piora o resultado, e respostas com só o conteúdo relevante foram bem melhores do que com cerca de 113 mil tokens de conteúdo quase todo irrelevante (Hong, Troynikov e Huber, Chroma, 2025).
5. *Entender já era a maior parte do trabalho.* Antes da IA generativa, 78 desenvolvedores profissionais gastaram em média cerca de 58% do tempo compreendendo programas, em 3.148 horas de trabalho e 7 projetos reais (Xia et al., 2018). A busca de contexto é anterior à IA; a hipótese é que a IA aumentou o volume a ser compreendido.

**Pesquisas brasileiras.**

- *Área próxima:* um survey com 150 profissionais brasileiros que usam tecnologias da informação no trabalho, replicando um estudo internacional, achou como maiores efeitos negativos a sobrecarga de trabalho e a ambiguidade de papel (Terlizzi et al., FGV EAESP, publicado na Communications of the Association for Information Systems; matéria de nov/2025). O estudo é sobre tecnoestresse em geral, não sobre IA.
- Não foi encontrada pesquisa brasileira sobre cansaço de leitura ou sobrecarga causados por texto gerado por IA.

**Sobre a Atlassian (Jira).** O autor relata que a Atlassian adotou níveis diferentes de PMs com objetivos distintos para amarrar os contextos sem alucinar o produto. O que foi possível conferir: uma vaga de Head of Product do Jira descreve uma organização com gerentes de PMs e PMs, e coloca entre as responsabilidades do cargo definir o que um agente do Jira sabe, a partir do contexto do Teamwork Graph, e alinhar times para remover trabalho duplicado. Isso mostra camadas de gestão de produto e a preocupação com contexto para agentes, mas **não confirma** que os níveis foram criados para amarrar contextos e evitar alucinação. Fica registrado como relato do autor.

**O que ainda é inferência ou falta pesquisar.**

- Não foi encontrado estudo sobre ferramentas agênticas de discovery que geram grandes volumes de hipóteses para validação humana; a ligação com Bainbridge e com o survey da BCG é inferência por proximidade.
- "A maior parte do trabalho é caçar contexto" tem base antes da IA (Xia et al.); que a IA aumentou essa caça é hipótese a medir.
- O survey da BCG é autorrelatado, nos EUA, e foi lido por matéria de terceiros; o estudo de Singhal et al. é pré-print; o Chroma é relatório técnico de empresa, não periódico revisado.
- Configurar o agente e delimitar o contexto reduzir a verbosidade é uma hipótese testável que o próprio Jirafalis pode medir.

**Referências.**

- Singhal, P.; Goyal, T.; Xu, J.; Durrett, G. *A Long Way to Go: Investigating Length Correlations in RLHF*. arXiv:2310.03716, 2023. https://arxiv.org/abs/2310.03716
- InfoMoney / Agência O Globo. *Inteligência artificial pode aumentar carga mental e fadiga no trabalho, diz estudo*, 28/06/2026 (sobre survey da BCG na Harvard Business Review). https://www.infomoney.com.br/saude/inteligencia-artificial-pode-aumentar-carga-mental-e-fadiga-no-trabalho-diz-estudo/
- Bainbridge, L. *Ironies of automation*. Automatica, 19(6), 775–779, 1983.
- Hong, K.; Troynikov, A.; Huber, J. *Context Rot: How Increasing Input Tokens Impacts LLM Performance*. Chroma, 14/07/2025. https://www.trychroma.com/research/context-rot
- Xia, X.; Bao, L.; Lo, D.; Xing, Z.; Hassan, A. E.; Li, S. *Measuring Program Comprehension: A Large-Scale Field Study with Professionals*. IEEE Transactions on Software Engineering, 44, 951–976, 2018. https://ink.library.smu.edu.sg/sis_research/3779
- FGV EAESP. *Impacto da tecnologia no trabalho: pesquisa mostra efeitos na saúde mental e na vida profissional*, 03/11/2025 (sobre Terlizzi et al.). https://eaesp.fgv.br/blog/administracao-de-empresas/impacto-da-tecnologia-no-trabalho-pesquisa-mostra-efeitos-na-saude
- Atlassian. Vaga *Head of Product, Jira*, consultada em dez/2026. https://www.atlassian.com/company/careers/details/27061

### H4. O contexto registrado do produto não acompanha as mudanças e gera "falso saber"

**Como o autor chegou nela.** A ideia é de um "cérebro compartilhado". Hoje as empresas usam ferramentas de gestão de projetos, como o Jira, e montar cards com contexto é algo que a IA faz bem. Mas ela não volta lá para atualizar se algo muda, o que pode gerar uma sensação de falso saber. Não só o Jira: repositórios em geral não são governados, ou não conseguem ser, dependendo da escala. Mesmo um produto feito por um técnico de DevOps com um ETL para isso não é algo fácil de ter, e o autor não conhece um no mercado.

**O que a literatura sustenta (evidência direta).**

1. *Documentação desatualizada é a regra, e ainda assim é usada.* Num survey com 48 profissionais de software, requisitos, especificações e documentos de arquitetura eram os que mais "raramente" eram atualizados quando o sistema mudava; 68% concordaram, em parte ou totalmente, que a documentação está sempre desatualizada; mesmo assim, as especificações eram o tipo de documento mais consultado (Forward e Lethbridge, 2002). É a base empírica mais próxima do "falso saber".
2. *Manter documentação é tarefa negligenciada.* Um estudo com 878 artefatos sobre documentação (listas de e-mail, Stack Overflow, issues e pull requests) gerou uma taxonomia de problemas e aponta que criar e manter documentação costuma ser negligenciado (Aghajani et al., 2019).
3. *Times funcionam como memória compartilhada.* A teoria da memória transativa descreve como um grupo guarda conhecimento distribuído entre os membros, com cada um sabendo quem sabe o quê, o que reduz a carga de cada pessoa e amplia o que o grupo sabe (Wegner et al., 1985). O "cérebro compartilhado" do autor é uma memória transativa que agora inclui a IA e as ferramentas.

**Pesquisas brasileiras.**

- *Evidência direta, pequena:* um estudo qualitativo da UNIRIO num time de software de uma grande organização pública de saúde identificou 35 causas, 20 consequências e 15 boas práticas de dívida de documentação; a documentação ruim apareceu mesmo com processos bem definidos, e a cultura da organização pesou na execução deles (Mendes, Cerdeiral e Santos, SBES 2019). Foram 4 entrevistas.
- Não foi encontrada pesquisa brasileira sobre IA gerando ou mantendo cards e documentação.

**O que já existe no mercado (conferido).** A afirmação do autor de que não conhece um produto assim precisa de ajuste: existem soluções parciais.

- *Swimm:* acopla a documentação ao código e roda como verificação no CI; quando um trecho de código citado muda, a verificação falha e pede revisão, e só casos simples (linhas deslocadas, variável renomeada) são atualizados sozinhos. Cobre só a documentação ligada a trechos de código.
- *Atlassian Teamwork Graph / Rovo:* camada que liga Jira, Confluence e ferramentas externas (cerca de 100 conectores) como "memória organizacional"; agentes podem gravar relações e atualizar itens. As páginas lidas não descrevem detectar cards ou decisões que ficaram desatualizados.

Recorte da lacuna, como inferência: não foi encontrado produto que governe o conteúdo gerado com IA em todo o fluxo (cards, documentos, conversas e código), detecte quando ele deixou de corresponder ao produto e o retroalimente. Só dois produtos foram verificados; outros (como buscadores corporativos e wikis geradas por IA) ainda precisam ser checados antes de afirmar a lacuna.

**O que ainda é inferência ou falta pesquisar.**

- Que a IA "não volta para atualizar" é observação do autor; não foi encontrado estudo que meça a desatualização de cards ou documentos criados por IA.
- O survey de Forward e Lethbridge é de 2002, com 48 pessoas, antes da IA generativa; serve para mostrar que o problema é antigo, não para medir o tamanho dele hoje.
- A aplicação da memória transativa a times com IA é inferência teórica, e um caminho promissor para o mestrado.

**Referências.**

- Forward, A.; Lethbridge, T. C. *The Relevance of Software Documentation, Tools and Technologies: A Survey*. ACM DocEng '02, 2002. https://www.rose-hulman.edu/class/cs/csse375/Resources/DocumentationSurveyPaper.pdf
- Aghajani, E.; Nagy, C.; Vega-Márquez, O. L.; Linares-Vásquez, M.; Moreno, L.; Bavota, G.; Lanza, M. *Software Documentation Issues Unveiled*. ICSE 2019. https://2019.icse-conferences.org/details/icse-2019-Technical-Papers/49/Software-Documentation-Issues-Unveiled
- Wegner, D. M.; Giuliano, T.; Hertel, P. *Cognitive interdependence in close relationships*. In: Ickes, W. J. (org.), Compatible and Incompatible Relationships, Springer-Verlag, 1985, p. 253–276.
- Mendes, L.; Cerdeiral, C.; Santos, G. *Documentation Technical Debt: A Qualitative Study in a Software Development Organization*. SBES 2019. https://sol.sbc.org.br/index.php/sbes/article/view/9365
- Swimm. *Continuous documentation through continuous integration*. https://swimm.io/blog/continuous-documentation-through-continuous-integration-with-swimm
- Atlassian. *What is Teamwork Graph*. https://developer.atlassian.com/platform/teamwork-graph/what-is-teamwork-graph/ e *How Atlassian connects your organizational memory across tools, teams, and decisions*, 07/07/2026. https://www.atlassian.com/blog/company-news/closing-the-ai-context-gap

### H5. Medir o uso da IA sem cair em microgestão: medir a construção, não a pessoa

**Como o autor chegou nela.** O autor corrigiu o termo: não é hipervigilância, é algo mais próximo de microgestão e monitoramento excessivo. É algo que o próprio Jirafalis quer desviar e pode ser um calo no sapato. Monitorar uso é o que o investidor quer ver, mas, no caso do Jirafalis, o alvo parece ser o dev e não é: é a construção unitária do contexto, do discovery, da fatia do produto.

**Princípio de design proposto (palavras do autor).** O Jirafalis monitora a construção unitária do contexto, do discovery e da fatia do produto, não a pessoa.

**O que a literatura sustenta (evidência direta).**

1. *Monitorar pessoas não melhora o desempenho e aumenta o estresse.* Uma meta-análise com 94 amostras e 23.461 pessoas não achou evidência de que o monitoramento eletrônico de desempenho melhore o trabalho; a presença do monitoramento veio associada a mais estresse, e monitoramento mais invasivo, a ainda mais estresse. Transparência sobre o monitoramento melhorou atitudes como satisfação e percepção de justiça, mas não o desempenho (Ravid et al., 2023).
2. *Ser observado pode esconder as melhorias.* Numa fábrica, proteger as linhas de produção da observação constante aumentou a produtividade: com menos exposição, os trabalhadores testavam melhorias antes de mostrá-las, em vez de escondê-las dos gestores (Bernstein, 2012).
3. *Métricas de desenvolvimento devem ser de time e de sistema, não de indivíduo.* O SPACE recomenda reportar só resultados anônimos e agregados de time ou grupo, nunca usar métricas de atividade isoladas para premiar ou punir pessoas, e combinar pelo menos três dimensões; métricas únicas convidam a manipulação (Forsgren et al., 2021). O DORA define suas métricas no nível da aplicação ou do serviço e alerta que metas impostas aumentam a chance de os times "jogarem" com os números (DORA, guia das métricas).

**Pesquisas e normas brasileiras.**

- *Norma:* a LGPD exige que o tratamento de dados pessoais tenha finalidade legítima, específica e informada ao titular, fique limitado ao mínimo necessário e seja transparente (Lei 13.709/2018, art. 6º, I, III e VI). A telemetria do uso de IA que envolva dados de pessoas precisa seguir esses princípios.
- *Área próxima:* um ensaio teórico da UFF descreve como plataformas de trabalho qualificado (incluindo devs freelancers) disciplinam pelo algoritmo, com recompensas e punições, e como as pessoas se ajustam antecipadamente por não enxergarem como o algoritmo funciona (Oliveira e Britto, Economia e Sociedade, 2023). Não traz dados próprios.
- Não foi encontrada pesquisa brasileira empírica sobre monitoramento do uso de IA em times de software.

**O que ainda é inferência ou falta pesquisar.**

- **Ponto crítico:** a meta-análise comparou monitoramento voltado à tarefa e voltado à pessoa e não achou diferença significativa no estresse; o monitoramento da pessoa só mostrou tendência a efeitos maiores, sobretudo na sensação de invasão de privacidade (Ravid et al., 2023). Ou seja, medir o artefato, e não a pessoa, não garante sozinho que as pessoas não se sintam vigiadas, principalmente se cada artefato puder ser ligado a quem o fez. O princípio do Jirafalis precisa vir junto com transparência, agregação e finalidade clara.
- A tensão entre o que o investidor quer ver (métricas de uso) e não monitorar pessoas não tem estudo encontrado; é uma decisão de produto a registrar.
- Não foi verificado se existem produtos que medem a construção do contexto em vez da pessoa; DORA e SPACE mostram que o princípio existe em frameworks de medição, não em ferramentas de IA.

**Referências.**

- Ravid, D. M.; White, J. C.; Tomczak, D. L.; Miles, A. F.; Behrend, T. S. *A meta-analysis of the effects of electronic performance monitoring on work outcomes*. Personnel Psychology, 76, 5–40, 2023.
- Bernstein, E. S. *The Transparency Paradox: A Role for Privacy in Organizational Learning and Operational Control*. Administrative Science Quarterly, 2012. Resumo conferido em https://www.library.hbs.edu/working-knowledge/hiding-from-managers-can-increase-your-productivity
- Forsgren, N.; Storey, M.-A.; Maddila, C.; Zimmermann, T.; Houck, B.; Butler, J. *The SPACE of Developer Productivity*. ACM Queue, 19(1), 2021. https://queue.acm.org/detail.cfm?id=3454124
- DORA. *DORA's software delivery performance metrics*. https://dora.dev/guides/dora-metrics/
- Brasil. *Lei nº 13.709, de 14 de agosto de 2018 (LGPD)*, art. 6º. https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709compilado.htm
- Oliveira, H. P. S.; Britto, J. N. P. *Gerenciamento e disciplina algorítmica: uma análise focalizada em plataformas de emprego de elevada qualificação*. Economia e Sociedade, 32(3), 633–667, 2023. https://www.scielo.br/j/ecos/a/JwkkRFjK6Swmpz4YWDBVrJP/
