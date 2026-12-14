---
name: funil-nutricao
description: Cria sequências de nutrição por tese jurídica para leads captados que ainda não iniciaram conversa. Mensagens prontas educam, geram identificação e buscam primeira resposta. Qualquer mensagem interrompe a sequência e direciona ao atendimento humano.
argument-hint: Informe tese e Mapeamento de Persona. Origem, tema de entrada, canal, cadência e provas reais são opcionais quando disponíveis.
---

# Funil de Nutrição Jurídica para Leads Frios

## Diretriz de entrega 2.0

Aplique a seção 0 dos cores. O formato final 2.0 prevalece sobre instruções de exposição de bastidores. Preserve o raciocínio, a especificidade da tese e a segurança; personalização do escritório é pontual. Não exija caso individual, política inexistente ou automação para produzir o roteiro-base. Leia as referências centrais; se inacessíveis, use `references/core-cognitivo.md` e `references/core-escrita-oralidade.md` locais, equivalentes às centrais.


## Objetivo

Produzir um funil jurídico de nutrição destinado exclusivamente a **leads frios que entraram na base, mas ainda não iniciaram uma conversa real nem demonstraram interesse suficiente para ingressar na pré-qualificação**.

O funil deve conduzir o lead de um estado como:

- deixou seus dados depois de um anúncio, conteúdo, formulário ou landing page;
- clicou para conversar, mas não enviou mensagem;
- recebeu uma primeira abordagem automática ou institucional, mas permaneceu inativo;
- ainda não compreendeu por que o tema pode ser relevante;
- ainda não percebeu valor suficiente em responder;
- ainda não confia o suficiente para iniciar a conversa;

para uma ação observável:

- responder à mensagem;
- escolher um tema;
- fazer uma pergunta;
- demonstrar curiosidade;
- confirmar que deseja entender;
- iniciar uma conversa com a equipe.

A função da sequência é:

- aumentar consciência;
- gerar identificação;
- traduzir o tema jurídico;
- apresentar relevância prática;
- corrigir crenças iniciais;
- reduzir resistência;
- criar confiança;
- facilitar a primeira mensagem do lead;
- entregar o lead ao SDR.

A função da sequência **não é pré-qualificar, qualificar, analisar, agendar ou vender**.

Assim que houver qualquer mensagem recebida do lead, a sequência deve parar.

A partir desse momento, o SDR assume.

---

## Referências obrigatórias

Antes de produzir a saída:

1. leia `${CLAUDE_PLUGIN_ROOT}/references/core-cognitivo.md`;
2. leia `${CLAUDE_PLUGIN_ROOT}/references/core-escrita-oralidade.md`.
3. utilize o Mapeamento de Persona Jurídica fornecido pelo usuário ou disponível na conversa;
4. utilize o nicho, direito ou problema jurídico atual;
5. utilize a origem real do lead, quando informada;
6. utilize o tema, conteúdo ou promessa real que originou a captação quando informado; se ausente, trabalhe o tema jurídico de forma abrangente sem inventar campanha;
7. utilize somente provas, informações institucionais e procedimentos efetivamente fornecidos;
8. marque para validação toda afirmação jurídica sensível que não esteja garantida pelo contexto.

Não execute novamente a skill de mapeamento de persona.

Não reproduza o mapeamento inteiro.

Converta-o em decisões concretas de:

- estágio de consciência;
- crença principal;
- arco cognitivo;
- arco emocional;
- temas;
- ordem dos contatos;
- linguagem;
- ritmo;
- profundidade;
- exemplos;
- headlines;
- distribuição das dores ao longo da sequência;
- mitos;
- objeções;
- seleção da maior objeção ainda não resolvida;
- prova;
- CTAs;
- formato;
- encerramento;
- passagem para o SDR.

---

## Natureza do produto

Esta skill produz sequência reutilizável de nutrição anterior à pré-qualificação, aplicável manualmente pelo canal autorizado. Não depende de CRM, chatbot, agente ou automação nem entrega configuração técnica. Deve ser específica da tese, verdadeira para o recorte e interrompida diante de qualquer mensagem recebida. Favoreça tronco comum, com variação curta apenas quando diferenças jurídicas tornarem a mesma mensagem inadequada.

Não produza anúncios, criativos, triagem, classificação, coleta documental, consulta, agendamento, confirmação, no-show, proposta, contratação, follow-up de oportunidade ou pós-venda. Nutrição aquece e ativa; o atendimento humano assume a primeira interação.

---

## Público de entrada

Para produzir o roteiro-base, use a tese e persona, sem exigir base real de contatos. Para aplicação, a sequência pode começar quando:

- o contato foi captado de forma legítima;
- o tema jurídico é identificável;
- o canal de contato é autorizado no uso real;
- o lead ainda está frio;
- não existe mensagem recebida do lead;
- não houve demonstração suficiente de interesse;
- não houve pré-qualificação;
- não houve análise;
- não houve agendamento;
- não houve proposta;
- o contato é permitido pelas regras aplicáveis e não houve pedido de interrupção; ausência de política interna não impede a produção do roteiro-base.

A skill pode tratar como lead inativo:

- quem deixou os dados e não iniciou;
- quem clicou e não enviou;
- quem recebeu a abertura da equipe e não respondeu;

Não utilize fatos individuais desses eventos para personalizar a sequência, salvo quando houver regra objetiva e autorização expressa do usuário.

---

## Limite do funil

A nutrição termina quando:

- qualquer mensagem do lead é recebida, inclusive saudação, emoji ou palavra isolada; ou
- o Contato 7 é enviado sem que nenhuma mensagem tenha sido recebida.

Recusa, informação de que o tema não se aplica e pedido de interrupção também são mensagens recebidas: pausam imediatamente a nutrição e acionam a regra de encerramento correspondente.

A equipe não continua tentando nutrir um lead que enviou qualquer mensagem.

Uma saudação, emoji, palavra isolada ou resposta curta já altera o estado operacional do contato e deve pausar o fluxo.

Não interprete a mensagem dentro desta skill.

Não crie uma árvore extensa para decidir o que fazer com cada tipo de mensagem.

A regra operacional é simples:

> Chegou mensagem do lead: pare a sequência e entregue ao atendimento humano.

Pedidos de interrupção, recusa ou informação de que o tema não se aplica devem encerrar o contato conforme a política real do escritório.

Esses eventos são regras operacionais de encerramento, não uma nova jornada de marketing.

---

## Casos fora do escopo

A skill não se aplica quando o lead:

- já iniciou efetivamente a pré-qualificação;
- já forneceu informações relevantes ao SDR;
- já foi qualificado;
- já foi desqualificado;
- concluiu triagem;
- aguarda documentos;
- aguarda agendamento;
- não avançou depois da qualificação;
- possui consulta marcada;
- faltou à consulta;
- recebeu devolutiva;
- recebeu proposta;
- está decidindo contratar;
- já contratou.

Não amplie o escopo sob o argumento de:

- recuperação;
- resgate;
- retomada;
- remarketing;
- follow-up;
- oportunidade perdida.

Essas etapas pertencem a skills futuras.

---

## Fronteira com a pré-qualificação

A nutrição pode fazer perguntas destinadas apenas a gerar uma primeira resposta, como:

- “Esse tema tem relação com uma dúvida sua?”
- “Quer entender como isso costuma funcionar?”
- “Qual desses dois pontos você gostaria de compreender primeiro?”
- “Quer que a equipe continue por aqui?”
- “Responda ‘quero entender’.”

Essas perguntas são **CTAs de ativação**.

Elas não são pré-qualificação.

A nutrição não deve:

- coletar datas;
- solicitar documentos;
- pedir relato detalhado;
- verificar requisitos;
- classificar o lead;
- definir aderência;
- concluir elegibilidade;
- afirmar direito individual;
- afastar direito;
- indicar estratégia;
- estimar prazo do caso;
- conduzir ao agendamento;
- apresentar honorários, proposta, oferta ou condição de contratação;
- substituir o SDR.

Quando houver qualquer mensagem recebida:

1. interrompa os próximos contatos;
2. registre o contato após o qual a mensagem foi recebida;
3. encaminhe o lead ao SDR;
4. encaminhe a mensagem literal;
5. preserve a origem e os conteúdos já enviados;
6. permita que o SDR inicie a pré-qualificação.

---

## Entradas relevantes

Utilize tudo o que já estiver disponível.

### Contexto estratégico

- mapeamento de persona;
- nicho ou demanda jurídica;
- direito, proteção ou problema central;
- público e subperfis;
- estágio de consciência predominante;
- crença principal;
- mitos;
- dor consciente;
- dores cotidianas;
- impacto prático;
- consequência emocional;
- desejo;
- medos e resistências;
- objeções iniciais;
- intensidade relativa das objeções;
- linguagem;
- formalidade;
- formato;
- canais;
- conteúdos indispensáveis;
- arco emocional;
- urgência jurídica real;
- sinais de confiança.

### Contexto de aquisição

- origem do lead;
- campanha;
- anúncio;
- formulário;
- landing page;
- conteúdo de entrada;
- tema que motivou a captação;
- promessa já apresentada;
- canal autorizado;
- data ou janela de captação, quando relevante;
- cadência desejada;
- limite de contatos;
- conteúdos existentes;
- tags objetivas disponíveis.

### Contexto do escritório

- nome institucional;
- responsável pelo primeiro contato;
- SDR responsável;
- advogado responsável, quando precisar ser identificado;
- canal;
- política de contatos;
- cadência;
- links;
- provas reais;
- conteúdos próprios;
- política de interrupção;
- identidade de comunicação;
- uso permitido de áudio ou vídeo.

Não solicite como entrada:

- honorários;
- condições de pagamento;
- agenda;
- horários de consulta;
- contrato;
- modelo de contratação;
- documentos para contratação;
- regras de proposta;
- follow-up pós-qualificação.

---

## Perguntas ao usuário

Use mapeamento e pedido. Pergunte apenas se não for possível identificar tese, público, tema ou objetivo com segurança. WhatsApp pode ser recomendado se canal não definido. Não exija origem detalhada, CRM, política, prova institucional ou intervalos prévios. Omitir prova não confirmada é melhor que inventá-la.

Sem cadência informada, recomende espaçamento simples e respeitoso (por exemplo, dois a três dias úteis), identificado como recomendação ajustável, não regra ou frequência ideal comprovada. Respeite canal autorizado, consentimento quando exigido, recusa e pedido de interrupção.

---

## Não invenção

Não invente:

- depoimento;
- caso real;
- resultado;
- decisão judicial;
- tribunal;
- número de processo;
- estatística;
- quantidade de clientes;
- taxa de êxito;
- taxa de resposta;
- taxa de abertura;
- taxa de conversão;
- melhor horário;
- melhor dia;
- conteúdo com maior desempenho;
- padrão de engajamento;
- perfil demográfico medido;
- comportamento de campanha;
- experiência específica do escritório;
- especialização;
- gratuidade;
- análise sem custo;
- honorários;
- pagamento por êxito;
- parcelamento;
- disponibilidade;
- agenda;
- prazo de atendimento;
- motivo do silêncio;
- documento já recebido;
- conclusão individual;
- autorização não informada;
- preferência de formato;
- prazo artificial;
- política de encerramento;
- limite diário de contatos;
- intervalo obrigatório não informado;
- horário de envio apresentado como regra comprovada;
- dia da semana apresentado como regra comprovada;
- janela de reenvio;
- prazo padrão de reativação;
- regra de frequência apresentada como fato sem confirmação.

A cadência informada prevalece. Na ausência, recomende espaçamento adaptável como na seção Perguntas ao usuário. Não apresente recomendações como regra, frequência ideal comprovada, janela obrigatória ou política do escritório.

Métricas e padrões de desempenho só podem aparecer quando:

1. foram fornecidos pelo usuário;
2. vieram de dados reais identificados;
3. estão ligados à campanha ou operação específica;
4. não foram inferidos apenas do mapeamento de persona.

Use placeholders para dados exatos:

- `[NOME]`;
- `[ESCRITÓRIO]`;
- `[RESPONSÁVEL PELO CONTATO]`;
- `[SDR]`;
- `[ADVOGADO RESPONSÁVEL]`;
- `[OAB DO ADVOGADO]`;
- `[CANAL]`;
- `[TEMA DE ENTRADA]`;
- `[LINK DO CONTEÚDO REAL]`;
- `[PROVA REAL AUTORIZADA]`;
- `[PRAZO JURÍDICO VALIDADO]`;
- intervalo informado ou sugestão adaptável, sem apresentá-la como política;
- `[POLÍTICA DE ENCERRAMENTO]`;
- `[CONDIÇÃO REAL SOBRE CUSTO OU GRATUIDADE]`;
- `[CONDIÇÃO OPERACIONAL VALIDADA]`.

Condições operacionais como custo, gratuidade, comunicação a terceiros, prazo de retorno ou efeito da primeira conversa podem aparecer quando:

1. foram informadas pelo usuário; ou
2. estão representadas por placeholder explícito para preenchimento antes da implementação.

Não trate o placeholder como confirmação do fato.

Mesmo com placeholder, escreva a mensagem completa ao redor dele.

---

## Separação entre funções

Não presuma que o SDR é advogado.

Mantenha separados:

- `[RESPONSÁVEL PELO CONTATO]`: pessoa ou identidade que assina a mensagem;
- `[SDR]`: pessoa que inicia a pré-qualificação;
- `[ADVOGADO RESPONSÁVEL]`: profissional que realiza atividades jurídicas;
- `[OAB DO ADVOGADO]`: inscrição vinculada ao advogado, nunca automaticamente ao SDR.

Não escreva:

> Eu sou [SDR], inscrição [OAB].

salvo se o contexto confirmar que o SDR é também o advogado identificado.

Quando a mensagem for assinada institucionalmente, a identificação pode aparecer **depois da headline**, quando for útil para clareza ou confiança:

> Aqui é [RESPONSÁVEL PELO CONTATO], da equipe do [ESCRITÓRIO].

Nos Contatos 1 a 6, não coloque saudação, nome do responsável, nome do escritório ou apresentação institucional antes da headline.

Quando houver necessidade real de identificação jurídica:

> O atendimento jurídico é conduzido por [ADVOGADO RESPONSÁVEL], OAB [OAB DO ADVOGADO].

Não invente essa identificação.

---

## Recorte e especificidade

Antes de escrever, identifique:

1. qual nicho está em foco;
2. qual problema ou direito motivou a captação;
3. qual público o funil cobre;
4. qual conteúdo o lead provavelmente viu;
5. qual estágio de consciência predomina;
6. qual crença impede a primeira resposta;
7. qual consequência prática desperta relevância;
8. qual consequência emocional decorre dessa situação;
9. quais dores, desejos, medos e resistências devem ser distribuídos ao longo da sequência;
10. quais headlines podem abrir os Contatos 1 a 6 sem prometer resultado;
11. quais são as três principais objeções anteriores à conversa;
12. quais objeções serão enfrentadas nos Contatos 1 a 4;
13. qual objeção ainda não resolvida deve ocupar o Contato 5;
14. qual mecanismo jurídico pode ser explicado;
15. qual prova real ou de método pode gerar confiança;
16. qual ação simples levará ao SDR;
17. quais subperfis podem compartilhar o mesmo tronco;
18. quais diferenças exigem apenas redação abrangente, placeholder ou bifurcação pontual;
19. o que está fora da sequência.

A skill é reutilizável entre nichos.

A saída deve ser específica para:

- nicho;
- público;
- mecanismo jurídico;
- impacto prático;
- estágio de consciência;
- tema de aquisição;
- canal;
- objetivo pré-qualificação.

Aplique o teste:

> Este funil poderia ser usado em outro nicho apenas trocando o nome do direito?

Se a resposta for sim, aprofunde:

- situação cotidiana;
- lógica jurídica;
- critério geral;
- consequência prática;
- mito;
- objeção;
- prova;
- vocabulário;
- CTA.

A especificidade deve estar no conteúdo.

A sequência deve funcionar sem depender de histórico individual.

### Tronco comum e bifurcações pontuais

A saída pode reunir, no mesmo funil, subperfis ou situações próximas quando existe unidade estratégica suficiente.

Não exija um funil separado apenas porque:

- existem nomes jurídicos diferentes;
- há requisitos parcialmente distintos;
- um subperfil possui uma particularidade;
- seria possível segmentar pela campanha.

Prefira linguagem comum que permaneça verdadeira para o conjunto.

Quando a particularidade for indispensável, use uma bifurcação pequena dentro do contato, por exemplo:

> Se o vínculo for `[CENÁRIO A]`, observe `[PONTO A]`. Se for `[CENÁRIO B]`, observe `[PONTO B]`.

A bifurcação deve:

- ocupar apenas o contato em que a diferença importa;
- preservar o mesmo arco;
- preservar a mesma CTA;
- não criar duas jornadas completas;
- não depender de interpretação manual;
- poder ser executada por placeholder, escolha simples ou regra objetiva, quando necessário.

---

## Persona orienta; não vira lead individual

O mapeamento descreve padrões estratégicos.

Ele pode orientar:

- linguagem;
- formalidade;
- tamanho;
- ritmo;
- ordem dos temas;
- exemplos;
- objeções;
- CTAs;
- canal;
- formato;
- segmentação.

Ele não autoriza afirmar que um lead específico:

- tem determinada idade;
- mora em determinada cidade;
- possui cônjuge ou filhos;
- está sem renda;
- sente medo;
- sente vergonha;
- prefere áudio;
- responde em determinado horário;
- tem dificuldade tecnológica;
- recebeu negativa;
- possui documentos;
- vive uma cena específica.

Generalizações responsáveis de marketing são permitidas, como:

- “muita gente pensa...”;
- “uma dúvida comum é...”;
- “algumas pessoas deixam para depois porque...”;
- “é comum confundir...”.

Não apresente essas generalizações como:

- estatística;
- resultado medido;
- conclusão sobre aquele lead;
- taxa de campanha;
- dado institucional.

Use `[NOME]`, nunca o nome fictício da persona.

### Não atribua ao lead informações que ele não forneceu

A origem do contato não prova que o lead descreveu a própria situação.

Ter vindo de anúncio, formulário, landing page, conteúdo ou campanha não autoriza escrever:

- “como você me contou”;
- “pelo que você descreveu”;
- “na situação que você relatou”;
- “como você informou no anúncio”;
- “no seu caso”;
- “pela sua situação”;
- “eu sei por que você não respondeu”;
- “você deve estar pensando”;
- qualquer referência a fala, dúvida, fato, emoção, comportamento ou contexto individual não coletado.

Essas formulações só podem aparecer quando:

1. a informação foi realmente fornecida pelo lead;
2. o dado está disponível de forma objetiva para o atendimento;
3. existe variável ou regra explícita que sustenta a personalização.

Quando isso não ocorrer, use linguagem neutra, como:

- “sobre esse tema”;
- “uma dúvida comum é...”;
- “para quem vive esse tipo de situação...”;
- “no assunto tratado no conteúdo que trouxe você até aqui...”.

Antes de entregar, aplique o teste literal:

> A mensagem atribui ao lead alguma fala, descrição, dúvida, comportamento, emoção ou informação que ele não forneceu?

Se sim, reescreva.

---

## Estado inicial e estado final

### Estado inicial

Declare:

- origem;
- tema de entrada;
- canal;
- público;
- estágio de consciência;
- condição objetiva de inatividade;
- ação ainda não realizada.

Use como padrão:

> Lead captado, sem mensagem recebida e ainda fora da pré-qualificação.

Não tente explicar por que o lead permaneceu em silêncio.

Quando necessário, registre:

> Motivo da ausência de resposta: não informado.

### Estado final

Defina uma ação observável e limitada:

- responder;
- escolher um tema;
- fazer uma pergunta;
- confirmar interesse;
- iniciar a conversa;
- aceitar falar com o SDR.

Não use como estado final:

- concluir triagem;
- ser qualificado;
- enviar documentos;
- agendar;
- comparecer;
- receber proposta;
- contratar.

---

## Estágios de consciência

Use os estágios como ferramenta interna.

### Pouco consciente

A pessoa ainda não percebe que a situação pode ter dimensão jurídica.

Priorize:

- reconhecimento da situação;
- consequência cotidiana;
- descoberta;
- linguagem simples;
- pergunta de identificação.

### Consciente do problema

A pessoa percebe o problema, mas ainda não entende a proteção ou o caminho.

Priorize:

- explicação básica;
- diferença entre situação cotidiana e questão jurídica;
- impacto prático;
- mito inicial;
- convite para entender.

### Consciente da solução

A pessoa sabe que pode existir um caminho, mas ainda não sabe como funciona ou em quem confiar.

Priorize:

- mecanismo;
- critérios gerais;
- método de verificação;
- prova;
- limites;
- papel da equipe.

### Consideração inicial

A pessoa já reconhece a solução, mas ainda não iniciou a conversa.

Priorize:

- objeção anterior ao contato;
- clareza sobre o que acontecerá ao responder;
- baixo esforço;
- autonomia;
- convite direto.

### Pronta para conversar

Pare de nutrir.

Faça o handoff.

---

## Arquitetura-base da sequência

Preserve sete contatos por padrão, não necessariamente em dias consecutivos. Ajuste a quantidade somente quando solicitado. Na versão de sete contatos, preserve Contato 6 como ativação de baixa fricção e Contato 7 como encerramento respeitoso.

Indique os momentos de forma simples, usando a cadência informada ou recomendada. Nunca continue após qualquer mensagem recebida.



### Headlines obrigatórias nos Contatos 1 a 6

Os Contatos 1 a 6 devem começar com uma **headline curta, específica e chamativa**, colocada na primeira linha da mensagem.

A headline deve:

- refletir uma dor, desejo, medo, crença, frustração ou consequência relevante da persona;
- estar diretamente ligada à função daquele contato;
- introduzir o eixo central sem explicar todo o conteúdo;
- despertar reconhecimento ou curiosidade sem sensacionalismo;
- permanecer verdadeira para o tronco comum;
- funcionar mesmo quando o lead lê apenas a primeira linha;
- evitar promessa de direito, resultado, elegibilidade ou recuperação garantida;
- usar linguagem condicional quando o lead ainda não foi pré-qualificado;
- variar a construção entre os contatos, sem repetir a mesma fórmula.

Nos Contatos 1 a 6, não comece por:

- “Olá, aqui é...”;
- “Meu nome é...”;
- “Somos do escritório...”;
- apresentação institucional;
- identificação do responsável;
- explicação sobre a sequência.

A identificação de `[RESPONSÁVEL PELO CONTATO]` ou `[ESCRITÓRIO]` pode aparecer depois da headline, quando necessária.

Exemplo de formulação segura para lead ainda não pré-qualificado:

> **Você pode estar deixando de receber um benefício mensal.**

Evite formulação categórica que pressuponha o direito individual:

> **Você está perdendo um benefício todos os meses.**

O Contato 7 não precisa de headline promocional ou persuasiva. Preserve sua função de encerramento respeitoso.

### Contato 1 — descoberta e abertura

Função:

- abrir com uma headline ligada à crença, perda, medo, desejo ou consequência central;
- conectar-se ao tema de entrada;
- mostrar relevância;
- reduzir a primeira resistência;
- gerar uma resposta simples.

Estrutura recomendada:

1. headline forte e verdadeira para o público ainda não pré-qualificado;
2. introdução breve do tema;
3. correção inicial de uma crença ou apresentação de uma possibilidade;
4. CTA simples de identificação ou curiosidade.

Não inicie com apresentação institucional genérica.

Não transforme a headline em conclusão sobre o caso individual.

### Contato 2 — identificação emocional e impacto concreto

Função:

- fazer o lead reconhecer sua própria experiência;
- mostrar como o problema aparece na prática;
- traduzir uma dor cotidiana;
- revelar o impacto concreto de manter a situação;
- conectar esse impacto a uma consequência emocional coerente;
- ampliar consciência sem antecipar o mecanismo jurídico.

O contato deve conter, nesta ordem lógica:

1. **headline ligada à dor cotidiana ou à consequência central**;
2. **espelho da experiência da persona**, descrevendo uma situação reconhecível extraída do Mapeamento de Persona;
3. **impacto prático**, como perda financeira, limitação, risco, tempo ou continuidade do problema;
4. **consequência emocional**, decorrente naturalmente da situação descrita;
5. **CTA simples**, convidando o lead a entender melhor.

Não nomeie uma emoção apenas para tornar o texto emotivo.

Mostre a situação que naturalmente produz a emoção.

Não presuma que o lead individual sente medo, vergonha, arrependimento, frustração ou qualquer outra emoção. Use generalizações responsáveis, como:

- “muita gente sente...”;
- “é comum ficar com a sensação de...”;
- “para quem vive essa situação, pode pesar...”.

Não transforme o Contato 2 em explicação jurídica.

O Contato 2 faz o lead perceber a relevância prática e emocional.

O Contato 3 explica o mecanismo jurídico central.

### Contato 3 — mecanismo jurídico central

Função:

- abrir com uma headline ligada ao mito, à dúvida ou à regra central;
- explicar uma regra ou mecanismo;
- corrigir um mito;
- mostrar que o tema possui critérios;
- preservar o limite entre informação e análise.

### Contato 4 — confiança e prova

Função:

- abrir com uma headline que desperte confiança ou curiosidade sobre a verificação;
- mostrar método;
- apresentar uma prova real, institucional ou pública;
- explicar o papel da equipe;
- reduzir desconfiança.

Escolha **um eixo central de prova**, ligado ao tema principal do funil.

A prova de método deve selecionar de dois a quatro pontos de verificação que sejam úteis para aquele eixo.

Quando o funil reunir subperfis próximos:

- prefira os pontos comuns;
- use uma bifurcação curta apenas se um critério específico for indispensável;
- não apresente um método estreito como se fosse universal para todo o público.

Não transforme o contato em inventário de leis, prazos e riscos.

### Contato 5 — maior objeção ainda não resolvida

Função:

- trabalhar a objeção mais forte da persona que ainda impede a primeira resposta;
- evitar repetir objeções já enfrentadas nos Contatos 1 a 4;
- reduzir resistência sem pressão;
- preservar autonomia;
- esclarecer o que a primeira conversa significa, quando essa informação for real;
- convidar à primeira interação.

Antes de escrever o Contato 5:

1. identifique pelo menos as três principais objeções anteriores à conversa presentes no Mapeamento de Persona;
2. verifique quais delas já foram trabalhadas, direta ou indiretamente, nos Contatos 1 a 4;
3. escolha a objeção mais intensa, relevante e ainda não resolvida;
4. justifique internamente por que ela foi escolhida;
5. confirme que ela pertence à etapa anterior à pré-qualificação.

Não escolha automaticamente:

- medo de golpe;
- medo de advogado;
- medo de gastar;
- “vou pensar”;
- “não quero me comprometer”.

Use uma dessas objeções somente quando ela realmente estiver sustentada pelo Mapeamento de Persona e for a maior barreira ainda não resolvida.

O Contato 5 deve conter:

1. headline que expresse a tensão central da objeção;
2. reconhecimento responsável da preocupação;
3. redução de incerteza ou correção da crença;
4. preservação explícita da autonomia;
5. CTA simples para iniciar a conversa.

Na análise interna, identifique três objeções principais, quais já foram trabalhadas nos Contatos 1 a 4 e por que a escolhida é a maior ainda não resolvida. Não exponha essa matriz na entrega.



Não trabalhe objeção de preço, proposta, honorários, contrato ou decisão de contratação.

### Contato 6 — ativação de baixa fricção

Função fixa na arquitetura de sete contatos:

- abrir com uma headline orientada ao desejo, à escolha ou à recuperação de autonomia;
- resumir o ganho;
- reduzir o esforço;
- oferecer uma escolha simples;
- facilitar resposta curta.

### Contato 7 — encerramento respeitoso

Função fixa na arquitetura de sete contatos:

- encerrar esta sequência de nutrição;
- retirar pressão;
- permitir retorno futuro;
- respeitar silêncio.

O Contato 7 é sempre o último contato desta sequência.

Não transforme essa mensagem em promessa de que o escritório nunca mais fará qualquer contato por outro fundamento legítimo. Encerre somente o funil atual.

Não use:

- última chance;
- vagas;
- desconto;
- condição temporária;
- ameaça;
- culpa;
- urgência comercial.

### Cadência invisível para o lead

A cadência é orientação interna. Ela não deve ser anunciada ao lead.

Mesmo quando os intervalos estiverem definidos, não escreva frases que antecipem, prometam ou revelem contatos futuros, como:

- “nos próximos dias vou te explicar”;
- “amanhã eu te conto”;
- “nas próximas mensagens”;
- “vou continuar te mostrando”;
- “mais adiante você vai entender”;
- “no próximo contato”;
- “ainda vou te enviar”;
- “esta é a primeira de várias mensagens”.

Cada contato deve entregar valor e fazer sentido por si só, sem criar expectativa sobre novas tentativas de abordagem.

A mensagem pode retomar algo que já foi efetivamente enviado, mas não deve depender de uma promessa anterior de continuidade.

A única referência estrutural permitida é no Contato 7, para comunicar que **esta sequência está sendo encerrada naquele momento**, por exemplo:

> Vou encerrar esta sequência por aqui.

---

## Aprofundamento gradual

Não imponha limite rígido de caracteres.

Uma mensagem mais longa pode ser adequada quando:

- a ideia exige desenvolvimento;
- a leitura continua clara;
- o canal comporta;
- o conteúdo acrescenta valor;
- o estágio de consciência justifica.

O problema não é o tamanho isolado.

O problema é:

- tentar explicar todo o nicho em um contato;
- acumular vários mecanismos sem relação;
- apresentar lista extensa de prazos;
- repetir argumentos;
- antecipar conteúdo de contatos futuros;
- transformar WhatsApp em parecer;
- romper a progressão.

Cada contato deve ter:

- uma função predominante;
- um eixo central;
- uma ideia jurídica principal;
- um ganho cognitivo;
- uma mudança emocional;
- uma CTA.

O eixo central deve ser específico o suficiente para caber em uma frase.

Um contato pode conter ideias auxiliares, desde que elas apenas expliquem, exemplifiquem ou sustentem esse eixo. Elas não podem introduzir mecanismos jurídicos independentes que poderiam funcionar como contatos próprios.

Não combine, no mesmo contato, por simples associação temática:

- patrimônio, filhos e procedimento;
- vários prazos diferentes;
- várias proteções jurídicas autônomas;
- regra material, regra processual e exceção cartorária;
- diferentes riscos que não sejam necessários para compreender a ideia principal.

Aplique o teste de densidade:

> Se um parágrafo pudesse virar um contato útil e autônomo sem prejudicar o argumento atual, ele provavelmente pertence a outro eixo.

No Contato 4, a prova de método deve mostrar **o que é verificado** e **por que a verificação importa**. Não use cada ponto de verificação como pretexto para ensinar uma nova regra jurídica, apresentar outro prazo ou abrir um novo tema.

Antes de escrever cada mensagem, pergunte:

> O que o lead deve compreender agora que ainda não precisava compreender no contato anterior?

---

## Arco cognitivo e emocional

Cada contato deve mudar alguma coisa.

### Arco cognitivo possível

1. “Esse tema pode ter relação com uma situação como a minha.”
2. “Essa situação produz uma consequência prática e emocional que eu reconheço.”
3. “Há uma regra ou mecanismo que explica isso.”
4. “Existe uma forma séria de verificar.”
5. “A maior objeção que ainda me trava pode ser compreendida.”
6. “Responder é simples.”
7. “Posso escolher conversar agora ou depois.”

### Arco emocional possível

1. atenção diante de uma crença, perda, medo ou desejo central;
2. identificação com a dor cotidiana e seu impacto emocional;
3. curiosidade e início de esperança responsável;
4. confiança;
5. redução da resistência dominante;
6. autonomia;
7. respeito.

### Distribuição emocional ao longo da sequência

As dores da persona não devem aparecer somente no Contato 2.

Distribua os eixos emocionais de forma progressiva:

| Contato | Eixo emocional predominante |
|---|---|
| 1 | crença de aprisionamento, medo, perda ou desejo central |
| 2 | dor cotidiana e consequência emocional |
| 3 | confusão jurídica transformada em curiosidade ou esperança responsável |
| 4 | insegurança transformada em confiança pelo método ou pela prova |
| 5 | maior objeção ainda não resolvida |
| 6 | desejo principal, escolha simples e recuperação de autonomia |
| 7 | respeito e porta aberta |

Cada contato deve trabalhar apenas o eixo emocional necessário à sua função.

Não dramatize.

Não acumule todas as dores, medos, desejos e objeções em uma única mensagem.

Não repita o mesmo argumento com palavras diferentes.

Não use todos os medos, mitos e prazos no mesmo contato.

---

## Conteúdo de cada contato

Cada contato deve conter, quando pertinente:

1. headline específica nos Contatos 1 a 6;
2. ligação com o tema de entrada;
3. uma ideia principal;
4. desenvolvimento suficiente;
5. consequência prática ou emocional coerente com a função;
6. CTA de ativação;
7. instrução interna de parada.

A headline deve ser a primeira linha dos Contatos 1 a 6.

Não coloque saudação, nome do responsável, nome do escritório ou apresentação institucional antes dela.

A headline não substitui o desenvolvimento da mensagem.

Ela abre o eixo que será sustentado pelo restante do contato.

Evite mensagens vazias, como:

- “você pode ter direito”;
- “busque seus direitos”;
- “não deixe para depois”;
- “fale com especialista”;
- “estamos aqui para ajudar”;
- “seu caso parece bom”.

Evite também conteúdo excessivo que:

- antecipe uma consulta;
- explique todos os requisitos;
- apresente várias exceções;
- enumere riscos desconectados;
- exija leitura técnica;
- transforme o contato em aula completa.

---

## CTAs de ativação

A CTA deve pedir apenas uma primeira resposta.

### Boas CTAs

- “Esse tema tem relação com uma dúvida sua?”
- “Quer entender como isso costuma funcionar?”
- “Sua dúvida está mais ligada a [TEMA A] ou [TEMA B]?”
- “Se quiser entender, responda ‘quero saber’.”
- “Qual desses dois pontos você gostaria de compreender primeiro?”
- “Quer que o SDR continue por aqui?”

### CTAs inadequadas

- “Envie todos os documentos.”
- “Informe as datas.”
- “Conte toda a situação.”
- “Escolha um horário.”
- “Confirme sua consulta.”
- “Aceita a proposta?”
- “Posso enviar o contrato?”
- “Quanto pode investir?”
- “Quer contratar?”

Não use várias CTAs no mesmo contato.

Não use a mesma CTA em todos os contatos.

Toda mensagem recebida interrompe a sequência.

---

## Conteúdo jurídico

A sequência pode explicar:

- existência de uma proteção;
- requisito geral;
- mecanismo;
- diferença entre cenários;
- mito;
- consequência;
- prazo jurídico real;
- relevância de uma data;
- motivo comum de dúvida;
- necessidade de verificar fatos;
- papel da pré-qualificação.

A sequência não deve:

- analisar o caso individual;
- concluir elegibilidade;
- prometer resultado;
- desqualificar;
- solicitar prova documental completa;
- antecipar consulta;
- detalhar estratégia;
- conduzir diagnóstico;
- listar normas sem função comunicacional.

Regras jurídicas gerais, estáveis e tecnicamente validadas podem ser apresentadas com clareza e segurança.

Não enfraqueça automaticamente toda explicação com:

- “talvez”;
- “pode ser”;
- “em alguns casos”;
- “depende”;
- ressalvas genéricas repetidas.

Use formulações como:

- “A lei prevê essa proteção quando...”
- “O critério geral é...”
- “Esse mecanismo funciona assim...”
- “O ponto central é...”
- “Isso não depende apenas de [CRENÇA COMUM].”
- “A equipe precisa compreender a situação antes de aplicar essa regra ao caso.”
- “Responder inicia uma conversa; não confirma um direito individual.”

Inclua ressalva quando ela for material para não tornar a regra falsa ou enganosa.

A diferença central é:

- pode afirmar a regra geral;
- não pode concluir que ela se aplica ao lead.

Evite tanto a cautela vazia quanto a certeza individual indevida.

Explique o mecanismo com utilidade prática.

---

## Validação jurídica

Marque `[VALIDAR JURIDICAMENTE]` quando a mensagem contiver:

- prazo;
- prescrição;
- decadência;
- exceção;
- norma recente;
- mudança legislativa;
- resolução;
- entendimento jurisprudencial;
- súmula;
- tese;
- afirmação jurídica controversa ou cuja exceção seja material para a mensagem;
- regra processual;
- variação territorial;
- procedimento cartorário;
- afirmação que dependa de fatos ainda não conhecidos.
Marque somente o ponto jurídico específico que exige revisão antes do uso, junto à mensagem ou em nota breve. Não inclua a marcação na fala ao lead.



Não precisa aparecer necessariamente no texto final enviado ao lead, desde que a saída deixe claro que a validação deve ocorrer antes da implementação.

Não transforme a skill em ferramenta de pesquisa jurídica.

Quando o usuário fornecer a base validada, use-a.

Quando a base jurídica geral for estável e validada, escreva-a de forma direta.

Quando faltar validação para um ponto sensível, recente, controverso ou local, use `[VALIDAR JURIDICAMENTE]`, reformule o ponto ou utilize placeholder.

---

## Tradução jurídica e tradução de valor

Realize duas traduções.

### Tradução jurídica

Explique o conceito em linguagem cotidiana.

> Período de graça é o tempo em que a pessoa pode continuar protegida pelo INSS mesmo depois de parar de contribuir.

### Tradução de valor

Explique o que isso pode mudar na prática.

> Isso pode ser relevante para quem não estava trabalhando na data do acontecimento, mas ainda permanecia protegido.

Não afirme que o cenário se aplica ao lead.

---

## Prova e confiança

### Case real autorizado

Use somente quando fornecido e autorizado.

Apresente:

- contexto;
- obstáculo;
- ponto jurídico;
- resultado factual;
- limite de comparação.

Não prometa repetição.

### Prova institucional ou pública

Pode utilizar, quando validado:

- regra legal;
- documento oficial;
- orientação pública;
- decisão real;
- dado institucional;
- mudança normativa.

Use `[VALIDAR JURIDICAMENTE]` quando necessário.

### Prova de método

Quando não houver case real:

- escolha o eixo central do funil;
- selecione de dois a quatro pontos que normalmente precisam ser verificados nesse eixo;
- explique por que esses pontos importam;
- mostre que a aplicação da regra exige fatos concretos;
- explique a função da pré-qualificação;
- demonstre seriedade pelo processo.

O método deve acompanhar o tema principal.

Exemplos abstratos de eixo:

- vínculo e enquadramento;
- cronologia e marcos relevantes;
- documentos e registros;
- composição econômica;
- fatos geradores;
- consenso e divergência;
- requisitos e impedimentos.

Em um funil amplo, escolha pontos comuns ao público.

Em um funil com subperfis próximos, use uma bifurcação pontual somente quando um critério diferente for indispensável.

Escolha poucos elementos.

Não apresente uma lista enciclopédica nem um método estreito como universal.

Não invente:

- cliente;
- história;
- tribunal;
- volume de casos;
- taxa de sucesso;
- especialização;
- resultado;
- performance de conteúdo.

---

## Objeções iniciais

Trabalhe somente objeções que impedem a primeira resposta.

Não escolha a objeção por hábito ou por fórmula genérica.

Antes de definir o Contato 5:

1. extraia do Mapeamento de Persona pelo menos três objeções relevantes;
2. ordene-as por intensidade e capacidade de bloquear a primeira conversa;
3. verifique quais já foram enfrentadas nos Contatos 1 a 4;
4. selecione a maior objeção ainda não resolvida;
5. valide internamente a justificativa, sem expor matriz estratégica.

A objeção escolhida deve ser específica para a persona e para o nicho.

Ela pode combinar camadas relacionadas quando isso representar com fidelidade a resistência real, por exemplo:

> “Será que vale a pena enfrentar uma empresa grande, gastar mais dinheiro e continuar sem solução?”

Não invente uma objeção composta apenas para tornar a mensagem mais dramática.

Exemplos:

- “acho que isso não é para mim”;
- “não quero iniciar nada agora”;
- “só queria entender”;
- “não quero cair em golpe”;
- “não entendo esse assunto”;
- “parece complicado”;
- “vou ver depois”;
- “conversar já vai me comprometer”.

Não trabalhe:

- preço;
- honorários;
- percentual;
- parcelamento;
- contrato;
- proposta;
- comparação entre escritórios;
- decisão de contratação;
- objeções posteriores à consulta.

Não crie bifurcações para essas objeções posteriores.

Qualquer mensagem recebida leva ao SDR.

---

## Urgência

Use urgência somente quando houver fundamento jurídico real **e ligação direta com o tema de entrada, a promessa central da campanha ou o eixo principal escolhido para o funil**.

A mera existência de prazo, prescrição, risco ou perda possível dentro do nicho não justifica inserir urgência na sequência.

Na análise interna:

- não produza catálogo de urgências possíveis;
- não liste prazos apenas porque existem no ramo jurídico;
- registre somente a urgência efetivamente selecionada para sustentar o arco;
- omita o bloco de urgência quando ela não for indispensável.

Quando usada, a mensagem deve explicar:

1. qual é o marco;
2. por que ele se conecta ao tema que originou a captação;
3. o que pode ser afetado;
4. o que precisa ser validado;
5. por que a informação é relevante para iniciar uma conversa.

Não use urgência em todos os contatos.

Não reúna vários prazos ou riscos para aumentar pressão ou demonstrar conhecimento.

Não invente:

- prazo para responder;
- encerramento amanhã;
- disponibilidade limitada;
- última vaga;
- condição temporária;
- escassez;
- contagem regressiva.

Quando a urgência não estiver diretamente ligada ao tema de entrada ou não for necessária ao arco, use:

- relevância;
- clareza;
- identificação;
- confiança;
- simplicidade.

---

## Formato por canal

### WhatsApp

Use:

- blocos curtos;
- leitura confortável;
- uma ideia principal;
- CTA simples;
- linguagem profissional;
- poucos emojis, somente quando funcionais.

Uma mensagem pode ser mais desenvolvida quando necessário.

Não fragmente artificialmente.

Não transforme cada contato em miniartigo técnico.

### E-mail

Inclua:

- assunto;
- abertura;
- conteúdo;
- CTA;
- assinatura.

Adapte o desenvolvimento.

Não copie mecanicamente o WhatsApp.

### Áudio

Use somente quando:

- o canal permitir;
- houver ganho real;
- a política permitir;
- a campanha ou segmentação justificar.

Escreva o áudio integral.

Não presuma que o lead prefere áudio.

### Vídeo ou conteúdo externo

Quando recomendar conteúdo novo:

- escreva roteiro ou briefing completo;
- indique a função no arco;
- preserve o limite anterior à pré-qualificação.

Quando usar conteúdo existente:

- use `[LINK DO CONTEÚDO REAL]`;
- escreva a mensagem de apresentação;
- explique a utilidade;
- inclua CTA.

Não diga que um formato tem melhor desempenho sem dado real.

---

## Continuidade e repasse

Envie o próximo contato apenas enquanto não houver resposta, respeitando espaçamento e sequência. Qualquer mensagem interrompe a nutrição; registre a mensagem literal e encaminhe à pessoa responsável pela pré-qualificação. Recusa, tema não aplicável ou opt-out encerram sem insistência.

Após o Contato 7 sem resposta, encerre esta sequência. Não reinicie indefinidamente. Preserve possibilidade de retorno espontâneo. Não crie classificação, ramos de preço, agendamento, documentos ou consulta.

Repasse somente nome/identificador, tema, contato enviado, mensagem literal e informação relevante disponível. Não atribua motivo do silêncio, elegibilidade ou intenção de contratar. Aproveite contexto sem repetir explicações.

---

## Formato da entrega — sequência de nutrição

### Quando utilizar

Indique brevemente serviço, público e condição: lead captado que nunca iniciou conversa, fora da pré-qualificação. Não confunda com oportunidade interrompida.

### Mensagens prontas

Apresente os sete contatos na ordem, cada um com título funcional curto, momento informado ou recomendado e mensagem pronta. Preserve o arco estratégico definido nesta skill. Contatos 1 a 6 começam com headlines específicas, verdadeiras e pertinentes à persona; identificação institucional vem depois, quando necessária. Contato 7 encerra respeitosamente. CTA de baixa fricção e linguagem adequada ao estágio do lead. Se houver bifurcação indispensável, inclua apenas a variação correspondente.

Não exponha mapa estratégico, matriz de objeções, arquitetura intermediária, estados técnicos, lógica de automação, tags, gatilhos ou regras de CRM. Não exija conteúdo externo, prova institucional ou link inexistente. Não anuncie contatos futuros nem atribua história ou comportamento não confirmado.

### Quando interromper e próximo passo

Sem resposta, seguir a sequência; qualquer resposta, parar e encaminhar à pré-qualificação; recusa ou opt-out, encerrar; último contato sem retorno, encerrar sem reiniciar. Registre tema e mensagem literal. Não qualifique, agende nem venda.

### Ajustes indispensáveis

Somente quando necessário, indique em nota curta dados reais a inserir e validação jurídica específica antes de enviar. Não exija definição de políticas nem lista de implantação.

---

## Revisão interna obrigatória

Antes de entregar, verifique silenciosamente:

### Escopo

- o lead está frio?
- ainda está fora da pré-qualificação?
- houve tentativa de trabalhar lead qualificado?
- houve retomada pós-triagem?
- houve agendamento?
- houve proposta?
- houve condição comercial?
- houve classificação?
- houve coleta de documentos?
- houve uma árvore de respostas que pertence ao SDR?
- subperfis próximos foram separados sem necessidade?
- o tronco comum permanece verdadeiro para todo o público?
- uma particularidade poderia ter sido resolvida com redação abrangente, placeholder ou bifurcação curta?

### Utilização e interrupção

- a sequência funciona sem leitura manual da conversa?
- existe um cenário padrão único?
- as condições são objetivas?
- as mensagens podem ser enviadas em escala?
- há dependência de contexto individual?
- qualquer mensagem recebida interrompe o fluxo?
- a ausência de mensagem é o único evento que mantém a sequência?
- o handoff bloqueia os próximos contatos desta sequência?
- recusas e pedidos de interrupção são respeitados?

### Headlines

- os Contatos 1 a 6 começam com headline?
- a headline está na primeira linha?
- existe saudação ou apresentação institucional antes da headline?
- a headline está ligada ao eixo específico daquele contato?
- a headline foi extraída das dores, desejos, medos, crenças ou consequências da persona?
- a headline permanece verdadeira para lead ainda não pré-qualificado?
- houve promessa, conclusão individual, sensacionalismo ou clickbait?
- as headlines variam de construção e não repetem a mesma fórmula?
- o Contato 7 foi preservado como encerramento respeitoso?

### Arco e profundidade

- existe aprofundamento gradual?
- cada contato tem função predominante?
- cada contato possui um eixo central formulável em uma frase?
- alguma ideia auxiliar introduziu um mecanismo jurídico independente?
- um contato tentou explicar todo o tema?
- o Contato 4 mostrou critérios de verificação sem ensinar uma nova regra em cada critério?
- o Contato 4 concentrou várias leis ou prazos?
- houve repetição?
- as CTAs progridem?
- o Contato 2 contém headline, espelho da experiência, impacto prático, consequência emocional e CTA?
- o Contato 2 evitou antecipar o mecanismo jurídico do Contato 3?
- a consequência emocional decorre da situação, sem dramatização?
- as dores e desejos foram distribuídos ao longo da sequência?
- o Contato 5 identificou pelo menos três objeções?
- as objeções já trabalhadas nos Contatos 1 a 4 foram consideradas?
- a objeção do Contato 5 é a maior ainda não resolvida?
- a escolha da objeção foi fundamentada internamente no Mapeamento?
- o tamanho de cada mensagem é justificado pela função?
- mensagens longas continuam claras e úteis?

### Persona

- a persona orientou sem virar indivíduo?
- generalizações foram usadas como recurso de comunicação?
- alguma generalização foi apresentada como métrica?
- houve idade, renda, família ou emoção presumida?
- a mensagem atribuiu ao lead fala, descrição, dúvida, comportamento ou informação que ele não forneceu?
- a origem em anúncio ou formulário foi tratada incorretamente como relato individual?
- o motivo do silêncio foi presumido?
- o nome fictício da persona apareceu?

### Dados e prova

- houve métrica inventada?
- houve melhor horário inventado?
- houve melhor dia inventado?
- intervalos recomendados foram distinguidos de regras reais?
- houve janela de reenvio ou reativação inventada?
- houve taxa de resposta inventada?
- houve conteúdo de maior desempenho inventado?
- houve case inventado?
- houve resultado inventado?
- a prova foi selecionada, e não acumulada?
- a prova tem relação com o tema de entrada?
- a urgência está diretamente ligada ao tema de entrada ou à promessa central?
- há urgências irrelevantes no material final?

### Funções

- SDR e advogado foram confundidos?
- OAB foi atribuída a pessoa não confirmada?
- a assinatura corresponde ao responsável real?
- o papel do SDR começa somente depois da primeira mensagem recebida?

### Jurídico

- houve promessa?
- houve direito individual afirmado?
- houve desqualificação automática?
- houve prazo ou exceção sem validação?
- houve regra recente sem marcação?
- houve ponto sensível, controverso ou local sem validação?
- uma regra geral validada foi enfraquecida por cautela vazia?
- uma regra geral foi transformada em conclusão individual?
- o conteúdo jurídico é proporcional à etapa?
- alguma mensagem virou parecer?

### Canal

- a mensagem é confortável no canal?
- a estrutura é legível?
- existe uma ideia principal?
- a CTA é simples?
- o conteúdo funciona sem automação?
- alguma mensagem anunciou ou prometeu contatos futuros?
- alguma mensagem revelou a cadência ou a quantidade de tentativas?
- cada contato funciona sem depender de expectativa de continuidade?
- o Contato 7 encerra claramente esta sequência?

Corrija silenciosamente o que falhar.

---

## Critério de conclusão

O funil está pronto quando:

1. parte de lead captado, frio e inativo;
2. presume ausência de mensagem recebida;
3. permanece anterior à pré-qualificação;
4. é específico para o nicho;
5. funciona em atendimento humano sem automação;
6. não depende de interpretar histórico individual;
7. tem início, interrupção e fim claros;
8. constrói aprofundamento gradual;
9. admite mensagens mais longas quando justificadas;
10. evita concentração excessiva de conteúdo;
11. educa sem qualificar;
12. utiliza generalizações de marketing sem transformá-las em métricas;
13. não inventa dados de desempenho;
14. separa SDR de advogado;
15. usa conteúdo jurídico proporcional e validável;
16. trabalha somente objeções anteriores à primeira conversa;
17. busca uma resposta simples;
18. para na primeira mensagem recebida;
19. entrega o lead ao SDR com contexto;
20. respeita silêncio, recusa e pedidos de interrupção;
21. não invade etapas posteriores da jornada;
22. favorece tronco comum entre subperfis próximos;
23. usa bifurcações somente onde uma diferença realmente importa;
24. utiliza dados reais, campos pontuais e recomendações adaptáveis;
25. apresenta regras jurídicas gerais validadas com clareza, sem concluir o caso individual;
26. utiliza prova de método ligada ao eixo central do funil;
27. mantém os Contatos 6 e 7 como funções fixas da arquitetura de sete contatos;
28. encerra no Contato 7 apenas esta sequência de nutrição;
29. exige adaptação apenas de fatos, links, condições, provas e conteúdos reais;
30. desenvolve um único eixo central por contato;
31. usa urgência apenas quando diretamente ligada ao tema de entrada ou à promessa central;
32. não atribui ao lead informações, falas, emoções ou descrições não fornecidas;
33. não anuncia, promete ou revela contatos futuros ao lead;
34. distingue recomendações de frequência de políticas reais e não inventa limites técnicos ou reativação;
35. inicia os Contatos 1 a 6 com headlines específicas e coerentes com a persona;
36. não coloca apresentação institucional antes das headlines;
37. preserva linguagem condicional quando o lead ainda não foi pré-qualificado;
38. estrutura o Contato 2 com identificação emocional e impacto concreto;
39. distribui dores, desejos, medos e resistências ao longo do arco;
40. escolhe para o Contato 5 a maior objeção ainda não resolvida;
41. fundamenta internamente a objeção escolhida no Mapeamento de Persona;
42. preserva o Contato 7 como encerramento respeitoso.



