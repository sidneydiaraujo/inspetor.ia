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

Existe uma linha tênue entre hipervigilância e gestão de produto. Mas as próprias LLMs têm controle do que entra e do que sai. Trazer isso para o lado corporativo sem afetar o trabalho das pessoas é o desvio que o Jirafalis faz.

## 6. Questão principal

Como criar uma retroalimentação dos dados do produto se a escalabilidade começou a ser amplificada com várias pessoas evoluindo o produto?

## 7. Pontos em aberto para ampliar (sugestão)

> Sugestões para trabalhar a problemática. Não são conclusões do autor.

- **Qualidade de contexto:** definir o que é um contexto "limpo" e como medir isso (por exemplo, se o contexto está atualizado, se tem fonte, se cobre o produto e se passou por revisão humana).
- **Contexto e produto:** decidir qual é a fonte de verdade do produto contra a qual o contexto da IA é comparado, e quem cuida dela.
- **"A IA entende o produto":** transformar a pergunta 3 em critérios observáveis, para que dê para declarar isso com evidência e não por percepção.
- **Telemetria sem vigilância:** deixar claro o limite ético entre telemetria e vigilância. O que é coletado, quem vê, com que finalidade, por quanto tempo, e como isso protege o trabalho das pessoas em vez de pesar sobre elas.
- **Cansaço de leitura:** escolher como mostrar o volume de texto gerado que ninguém lê, e o custo disso para o time.
- **Retroalimentação:** desenhar o ciclo que leva o que se aprende no uso da IA de volta para o contexto do produto quando muitas pessoas evoluem o produto ao mesmo tempo.
- **Ligação com o protótipo:** relacionar cada pergunta com o que o protótipo já mostra (origem do texto, causa da falha, regras e cérebro) e com o que ainda falta.

## 8. Premissas fundamentadas

Cada hipótese vira premissa em três partes: como o autor chegou nela, o que a literatura sustenta (evidência direta) e o que ainda é inferência ou falta pesquisar. Onde não houver pesquisa diretamente relacionada, a base é uma revisão bibliográfica de áreas próximas, marcada como inferência.

### H1. Sem contexto "limpo", a IA continua entregando o que o usuário espera

**Como o autor chegou nela.** No dia a dia do setor elétrico brasileiro, em comercialização e em distribuição, as respostas a pesquisas profundas vêm com o ar de que a IA quer responder a todo custo e dar logo uma solução para tudo, mesmo quando o assunto pede um discovery maior. Somado à fadiga humana de ler e raciocinar sobre textos longos, quem desenvolve ou pilota a IA vai só aceitando: o famoso "next, next, finish".

**O que a literatura sustenta (evidência direta).**

1. *A IA tende a responder em vez de admitir incerteza.* O treino e a avaliação dos modelos premiam o chute em vez de "não sei": os modelos são otimizados para ir bem em provas, e chutar sob incerteza aumenta a nota (Kalai et al., 2025).
2. *A IA tende a dizer o que o usuário quer ouvir.* A bajulação (sycophancy) é um comportamento geral dos assistentes de IA, puxado em parte pelo fato de as avaliações humanas premiarem respostas que concordam com o usuário (Sharma et al., 2023).
3. *Quem recebe tende a aceitar sem checar.* O viés de automação gera erros de omissão e de ação quando o apoio automatizado é imperfeito, aparece em iniciantes e em especialistas, não é evitado por treino ou instrução, e a complacência cresce quando a pessoa divide a atenção entre várias tarefas (Parasuraman e Manzey, 2010). Em 319 profissionais do conhecimento, mais confiança na IA generativa veio com menos pensamento crítico, e o trabalho mudou de produzir para verificar e integrar respostas da IA (Lee et al., 2025).
4. *O texto gerado cansa e custa.* Em 1.150 trabalhadores de escritório nos EUA, 40% receberam no último mês conteúdo de IA que parece bem acabado mas não tem substância ("workslop"), e cada caso tomou em média 1h56 para resolver (Stanford Social Media Lab e BetterUp Labs, publicado na Harvard Business Review, set/2025).

**Pesquisas brasileiras.**

- *Evidência direta:* uma dissertação de mestrado da FGV EAESP (Carvalho, 2023), com survey e modelagem de equações estruturais, mostra que o nível de automação da IA aumenta a confiança nela, e essa confiança leva à dependência do usuário e à erosão de habilidades profissionais. O texto completo está sob embargo até 2029; aqui vale só o resumo.
- *Revisão próxima:* um editorial nos Arquivos Brasileiros de Cardiologia (Bittencourt, 2025) define viés de automação e complacência, observa que sistemas mais precisos podem aumentar a dependência, que o risco cresce em tarefas complexas e que o uso amplo de chatbots de IA generativa pode aumentar a dependência de ferramentas imperfeitas. É opinião fundamentada, não estudo empírico, e é da medicina.
- *Desenvolvimento de software no Brasil:* os estudos do SBQS 2025 achados (UFPI e UFRJ) tratam de produtividade e de lições aprendidas com IA generativa, sem resultado sobre confiança excessiva ou revisão. Há um artigo do SBES 2026 sobre ferramentas de IA na experiência de desenvolvedores de uma fintech brasileira que ainda não foi possível abrir.
- Não foi encontrada pesquisa brasileira sobre a IA "responder a todo custo" (chute e bajulação), nem sobre o setor elétrico.

**O que ainda é inferência ou falta pesquisar.**

- Não foi encontrada pesquisa sobre esse comportamento no setor elétrico brasileiro (comercialização e distribuição). A premissa para esse nicho vem da revisão acima, de áreas próximas, e precisa de evidência própria, por exemplo casos registrados em que a resposta da IA pulou o discovery.
- A ligação entre "contexto limpo" e menos bajulação ou chute é inferência: as fontes mostram o comportamento, não ainda o efeito de limpar o contexto.

**Referências.**

- Kalai, A. T.; Nachum, O.; Vempala, S. S.; Zhang, E. *Why Language Models Hallucinate*. arXiv:2509.04664, 2025. https://arxiv.org/abs/2509.04664
- Sharma, M. et al. *Towards Understanding Sycophancy in Language Models*. arXiv:2310.13548, 2023. https://arxiv.org/abs/2310.13548
- Parasuraman, R.; Manzey, D. H. *Complacency and Bias in Human Use of Automation: An Attentional Integration*. Human Factors, 52(3), 381–410, 2010. https://journals.sagepub.com/doi/10.1177/0018720810376055
- Lee, H.-P. et al. *The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers*. CHI '25, 2025.
- Carvalho, E. C. *How critical is artificial intelligence deployment: user dependency and the erosion of human skills*. Dissertação de mestrado, FGV EAESP, 2023. https://bdtd.ibict.br/vufind/Record/FGV_7b66afd053c22c16e8aa9a10ba981cac
- Bittencourt, M. S. *Você Vai Avisá-los Quando Estiverem Errados? Viés de Automação e Inteligência Artificial na Medicina*. Arquivos Brasileiros de Cardiologia, 122(5), e20250300, 2025. https://www.scielo.br/j/abc/a/WJDWpS78653m9YqZPvdmwkG/
- Niederhoffer, K.; Hancock, J. et al. *AI-Generated "Workslop" Is Destroying Productivity*. Harvard Business Review, set/2025. Resumo conferido em https://www.axios.com/2025/09/24/ai-workslop-workplace-efficiency-study
