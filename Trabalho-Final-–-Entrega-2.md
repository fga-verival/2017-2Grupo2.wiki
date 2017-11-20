[1. Introdução](#1-introdução)

[2. Problema](#2-problema)

[3. Objetivos](#3-objetivos)

[4. Questões de pesquisa](#4-questões-de-pesquisa)

[5. Referencial teórico](#5-referencial-teórico)

&nbsp;&nbsp;[5.1 Metodologia de Pesquisa](#51-metodologia-de-pesquisa)

&nbsp;&nbsp;[5.2 Aplicação](#52-aplicação)

&nbsp;&nbsp;[5.3 Metodologias Ágeis](#53-metodologias-ágeis)

&nbsp;&nbsp;[5.4 Testes](#54-testes)

&nbsp;&nbsp;&nbsp;&nbsp;[5.4.1 Testes de Aceitação](#541-testes-de-aceitação)

&nbsp;&nbsp;[5.5 Revisão em pares](#55-revisão-em-pares)

[6. Proposta de solução](#6-proposta-de-solução)

&nbsp;&nbsp;[6.1 Processo de Verificação e Validação](#61-processo-de-verificação-e-validação)

&nbsp;&nbsp;&nbsp;&nbsp;[6.1.1 Processo de Aplicação de Teste de Aceitação](#611-processo-de-aplica%C3%A7%C3%A3o-de-teste-de-aceita%C3%A7%C3%A3o)

&nbsp;&nbsp;&nbsp;&nbsp;[6.1.2 Sub-Processo de Realizar Técnica Estática de Verificação do Plano](#612-sub-processo-de-realizar-técnica-estática-de-verificação-do-plano)

&nbsp;&nbsp;&nbsp;&nbsp;[6.1.3 Sub-Processo de Realizar Teste de Aceitação](#613-sub-processo-de-realizar-teste-de-aceitação)

&nbsp;&nbsp;[6.2 Avaliação do processo](#62-avaliação-do-processo)

[7. Artefatos Propostos](#7-artefatos-propostos)

&nbsp;&nbsp;[7.1 Plano de Testes](#71-plano-de-testes)

&nbsp;&nbsp;[7.2 Teste de Aceitação](#72-teste-de-aceitação)

[8. Execução](#8-execução)

&nbsp;&nbsp;[8.1 Definir ferramenta para a execução dos testes](#81-definir-ferramenta-para-a-execução-dos-testes)

&nbsp;&nbsp;[8.2 Configurar Ambiente da Equipe para uso da ferramenta](#82-configurar-ambiente-da-equipe-para-uso-da-ferramenta)

&nbsp;&nbsp;[8.3 Identificar requisitos a serem testados](#83-identificar-requisitos-a-serem-testados)

&nbsp;&nbsp;[8.4 Plano de Testes da Sprint](#84-plano-de-testes-da-sprint)

&nbsp;&nbsp;[8.5 Verificação do Plano de Testes](#85-verificação-do-plano-de-testes)

&nbsp;&nbsp;&nbsp;&nbsp;[8.5.1 Definição do Examinador](#851-definição-do-examinador)

&nbsp;&nbsp;&nbsp;&nbsp;[8.5.2 Check List](#852-check-list)

&nbsp;&nbsp;&nbsp;&nbsp;[8.5.3 Aplicação do Check List](#853-aplicação-do-check-list)

&nbsp;&nbsp;&nbsp;&nbsp;[8.5.4 Análise do Resultado](#854-análise-do-resultado)

&nbsp;&nbsp;[8.6 Execução e Análise dos Testes](#86-execução-e-análise-dos-testes)

[9. Avaliação dos Resultados Obtidos e Conclusões](#9-avaliação-dos-resultados-obtidos-e-conclusões)

[10. Trabalhos futuros](#10-trabalhos-futuros)

[11. Apêndices](#11-apêndices)

Trabalho 2 Verival
===

### 1. Introdução

<p align = "justify">Na produção de um software, a realização de testes tem como objetivo encontrar erros que foram cometidos durante o desenvolvimento. Isso ajuda a garantir a qualidade e a confiabilidade do produto que está sendo desenvolvido. </p>

<p align = "justify"> Neste contexto, os testes de aceitação, popularizados com a ascenção das metodologias ágeis, visam garantir que o software produzido atenda aos desejos do cliente. A realização destes testes dá aos interessados no produto a sensação de que ele está indo na direção correta.</p>

<p align = "justify"> Apesar disso, a realização dos testes de aceitação é uma tarefa tediosa, cansativa e demorada. A automação dos testes de aceitação tem como objetivo solucionar estes problemas, documentando os requisitos de forma que eles possam ser testados de maneira repetida e automática. </p>

<p align = "justify"> O desenvolvimento de software dentro da Universidade de Brasília faz uso de testes como medidor da qualidade de um software. No entando, a realização de testes de aceitação dentro do ambiente universitário é difícil, o que acaba fazendo com que estes testes não sejam realizados. </p>

<p align = "justify">Este relatório explora os problemas relacionados a realização de testes de aceitação no ambiente universitário, e propõe um processo para que estes testes sejam feitos. Além disso, o relatório apresenta um estudo de caso, que consiste na aplicação do modelo proposto em um projeto desenvolvido dentro da universidade.  </p>

### 2. Problema

<p align = "justify"> A disciplina de Gestão de Projetos e Portfólios de Software tem como objetivo capacitar alunos nas técnicas, conhecimentos e habilidades relacionadas ao gerenciamento de um projeto. Essas técnicas incluem métodos de planejamento, monitoramento e controle, que tem como função otimizar o uso dos recursos disponíveis para o projeto. Já o objetivo da disciplina de Métodos de Desenvolvimento de Software é capacitar os alunos na compreensão de diferentes métodos, ferramentas e procedimentos do desenvolvimento de software, além de possibilitar que ele aplique e adapte os processos a problemas de software específicos.</p>
    
<p align = "justify"> A metodologia destas disciplinas inclui a produção de um software para um cliente real, utilizando diferentes metodologias, incluindo as metodologais ágeis. Logo, há a expectativa que o software produzido atinja um certo grau de qualidade, e que ele consiga atender às necessidades deste cliente.</p>

<p align = "justify"> Um dos termômetros para a garantia desta qualidade é porcentagem de cobertura de testes realizada sobre o código produzido durante a execução do projeto. A disciplina exige que os alunos consigam atingir no mínimo 90% de cobertura do código.</p>

<p align = "justify"> O principal problema observado pela equipe do projeto está relacionado a não realização de testes de aceitação durante a execução do projeto na disciplina. Onde este poderia contribuir de forma positiva na garantia da qualidade e de cumprimento dos requisitos desejados pelo cliente.</p>

<p align = "justify"> Para verificar de maneira superficial como as equipes das disciplinas se comportam em relação aos testes de aceitação e demonstrar a baixa realização deste, foi realizada uma pesquisa que avalia os repositórios do segundo semestre de 2016 e primeiro semestre de 2017, com o objetivo de evidenciar a porcentagem de commits que inclui as palavras 'acceptance' ou 'acceptance test'. Essa porcentagem foi realizada com o auxílio do comando abaixo, seguido da contagem manual dos commits:</p>

```
git shortlog --all --grep='acceptance' --grep='acceptance test' -i
```

<p align = "justify"> A tabela abaixo mostra os resultados da pesquisa. Apesar dessa medida estar longe de ser uma medida ideal, é um alerta para a falta de entendimento das equipes para com este tipo de teste. </p>

| Projeto Avaliado | Link do repositório | Total de Commits | Commits relacionados a testes de aceitação | Porcentagem dos commits relacionados a testes de aceitação |
|:--:|:---:|:--:|:---:|:--:|
| Wikilegis | https://github.com/fga-gpp-mds/2016.2-WikiLegis | 758 | 0 | 0% |
| Missão Nascente | https://github.com/fga-gpp-mds/2016.2-MissaoNascente | 491 | 8 | 1.6% |
| SME UnB | https://github.com/fga-gpp-mds/2016.2-SME_UnB | 406 | 12 | 2.95% |
| SAAP | https://github.com/fga-gpp-mds/2016.2-SAAP | 372 | 0 | 0% |
| Cidade Democrática | https://github.com/fga-gpp-mds/2016.2-CidadeDemocratica | 442 | 0 | 0% |
| SAS FGA | https://github.com/fga-gpp-mds/2016.2-SAS_FGA | 1302 | 6 | 0.46% |
| Jardim Botânico Web | https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web | 1118 | 42 | 3.75% |
| Fórum Coordenadores DEG | https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG | 406 | 12 | 2.95% |
| SIGS | https://github.com/fga-gpp-mds/2017.1-SIGS | 910 | 45 | 4.94% |
| Escola X | https://github.com/fga-gpp-mds/2017.1-Escola-X | 830 | 0 | 0% |
| Onde é UnB | https://github.com/fga-gpp-mds/2017.1-OndeE-UnB | 651 | 16 | 2.45% |
| Trezentos | https://github.com/fga-gpp-mds/2017.1-Trezentos | 405 | 0 | 0% |
| Plataforma de Jogos UnB | https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB | 999 | 5 | 0.5% |

<p align = "justify">Considerando estes dados a equipe buscou encontrar algumas razões para este problema ocorrer. Levando em conta o conhecimento dos membros deste trabalho sobre as disciplinas e a opinião de outros alunos que ja fizeram parte destas, observamos algumas razões que estão elencadas a seguir: </p>

<p align = "justify">Primeiramente notou-se que a baixa realização de testes de aceitação esta ligado ao fato do período de desenvolvimento dentro destas disciplinas ser curto. Fazendo com que os alunos prorizem a realização da entrega de funcionalidades e negligenciando a realização de outras atividades que demandem tempo e não pareçam agregar valor ao projeto de forma rápida.</p>
    
<p align = "justify">A razão anterior nos levou a outro fato. Muitas vezes os alunos que estão realizando a disciplina não possuem, por muitas vezes, o conhecimento correto de como são realizados os testes de aceitação e sua importância para um projeto. </p>

<p align = "justify">Outro fator que nos leva à baixa porcentagem de testes de aceitação realizados nos repositórios também está relacionada ao pensamento de que testes de aceitação são simplesmente testes realizados na camada <i>front-end</i> dos sistemas, o que é um pensamento errôneo reproduzido pelos próprios alunos em vários semestres, sendo este pensamento replicado ao longo dos semestres.</p>

<p align = "justify">Todo este contexto e fatores fazem com que, muitas vezes, os softwares desenvolvidos nestas disciplinas não atendam devidamente às necessidades dos clientes. Fazendo com que a maior parte dos projetos seja descontinuada após o fim do semestre letivo,ou fazendo com que estes passem por um extenso período de evolução e de manutenção corretiva.</p>

### 3. Objetivos

<p align = "justify"> O objetivo deste relatório é fornecer um processo para que seja possível e viável o desenvolvimento de testes de aceitação de maneira automatizada no contexto das disciplinas da Universidade de Brasília. Esse processo deve levar em consideração o tempo para a realização do projeto nas disciplinas, o contato com o cliente, e também as peculiaridades que a disciplina impõe nas metodologias de desenvolvimento, como a transição entre metodologias traidicionais e ágeis.</p>

<p align = "justify"> Com isso, buscamos aumentar a taxa de sucesso na realização e utilização dos testes de aceitação automatizados nas disciplinas, de maneira que cada um dos projetos desenvolvidos atenda corretamente às necessidades do cliente, e possa ser utilizado mesmo após o fim do semestre letivo.
</p>

<p align = "justify"> Para garantir que a solução proposta seja válida e possa ser executada no contexto da disciplina, o processo criado será aplicado em um dos projetos que está sendo desenvolvido nas disciplinas no segundo semestre de 2017. A execução do processo, os resultados obtidos e as conclusões tiradas também serão retratadas neste documento.</p>

### 4. Questões de pesquisa

- Qual a quantidade de commits relacionados a testes de aceitação nos projetos das disciplinas de Métodos de desenvolvimento de software e Gestão de Portfólios e Projetos de software?
- Qual a quantidade de issues relacionadas a testes de aceitação destas disciplinas?
- Qual a quantidade de projetos que, após o fim da disciplina, continuam ativos?
- Quantos dos projetos das disciplinas possuem um plano de testes? Quantos destes planos incluem testes de aceitação?
- Como devem ser escritos os testes de aceitação?
- Quando os testes devem ser executados? Quem deve executá-los?
- Quais os testes de aceitação devem ser automatizados? Por que automatizar os testes é uma boa ideia?

### 5. Referencial teórico

#### 5.1 Metodologia de Pesquisa

<p align = "justify"> A escolha de uma metodologia de pesquisa tem como objetivo definir quais são as atividades e passos necessários para o estabelecimento de um referencial teórico para o relatório. Além disso, a metodologia também ajuda a definir quais são as melhores fontes de pesquisa para a construção do conhecimento básico em relação ao tema do relatório. </p>

<p align = "justify"> Para que fosse possível ter uma visão do que já foi produzido no âmbito científico em relação aos testes de aceitação, foi utilizado o trabalho de Børge Haugset e Geir Kjetil Hanssen, que realizou uma revisão da literatura no tema de testes de aceitação automatizados.</p>

<p align = "justify"> A técnica de <b>Revisão sistemática integrada da literatura</b> é uma técnica que tem como objetivo estabelecer um entendimento do estado atual de uma área em relação a pesquisa científica (HAUGSET; HANSSEN. 2008). Esse tipo de revisão sistemática sintetiza a literatura em um tópico especifico de maneira que novas perspectivas são geradas (TORRACO. 2005).</p>

<p align = "justify"> A revisão de literatura pode ser aplicada principalmente para tópicos maduros, que já possuem uma pesquisa consolidada, e também para tópicos novos e emergentes. Quando os tópicos já estão estabelecidos, surge a necessidade de reconceitualizar, revisar e criticar o que já foi definido. Em tópicos mais novos, a revisão é aplicada com o objetivo de criar conceitos e sínteses para a literatura, de maneira que trabalhos posteriores tenham uma maior facilidade de trabalhar com o tema (TORRACO. 2005). </p>

<p align = "justify"> O trabalho de Haugset e Hanssen define ainda, <i>strings</i> de busca para que artigos e material científico referente ao tema fossem utilizados. Essas mesmas <i>strings</i> foram utilizadas como entradas na busca por materiais que auxiliassem a construir o referencial teórico do relatório.</p>

1. “automated acceptance test”
2. “executable acceptance test”
3. “user acceptance test”
4. “customer acceptance test”

<p align = "justify"> Estas <i>strings</i> de busca foram utilizadas em diversas bases de dados, com o objetivo de agariar mais informações para o referencial teórico. As bases de dados utilizadas foram aquelas as quais a Universidade de Brasília fornece aos estudantes, como o Portal de Periódicos, da Coordenação de Aperfeiçoamento de Pessoal de Nível Superior (Capes), além das bases abertas como o Banco de Teses da Capes e a Biblioteca Digital de Teses e Dissertações do IBICT. Como forma mais genérica para a pesquisa, também foi utilizado o <i>Google Academics</i>, que fornece diversas páginas acadêmicas indexadas pelo buscador <i>Google</i>.</p>

#### 5.2 Aplicação

<p align = "justify"> Como parte da pesquisa realizada, o processo que será posteriormente definido neste relatório como proposta será <b>aplicado</b> em um dos projetos que está sendo desenvolvido nas disciplinas de Gestão de Portfólios e Projetos de Software e Métodos de Desenvolvimento de Software no segundo semestre de 2017. Essa aplicação tem como objetivo avaliar a proposta, e fornecer dados para sua melhoria.  </p>

<p align = "justify"> O projeto a ser utilizado para está aplicação é o Receituário Médico. O Receituário Médico é um sistema direcionado para os profissionais de saúde que foi idealizado pelo médico Getúlio de Morato Filho com o objetivo de tornar a prescrição médica mais rápida, simples e eficiente. Outro viés que o sistema atende é o de aproximar o contato do paciente com o médico através de um portal onde é possível visualizar suas receitas e tirar eventuais dúvidas sobre elas.</p>

<p align = "justify"> A aplicação do processo será realizada em <i>sprints </i> da segunda parte do desenvolvimento do projeto. Mais detalhes serão explicados, juntamente com a proposta, na seção <a href="#6-proposta-de-solução"> Proposta de Solução</a>.</p>

#### 5.3 Metodologias Ágeis

<p align = "justify"> Os métodos ágeis são métodos de desenvolvimento incremental em que os incrementos são pequenos e, normalmente, as novas versões do sistema são criadas e disponibilizadas aos clientes a cada uma, duas ou três semanas. Elas envolvem os clientes no processo de desenvolvimento para obter <i>feedback</i> rápido sobre a evolução do sistema e dos requisitos (SOMMERVILLE, 2011).</p>

<p align = "justify"> As metodologias ágeis são baseadas no Manisfesto Ágil. A filosofia desse manifesto pode ser definida em quatro grandes pilares, conforme segue abiaxo: </p>

* <b>Indivíduos e Interações</b> são mais valorizados do que processos e ferramentas;
* <b><i>Software</i> que funcione</b> é mais relevante do que documentação abrangente;
* <b>Colaboração dos clientes</b> é mais valorizada do que negociações contratuais;
* <b>Respostas a mudanças</b> é mais importante do que seguir um plano (BECK, et al., 2001).

<p align = "justify"> As abordagens ágeis de desenvolvimento de <i>software</i> consideram o projeto e a implementação como atividades centrais no processo de <i>software</i>. Além disso, elas incorporam outras atividades, como elicitação de requisitos e testes no projeto e na implementação (SOMMERVILLE, 2011).</p>

<p align = "justify"> Dentre as metodologias ágeis  existentes temos algumas bem conhecidas como, o <i>Exteme Programming</i> - que integra um conjunto de boas práticas de programação, como releases frequentes do <i>software</i>, melhorias contínuas do <i>software</i> e participação do cliente na equipe de desenvolvimento. Um ponto forte dessa metodologia é o desenvolvimento de testes automatizados antes da criação de um recurso do programa: quando um incremento é integrado ao sistema, todos os testes devem ser executados com sucesso - e o <i>Scrum</i> - que fornece um framework de gerenciamento de projeto centralizado em torno de um conjunto de <i>sprints</i>, que são períodos determinados de tempo, quando um incremento de sistema é desenvolvido, o planejamento é baseado na priorização de um <i>backlog</i> de trabalho e na seleção das tarefas mais importantes para um sprint (SOMMERVILLE, 2011).

#### 5.4 Testes

<p align = "justify">Testes são feitos para revelar erros cometidos inadvertidamente durante o desenvolvimento do projeto. Segundo (PRESSMAN, 2011), o teste em <i>software</i> é um processo individualista e o número de testes possíveis variam muito. Teste não é algo atômico, portanto, podem ser planejadas com antecedência e seguidos sistematicamente.</p>

<p align = "justify">Em conformidade com (PRESSMAN, 2011), (MAYERS, 2004) afirma que o teste é o processo de execução de um programa com a intenção de encontrar erros. Dessa forma, os testes não garantem a qualidade de um <i>software</i> mas procura erros cometidos no desenvolvimento.</p>

<p align = "justify">Os testes podem ser agrupados em duas categorias, são elas: funcionais e não-funcionais. De acordo com (MAYERS, 2004), o teste funcional é um processo de tentativa de encontrar discrepâncias entre o programa e a especificação externa. Uma especificação externa é uma descrição precisa do comportamento do programa do ponto de vista do usuário final. Logo os testes funcionais são testes voltadas para os requisitos especificados e englobam os testes unitários, de aceitação, integração e afins. </p>

<p align = "justify">Os testes não funcionais são testes baseados em requisitos não funcionais ou requisitos de qualidade, que englobam usabilidade, performance e outros.</p>

<p align = "justify">Os testes relacionados ao código podem ser classificados em dois níveis: caixa-preta e caixa-branca. O teste caixa-branca é uma filosofia de projeto de casos de teste que usa a estrutura de controle descrita como parte do projeto no nível de componentes para derivar casos de teste (PRESSMAN, 2011). Por consequência, o código deve ser conhecido pelo testador, sendo possível testar todos os caminhos de um módulo.</p>

<p align = "justify">O teste caixa-preta focaliza nos requisitos funcionais do <i>software</i>. As técnicas de teste caixa-preta permitem derivar séries de condições de entrada que utilizarão completamente todos os requisitos funcionais do programa (PRESSMAN, 2011). Assim, nos testes caixa-preta o analista não têm conhecimento algum sobre a estrutura interna do módulo a ser testado, ou não necessita de tal conhecimento.</p>

##### 5.4.1 Testes de Aceitação

<p align = "Justify"> Um teste de aceitação funciona como uma descrição formal do comportamento de um produto de software, normalmente expresso como um cenário de uso. Ele visa verificar se o que foi implementado atende corretamente ao que o cliente esperava, ou seja, validar o sistema do ponto de vista do cliente. </p>

<p align = "Justify"> Estes testes costumam ser realizados por meio de uma interface de usuário, já que este teste necessita mais do que chamadas de métodos e procedimentos. Ele abrange o sistema de uma forma maior, pois a realização dele envolve todas as camadas do sistema, dependendo que todos os módulos internos do sistema estejam funcionando, o que torna a escrita de testes de aceitação uma tarefa não trivial.</p>

<p align = "Justify"> Para testar uma funcionalidade com o teste de aceitação, é necessário que ocorra a simulação de ações de um usuário realizando a interação com o sistema, seja por meio de um clique com mouse, tecla pressionada, entre outros.</p>

<p align = "justify"> Miller e Collins descrevem a importância dos testes de aceitação com três pontos: </p>

1. <p align = "justify"> Testes de aceitação são uma excelente maneira de capturar quais são os requisitos do software. Diferente da especificação de requisitos usual, que não pode ser realizada por completo, os testes de aceitação podem crescer juntamente com o sistema, garantindo que os requisitos do cliente sejam sempre atuais. Além disso, os testes de aceitação garantem a completude do requisito: se o teste passa, significa que o valor para o cliente foi alcançado. (MILLER, COLLINS). </p>

2. <p align = "justify"> Como os testes de aceitação são testes funcionais, eles garantem que as funcionalidades exigidas pelo cliente funcionem corretamente, ao contrário dos testes unitários, que não conseguem alcançar esse tipo de valor. </p>

3. <p align = "justify"> Além disso, testes de aceitação permitem com que se possa ter a certeza de quando o projeto ou sistema está finalizado. Segundo os autores, um sistema está finalizado quando está pronto para a release, o que acontece quando os testes de aceitação das funcionalidades mais críticas exigida pelos clientes estão passando. </p>

<p align = "justify"> Miller e Collins definem, ainda, um formato para a aplicação de testes de aceitação:</p>

1. <p align = "justify"> Os testes devem ser escritos pelo lado de negócios do projeto, o que significa que o próprio cliente ou, nas metodologias ágeis, ferramentao <i>product owner</i> deve escrevê-los. Estes testes devem ser escritos em uma linguagem natural para o gerente de negócios ou para o cliente, o que podem incluir jargões do negócio, metáforas, etc. </p>

2. <p align = "justify"> Os testes de aceitação devem ser escritos <b>antes do código daquela funcionalidade ser implementada</b>. Segundo os autores, isso minimiza o risco de falhas de comunicação, e também faz com que o código das funcionalidades seja simples. </p>

3. <p align = "justify"> Testes de aceitação devem rodar de maneira <b>automática</b> de acordo com uma frequência que possa ser facilmente modificada, e também de maneira manual caso seja necessário. A escrita e a execução de testes de aceitação deve ser tão natural para o time quanto a escrita de testes unitários.</p>

#### 5.5 Revisão em pares

<p align = "Justify">Qualidade de Software é um processo sistemático que focaliza todas as etapas e artefatos produzidos com o objetivo de garantir a conformidade de processos e produtos, prevenindo e eliminando defeitos. Nesse processo de alcançar a garantia de qualidade são utilizadas atividades de verificação e validação com o intuito de encontrar erros em todas as fases do processo de desenvolvimento de um sistema.</p>

<p align = "Justify">Essas atividades são muito importantes, pois servem para mitigar o mais rápido possível que os erros se propaguem para as fases posteriores do processo.</p>

<p align = "Justify">Dentre as atividades utilizadas para garantir a qualidade do sistema temos as revisões que são como um filtro para o processo de engenharia de software, já que são aplicadas em várias etapas da engenharia de software eliminando defeitos em cada fase antes de passar para a fase seguinte.</p>

<p align = "Justify">Dentre as revisões podemos ainda identificar as Revisões Técnicas Formais (RTF), que são avaliações técnicas do software. Por fim, chegamos às revisões em pares, que são uma categoria de RTF.</p>

<p align = "Justify">Segundo Silvana Melo a revisão em par é uma técnica formal de inspeção de código realizada em pares de programadores com mesmo nível de conhecimento. O objetivo desta técnica é obter pontos de vista diferentes do desenvolvedor e revisar o material, a fim de encontrar problemas de qualidade. Apenas um programa ou algumas funcionalidades são revisados de cada vez. Os resultados obtidos vão para um relatório para a revisão e se forem pertinentes passam para o relatório final oficial.</p>

<p align = "Justify">Como parte do nosso processo de verificação e validação temos a revisão em pares, que é um tipo de análise estática usada para garantir a qualidade.</p>


### 6. Proposta de solução

<p align = "justify">Com a intenção de aumentar a taxa de realização dos testes de aceitação dentro das diciplinas de Gestão de Portfólios e Projetos de Software e Métodos de Desenvolvimento de Software, é proposto que a equipe siga o processo definido nesta seção. Este processo foi definido com base no trabalho apresentado por Miller e Collins, que descrevem passos simples para a elaboração dos testes de aceitação.</p>

1. Elaboração das histórias de usuário.
2. Detalhamento das histórias.
3. Escrita inicial dos testes de aceitação e validação com o cliente.
4. Execução dos testes iniciais, validação dos resultados com o cliente.
5. Escrita dos demais testes de aceitação por parte do cliente.

<p align = "justify"> O processo de verificação e validação definido adapta o processo base para que este se encaixe melhor nas disciplinas citadas, possibilitanto aos alunos que executem os testes com uma maior facilidade.</p>

<p align = "justify"> Um dos principais aspectos que deve ser levado em conta na aplicação do processo é a flexibilidade na criação do plano de testes, tendo em vista que, no ambiente acadêmico, o tempo da Sprint é curto e os estudantes não dispões de uma grande quantidade de tempo para escrever documentos exaustivos. Dessa forma, o plano de teste deve ser, somente, completo o suficiente para que o time seja capaz de entender todos os aspectos que circundam os testes de aceitação que devem ser executados na Sprint corrente. </p>

<p align = "justify"> Ainda que o plano de testes, mesmo sendo enxuto de acordo com as necessidades da equipe, continue cansativo de ser realizado, é importante que a equipe adote a prática de insentar o Scrum Master e o Product Owner das tarefas relacionadas a codificar histórias na Sprint, de modo que eles possam focar seus respectivos esforços em tarefas como a criação de artefatos - incluindo o plano de testes - entre outras atividades intrínsecas do próprio papel representado no ambiente ágil. </p>

#### 6.1 Processo de Verificação e Validação

##### 6.1.1 Processo de Aplicação de Teste de Aceitação

![Testes de Aceitação](https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/aplicacaodetestedeaceitacao.png)

<a href="https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/aplicacaodetestedeaceitacao.png"><i>Clique aqui para ampliar a imagem.</i> </a>

<p align = "justify"> Este processo se inicia com a escolha da ferramenta de aplicação de testes de aceitação automatizados pelo PO (<i>Product Owner</i>) em conjunto com o SM (<i>Scrum Master</i>), dessa forma, com a ferramenta definida deve-se configurar o ambiente de toda equipe para que os testes possam ser efetuados e executados por quem se interessar.</p>

<p align = "justify"> Após a instalação das ferramentas, aguarda-se o início da <i>Sprint</i>, onde seu início é ativado através do envio de um sinal advindo do Processo de Desenvolvimento de GPP/MDS encontrado no <a href="#62-avaliação-do-processo">Tópico 6.2</a>. Ao iniciar a <i>Sprint</i> deve-se identificar se ela se trata de uma <i>Sprint</i> de estabilização ou comum, esta requer que os requisitos alvos sejam identificados para realizar a criação do plano de testes da <i>Sprint</i>, aquela requer que as funcionalidades alvos advindas da integração de requisitos implementados sejam identificadas paro o mesmo fim da Sprint comum.</p>

<p align = "justify"> Deve-se realizar uma análise estática do Plano de Teste da Sprint, onde, nesse processo, foi modelada a aplicação da revisão por pares paralelamente a criação do Plano para esse fim. O Plano de Teste da Sprint estando criado, o time ágil deve realizar os testes de Aceitação com base no Plano, submetendo posteriormente, os testes para a análise do PO e do SM, de modo que irão definir se estão satisfatórios ou não, encerrando o processo de aplicação desses testes ou retornando pra a aplicação deles novamente, caso não estejam de acordo com o solicitado.</p>

<p align = "justify"> Vale ressaltar que caso a Sprint seja encerrada em qualquer etapa do projeto após o início desta, deve-se analisar a necessidade de realizar os testes de aceitação dos requisitos nas sprints seguintes, já que serão dívidas técnicas, levando em conta o fato de que o requisito só estará concluído caso esteja testado.</p>

##### 6.1.2 Sub-Processo de Realizar Técnica Estática de Verificação do Plano

![Processo_Receituario](https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/realizartecnicaestaticadeverificaçaonoplano.png)

<a href="https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/realizartecnicaestaticadeverificaçaonoplano.png"><i>Clique aqui para ampliar a imagem.</i> </a>

<p align = "justify"> Para aplicar a revisão por pares, primeiramente, define-se o examinador que irá acompanhar a criação do Plano de Teste, de modo que este deve criar um CheckList com os critérios objetivos de Revisão para o Plano. Após esta preparação, deve-se aplicar a revisão por pares simultaneamente ao desenvolvimento do Plano, de modo que no caso de defeitos serem encontrados, deve-se corrigi-los e gerar o relatório de Defeitos encontrados e corrigidos. Caso a verificação seja satisfatória, a verificação está encerrada, caso contrário deve-se realizá-la novamente. Vale ressaltar que no contexto ágil, pouquíssimos casos requerem que a revisão seja refeita, de modo que tempo e dinheiro seja economizado.</p>

<p align = "justify"> Após a revisão ter sido satisfatória, deve-se disponibilizar os resultados para que os stakeholders possam ter acesso caso estejam interessados.</p>

##### 6.1.3 Sub-Processo de Realizar Teste de Aceitação

![Realizar Teste de Aceitação](https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/realizartestesdeaceitacao.png)

<a href="https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/realizartestesdeaceitacao.png"><i>Clique aqui para ampliar a imagem.</i> </a>

<p align = "justify"> Primeiramente, verifica-se se algum requisito alvo do plano de teste da <i>Sprint</i> está apto a receber a implementação dos testes planejados. Caso não haja algum requisito testável, deve-se aguardar até que algum deles esteja pronto para receber a aplicação do teste de aceitação.</p>

<p align = "justify"> Com o requisito testável, deve-se implementar o teste de aceitação e executá-lo, de modo que é necessário verificar se retornou o valor esperado ou não. Caso não tenha "passado" deve-se corrigir os erros no teste ou na funcionalidade e aplicá-lo novamente, caso tenha recebido o resultado esperado, verifica-se se ainda possuem requisitos alvos a serem testados nessa <i>Sprint</i>i>, nos quais, se existirem, devem ser testados, se não existirem, o Sub-processo será encerrado, dando continuidade ao maior.</p>

#### 6.2 Avaliação do processo

<p align = "justify"> Para que seja possível avaliar a viabilidade do uso da solução proposta no contexto das disciplinas citadas, ele será aplicado durante o desenvolvimento de um dos projetos do segundo semestre de 2017, o Receituário Médico.</p>

<p align = "justify"> O processo de desenvolvimento do projeto Receituário Médico segue a abordagem híbrida exigida pela disciplina em que o mesmo está sendo realizado. Essa abordagem de desenvolvimento é dividida em duas partes: Release 1 e Release 2. </p>

<p align = "justify"> A <i>Release</i> 1 do projeto tem um foco maior no planejamento. Este planejamento é realizado utilizando-se o RUP - <i>Rational Unified Process</i>i> -, uma abordagem tradicional. O RUP mostra como o sistema será construído na fase de implementação, gerando o modelo do projeto e, opcionalmente, o modelo de análise que é utilizado para garantir a robustez. O RUP define perfeitamente quem é responsável pelo que, como as atividades deverão ser feitas e quando devem ser realizadas, descrevendo todas as metas de desenvolvimento num nível específico para que sejam alcançadas.</p>

<p align = "justify"> A <i>Release</i> 2 do projeto tem um foco maior no desenvolvimento do produto anteriormente planejado. Neste momento são utilizadas um conjunto de abordagens ágeis como o <i>Scrum</i> e o <i>XP</i> para auxiliar no desenvolvimento, visando o máximo de produtividade das equipes e um maior contato com os clientes dos projetos. </p>

<p align = "justify"> Durante essa segunda fase do projeto serão realizadas as atividades propostas neste trabalho. A realização dessas atividades será  de acordo com o seguinte processo:</p>

![Processo_Receituario](https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/GPP_%C3%81gil_Process.png)

<a href="https://raw.githubusercontent.com/wiki/fga-verival/2017-2Grupo2/Images/GPP_%C3%81gil_Process.png"> <i>Clique aqui para ampliar a imagem.</i> </a>

<p align = "justify"> O processo é baseado na abordagem tradicional do <i>Scrum</i>, com a adição de algumas atividades relacionadas a transição de metodologia necessária nas disciplinas de GPP e MDS. </p>

<p align = "justify"> Inicialmente, após a transição, é realizada uma refatoração da documentação do projeto, ajustando pendências ou erros encontrados após a R1, sendo assim possível prosseguir.</p>

<p align = "justify"> Com os ajustes realizados, inicia-se a transição para o ágil. Os casos de uso provenientes do <i>RUP</i> são transcritos em histórias de usuário, gerando o <i>Product Backlog</i>. Essa derivação também auxilia na identificação das dívidas técnicas. </p>

<p align = "justify"> Caso seja necessária uma refatoração no código, essa atividade é realizada antes de prosseguir. Assim que finalizada a atividade anterior, os artefatos necessários para o desenvolvimento ágil são preparados, e o projeto encontra-se pronto para desenvolver de acordo com que a abordagem ágil descreve.  </p>

<p align = "justify"> Com tudo preparado, inicia-se o processo ágil de desenvolvimento segundo o <i>Scrum</i> . As atividades a seguir são realizadas a cada sprint até o término do projeto:</p>

<p align = "justify"> As histórias são priorizadas para serem implementadas na sprint. Com as histórias priorizadas é realizado o planejamento da sprint, onde é gerado o Sprint Backlog, e após isso inicia-se a implementação propriamente dita.</p>

<p align = "justify"> No fim de cada sprint são realizadas a restropectiva e a revisão da sprint. Caso exista mais histórias para serem implementadas no backlog, inicia-se este processo novamente. Caso não existam, o projeto é finalizado.</p>

### 7. Artefatos Propostos

#### 7.1 Plano de Testes

<p align = "justify"> O artefato de maior importância proposto pelo processo definido é o <b>Plano de Testes da Sprint</b>. </p>

<p align = "justify"> O plano de testes funciona como um guia para a execução e implementação dos testes, além de ser também um guia para o próprio desenvolvimento do código. O objetivo deste artefato é definir quais serão as técnicas, as ferramentas e os critérios aceitáveis para a saída de cada um dos testes que será desenvolvido.  </p>

<p align = "justify"> O plano de testes que será desenvolvido para o projeto do Receituário Médico precisa conter: </p>

1. O nome do caso de teste que será realizado.
2. Qual o objetivo do teste, que é algo ligado ao valor que o cliente irá obter da funcionalidade.
3. O foco de qualidade.
4. O nível do teste.
5. A técnica utilizada.
6. O ambiente que será utilizado nos testes.
7. A descrição do teste, que contém os passos que serão realizados pela ferramenta de automação.
8. Os resultados esperados.
9. Um campo para preenchimento do testador, que contém a aprovação ou não do teste.

#### 7.2 Teste de Aceitação

<p align = "justify"> Outro artefato gerado pela solução proposta é o teste de aceitação. </p>

<p align = "justify">Como os testes serão feitos de maneira automatizada, é necessário que estes tenham algum código, de maneira que possam ser repetidos quantas vezes forem necessárias em diferentes máquinas utilizadas no desenvolvimento.</p>

<p align ="justify"> Isto impõe uma restrição na escolha da ferramenta, uma vez que ferramentas que não geram um código para que os testes sejam executados em outras máquinas não são úteis, no contexto do processo definido. </p>

<p align = "justify"> Os testes de aceitação serão relatados na seção de execução do relatório, assim como a melhor forma para executá-los.</p>

### 8. Execução

#### 8.1 Definir ferramenta para a execução dos testes
<p align = "justify">Para a definição da ferramenta a ser utilizada para a realização automatizada dos testes de aceitação, considerou-se principalmente os seguintes critérios: </p>

  * Afinidade da ferramenta com a equipe
  * Licença de uso da ferramenta
  * Compatibilidade com os recursos disponíveis

<p align = "justify">Após uma pesquisa realizada pelos membros, a ferramenta que mais se enquadrou nos critérias definidos e foi escolhida pelos membros foi a <i>Kantu Browser Automation</i> na versão 0.9.1. </p>
<p align = "justify">Esta ferramenta é utilizada como um plugin no navegador <i>Google Chrome</i>, e tem se funcionamento semelhante a conhecida ferramenta Selenium que foi descontinuada.</p>

#### 8.2 Configurar Ambiente da Equipe para uso da ferramenta

<p align = "justify">A instalação dessa ferramenta ocorreu de forma simples nas máquinas utilizadas para a realização do teste.</p>
<p align = "justify">Para mais informações sobre a ferramenta,
<a href="https://chrome.google.com/webstore/detail/kantu-browser-automation/gcbalfbdmfieckjlnblleoemohcganoc">clique aqui.</a></p>


#### 8.3 Identificar requisitos a serem testados

<p align = "justify"> As histórias de usuário foram escolhidas de acordo com o que foi feito na <i>sprint 6</i> do projeto Receituário Médico. Logo foram escolhidas as seguintes histórias de usuário:</p>

* <p align = "justify"><b>US41 - Print Prescription</b>: Eu, como profissional de saúde, desejo imprimir prescrição para fornecer ao paciente um registro físico da prescrição.</p>
* <p align = "justify"><b>US42 - See Favorite Prescription</b>:Eu, como profissional de saúde, desejo visualizar receituários favoritos para poder consulta-los.</p>
* <p align = "justify"><b>US43 - Add Favorite Prescription</b>:Eu, como profissional de saúde, desejo selecionar prescrições favoritas para agrupar os receituários mais importantes os acessando mais facilmente.</p>
* <p align = "justify"> <b>US44 - Remove Favorite Prescription</b>:Eu, como profissional de saúde, desejo remover prescrição favorita para desagrupa-lo dos receituários mais importantes.</p>
* <p align = "justify"><b>US45 - Prescription Copy</b>:Eu, como profissional de saúde, desejo editar uma cópia de uma prescrição para facilitar a criação de prescrições similares.</p>
* <p align = "justify"><b>US46 - See Done Prescription</b>:Eu, como profissional de saúde, desejo carregar uma prescrição feita anteriormente para deixar mais eficiente a criação de prescrições similares.</p>

#### 8.4 Plano de Testes da Sprint

* **US42 - See Favorite Prescription**

| **Nome do caso de teste** | 
|--|
|   CT01 - Visualizar prescrições favoritas|
| **Objetivo do teste**     |
| Visualizar as prescrições que o profissional de saúde tem como favoritas em uma lista.     |
| **Pré condição**     |
| O profissional de saúde deve ter se autenticado.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opção favoritos.|
| 4. O profissional de saúde será redirecionado para a página de listagem de prescrições favoritas.|
| **Resultado**     |
| O profissional de saúde poderá visualizar a lista de prescrições na qual ele tem como favorito. |
| **Status do teste**     |
| Aceito / Recusado     |
<br>

* **US43 - Add Favorite Prescription**

| **Nome do caso de teste** | 
|--|
|   CT01 - Adicionar prescrição aos favoritos|
| **Objetivo do teste**     |
| Adicionar prescrição a lista de favoritos.|
| **Pré condição**     |
| O profissional de saúde deve ter se autenticado.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá marcar a prescrição como favorita, via botão ao lado da prescrição.|
| **Resultado**     |
| O botão ao lado da prescrição deverá mudar de estado, ou seja, de não-favorito para favorito, no instante da seleção da prescrição. |
| **Status do teste**     |
| Aceito / Recusado     |
<br>

* **US44 - Remove Favorite Prescription**

| **Nome do caso de teste** | 
|--|
|   CT01 - Remover prescrição dos favoritos pela listagem geral|
| **Objetivo do teste**     |
| Remover prescrição a lista de favoritos .|
| **Pré condição**     |
| O profissional de saúde deve ter se autenticado.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a prescrição que está como favorita, via botão ao lado da prescrição.|
| **Resultado**     |
| O botão ao lado da prescrição deverá mudar de estado, ou seja, de favorito para não-favorito, no instante da seleção da prescrição. |
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT02 - Remover prescrição dos favoritos pela listagem de favoritos|
| **Objetivo do teste**     |
| Remover prescrição a lista de favoritos .|
| **Pré condição**     |
| O profissional de saúde deve ter se autenticado.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opção favoritos.|
| 4. O profissional de saúde será redirecionado para a página de listagem de prescrições favoritas.|
| 5. O profissional de saúde deverá selecionar a prescrição que está como favorita, via botão ao lado da prescrição.|
| **Resultado**     |
| O botão ao lado da prescrição deverá mudar de estado, ou seja, de favorito para não-favorito, no instante da seleção da prescrição. |
| **Status do teste**     |
| Aceito / Recusado     |
</br>

* **US46 - See Done Prescription**

| **Nome do caso de teste** | 
|--|
|   CT01 - Visualizar prescrição feita apenas com medicamentos|
| **Objetivo do teste**     |
| Visualizar uma prescrição que o profissional de saúde fez anteriormente.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opção de visualizar ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde poderá visualizar os detalhes dos medicamentos prescritos e o nome do paciente e a provável doença relacionada à prescrição.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT02 - Visualizar prescrição feita apenas com exames|
| **Objetivo do teste**     |
| Visualizar uma prescrição que o profissional de saúde fez anteriormente.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de visualizar ao lado da prescrição desejada.|
| 4. O profissional de saúde deverá selecionar a opção exames.|
| **Resultado**     |
| O profissional de saúde poderá visualizar os detalhes dos exames prescritos e o nome do paciente e a provável doença relacionada à prescrição.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT03 - Visualizar prescrição feita apenas com recomendações|
| **Objetivo do teste**     |
| Visualizar uma prescrição que o profissional de saúde fez anteriormente.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de visualizar ao lado da prescrição desejada.|
| 4. O profissional de saúde deverá selecionar a opção recomendações.|
| **Resultado**     |
| O profissional de saúde poderá visualizar os detalhes dos recomendações prescritas e o nome do paciente e a provável doença relacionada à prescrição.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT04 - Visualizar prescrição feita|
| **Objetivo do teste**     |
| Visualizar uma prescrição que o profissional de saúde fez anteriormente.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de visualizar ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde poderá visualizar os detalhes de uma prescrição feita previamente, ou seja, com medicamentos, exames e recomendações além do nome do paciente e a provável doença relacionada à prescrição.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

* **US41 - Print Prescription**

| **Nome do caso de teste** | 
|--|
|   CT01 - Imprimir prescrição apenas com medicamentos|
| **Objetivo do teste**     |
| Imprimir precrição que o profissional de saúde  requerir.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente apenas com medicamentos .|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de imprimir ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde deverá ser redirecionado para uma página onde se encontra o pdf da prescrição apenas com medicamentos.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT02 - Imprimir prescrição apenas com exames|
| **Objetivo do teste**     |
| Imprimir precrição que o profissional de saúde  requerir.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente apenas com exames.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de imprimir ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde deverá ser redirecionado para uma página onde se encontra o pdf da prescrição apenas com exames.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT03 - Imprimir prescrição apenas com recomendações|
| **Objetivo do teste**     |
| Imprimir precrição que o profissional de saúde  requerir.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente apenas com recomendações.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de imprimir ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde deverá ser redirecionado para uma página onde se encontra o pdf da prescrição apenas com recomendações.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT04 - Imprimir prescrição|
| **Objetivo do teste**     |
| Imprimir precrição que o profissional de saúde  requerir.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de imprimir ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde deverá ser redirecionado para uma página onde se encontra o pdf da prescrição, este deve ser dividido em páginas específicas para cada grupo de itens da prescrição (medicamento, exame e recomendações).|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

* **US45 - Prescription Copy**

| **Nome do caso de teste** | 
|--|
|   CT01 - Abrir espaço para edição de uma prescrição feita|
| **Objetivo do teste**     |
| Utilizar prescrição que o profissional de saúde fez anteriormente como base para a criação de uma nova.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de editar uma cópia ao lado da prescrição desejada.|
| **Resultado**     |
| O profissional de saúde poderá editar os dados de uma prescrição conforme sua necessidade em um espaço de edição para a prescrição.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

| **Nome do caso de teste** | 
|--|
|   CT02 - Editar cópia de uma prescrição feita|
| **Objetivo do teste**     |
| Utilizar prescrição que o profissional de saúde fez anteriormente como base para a criação de uma nova.|
| **Pré condição**     |
| O profissional de saúde deve ter feito ao menos uma prescrição previamente.|
| **Foco de qualidade**     |
| Teste Funcional     |
| **Nível**     |
| Aceitação     |
| **Técnica utilizada**     |
| Caixa Preta     |
| **Ambiente**     |
| Ambiente específico para testes     |
| **Descrição**     |
| 1. O profissional de saúde deverá clicar em prescrições no menu.|
| 2. O profissional de saúde será redirecionado para as prescrições gerais.|
| 3. O profissional de saúde deverá selecionar a opçao de editar uma cópia ao lado da prescrição desejada.|
| 4. O sistema criará um espaço para edição de uma cópia de uma prescrição.|
| 5. O profissional de saúde deverá adicionar um novo medicamento à prescrição.|
| 6. O profissional de saúde seleciona a opção salvar.|
| **Resultado**     |
| O profissional de saúde terá registrada uma prescrição feita com base uma feita previamente.|
| **Status do teste**     |
| Aceito / Recusado     |
</br>

#### 8.5 Verificação do Plano de Testes

##### 8.5.1 Definição do Examinador
    
<p align = "justify"> O examinador possui a responsabilidade de verificar e identificar uma possível ocorrência de um erro no plano de teste produzido, como por exemplo uma incoerência entre os critérios de aceitação da história e o plano de teste da mesma. </p>
    
<p align = "justify"> Para o contexto da disciplina foi definido que o <i>Scrum Master</i> da <i>Sprint</i> desempenharia este papel. Isso se deve por este membro não possuir a responsabilidade de ser um desenvolvedor como os outros membros, além do fato deste membro possuir a responsabilidade de avaliar o que foi desenvolvido durante a <i>Sprint</i>.</p>

##### 8.5.2 Check List

**Objetivo**: Verificar a relevância do plano de teste para a _sprint_, além de verificar a ocorrência de incoerências na concepção do plano. 

* **Plano de testes**: São itens relacionados ao plano de teste em geral.

- [ ] Os casos de teste compreendem todas as funcionalidades desenvolvidas na *sprint* em questão.

* **Caso de teste**: São itens relacionados a cada caso de teste em específico.
- [ ] O caso de teste é relevante para o requisito em questão.
- [ ] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
- [ ] O objetivo do casos de teste condiz com o requisito selecionado.
- [ ] As pré-condições são possíveis de se obter.
- [ ] O caso de teste é possível de ser executado.


##### 8.5.3 Aplicação do Check List

* **Plano de testes**
- [x] Os casos de teste compreendem todas as funcionalidades desenvolvidas na *sprint* em questão.

* **US42 - See Favorite Prescription**
  * **CT01 - Visualizar prescrições favoritas**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.

 
* **US43 - Add Favorite Prescription**
  * **CT01 - Adicionar prescrição aos favoritos**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.

* **US44 - Remove Favorite Prescription**
  * **CT01 - Remover prescrição dos favoritos pela listagem geral**
     - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
 
  * **CT02 - Remover prescrição dos favoritos pela listagem de favoritos**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.

* **US46 - See Done Prescription**
  * **CT01 - Visualizar prescrição feita apenas com medicamentos**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT02 - Visualizar prescrição feita apenas com exames**

    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT03 - Visualizar prescrição feita apenas com recomendações**

    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT04 - Visualizar prescrição feita**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.

* **US41 - Print Prescription**
  * **CT01 - Imprimir prescrição apenas com medicamentos**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT02 - Imprimir prescrição apenas com exames**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT03 - Imprimir prescrição apenas com recomendações**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT04 - Imprimir prescrição**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.

* **US45 - Prescription Copy**
  * **CT01 - Abrir espaço para edição de uma prescrição feita**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.
  * **CT02 - Editar cópia de uma prescrição feita**
    - [x] O caso de teste é relevante para o requisito em questão.
    - [x] A descrição do caso de teste está detalhado o suficiente para impedir ambiguidade.
    - [x] O objetivo do casos de teste condiz com o requisito selecionado.
    - [x] As pré-condições são possíveis de se obter.
    - [x] O caso de teste é possível de ser executado.


##### 8.5.4 Análise do Resultado

<p align = "justify">Durante a revisão por pares não foram constatados erros na criação do plano de testes da <i>sprint</i> em questão. Portanto, não foi necessário a correção de defeitos.</p> 

<p align = "justify"> O plano de testes engloba todas as funcionalidades desenvolvidas na <i>sprint 6</i> dessa forma, não foi necessário a adição de novos casos de teste. Além disso, foi constatado que os casos de teste conseguem testar os requisitos em questão e por isso, de acordo com os examinadores, o plano se encontra pronto para ser executado.</p>


#### 8.6 Execução e Análise dos Testes
<p align = "justify">A execução dos testes se deu através da extensão Kantu instalada no navegador <i>Google Chrome</i>, com ela é possível através de arquivos <b>JSON</b> programar funções automáticas no navegador como <i>click</i> e verificação de texto nas <i>tags</i> do <b>HTML</b>. A execução se deu de forma tranquila e satisfatória a ferramenta apresentou um bom desempenho com uma curva de aprendizado grande, ou seja, com pouco tempo de uso o grupo já apresentou certo domínio sobre a ferramenta</p>

<p align = "justify">A equipe utilizou os critérios de aceitação para realizar os testes automatizados e verificou se o que foi feito condizia com o esperado. Como a ferramenta utilizada é um <i>plugin do browser</i> e o sistema em que está sendo avaliado não é muito complexo, os testes foram realizados de maneira rápida e eficiente, demorando pouco tempo para serem executados.</p>

<p align = "justify">A maioria dos testes retornou o status de aceito, pois passaram nos critérios de aceitação que foram estabelecidos pelo <i>Product Owner</i> do projeto. Os teste de aceitação dessa <i>sprint</i> foram focados na prescrição médica, pois esse é o core da aplicação e precisa estar verificado e validado que o mesmo contempla as necessidades do cliente.</p>

<p align = "justify">Dos testes que foram proposto apenas um falhou, pelo motivo que a funcionalidade não foi entregue pela equipe de desenvolvimento e por isso não foi possível testar a funcionalidade. Com o retorno do status de recusado a equipe de desenvolvimento foi informada que seria necessário a finalização desta funcionalidade. A funcionalidade de prescrever uma cópia já foi realocada para a próxima <i>sprint</i> e será realizado novamente seu teste de aceitação no final da próxima <i>sprint</i>.</p>

### 9. Avaliação dos Resultados Obtidos e Conclusões

<p align = "justify">Tendo em vista que a solução apresentada foi somente utilizada em uma <i>Sprint</i> de apenas um grupo das disciplinas de <b>GPP</b> e <b>MDS</b>, pode-se considerar esta aplicação apenas como um teste piloto do processo completo apresentado neste trabalho.</p>

<p align = "justify">Com a realização dos testes de aceitação notou-se que a validação e verificação da correspondência dos critérios de aceitação com o que foi implementado foi facilitado. </p>

<p align = "justify">A automatização da realização dos mesmos foi outro ponto positivo, pois a realização dos testes de aceitação dessa forma garantiu a realização do teste de acordo com o que foi programado no roteiro de teste. Isso ocorre porque agentes externos que possam realizar alguma ação fora do planejado não participam desse processo.</p>

<p align = "justify">Apesar do processo ter sido seguido durante uma sprint corretamente, a equipe de desenvolvimento responsável por sua aplicação considerou que ele possui muitas atividades para ser realizado no contexto das disciplinas. Dessa forma, observou-se que as atividades de criação dos casos de teste e a aplicação da técnica de revisão por pares para análise do plano de teste são muito custosas para o tempo de uma <i>sprint</i>, portanto, para a otimização do tempo da <i>sprint</i> é recomendável que essas atividades sejam eliminadas do processo ou adaptadas para que o processo fique mais simples. Um exemplo dessa adaptação é a simplificação do plano de testes de modo a conter apenas a descrição dos passos necessários para a realização do teste. É importante, porém, pesar quais serão as adaptações feitas, para que a qualidade não seja perdida.</p>

<p align = "justify">Outra possibilidade para a melhoria do processo, mantendo a qualidade, é a terceirização das atividades de criação do plano de testes e manutenção dos casos de teste para que sejam realizadas por outras disciplinas da faculdade. Dessa maneira, as equipes de desenvolvimento podem se focar na implementação e na realização dos testes, de modo que a qualidade dos testes se mantém e o processo é realizado por completo.</p>

### 10. Trabalhos futuros

<p align = "justify">Para que a solução aqui apresentada mostre-se verdadeira, efetiva e comprovada, é necessária a análise através de <b>estudo de caso</b> desta, de modo que os dados sejam coletados e analisados em circunstâncias controladas, o que não foi possível de ser aplicado em tempo hábil neste trabalho. </p>

<p align = "justify">Por isso propõe-se algumas soluções para contornar o problema citado anteriormente: </p>


<p align = "justify"> A primeira solução refere-se a separação dos papéis, indicados no processo, entre diferentes equipes. Essas equipes seriam compostas por membros de diferentes disciplinas que trabalhariam de forma integrada, por exemplo uma equipe da disciplina de Verificação e Validação teria o papel de desempenhar as atividades propostas neste relatório em um projeto da disciplina de GPP.</p>

<p align = "justify">Outra proposta de solução é a dificuldade de criação de um plano de testes em projetos ágeis, portanto, é recomendável verificar qual a contribuição do plano para a execução dos testes de aceitação.</p>

### 11. Apêndices
#### US41 - Print Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link=Login@POS=2",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "css=form.center-block.g-width-350--xs.g-bg-color--white-opacity-lightest.g-box-shadow__blueviolet-v1.g-padding-x-40--xs.g-padding-y-60--xs.g-radius--4",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "id=id_email",
      "Value": ""
    },
    {
      "Command": "type",
      "Target": "id=id_email",
      "Value": "med@med.com"
    },
    {
      "Command": "type",
      "Target": "id=id_password",
      "Value": "medmed"
    },
    {
      "Command": "clickAndWait",
      "Target": "css=button.text-uppercase.btn-block.s-btn.s-btn--md.s-btn--white-bg.g-radius--50.g-padding-x-50--xs.g-margin-b-20--xs",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "/html/body/div/aside/section/ul/li[2]/a/span",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "css=i.fa.fa-print",
      "Value": ""
    }
  ]
}
```

#### US42 - See Favorite Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/dashboard_health_professional/health_professional/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link= Prescrições",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link=Favoritas",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "/html/body/div/div[2]/section/div/table/tbody/tr/td[2]",
      "Value": ""
    }
  ]
}```

#### US43 - Add Favorite Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/dashboard_health_professional/health_professional/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link= Prescrições",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "css=button.likes.post-likes",
      "Value": ""
    },
    {
      "Command": "assertText",
      "Target": "css=span.fa.fa-star",
      "Value": ""
    }
  ]
}
```


#### US44.1 - Remove Favorite Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/dashboard_health_professional/health_professional/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link= Prescrições",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "/html/body/div/div[2]/section/div/table/tbody/tr[2]/td[1]/button",
      "Value": ""
    },
    {
      "Command": "assertText",
      "Target": "css=span.fa.fa-star-o",
      "Value": ""
    }
  ]
}
```

#### US44.2 - Remove Favorite Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/dashboard_health_professional/health_professional/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link= Prescrições",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link=Favoritas",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "css=span.fa.fa-star",
      "Value": ""
    },
    {
      "Command": "assertText",
      "Target": "css=span.fa.fa-star-o",
      "Value": ""
    }
  ]
}
```

#### US46 - See Done Prescription
```javascript=2
{
  "CreationDate": "2017-11-19",
  "Commands": [
    {
      "Command": "open",
      "Target": "http://localhost:8000/dashboard_health_professional/health_professional/",
      "Value": ""
    },
    {
      "Command": "clickAndWait",
      "Target": "link= Prescrições",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "link=Visualizar@POS=2",
      "Value": ""
    },
    {
      "Command": "assertText",
      "Target": "css=div.form-control",
      "Value": "Joao da Silva \\n"
    },
    {
      "Command": "assertText",
      "Target": "//*[@id=\"modal-prescription\"]/div/div/div/div[2]/div[1]/div[2]",
      "Value": "pac@pac.com"
    },
    {
      "Command": "click",
      "Target": "//*[@id=\"modal-prescription\"]/div/div/div/div[2]/div[2]/div",
      "Value": " F01   Demencia vascular"
    },
    {
      "Command": "assertText",
      "Target": "//*[@id=\"panel\"]/div[1]/div/div/div",
      "Value": "Via Intravenosa"
    },
    {
      "Command": "assertText",
      "Target": "//*[@id=\"panel\"]/div[2]/li/div/div[1]/div[1]/div",
      "Value": "CEFTAZIDIMA"
    },
    {
      "Command": "assertText",
      "Target": "//*[@id=\"panel\"]/div[2]/li/div/div[2]/div/div",
      "Value": "Tomar em jejum durante 10 dias"
    },
    {
      "Command": "assertText",
      "Target": "css=div.select-quantity",
      "Value": "1 unidade"
    },
    {
      "Command": "click",
      "Target": "link=Exames",
      "Value": ""
    },
    {
      "Command": "assertText",
      "Target": "//*[@id=\"object_exam\"]/div/li/div/div/div/div",
      "Value": "Diálise peritoneal intermitente - agudo ou crônico (por sessão)"
    },
    {
      "Command": "click",
      "Target": "link=Recomendações",
      "Value": ""
    },
    {
      "Command": "click",
      "Target": "//*[@id=\"object_recommendation\"]/div/li/div/div/div/div",
      "Value": "Fazer caminhada durante 10 dias"
    }
  ]
}
```