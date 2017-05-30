# Spotify Agile
 
## 1) Introdução:
 
O Spotify desenvolveu uma abordagem alternativa para a metodologia ágil que gerou diversos resultados positivos para a empresa. Dessa forma, demonstraremos aqui, como essa empresa construiu uma das melhores culturas de engenharia e como ela funciona.
 
## 2) Origem:
 
Em 2009, um pequeno grupo de funcionários do Spotify decidiram criar uma cultura para a empresa diferente do que já existe na maior parte das companhias. O Spotify estava se expandindo rapidamente, e precisava garantir que esse desenvolvimento acelerando não impactasse na produtividade de suas equipes.
 
Inicialmente, a equipe pela qual o Spotify era composta era uma equipe ágil, porém seria necessário adaptá-la para um grupo grande e crescente de funcionários. Dessa forma, muitos dos engenheiros da equipe foram para conferências, leram livros, conversaram com outros engenheiros de empresas como Twitter, Netflix e Google  e, posteriormente, realizaram experimentos com o conhecimento e as novas ideias obtidas.
 
Segundo Henrik Kniberg, um dos coaches agil do Spotify, grande parte da estrutura da empresa não foram desenhada desde o início. Para construir essa cultura, foi necessário realizar inúmeros experimentos e desde o início, ter uma cultura  que abraça a mudança. 
 
 
## 3) Características interessantes da cultura do spotify:
	
#### 3.1) Ágil é mais importante que Scrum (ou de qualquer metodologia), princípios dos ágeis são mais importantes do que qualquer prática específica.
 
- “Regras são boas para começar, mas quebre-as quando necessário”
 
**Exemplos:**
- As práticas padrões do scrum (ou outras metodologias ágeis) são opcionais. Com o crescimento da empresa, algumas práticas comuns de equipes ágeis como "Sprint Planning Meeting”, “Task Breakdown”, “Velocity”, “Burndown Chart" começaram a atrapalhar, dessa forma passaram a ser opcionais.

- Mudaram o nome de "Scrum Master" para "Agile Coach”, para que esse papel fosse visto mais como um Líder do que um Mestre.

- Scrum Team foi renomeada como Squad.
 
 
 
#### 3.2) Foco na Autonomia
 
- “Our key driving force became AUTONOMY” (Autonomia passou a ser a principal força que os guia).

- Equipes mais motivadas e ágeis (decisões são tomadas localmente e, portanto, são mais rápidas). 

- Minimiza-se entregas de uma equipe para outra, e a espera de uma pela outra. Diminuindo a dependência entre as equipes é mais fácil de expandir a companhia como um todo.
 
**Exemplos:**

SQUADS (Equipes)

- Uma Squad é uma equipe pequena, com diversas funções, que gerencia a si própria, se organiza. Normalmente, é formada por menos de 8 pessoas.

- Cada Squad tem uma missão específica, podendo ser, inclusive, algo técnico. Por exemplo, “fazer com que Spotify seja a melhor plataforma para descobrir músicas”.
 
- As squads são autônomas, isso significa que elas decidem o que construir, como construir e como trabalharão juntos. Apesar disso, seguem a missão específica da squad e o objetivo estratégico da empresa (e do produto). As Squads tem objetivos a curto prazo, mas esses são negociáveis de 3 em 3 meses.

- Cada uma das Squads tem responsabilidade de realizar as tarefas relacionadas ao que estão desenvolvendo do início a fim, ou seja, “design”, “commit”, “deploy”, “maintenance”, “operation”. 
 
	
 
#### 3.3) Junto com a autonomia é necessário **Alinhamento**
 
- As Squads devem estar alinhadas para atingir objetivos que são interesse comuns da empresa.
 
**Exemplos:**
- "Squads pouco acopladas, mas muito alinhadas". 

- Missão do spotify é mais importante do que a missão de uma específica squad.
 
 
 
#### 3.4) Cross-Pollination
 
- As squads escolhem quais práticas ou ferramentas serão utilizadas, não é exigido a padronização. Porém, quando muitas começam a utilizar certas ferramentas ou práticas, outras squads, normalmente, também começam a adotá-las, um exemplo é o GIT.

- Dessa forma, apesar da flexibilidade, também existe consistência entre as Squads.
 
 
#### 3.5) Pessoas são muito importantes
- Foco na colaboração, troca de conhecimento, satisfação dos funcionários.
 
**Exemplos:**
- Os ambientes são voltados para colaboração, dessa forma, os integrantes da squad trabalham próximos uns aos outros, podendo ver a tela dos colegas. Grande parte das paredes são quadros brancos, onde podem compartilhar ideias.

- Utiliza-se "peer code review". Com isso a qualidade é aumentada, e o conhecimento é compartilhado.

- Respeito mútuo entre as pessoas.

- Alta preocupação com a satisfação dos funcionários.
 
#### 3.6) Comunidade ao invés de estrutura hierárquica
- As squads são agrupadas em Tribos.
 
- Também utilizam Guilds( grupo de pessoas com os mesmos interesses), que visa compartilhar conhecimentos sobre determinado assunto.
 
 
 
#### 3.7) Arquitetura desacoplada
- Composta por uma grande quantidade de sistemas (acima de 100) independentes, que focam em necessidades específicas.

- Tenta-se torna esses subsistemas pequenos e desacoplados, com uma interfaces bem definidas.

- Cada squad é responsável por um ou mais desses módulos e, normalmente, é ela quem mantém o módulo. Porém, o sistema como um todo é compartilhado entre às Squads, e nada as impede de alterar realizar alterações subsistemas de outras Squads e pedir para serem revisados.
 
 
 
#### 3.8) Releases pequenas e frequentes
- Bastante investimento em testes automatizados e infraestrutura para releases contínuas.

- As releases são desacopladas, ou seja, cada Squad pode realizar a sua própria release (de um subsistema) independentemente das outras.
 
 
 
#### 3.9) Release Trains + Feature Toggles
- Cada tipo de aplicação dos clientes tem um "trem de release" que segue um cronograma. Ou seja, a intervalo de tempo definido (como 1 semana), uma série de features será entregue para o cliente.

- Os trens contém as features feitas ou sendo feitas, mesmo se essas não estiverem concluídas.

- Às features não acabadas são escondidas utilizando um "feature toggle". A vantagem disso é que problemas de integração são expostos cedo, minimiza a necessidade de utilizar novas "branches".
 
 
 
#### 3.10) Confiança é mais importante do que controle
- "Confiança é mais importante do que controle".

- Dessa forma é possível reduzir burocracia e política.

- "Ágil em escala necessita de confiança em escala"

- Confiança também diminui o medo, e isso aumenta a produtividade (visto que pessoas tentarão novas coisas sem medo).
		
**Exemplos:**
- Não tem um controle formal centralizado do que entrará em produção, às próprias squads decidem.
 
 
 
#### 3.11) Fail-friendly environment & Continuous Improvement
- Ao falhar rápido, é possível aprender rápido e, consequentemente, melhorar rápido. Essa é uma boa estratégia para sucesso a longo prazo. 

- "Nosso objetivo é errar mais rápido do que qualquer um" - Daniel Ek

- Porém é bom aprender algo com os erros, e para isso existe o postmortem, onde indica-se o que foi aprendido e quais mudanças seriam feitas.
 
**Exemplos:**
- Algumas Squad tem até um quadro dos erros, onde indicam os erros que cometeram e o que aprenderam.
 
 
 
#### 3.12) Limited Blast Radius & Gradual Rollout
- Se uma Squad comete um erro, isso não pode afetar todo o sistema, deve afetar somente uma pequena parte do sistema.

- Dessa forma, um erro tem um impacto limitado ("Limited Blast Radius").

- "Gradual Rollout" está relacionado ao fato de que as alterações são entregues para um número pequeno de usuários de cada vez. Dessa forma, se houver alguma falha, o número de pessoas impactadas será pequeno.

- Isso dá mais coragem para as Squads realizarem mais experimentos e aprender rapidamente.
 
 
 
#### 3.13) Lean Startup
- Antes de criar algo, deve-se pensar sobre o assunto. Será que as pessoas realmente querem aquilo?

- Depois pensa-se em como aquilo impactará positivamente o produto. E são criados protótipos.

- Posteriormente, é criado um MVP ("Minimum viable product"), para validar os conceitos.

- Depois é criado uma release para um pequeno número de usuários.

- Após isso, dados dos usuários são colhidos, para identificar se o impacto desejado foi atingido, caso negativo, são feitas alterações.
 
 
 
#### 3.14) Impacto mais importante que velocidade
- Uma feature não é considerada pronta até atingir o impacto desejado. 

- Se o impacto desejado não tiver sido alcançado, são feitas novas modificações.
 
 
#### 3.15) Inovação mais importante do que Previsibilidade
- O foco da organização não é em planejar o que deve ser feito, mas sim em inovar.

- Muito planejamento e previsibilidade impactam diretamente na inovação.

**Exemplos:**
- "Como sabemos o que será entregue daqui a um tempo determinado? A resposta curta é que em geral não sabemos."
 
 
 
#### 3.16) Experiment-friendly culture
 
Todos são incentivados a experimentar.

**Exemplos:**
- Não sabe qual ferramenta utilizar, testa as duas!

- Realmente precisamos do planejamento da sprint? Não sabemos, vamos experimentar algumas sprints sem planejamento!
 
 
 
#### 3.17) Data-Driven Decisions

Decisões baseadas em dados.

- Após realizar uma série de experimentos, é recomendado coletar dados para sabermos se houveram ou não melhorias.

- Dessa forma é possível evitar decisões tomadas por opiniões, achismo, ou até mesmo por autoridades.
 
 
 
#### 3.18) Waste-repellent culture

Cultura que evita desperdicio

- Ao testar novas coisas, o que funciona é mantido, o que é inútil ou atrapalha é descartado.
 
 
#### 3.19) Caos vs Burocracia
É extremamente complicado estruturar uma organização que não seja Caótica e que não possua Burocracia. A falta de um, implica no outro. Dessa forma, procura-se alcançar a quantidade ideal de cada um.

- Utiliza-se o mínimo de burocracia (estrutura e processos) possível que garanta que a empresa não fique em uma situação caótica.

- Se não houver nenhum processo ou estrutura, a empresa ficaria caótica, mas ao mesmo tempo, isso afeta negativamente a produtividade.
 
#### 3.20) Definition of Awesome

- As squads definem o que seria perfeito para elas, com relação ao produto, processo, e tentam mover-se nessa direção.

- Serve como um guia, direcionando a equipe.
 
#### 3.21) Cultura Saudável cura um Processo Ruim

- Uma empresa com uma boa cultura irá continuamente modificar o seu processo de tal forma que ele melhore e se torne um bom processo.
