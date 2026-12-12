# PDF - Completo (00)


<!-- Página 1 -->

# Aula 00


### INSS (Técnico do Seguro Social) Noções


### de Informática


### Autor:


### Diego Carvalho, Renato da Costa,


### Equipe Informática e TI


### 10 de Junho de 2025



<!-- Página 2 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


# Índice


..............................................................................................................................................................................................


1) Apresentação do Prof. Diego Carvalho - Informática


3


..............................................................................................................................................................................................


2) Internet - Conceitos Básicos, Protocolos e Serviços


5


..............................................................................................................................................................................................


3) Internet - Conceitos Básicos, Protocolos e Serviços - Resumo


131


..............................................................................................................................................................................................


4) Internet - Conceitos Básicos, Protocolos e Serviços - Questões Comentadas - Cebraspe


145


..............................................................................................................................................................................................


5) Internet - Conceitos Básicos, Protocolos e Serviços - Lista de Questões - Cebraspe


158


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


2


164



<!-- Página 3 -->

# APRESENTAÇÃO DO PROFESSOR


## PROFESSOR DIEGO CARVALHO - www.instagram.com/professordiegocarvalho


**Sobre o curso: galera, todos os tópicos da aula possuem**


**Faixas de Incidência, que indicam se o assunto cai muito ou**


**pouco em prova. Diego, se cai pouco para que colocar em**


aula? Cair pouco não significa que não cairá justamente na sua


prova! A ideia aqui é: se você está com pouco tempo e precisa


ver somente aquilo que cai mais, você pode filtrar pelas


incidências média, alta e altíssima; se você tem tempo


sobrando e quer ver tudo, vejam também as incidências baixas


e baixíssimas. Fechado?


INCIDÊNCIA EM PROVA: baixíssima


INCIDÊNCIA EM PROVA: baixa


INCIDÊNCIA EM PROVA: média


INCIDÊNCIA EM PROVA: ALTA


INCIDÊNCIA EM PROVA: Altíssima


Além disso, essas faixas não são por banca – é baseado tanto


na


quantidade


de


vezes


que


caiu


em


prova


independentemente da banca quanto nas minhas próprias


avaliações sobre cada assunto.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


3


164


==3d76e4==



<!-- Página 4 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


4


164



<!-- Página 5 -->

**1**


## INTERNET


## Conceitos Básicos


**INCIDÊNCIA EM PROVA: MÉDIA**


A Internet pode ser definida como um vasto conjunto de redes de computadores distintas que utilizam


padrões comuns de comunicação e oferecem determinados serviços integrados aos usuários. Embora o


acesso à internet seja amplamente difundido na atualidade, é importante compreender como essa rede


mundial teve sua origem. Para isso, é necessário revisitar brevemente a sua história e os motivos que


impulsionaram o seu desenvolvimento.


O contexto inicial remonta ao final da década de 1950, durante o auge da Guerra Fria entre Estados


Unidos e União Soviética. Um dos grandes temores da época era a possibilidade de uma guerra nuclear,


especialmente após o uso de bombas atômicas na Segunda Guerra Mundial. Nesse cenário, o


Departamento de Defesa dos Estados Unidos percebeu a necessidade de desenvolver uma rede de


controle e comando que fosse resiliente a ataques, incluindo uma eventual guerra nuclear.


Naquele período, a rede pública de telefonia já estava difundida entre a população e era amplamente


utilizada para comunicações militares. No entanto, essa infraestrutura era considerada vulnerável, uma


vez que se assemelhava a uma arquitetura de cliente/servidor, com centrais telefônicas espalhadas pelo


país. Dessa forma, bastaria a destruição de algumas dessas centrais para comprometer toda a


comunicação nacional.


O marco de 1957 acelerou as preocupações norte-americanas: a União Soviética lançou o Sputnik, o


primeiro satélite artificial do mundo. Em resposta, o presidente Dwight Eisenhower criou a ARPA


(Advanced Research Projects Agency), uma agência de pesquisa destinada a impulsionar o avanço


tecnológico militar. A ARPA não possuía cientistas ou laboratórios próprios, mas era responsável por


financiar projetos de pesquisa em universidades e empresas que apresentassem propostas inovadoras,


mantendo os Estados Unidos tecnologicamente à frente dos soviéticos.


Nos primeiros anos, a ARPA investiu em diversos projetos. Contudo, sob a direção de Larry Roberts, a


agência voltou sua atenção para a antiga ideia de criação de uma rede de comunicação descentralizada.


Em 1969, com a adesão de algumas universidades de ponta, iniciou-se a construção dessa rede, que ficou


conhecida como ARPANET — nome derivado de seu financiamento pela ARPA. A ARPANET representaria


o embrião do que viria a ser, décadas depois, a Internet moderna.


**(MOURA MELO / Prefeitura de Cajamar-SP – 2016) A Internet surgiu nos tempos da Guerra**


Fria com o nome de:


a) Extranet


b) ArpaNet.


c) OnlyNet.


d) Unix.


**_______________________**


**Comentários: (a) Errado. Extranet é uma extensão da intranet de uma organização para usuários externos autorizados, sem relação**


com a origem da Internet; (b) Correto. A Internet surgiu a partir da ARPANET (Advanced Research Projects Agency Network),


desenvolvida nos tempos da Guerra Fria para garantir a comunicação militar e acadêmica; (c) Errado. OnlyNet não tem relação


histórica com a criação da Internet; (d) Errado. Unix é um sistema operacional criado na mesma época, mas não é o nome da rede


**que deu origem à Internet (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


5


164



<!-- Página 6 -->

**2**


Tudo começou bem pequeno, como um serviço de mensagens entre computadores da Universidade da


Califórnia, Universidade de Stanford e a Universidade de Utah. Nas décadas seguintes, os cientistas e


engenheiros adicionaram diversos outros recursos e serviços que ainda hoje compõem o que fazemos na


Internet. A primeira grande inovação da ARPANET foi a comutação por pacotes! Vamos falar um pouco


sobre comutação antes de seguir nossa história.


### Comutação por Circuito


Antigamente havia um emprego que hoje em dia não existe mais: telefonista! Naquela época, quando


alguém queria ligar para um amigo, era necessário ligar primeiro para uma central telefônica. Nesse local,


havia centenas de operadoras que recebiam a sua ligação, perguntavam para quem você queria ligar, e


só então conectavam você ao telefone do seu amigo1. Essa comunicação funcionava por meio da


comutação por circuito.


Observem na imagem anterior que existem cinco operadoras com fones de ouvido e microfones. Na


frente delas, é possível ver um painel com pequenos buracos e cabos plugados em alguns desses


buracos. Em todo telefone, saía um cabo e passava por debaixo da terra por quilômetros e quilômetros


até chegar a uma central telefônica. Esses cabos que vocês estão vendo são os mesmos cabos conectados


aos telefones residenciais.


Quando você queria telefonar para o seu amigo, você falava primeiro com a operadora por meio do cabo


que saía da sua casa até a central telefônica. Ela perguntava com quem você queria falar e simplesmente


plugava o cabo telefônico da sua casa ao cabo telefônico da casa do seu amigo. Pronto! A partir desse


momento vocês possuíam a reserva de um canal de comunicação dedicado e poderiam conversar sem


interferências.


1 Curiosidade: em 1935 foi realizada a primeira ligação telefônica que circundava o planeta – ela demorou 3h25min apenas para tocar no destinatário.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


6


164



<!-- Página 7 -->

**3**


É claro que se outra pessoa estivesse tentando te ligar, você não conseguiria atendê-la porque você está


com o seu canal de comunicação ocupado/reservado. Isso que nós acabamos de descrever se chama


comutação por circuito. E o que significa esse termo comutação? No contexto de telecomunicações, é o


processo de interligar dois ou mais pontos. No caso da telefonia, as centrais telefônicas comutam ou


interligam terminais.


Observem que a comutação por circuito estabelece um caminho fim a fim dedicado, reservando um canal


de comunicação temporariamente, para que dados de voz sejam transmitidos. Nesse caso, a informação


de voz sempre percorre a mesma rota e sempre chega na mesma ordem. O processo de comutação por


circuito possui uma fase de estabelecimento da conexão, uma fase de transferência de dados e uma fase


de encerramento da conexão.


Ainda hoje a telefonia funciona com comutação de circuitos, mas não precisamos mais de operadores


porque os circuitos são capazes de se mover automaticamente em vez de manualmente. Ocorre que a


comutação por circuito é completamente inviável na internet, porque há muito desperdício de recursos.


Quando um dispositivo de origem estabelece uma conexão com um dispositivo de destino, fecha-se uma


conexão e ambas as linhas permanecem dedicadas mesmo que não esteja havendo comunicação.


Imaginem que eu estou falando com um amigo no telefone, mas estou apertado para ir ao banheiro. Se


eu passar meia hora no banheiro, a linha continuará reservada mesmo sem eu estar utilizando. Além disso,


a comutação por circuito só permite que eu telefone para uma única pessoa simultaneamente – eu não


consigo conversar com dois amigos simultaneamente. Já imaginaram se a internet funcionasse assim?


Nesse caso, seu computador só poderia se conectar a um único dispositivo ao mesmo tempo. Seria


impossível acessar dois sites simultaneamente – você teria que fechar um site para poder acessar outro.


Além disso, o tráfego na internet é muito inconstante. Por exemplo: você começa a estudar uma aula de


informática em nosso site, depois você sai para comer, depois você volta e entra em um site para ouvir


uma música relaxante. Vocês percebem que o perfil de utilização é totalmente diferente? Se utilizássemos


a comutação por circuito na internet, você sairia para comer e deixaria a linha reservada mesmo sem a


estar utilizando, desperdiçando recursos.


Algumas vezes, por questão de segurança ou por questão de relevância, é necessário manter uma linha


exclusiva e dedicada. Por essa razão, forças armadas, bancos e outras organizações que possuem


processos de alta criticidade mantêm linhas ou circuitos dedicados para conectar seus centros de dados


como mostra a imagem anterior. Vejamos as principais características da comutação por circuitos:


**COMUTAÇÃO POR**


**CIRCUITOS**


**DESCRIÇÃO**


**CONEXÃO**


Estabelecida antes da transmissão de dados.


**EXCLUSIVIDADE**


Circuito dedicado durante toda a comunicação.


**EFICIÊNCIA**


Pode ser baixa, pois a linha fica ocupada mesmo em silêncio.


**LATÊNCIA**


Baixa, ideal para voz em tempo real.


**ROBUSTEZ**


Menos flexível, difícil de redirecionar em caso de falha.


**EXEMPLOS**


Ligações telefônicas tradicionais.


A comutação por circuito foi essencial para as comunicações tradicionais, oferecendo conexões contínuas


e estáveis. Vejamos alguns exemplos:


▪


**Telefonia Fixa Tradicional: ao ligar para alguém, uma linha é reservada apenas para aquela**


chamada.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


7


164



<!-- Página 8 -->

**4**


▪


**Centrais Telefônicas Antigas: telefonistas conectavam manualmente os cabos para estabelecer**


a comunicação.


▪


**Sistemas Antigos de Transmissão de Dados: antes da internet, redes privadas de grandes**


empresas também usavam comutação por circuito para interligar filiais.


**Saiba mais:**


Imagine que você quer viajar de uma cidade para outra. Ao invés de usar o transporte público


(ônibus ou metrô compartilhado), você aluga uma estrada só para você durante a viagem. Mesmo


que você pare para comer ou descansar, a estrada continua reservada exclusivamente para seu


uso, sem permitir que outras pessoas a utilizem até você chegar ao seu destino. É assim que a


comutação por circuito funciona: uma "estrada" dedicada para sua comunicação, ocupada do


início ao fim, mesmo nos momentos de silêncio.


### Comutação por Pacotes


A comutação por pacotes surgiu na década de 1960 como uma alternativa mais eficiente à comutação


por circuito, muito usada na telefonia da época. O conceito foi desenvolvido como uma forma de


comunicação mais resiliente, principalmente diante de preocupações com ataques nucleares no contexto


da Guerra Fria. A ideia foi utilizada no projeto da ARPANET, permitindo que dados fossem enviados em


pequenas unidades chamadas pacotes, e que pudessem seguir caminhos variados até o destino.


Cada pacote contém parte dos dados originais e informações de controle (como endereço de origem e


destino). Os pacotes são enviados individualmente, podendo seguir rotas diferentes pela rede,


dependendo da disponibilidade e eficiência dos caminhos no momento. Ao chegar ao destino, eles são


reorganizados na ordem correta para reconstruir a mensagem original. Vejamos as principais


características da comutação por pacotes:


**COMUTAÇÃO POR**


**PACOTES**


**DESCRIÇÃO**


**DIVISÃO DE DADOS**


Dados são divididos em pacotes menores.


**ROTAS**


Cada pacote pode seguir um caminho diferente.


**EFICIÊNCIA**


Uso mais dinâmico dos recursos da rede.


**REORGANIZAÇÃO**


Pacotes são remontados na ordem correta no destino.


**ROBUSTEZ**


Se um caminho falhar, os pacotes são redirecionados.


**UTILIZAÇÃO**


Base das redes modernas (Internet, VPNs, etc).


Essa técnica aumenta a eficiência, resiliência e economia de recursos da rede, pois os caminhos são


usados sob demanda e não ficam ocupados durante toda a comunicação. Vejamos alguns exemplos:


▪


**Internet: ao enviar um e-mail, fazer uma videochamada ou acessar um site, os dados são**


enviados em pacotes pela rede.


▪


**WhatsApp: uma mensagem de áudio pode ser quebrada em pacotes e enviada por caminhos**


diferentes até chegar completa no celular do destinatário.


▪


**Transmissão de Vídeos: plataformas como YouTube e Netflix utilizam pacotes para transmitir**


vídeos sob demanda.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


8


164



<!-- Página 9 -->

**5**


**Saiba mais:**


Imagine que você quer enviar um livro para um amigo. Em vez de enviar o livro inteiro em uma


única caixa (como na comutação por circuito), você desmonta o livro página por página e envia


cada página por correios diferentes. Cada carta (página) pode seguir rotas distintas: algumas


podem passar por aviões, outras por caminhões, e outras por barcos. Quando todas as páginas


chegam, seu amigo reorganiza tudo na ordem certa para formar novamente o livro.


Se uma carta se perder ou atrasar, você só precisa reenviar aquela página — e não o livro inteiro.


Aliás, pode ser que as dez primeiras páginas cheguem por último e as últimas dez páginas


cheguem primeiro. Quando se envia dados pela internet, não é possível prever o caminho


percorrido pelo pacote até chegar ao seu destino final. Cada pacote enviado pode seguir por


uma rota diferente chegando em ordem diferente da ordem enviada (claro que, após todos os


pacotes chegarem, o arquivo é remontado na forma original).


**VANTAGENS DA COMUTAÇÃO POR PACOTES**


**DESVANTAGENS DA COMUTAÇÃO POR PACOTES**


**Maior eficiência no uso da rede**


Pode haver atraso (latência) na entrega dos pacotes


**Melhor tolerância a falhas e congestionamentos**


Pacotes podem chegar fora de ordem


**Reduz custos de transmissão**


Necessita de protocolos de controle para reorganizar


pacotes


Suporte para múltiplos tipos de comunicação


simultânea


Exige maior capacidade de processamento dos


dispositivos


As primeiras redes utilizam tecnologias que funcionavam apenas com equipamentos semelhantes. Em


1978, já havia mais de cem computadores conectados à Arpanet por todo Estados Unidos e até Inglaterra.


Nos anos seguintes, começaram a surgir redes semelhantes à Arpanet em diferentes lugares do mundo


com mais computadores, o que começou a ocasionar alguns problemas. Cada rede criada formatava seus


pacotes de maneira diferente, então – apesar de ser possível conectar redes diferentes – isso causava uma


dor de cabeça.


Era preciso criar um conjunto de regras (protocolos) que permitisse que computadores diferentes se


entendessem, ou seja, que fossem capazes de se comunicar mesmo sendo de marcas, modelos e sistemas


operacionais distintos. Para resolver isso, foi criada uma solução revolucionária: um modelo de


comunicação baseado na comutação por pacotes que seria independente do tipo de máquina chamado


TCP/IP, que foi oficializado como padrão da ARPANET em 1983.


### Arquitetura TCP/IP


O TCP/IP (Transmission Control Protocol/Internet Protocol) é um conjunto de protocolos de comunicação


que permite que dispositivos diferentes em uma rede troquem informações entre si, especialmente na


Internet. Ele define como os dados devem ser divididos em pacotes, endereçados, transmitidos, roteados


e recebidos no destino correto. Podemos dizer basicamente que o IP cuida de "para onde os dados vão"


(endereçamento) e o TCP cuida de "como os dados chegam" (controle de erros, reenvio, reordenação).


Quando duas ou mais redes se conectam utilizando a pilha de protocolos TCP/IP, fica bem mais fácil


conectá-las. O conjunto de redes de computadores que utilizam esse conjunto de protocolos e que


consiste em milhões de equipamentos, com alcance local ou global, e que está ligada a uma grande


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


9


164



<!-- Página 10 -->

**6**


variedade de tecnologias de rede é também conhecida popularmente como: Internet. Veremos mais


detalhes sobre o TCP/IP na próxima aula.


### Serviços de Internet


A Internet é uma gigantesca rede mundial que interconecta milhões de dispositivos (computadores,


smartphones, servidores, sensores, etc) utilizando protocolos de comunicação padronizados. Ela funciona


como uma “rede de redes”, permitindo que dispositivos de diferentes lugares do mundo se comuniquem


entre si para trocar informações, acessar serviços, compartilhar arquivos e utilizar aplicações online.


Dentro os principais serviços, os mais conhecidos são:


**SERVIÇOS DA**


**INTERNET**


**DESCRIÇÃO**


**WORLD WIDE WEB**


**(WWW)**


Trata-se do serviço de visualização de páginas web organizadas em sites em que milhares


de pessoas possuem acesso instantâneo a uma vasta gama de informação online em


hipermídia que podem ser acessadas via navegador – é o serviço mais utilizado na


Internet. Em geral, esse serviço utiliza protocolos como HTTP e HTTPS.


**CORREIO**


**ELETRÔNICO**


Trata-se do serviço de composição, envio e recebimento de mensagens eletrônicas entre


partes de uma maneira análoga ao envio de cartas – é anterior à criação da Internet. Utiliza


tipicamente um modo assíncrono de comunicação que permite a troca de mensagens


dentro de uma organização. Esse serviço utiliza protocolos como POP3, IMAP e SMTP.


**ACESSO REMOTO**


Trata-se do serviço que permite aos usuários facilmente se conectarem com outros


computadores, mesmo que eles estejam em localidades distantes no mundo. Esse acesso


remoto pode ser feito de forma segura, com autenticação e criptografia de dados, se


necessário. Em geral, esse serviço utiliza protocolos como SSH, RDP, VNC.


**TRANSFERÊNCIA**


**DE ARQUIVOS**


Trata-se do serviço de tornar arquivos disponíveis para outros usuários por meio de


downloads e uploads. Um arquivo de computador pode ser compartilhado ou transferido


com diversas pessoas através da Internet, permitindo o acesso remoto aos usuários. Em


geral, esse serviço utiliza protocolos como FTP e P2P.


Esses são os serviços principais, mas existem muitos outros oferecidos via Internet (Ex: grupos de


discussão, mensagens instantâneas, bate-papo, redes sociais, computação em nuvem, entre outros).


**(CONSULPAM / Câmara de Juiz de Fora-MG – 2018) A possibilidade de redigir, enviar e**


receber mensagens de correio eletrônico é uma realidade criada já na fase inicial da ARPANET


(precursora da Internet) e é imensamente popular.


**_______________________**


**Comentários: o correio eletrônico (e-mail) foi um dos primeiros serviços desenvolvidos na ARPANET, ainda nos anos 1970, e**


**rapidamente se tornou uma das aplicações mais populares da rede (Correto).**


**(ESAF / Ministério da Integração – 2012) Os serviços de Internet mais populares e difundidos**


são:


a) Wide Worring Web, correio eletrônico, sequenciamento de arquivos, login remoto e desktop


remoto.


b) World Wide Web, correio eletrônico, transferência de arquivos, login remoto e desktop


remoto.


c) World Wide Web, comutação de servidores, transferência de arquivos, login remoto e


debugging remoto.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


10


164



<!-- Página 11 -->

**7**


d) World Wide Wedge, correio eletrônico, transferência de endereços, controle remoto e


desktop local.


e) Wood Wide Weed, controle eletrônico, transferência de arquivos, login remoto e backup


remoto.


**_______________________**


**Comentários: (a) Errado. "Wide Worring Web" está incorreto — o correto é "World Wide Web" — e "sequenciamento de arquivos"**


não é um serviço básico da Internet; (b) Correto. World Wide Web, correio eletrônico, transferência de arquivos (FTP), login remoto


(Telnet ou SSH) e desktop remoto são serviços amplamente populares e difundidos na Internet; (c) Errado. "Comutação de servidores"


e "debugging remoto" não estão entre os serviços mais populares da Internet; (d) Errado. "World Wide Wedge" e "transferência de


endereços" são termos incorretos ou inexistentes nesse contexto; (e) Errado. "Wood Wide Weed" e "controle eletrônico" são termos


**errados ou fora do escopo da Internet (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


11


164



<!-- Página 12 -->

**8**


## Classificação de Redes


## ABRANGÊNCIA GEOGRÁFICA


Em redes de computadores, a classificação de redes de acordo com a área de abrangência se refere ao


tamanho e à extensão geográfica que a rede cobre, ou seja, é a maneira de agrupar redes conforme o


espaço físico que elas interligam.


Uma rede de computadores pode ser classificada quanto à dimensão, tamanho ou abrangência de área


geográfica. Atenção: apesar de existir um certo consenso, não existem números exatos.


PAN (Personal Area Network)


**INCIDÊNCIA EM PROVA: BAIXA**


## DISTÂNCIA


ALGUNS CENTÍMETROS A POUCOS METROS


Trata-se de uma rede de computadores de alcance muito limitado, geralmente restrita a poucos metros,


destinada à comunicação entre dispositivos pessoais de um único usuário. Ela conecta equipamentos


como smartphones, tablets, laptops, fones de ouvido, smartwatches e impressoras, utilizando tecnologias


como Bluetooth, infravermelho ou conexões USB. Seu principal objetivo é facilitar o compartilhamento


rápido de dados e o uso de recursos entre dispositivos próximos, promovendo mobilidade, praticidade


e integração no dia a dia do usuário.


**Saiba mais:**


Um exemplo clássico de Personal Area Network (PAN) é quando uma pessoa conecta seu


smartphone ao seu fone de ouvido Bluetooth para ouvir música ou atender chamadas sem fio.


Nesse caso, a comunicação ocorre em um espaço pessoal, de curta distância, usando tecnologia


sem fio, e envolve apenas dispositivos pertencentes ao mesmo usuário.


Vejamos uma tabela com as principais características desse tipo de rede de computadores:


**CARACTERÍSTICAS**


**DE REDES PAN**


**DESCRIÇÃO**


**DEFINIÇÃO**


Rede pessoal que cobre uma área pequena, geralmente cerca de alguns metros.


**COBERTURA**


Alguns centímetros a poucos metros.


**FINALIDADE Conectar dispositivos pessoais de curto alcance.**


**VELOCIDADE Geralmente de alta velocidade devido à proximidade dos dispositivos.**


**TECNOLOGIAS**


Em geral, Bluetooth, Wi-Fi, USB.


**SEGURANÇA**


Geralmente mais segura devido à proximidade física.


**COMPLEXIDADE**


Menos complexa devido à simplicidade da conexão.


**ISOLAMENTO**


Fácil de isolar problemas devido à proximidade.


**APLICAÇÕES Conexão de dispositivos pessoais (Ex: fones de ouvido sem fio, teclados, etc).**


**(INSTITUTO VERBENA / IFG – 2022) Uma classificação para os tipos de redes de comunicação**


de dados, ou redes de computadores, e que é muito adotada na literatura técnica dessa área,


**PAN**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


12


164



<!-- Página 13 -->

**9**


leva em conta o alcance máximo de transmissão, seja por meio de cabo, seja sem fio.


Considerando o critério acima mencionado, a tecnologia de rede sem fio denominada


Bluetooth® é um exemplo de classificação do tipo:


a) Local Area Network (LAN).


b) Wide Area Network (WAN).


c) Personal Area Network (PAN).


d) Metropolitan Area Network (MAN).


**_______________________**


**Comentários: (a) Errado. LAN (Local Area Network) conecta dispositivos em áreas pequenas como edifícios ou escritórios, mas cobre**


distâncias maiores que o Bluetooth; (b) Errado. WAN (Wide Area Network) abrange grandes áreas geográficas, como cidades ou


países, muito além do alcance do Bluetooth; (c) Correto. PAN (Personal Area Network) é voltada para a comunicação em curtas


distâncias, geralmente alguns metros, como no caso do Bluetooth; (d) Errado. MAN (Metropolitan Area Network) cobre áreas urbanas


**inteiras, como bairros ou cidades, não se aplicando ao alcance limitado do Bluetooth (Letra C).**


**(QUADRIX / CRF-MA – 2021) Assinale a alternativa que apresenta a rede de curto alcance que**


permite a conexão de componentes sem a utilização de fios, como, por exemplo, a conexão de


um computador com uma impressora.


a) Wide Area Network


b) Storage Area Network


c) Personal Area Network


d) Metropolitan Area Network


e) Regional Area Network


**_______________________**


**Comentários: (a) Errado. Wide Area Network (WAN) conecta redes em grandes distâncias geográficas, como cidades ou países, não**


sendo focada em curto alcance; (b) Errado. Storage Area Network (SAN) é uma rede dedicada para o armazenamento de dados, sem


relação direta com redes de curto alcance e conexão de periféricos; (c) Correto. Personal Area Network (PAN) é destinada à conexão


de dispositivos próximos, como computador e impressora, geralmente sem fio e de curto alcance; (d) Errado. Metropolitan Area


Network (MAN) cobre áreas urbanas maiores, como uma cidade inteira, não sendo usada para conexões pessoais de curto alcance;


(e) Errado. Regional Area Network (RAN) não é uma classificação padrão de redes na literatura técnica de redes de computadores


**(Letra C).**


**(CIEE / TJ-RR – 2019) “Redes de Computadores, de curta distância (poucos metros), que têm**


como principal tecnologia o Bluetooth e permitem a conexão sem fio de fones de ouvido a


telefones celulares, assim como teclados e mouses sem fio a computadores dotados desta


tecnologia”. Trata-se de:


a) LAN (Local Área Network).


b) CAN (Campus Área Network)


c) PAN (Personal Área Network).


d) MAN (Metropolitan Área Network).


**_______________________**


**Comentários: (a) Errado. LAN (Local Area Network) cobre redes de pequeno a médio porte, como redes domésticas ou empresariais,**


mas com alcance maior que o descrito; (b) Errado. CAN (Campus Area Network) interliga redes em uma área como um campus


universitário ou base militar, com alcance bem superior ao de poucos metros; (c) Correto. PAN (Personal Area Network) conecta


dispositivos pessoais em curta distância, utilizando tecnologias como Bluetooth para comunicação sem fio; (d) Errado. MAN


**(Metropolitan Area Network) abrange áreas urbanas inteiras, conectando redes de diferentes edifícios em uma cidade (Letra C).**


LAN (Local Area Network)


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


13


164



<!-- Página 14 -->

**10**


## DISTÂNCIA


**DE ALGUMAS CENTENAS DE METROS A ALGUNS QUILÔMETROS**


Trata-se de uma rede de computadores limitada a uma área geográfica restrita, como uma residência, um


escritório, um laboratório, um prédio inteiro ou um campus universitário, permitindo que dispositivos


compartilhem dados e recursos de forma rápida e eficiente. As LANs são normalmente compostas por


computadores, impressoras, servidores e outros equipamentos interconectados por cabos ou por


conexões sem fio, apresentando baixa taxa de erros e elevada confiabilidade.


**Saiba mais:**


Um exemplo clássico de Local Area Network (LAN) é a rede interna de uma empresa, onde todos


os computadores dos funcionários, impressoras e servidores estão conectados entre si dentro do


mesmo escritório, permitindo o compartilhamento de arquivos, impressões e acesso à internet


de forma rápida, segura e confiável.


Vejamos uma tabela com as principais características desse tipo de rede de computadores:


**CARACTERÍSTICAS**


**DE REDES LAN**


**DESCRIÇÃO**


**DEFINIÇÃO**


Rede local que abrange uma área geográfica limitada (Ex: edifício ou campus).


**COBERTURA**


De algumas centenas de metros a alguns quilômetros.


**FINALIDADE Facilitar a comunicação dentro de uma organização local.**


**VELOCIDADE Alta velocidade dentro da rede local.**


**TECNOLOGIAS**


Em geral, Ethernet e Wi-Fi.


**SEGURANÇA**


Pode ser configurada com medidas de segurança, como firewalls.


**COMPLEXIDADE**


De complexidade moderada, dependendo do tamanho da rede.


**ISOLAMENTO**


Problemas podem ser isolados com relativa facilidade.


**APLICAÇÕES Uso em escritórios, escolas e redes corporativas locais.**


**(AMEOSC / Prefeitura de São João do Oeste-SC – 2023) "No contexto da informática, uma**


rede consiste em diversos processadores que estão interligados e compartilham recursos entre


si". (Tanenbaun, 2014). Os principais tipos de redes de computadores são: LAN, MAN, WAN,


WLAN. Assinale a seguir a alternativa que fala corretamente sobre as redes tipo LAN:


a) As LANs são redes de computadores que abrangem uma área restrita, como um escritório,


uma escola ou um prédio, permitindo a comunicação entre dispositivos próximos.


b) As LANs são redes de computadores que utilizam apenas tecnologias sem fio (Wi-Fi) para


conectar dispositivos dentro de uma área restrita, como um escritório ou uma casa.


c) As LANs são redes de computadores que conectam dispositivos em longas distâncias,


utilizando cabos submarinos e satélites para comunicação global.


d) As LANs são redes de computadores que abrangem uma ampla área geográfica, como um


país inteiro, permitindo a conexão entre diferentes regiões.


**_______________________**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


14


164



<!-- Página 15 -->

**11**


**Comentários: (a) Correto, ela realmente é projetada para abranger uma área geograficamente restrita, como um escritório, uma**


escola, um prédio ou uma residência, permitindo a comunicação entre dispositivos próximos; (b) Errado, elas podem empregar tanto


tecnologias com fio quanto sem fio, dependendo das necessidades e da infraestrutura do ambiente; (c) Errado, redes de longas


distâncias são chamadas de WAN (Wide Area Network); (d) Errado, elas abrangem áreas restritas e não têm a capacidade de conectar


**diferentes regiões ou países (Letra A).**


**(COMPERVE / TJ-RN – 2020) Um analista de Suporte Pleno foi designado para escolher a rede**


de computadores mais adequada, em relação à área geográfica, para instalação em um


laboratório do Tribunal de Justiça do RN. Foram estabelecidos alguns critérios para a escolha da


rede, que deveria ser utilizada para conexão de estações de trabalho em escritórios, para permitir


o compartilhamento de arquivos entre os membros e restringir o acesso apenas a quem estivesse


dentro do prédio. O tipo de rede adequado para atender a essa demanda é:


a) WAN.


b) MAN.


c) LAN.


d) PAN.


**_______________________**


**Comentários: (a) Errado. WAN (Wide Area Network) é usada para interligar redes em grandes áreas geográficas, como cidades ou**


países, não sendo apropriada para um único prédio; (b) Errado. MAN (Metropolitan Area Network) conecta redes em uma área


metropolitana, como entre diferentes prédios em uma cidade, e não é necessária para um único laboratório; (c) Correto. LAN (Local


Area Network) é ideal para conectar estações de trabalho em uma área restrita, como um prédio, permitindo compartilhamento


seguro de arquivos entre usuários locais; (d) Errado. PAN (Personal Area Network) é voltada para comunicação entre dispositivos


**pessoais em curtíssimas distâncias, como Bluetooth entre fones de ouvido e celulares (Letra C).**


MAN (Metropolitan Area Network)


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


## DISTÂNCIA


**ALGUMAS DEZENAS DE QUILÔMETROS**


Trata-se de uma rede de computadores que interliga diversos dispositivos e redes locais dentro de uma


área geográfica maior, geralmente abrangendo uma cidade. Seu objetivo é conectar múltiplas redes


próximas para permitir a troca rápida de dados e o compartilhamento de recursos em uma região


metropolitana. Elas possuem abrangência maior que a de uma rede local e menor que a de uma rede


extensa – que veremos a seguir.


Elas podem ser utilizadas, por exemplo, para integrar as unidades de uma mesma empresa espalhadas


pela cidade, instituições de ensino ou órgãos públicos, utilizando infraestruturas como cabos de fibra


óptica ou conexões sem fio de alta capacidade. Na imagem anterior, temos uma foto aérea de Brasília


com a localização de dezenas de filiais do Giraffas – essas filiais podem se conectar formando uma única


rede de área metropolitana espalhada em diferentes locais dentro de uma mesma cidade ou metrópole.


**Saiba mais:**


Um exemplo clássico de Metropolitan Area Network (MAN) é a rede que interliga todas as


unidades de uma universidade espalhadas por diferentes bairros de uma mesma cidade.


Outro exemplo é a rede de câmeras de monitoramento urbano que conecta diversos pontos de


uma cidade à central de controle da prefeitura.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


15


164



<!-- Página 16 -->

**12**


Vejamos uma tabela com as principais características desse tipo de rede de computadores:


**CARACTERÍSTICAS**


**DE REDES MAN**


**DESCRIÇÃO**


**DEFINIÇÃO**


Rede metropolitana que abrange uma cidade ou uma área metropolitana.


**COBERTURA**


Algumas dezenas de quilômetros.


**FINALIDADE Conectar redes locais dentro de uma área metropolitana.**


**VELOCIDADE Velocidade variável, dependendo da infraestrutura da rede.**


**TECNOLOGIAS**


Em geral, Ethernet e fibra óptica.


**SEGURANÇA**


Maior risco devido à extensão geográfica, exigindo segurança adicional.


**COMPLEXIDADE**


Moderadamente complexa devido à necessidade de infraestrutura metropolitana.


**ISOLAMENTO**


Pode ser desafiador isolar problemas devido à extensão geográfica.


**APLICAÇÕES Integração de redes locais em uma área metropolitana.**


**(VUNESP / ALESP – 2022) O aspecto principal que distingue as tecnologias de rede do tipo A**


das tecnologias de rede do tipo B é a escalabilidade, pois uma rede do tipo A deve ter a


capacidade de crescer o quanto for necessário para permitir a conexão de uma grande


quantidade de sites espalhados a grandes distâncias geográficas, com muitos computadores


presentes em cada site. A e B são, respectivamente:


a) LAN (Local Area Network) e WAN (Wide Area Network).


b) LAN (Local Area Network) e MAN (Metropolitan Area Network).


c) WAN (Wide Area Network) e LAN (Local Area Network).


d) PAN (Personal Area Network) e WMAN (Wireless Metropolitan Area Network).


e) PAN (Personal Area Network) e WAN (Wide Area Network).


**_______________________**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


16


164



<!-- Página 17 -->

**13**


**Comentários: escalabilidade é a capacidade de um sistema, rede, aplicativo ou recurso de expandir sua capacidade para acomodar**


um aumento crescente na carga de trabalho ou no volume de dados. Em termos mais simples, significa que um sistema escalável é


capaz de crescer e lidar com demandas crescentes sem perder desempenho ou eficiência.


As redes WAN são projetadas para abranger grandes distâncias geográficas e interconectar sites distribuídos globalmente, o que


requer escalabilidade para suportar muitos computadores em cada site. Por outro lado, as LANs são redes locais que normalmente


abrangem uma área geográfica restrita, como um escritório, escola ou prédio, e geralmente não precisam suportar a mesma escala


**que as WANs (Letra C).**


**(CEBRASPE / PC-AL – 2021) Rede metropolitana (MAN) é aquela que abrange uma grande área**


geográfica — com frequência um país ou continente — e contém um conjunto de máquinas cuja


finalidade é executar os programas (ou seja, as aplicações) do usuário.


**_______________________**


**Comentários: MAN não abrange uma grande área geográfica como um país ou continente, mas – sim – uma área geográfica menor,**


como uma cidade ou região metropolitana. Ademais, a definição menciona a execução de programas de usuário, o que não é o foco


principal de uma MAN. Seu objetivo principal é fornecer conectividade de rede eficiente em uma área metropolitana para facilitar a


**comunicação e o compartilhamento de recursos entre organizações localizadas nessa região (Errado).**


**(QUADRIX / CRP-MS – 2021) Uma MAN é uma rede doméstica que ocupa o espaço de uma**


sala. Ela é destinada à conexão de, no máximo, dois computadores.


**_______________________**


**Comentários: ela não se refere a uma rede doméstica ou uma rede que ocupa o espaço de uma sala. Trata-se de uma rede de**


comunicação de dados que abrange uma área geográfica maior do que uma rede local, como uma cidade ou uma região


metropolitana. Ela é projetada para conectar várias redes locais em uma área geográfica maior, permitindo a comunicação de dados


entre essas redes. Não há restrição para o número de computadores em uma rede metropolitana, e seu propósito é fornecer


**conectividade de rede em uma área metropolitana para instituições, empresas ou organizações (Errado).**


**(QUADRIX / CRO-AC – 2019) A Internet é uma rede do tipo MAN, pois consegue interligar**


computadores localizados em diferentes cidades por meio das linhas de comunicação fornecidas


pelas empresas de telecomunicação.


**_______________________**


**Comentários: a Internet não é classificada como uma rede do tipo MAN (Metropolitan Area Network). A Internet é, na verdade, uma**


rede global de escala muito maior e complexa, que se enquadra na categoria de WAN (Wide Area Network), ou seja, uma rede de


**longa distância que cobre vastas áreas geográficas, frequentemente de alcance global (Errado).**


**(CEBRASPE / PF – 2014) Embora apresentem abrangência ampla e sejam utilizadas para**


interligar cidades distantes, as redes MAN (Metropolitan Area Network) não utilizam tecnologias


de transmissão sem fio.


**_______________________**


**Comentários: embora as redes MAN (Metropolitan Area Networks) sejam tipicamente usadas para interligar cidades ou áreas**


metropolitanas, elas podem utilizar uma variedade de tecnologias de transmissão, incluindo tanto tecnologias com fio (cabeadas)


**quanto tecnologias sem fio. Ademais, se as cidades forem distantes, o ideal é utilizar uma WAN (Errado).**


WAN (Wide Area Network)


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


## DISTÂNCIA


**CENTENAS A MILHARES DE QUILÔMETROS**


Trata-se de uma rede de computadores utilizada para conectar e transmitir dados entre dispositivos


**localizados em uma grande área geográfica. E quando eu digo grande, é grande mesmo – podendo ser**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


17


164



<!-- Página 18 -->

**14**


entre estrados, países ou – até mesmo – entre continentes diferentes. O Programa Antártico Brasileiro


(PROANTAR) – por exemplo – realiza pesquisas nesse continente e envia os dados para o Brasil por meio


de uma Rede WAN.


Seu principal objetivo é possibilitar a comunicação e o compartilhamento de dados entre dispositivos


localizados a grandes distâncias. As WANs utilizam infraestruturas públicas e privadas, como linhas


telefônicas, cabos submarinos, satélites e redes de fibra óptica, e geralmente contam com provedores de


serviços de telecomunicações para a transmissão de dados.


**Saiba mais:**


Um exemplo clássico de Wire Area Network (WAN) é a própria Internet. A Internet conecta


milhões de redes e dispositivos ao redor do mundo, permitindo a comunicação e o


compartilhamento de informações entre pessoas e organizações localizadas em diferentes países


e continentes.


Vejamos uma tabela com as principais características desse tipo de rede de computadores:


**CARACTERÍSTICAS**


**DE REDES WAN**


**DESCRIÇÃO**


**DEFINIÇÃO**


Rede de grande área que pode abranger cidades, países ou até continentes.


**COBERTURA**


Centenas a milhares de quilômetros.


**FINALIDADE Conectar redes em diferentes locais geograficamente distantes.**


**VELOCIDADE Geralmente menor velocidade devido a longas distâncias.**


**TECNOLOGIAS**


Frame Relay, MPLS, Internet.


**SEGURANÇA**


Medidas de segurança rigorosas devido ao alcance e à exposição a ameaças.


**COMPLEXIDADE**


Complexa devido à escala global e aos diferentes tipos de tecnologia.


**ISOLAMENTO**


Requer ferramentas avançadas para isolar problemas em redes extensas.


**APLICAÇÕES Comunicação em escala regional, nacional ou global.**


**(IBFC / DETRAN-AM – 2022) Segundo MANZANO (2207) a rede de computadores que abrange**


um país, continente ou mesmo dois continentes, como a Internet, é considerada tipicamente


como sendo uma:


a) PAN


b) MAN


c) LAN


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


18


164



<!-- Página 19 -->

**15**


d) WAN


**_______________________**


**Comentários: (a) Errado. PAN (Personal Area Network) é destinada a conexões de dispositivos pessoais em curtas distâncias, como**


Bluetooth, não abrangendo grandes áreas geográficas; (b) Errado. MAN (Metropolitan Area Network) cobre áreas de tamanho


intermediário, como uma cidade, e não um país ou continente; (c) Errado. LAN (Local Area Network) conecta dispositivos em uma


área local limitada, como um escritório ou prédio, sem alcance continental; (d) Correto. WAN (Wide Area Network) abrange grandes


**áreas geográficas, como países ou continentes, sendo o tipo de rede da Internet (Letra D).**


**(QUADRIX / CFT – 2021) A Internet, que é uma rede global, é um exemplo de rede WAN (Wide**


Area Network).


**_______________________**


**Comentários: a Internet é um exemplo clássico de uma Rede WAN. Ela abrange uma grande área geográfica, conectando**


dispositivos em diferentes locais, como cidades, países ou mesmo continentes. A Internet é a maior rede WAN do mundo, conectando


**bilhões de dispositivos em todo o planeta, permitindo a troca de dados e comunicação entre eles (Correto).**


**(AOCP / UFFS – 2019) Para que possa ser implementada uma correta e adequada interconexão**


de redes de computadores, é muito importante definir que tipo de rede será construída e


utilizada para a comunicação. Dentro desse cenário, a rede a ser desenvolvida possui as


seguintes características: deve cobrir áreas geograficamente dispersas, abrangendo uma grande


área; deve possuir a interconexão de várias sub-redes de comunicação; e deve conter inúmeras


linhas de transmissão. Com base nas características apresentadas, qual é o melhor tipo de rede


para implementação?


a) MAN (Metropolitan Area Networks).


b) LAN (Local Area Networks).


c) WAN (Wide Area Networks).


d) PAN (Personal Area Networks).


e) VLAN (Virtual Local Area Networks).


**_______________________**


**Comentários: (a) Errado. MAN cobre áreas de tamanho médio, como uma cidade ou campus, não sendo adequada para áreas**


geograficamente muito dispersas; (b) Errado. LAN é usada para conectar dispositivos em uma área pequena e local, como um prédio,


sem abranger grandes distâncias; (c) Correto. WAN (Wide Area Networks) é ideal para cobrir áreas geográficas extensas, interligando


várias sub-redes com múltiplas linhas de transmissão; (d) Errado. PAN conecta dispositivos pessoais em curtíssimas distâncias, como


fones de ouvido e celulares, sendo inadequada para interconexões amplas; (e) Errado. VLAN é uma rede virtual criada dentro de uma


**LAN para segmentar grupos de dispositivos, não para cobrir grandes áreas (Letra C).**


**(CEBRASPE / MPC-PA – 2019) Considere que quatro empresas distintas, localizadas em países**


e continentes diferentes, tenham de acessar e compartilhar dados entre si. Essa demanda pode


ser atendida mediante a elaboração de projeto em que se conste a implementação de uma rede:


a) VoIP (voice over IP).


b) PGP (Pretty Good Privacy).


c) LAN (local area network).


d) SSL (secure sockets layer).


e) WAN (wide area network).


**_______________________**


**Comentários: (a) Errado. VoIP é uma tecnologia para transmissão de voz pela Internet, não um tipo de rede de comunicação entre**


empresas; (b) Errado. PGP é uma ferramenta de criptografia para proteger dados, não um tipo de rede para conexão entre empresas;


(c) Errado. LAN conecta dispositivos em áreas locais pequenas, como escritórios ou prédios, não entre países e continentes; (d)


Errado. SSL é um protocolo de segurança para transmissão de dados, não um tipo de rede de interligação geográfica; (e) Correto.


WAN (Wide Area Network) é o tipo de rede adequado para conectar empresas em diferentes países e continentes, permitindo o


**compartilhamento de dados (Letra E).**


Em suma, a classificação quanto à dimensão pode ser resumida na seguinte tabela:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


19


164



<!-- Página 20 -->

**16**


**TIPO DE REDE**


**SIGLA**


**DESCRIÇÃO**


**DISTÂNCIA**


**PERSONAL**


**AREA NETWORK**


**PAN**


Rede de computadores pessoal (celular,


tablet, notebook, entre outros).


De alguns centímetros a alguns


poucos metros.


**LOCAL**


**AREA NETWORK**


**LAN**


Rede de computadores de lares, escritórios,


prédios, entre outros.


De algumas centenas de metros a


alguns quilômetros.


**METROPOLITAN**


**AREA NETWORK**


**MAN**


Rede de computadores entre uma matriz e


filiais em uma cidade.


Cerca de algumas dezenas de


quilômetros.


**WIDE**


**AREA NETWORK**


**WAN**


Rede de computadores entre cidades,


países ou até continentes.


De algumas dezenas a milhares de


quilômetros.


Essa classificação representa tipos de redes classificadas pela área geográfica que


cobrem. Quando falamos em redes sem fio, acrescentamos o prefixo "W" (de


Wireless), mas – em questões de concurso — geralmente não se exige esse rigor


técnico. É muito comum enunciados simplesmente falarem "LAN" mesmo se


tratando de uma rede Wi-Fi doméstica, por exemplo, sem citar "WLAN". Nós temos


PAN e WPAN, LAN e WLAN, MAN e WMAN e WAN e WWAN.


**Saiba mais:**


A título de curiosidade, existem diversas outras classificações menos tradicionais (sua cobrança


é raríssima em prova). Vejamos algumas delas:


**| BAN (Body Area Network): refere-se a uma rede de sensores ligados ao corpo humano ou**


vestíveis (wearables), como smartwatches, monitores cardíacos, sensores de glicose, etc. A


comunicação geralmente ocorre via Bluetooth ou tecnologias semelhantes, e o objetivo é


monitorar e transmitir dados corporais em tempo real.


**| CAN (Campus Area Network): refere-se a uma rede que interliga diversas redes domésticas**


(LANs) dentro de um mesmo campus, como em uma universidade, hospital ou complexo


empresarial. Em regra, esse tipo de rede de computadores é maior que uma LAN, mas menor


que uma MAN.


**| SAN (Storage Area Network): refere-se a uma rede especializada em conectar servidores a**


dispositivos de armazenamento, em alta velocidade e segurança, normalmente usada em data


centers. (Apesar de ter "Area Network" no nome, não se refere a uma área geográfica, mas sim a


uma área lógica de armazenamento.)


**| GAN (Global Area Network): refere-se a uma rede que conecta diferentes redes ao redor do**


globo, sendo até mesmo maior que uma Wide Area Network (WAN). Em algumas oportunidades,


a própria internet pode ser chamada de Global Area Network (GAN) em contextos técnicos mais


específicos.


**| IAN (Interplanetary Area Network): refere-se a uma rede de internet espacial projetada para**


comunicação entre planetas, espaçonaves e estações espaciais. Sabe a Curiosity? Ela é um


veículo-sonda que está percorrendo a superfície de Marte desde 2012 e enviando dados para a


Terra em uma rede de área interplanetária de alguns milhões de quilômetros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


20


164



<!-- Página 21 -->

**17**


## Web (WWW)


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


Web é uma contração do termo World Wide Web (WWW). Muito cuidado: alguns alunos confundem


Internet com Web. A Internet é o conjunto de redes, cabos, satélites, roteadores, protocolos (como


TCP/IP) que permitem a conexão e a troca de dados entre dispositivos no mundo inteiro; já a Web é o


conjunto de páginas, sites e conteúdos acessados por navegadores (Ex: Google Chrome, Mozilla Firefox


e Microsoft Edge) utilizando o protocolo HTTP/HTTPS. Vejamos alguns exemplos:


**Saiba mais:**


A Internet pode ser vista como uma vasta rede rodoviária que conecta cidades, estados e países.


Essas estradas permitem que você vá de um lugar para outro, independentemente de qual seja


o seu destino. Nessa rede rodoviária, você pode dirigir um carro, andar de bicicleta, caminhar,


pegar um ônibus ou usar qualquer outro meio de transporte que desejar. A estrutura das estradas


e rodovias é o que torna tudo isso possível.


Agora, pense na web como lojas, casas, escritórios e pontos de interesse que você encontra ao


longo das estradas da Internet. Cada loja ou local representa um site da web, e você pode visitá-


los para obter informações, fazer compras, se divertir, entre outros. Os sites da web são destinos


ao longo da estrada.


**COMPONENTES**


**DA WEB**


**DESCRIÇÃO**


**HIPERTEXTO**


A Web é baseada em documentos que contêm links (hiperlinks) para outros documentos


relacionados. Isso permite que os usuários naveguem de uma página para outra,


seguindo os links.


**URL**


Cada documento ou recurso na Web é identificado por um URL exclusivo, que é um


**endereço usado para acessar o recurso em um navegador.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


21


164



<!-- Página 22 -->

**18**


**NAVEGADORES DA**


**WEB**


São aplicativos que permitem aos usuários visualizar e interagir com documentos da


Web. Exemplos populares de navegadores incluem o Google Chrome, Mozilla Firefox,


Microsoft Edge e Safari.


**PROTOCOLOS DE**


**COMUNICAÇÃO**


A Web utiliza protocolos de comunicação, como HTTP (Hypertext Transfer Protocol) e


**HTTPS (HTTP Secure), para transferir dados entre navegadores e servidores web.**


**SERVIDORES WEB**


São computadores que hospedam documentos e recursos da Web. Eles respondem às


**solicitações dos navegadores e fornecem os conteúdos solicitados.**


**PÁGINAS DA WEB**


São documentos criados usando linguagens de marcação, como HTML (Hypertext


Markup Language). As páginas da web podem conter texto, imagens, links e outros


elementos interativos.


**MOTORES DE**


**BUSCA**


São ferramentas que ajudam os usuários a encontrar informações na Web, indexando e


**classificando páginas da web com base em palavras-chave.**


**(COTEC / Prefeitura de São Francisco-MG – 2020) Os termos internet e World Wide Web**


(WWW) são frequentemente usados como sinônimos na linguagem corrente, e não são porque:


a) a internet é uma coleção de documentos interligados (páginas web) e outros recursos,


enquanto a WWW é um serviço de acesso a um computador.


b) a internet é um conjunto de serviços que permitem a conexão de vários computadores,


enquanto WWW é um serviço especial de acesso ao Google.


c) a internet é uma rede mundial de computadores especial, enquanto a WWW é apenas um dos


muitos serviços que funcionam dentro da internet.


d) a internet possibilita uma comunicação entre vários computadores, enquanto a WWW, o


acesso a um endereço eletrônico.


e) a internet é uma coleção de endereços eletrônicos, enquanto a WWW é uma rede mundial de


computadores com acesso especial ao Google.


**_______________________**


**Comentários: (a) Errado. A internet não é apenas uma coleção de documentos, e a WWW também não é simplesmente um serviço**


de acesso a um computador; (b) Errado. WWW não é um serviço de acesso exclusivo ao Google; é uma plataforma de acesso a


conteúdos em toda a internet; (c) Correto. A internet é uma vasta rede mundial de computadores interconectados, enquanto a World


Wide Web (WWW) é apenas um dos muitos serviços que operam sobre essa rede, permitindo acesso a páginas e documentos; (d)


Errado. A definição é incompleta e confusa em relação ao que a WWW realmente representa; (e) Errado. A internet não é apenas


**uma coleção de endereços eletrônicos, e a WWW não é restrita a acesso ao Google (Letra C).**


Agora vamos falar um pouco sobre as gerações da web (note que elas não se excluem, elas se


sobrepõem). Vamos vê-las em detalhes...


### Web 0.0


Em março de 1989, a World Wide Web teve a primeira especificação composta pelo Protocolo HTTP e a


Linguagem HTML lançada por Tim Berners-Lee. Até então, a web era uma fonte de acesso a informações,


onde páginas de hipertexto (textos com links), de conteúdo estático, escritas por jornalistas e outros


profissionais eram publicadas em Servidores Web e podiam apenas ser lidas pelos demais usuários.


Galera, vocês querem conhecer a primeira página web da história? Segue o link abaixo:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


22


164



<!-- Página 23 -->

**19**


## HTTP://INFO.CERN.CH/HYPERTEXT/WWW/THEPROJECT.HTML


Em 1991, a página web acima era a única do mundo; em 1994, já havia 2.738 páginas web – inclusive o


Yahoo!; em 1998, já havia 2.410.067 páginas web – inclusive o Google; em 2001, já havia 29.254.370


páginas web – inclusive a Wikipedia; em 2005, já havia 64.780.617 páginas web – inclusive o Youtube; em


2008, já havia 172.338.776 páginas web – inclusive o Dropbox; e em 2018, temos 1.805.260.010 páginas


web – inclusive o Estratégia Concursos!


### Web 1.0


A Web 1.0 é considerada a primeira geração da internet pública, surgida no início dos anos 1990,


especialmente após a criação da Web. Essa fase da web era caracterizada por páginas estáticas, ou seja,


documentos que eram criados em HTML e exibidos para os usuários de forma fixa, sem interação


significativa. Os sites funcionavam basicamente como cartões de visita online: forneciam informações


para leitura, mas não havia possibilidade real de interação entre o visitante e o conteúdo. As páginas eram


simples, muitas vezes com texto, imagens básicas e poucos recursos gráficos.


**Saiba mais:**


Imagine a Web 1.0 como uma grande biblioteca virtual. Nessa biblioteca, você pode encontrar


uma enorme quantidade de livros e revistas, mas eles são todos impressos e não podem ser


alterados. Você pode navegar pelos corredores, pegar um livro e lê-lo, mas não pode escrever


ou adicionar suas próprias anotações nos livros. A biblioteca é um recurso de leitura valioso, mas


é estática, sem interatividade.


Nesse cenário, as empresas e instituições são como os curadores da biblioteca, selecionando e


disponibilizando informações para os visitantes. Os visitantes podem encontrar informações


úteis, mas não têm a capacidade de contribuir com seu próprio conteúdo ou interagir com outros


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


23


164



<!-- Página 24 -->

**20**


visitantes. A Web 1.0 é semelhante a essa biblioteca digital, onde o conteúdo é fornecido para


leitura, mas não há recursos avançados de interatividade, colaboração ou personalização.


Na Web 1.0, os usuários eram meros consumidores de conteúdo, sem participação ativa no processo de


criação ou modificação das informações disponíveis. As empresas, universidades e governos eram os


principais produtores de conteúdo e a comunicação era unidirecional: do site para o usuário. Ferramentas


de busca ainda eram bastante limitadas, e para encontrar informações era comum usar diretórios


organizados manualmente. Apesar dessas limitações, essa fase foi fundamental para democratizar o


acesso à informação e pavimentar o caminho para as evoluções que viriam a seguir, como a Web 2.0, que


introduziu a participação ativa dos usuários.


**(QUADRIX / SEDF – 2022) A Web 1.0 foi a primeira fase de desenvolvimento da Web, na qual o**


volume de usuários com acesso à rede era alto.


**_______________________**


**Comentários: a Web 1.0, na verdade, foi a primeira geração da World Wide Web, caracterizada pelo acesso predominantemente de**


leitura. Nessa fase, os usuários podiam acessar informações estáticas na forma de páginas da web, mas não tinham as mesmas


capacidades de interação e contribuição que as gerações subsequentes, como a Web 2.0. Logo, a Web 1.0 não se destacou pelo alto


**volume de usuários com acesso à rede, mas sim pela limitação da interatividade e da contribuição dos usuários (Errado).**


**(QUADRIX / CREF3 – 2023) A web 1.0 é a terceira fase da web, que está sendo vivenciada hoje:**


ela é marcada pelo uso da inteligência artificial, para que os computadores executem, de forma


automática, funções que antes seriam executadas pelo usuário.


**_______________________**


**Comentários: a descrição apresentada na afirmação não corresponde à Web 1.0. A Web 1.0 é, na verdade, a primeira fase da web,**


que se estendeu até meados dos anos 2000. Nessa fase, a web era caracterizada principalmente pela apresentação de informações


estáticas e não interativas. Não havia um uso generalizado de inteligência artificial para automação de funções. A afirmação se


assemelha mais à descrição da Web 3.0, que se refere à web semântica e à automação inteligente de tarefas por meio de máquinas


**e algoritmos (Errado).**


### Web 2.0


A Web 2.0 marca uma nova era na internet, surgida no início dos anos 2000, caracterizada principalmente


pela interatividade e pela colaboração dos usuários. Diferente da Web 1.0, em que as páginas eram


estáticas e o usuário apenas consumia conteúdo, na Web 2.0 os próprios usuários passaram a criar,


compartilhar e modificar informações em tempo real. Redes sociais, blogs, fóruns, wikis (como a


Wikipédia) e plataformas de vídeos (como o YouTube) são exemplos claros dessa nova fase, onde a


comunicação passou a ser bidirecional: usuários não apenas recebem conteúdo, mas também produzem


conteúdo para outros usuários.


**Saiba mais:**


Imagine a Web 2.0 como uma biblioteca em que você não apenas lê os livros, mas pode adicionar


seus próprios capítulos, comentários e até mesmo escrever seus próprios livros. Além disso, você


pode se conectar com outros leitores, discutir ideias, fazer recomendações e criar novas histórias


juntos. É como se a biblioteca se transformasse em um espaço de colaboração ativa, onde todos


são autores e leitores ao mesmo tempo.


Da mesma forma, a Web 2.0 permitiu que os usuários não apenas consumissem informações,


mas também as criassem, compartilhassem e colaborassem em um ambiente online, tornando a


internet mais interativa e participativa. É uma mudança de uma web estática e informativa para


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


24


164



<!-- Página 25 -->

**21**


uma web dinâmica e social, onde os usuários desempenham um papel ativo na criação e


compartilhamento de conteúdo.


O conceito de Web 2.0 trouxe também a popularização de aplicações dinâmicas baseadas em


tecnologias como JavaScript, AJAX e XML, permitindo a criação de sites muito mais interativos e


responsivos. Nesse novo ambiente, surgiram grandes plataformas de redes sociais, comércio eletrônico


e serviços baseados em nuvem, transformando a internet em um espaço de intensa colaboração,


personalização e interação social. Em resumo, a Web 2.0 transformou a internet em uma plataforma


participativa, onde o usuário é tanto consumidor quanto produtor de informação.


**(CONSULPLAN / TJM-MG – 2021) Alguns recursos das mídias sociais estão inovando os**


processos de comunicação organizacional de empresas e instituições. Quais características


fazem parte dos critérios de identificação do ambiente da WEB 2.0?


a) Compartilhamento de imagens.


b) Predomínio do emissor sobre o controle do conteúdo.


c) Compartilhamento de conteúdo, opiniões, ideias e mídias, possibilitando conversações


d) Baixa capacidade de personalização do conteúdo e baixa intervenção do usuário ou receptor


no conteúdo da comunicação.


**_______________________**


**Comentários: (a) Errado, essa é uma característica da Web 2.0, mas não é a característica que a identifica; (b) Errado, há uma**


democratização do conteúdo, permitindo que os usuários tenham mais controle e influência sobre o conteúdo compartilhado, ao


contrário do predomínio exclusivo do emissor; (c) Correto, a Web 2.0 é marcada pelo compartilhamento de conteúdo, pela


interatividade e pela participação ativa dos usuários, que podem compartilhar suas opiniões, ideias e mídias, bem como engajar-se


em conversas e colaboração online; (d) Errado, a Web 2.0 é caracterizada por uma maior capacidade de personalização e interação


**dos usuários com o conteúdo, o que a torna uma descrição inadequada desse ambiente (Letra C).**


**(QUADRIX / CRT4 – 2022) Os princípios da Web 2.0 desmotivam o público a participar da**


construção e da customização de serviços e mensagens.


**_______________________**


**Comentários: os princípios da Web 2.0, na verdade, têm o efeito oposto: eles incentivam ativamente o público a participar da**


construção e da customização de serviços e mensagens. A Web 2.0 é caracterizada pela colaboração, interatividade e participação


dos usuários na criação e compartilhamento de conteúdo online, o que a torna uma abordagem muito mais aberta e envolvente em


**comparação com a Web 1.0 (Errado).**


**(FUNCERN / Câmara de Natal-RN – 2023) É um conjunto de arquiteturas e ferramentas, na**


Internet, que permite gerar uma inteligência coletiva, baseando-se no conteúdo produzido pelos


próprios usuários. Essa descrição conceitua:


a) WIKI


b) TAGS


c) WEB 2.0


d) WEB 1.0


**_______________________**


**Comentários: (a) Errado. Wiki é uma ferramenta colaborativa específica (como a Wikipédia), mas não representa o conceito geral**


descrito na questão; (b) Errado. Tags são marcadores usados para classificar conteúdos na internet, não o conceito amplo de


inteligência coletiva; (c) Correto. A Web 2.0 descreve a evolução da internet para plataformas que permitem maior interação e


colaboração dos usuários, gerando inteligência coletiva com conteúdos criados e compartilhados; (d) Errado. A Web 1.0 refere-se à


**internet inicial, onde os usuários eram apenas consumidores de conteúdo, sem participação ativa na criação (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


25


164



<!-- Página 26 -->

**22**


### Web 3.0


A Web 3.0, também chamada de Web Semântica, é considerada a próxima evolução da internet,


buscando tornar a interação online mais inteligente, autônoma e personalizada. Diferente da Web 2.0,


que enfatizou a colaboração e a criação de conteúdo pelos usuários, a Web 3.0 propõe que as máquinas


entendam e processem as informações de maneira mais próxima à interpretação humana. Isso é possível


graças ao uso de tecnologias como inteligência artificial (IA), blockchain, big data e machine learning, que


permitem que os sistemas sejam capazes de interpretar o contexto e o significado dos dados, e não


apenas lê-los de forma literal.


**Saiba mais:**


Agora, a biblioteca é inteligente o suficiente para entender o conteúdo de cada livro. Ela sabe o


enredo, os personagens, as informações-chave e como os livros se relacionam uns com os outros.


Quando você faz uma pergunta ao bibliotecário, ele não apenas recomenda os livros certos, mas


também pode dizer coisas como "Há um livro que menciona isso que você está procurando na


seção de história, mas também pode estar relacionado à política na seção de não ficção".


A biblioteca está interconectada e usa inteligência artificial para fornecer informações


significativas instantaneamente. Então, na analogia, a Web 1.0 é como uma biblioteca sem


catálogo, a Web 2.0 é como uma biblioteca com etiquetas e um bibliotecário eficiente, e a Web


3.0 é como uma biblioteca ultra-inteligente que compreende o conteúdo de todos os livros e


fornece respostas detalhadas com base em seu conhecimento profundo.


Na prática, a Web 3.0 busca oferecer experiências mais personalizadas, respostas mais relevantes e


serviços mais descentralizados. Aplicações como assistentes virtuais (ex: Siri, Alexa), contratos inteligentes


baseados em blockchain e o conceito de identidade digital descentralizada são exemplos de iniciativas


alinhadas à visão da Web 3.0. Além disso, na Web 3.0, o controle dos dados tende a ser devolvido aos


usuários, promovendo mais privacidade, autonomia e segurança em um ambiente mais transparente e


descentralizado.


**GERAÇÕES DA WEB**


**WEB 1.0**


**WEB 2.0**


**WEB 3.0**


**INTERATIVIDADE**


**Baixa**


**Alta**


**Muito Alta**


**CONTEÚDO**


Estático e somente leitura


Dinâmico, com feedback


do usuário


**Inteligente, com semântica**


**USUÁRIOS**


**Consumidores passivos**


**Produtores de conteúdos**


**Participantes ativos**


**SOCIALIZAÇÃO**


Ausente


Integração de redes


**sociais**


Integração com IA e


Internet das Coisas


**EXPERIÊNCIA DO**


**USUÁRIO**


Limitada


Melhorada e


personalizada


**Altamente personalizada**


**TECNOLOGIA**


HTML


AJAX, APIs e RSS


IA e Aprendizado de


Máquina


**EXEMPLOS**


Sites estáticos de início da


web


Redes sociais, blogs e


wikis


**Assistentes virtuais**


**PRINCIPAIS**


**APLICAÇÕES**


Sites informativos e


institucionais


Redes sociais e


colaboração online


Assistentes virtuais e


Internet das Coisas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


26


164



<!-- Página 27 -->

**23**


**(CEPUERJ / UERJ – 2022) A Web 3.0 é identificada como web:**


a) pragmática


b) semântica


c) semiótica


d) ubíqua


**_______________________**


**Comentários: (a) Errado. Web pragmática não é um termo reconhecido para identificar a evolução da internet; (b) Correto. A Web**


3.0 é conhecida como a Web Semântica, pois visa dar significado aos dados, permitindo que as máquinas compreendam e processem


as informações de forma mais inteligente; (c) Errado. Semiótica é o estudo dos signos e símbolos, não o conceito usado para definir


a Web 3.0; (d) Errado. Embora a Web 3.0 também tenha características de ubiquidade (acesso em qualquer lugar), o termo mais


**adequado e consagrado é Web Semântica (Letra B).**


**(QUADRIX / SEDF – 2022) A Web 3.0, alcunhada como Web semântica por Tim Berners-Lee,**


aumenta a capacidade de busca e autorreconhecimento dos conteúdos por meio de metadados.


**_______________________**


**Comentários: a Web 3.0 de fato envolve o uso de metadados para aumentar a capacidade de busca e autorreconhecimento dos**


conteúdos na internet. Metadados são informações que descrevem outros dados, ajudando a máquina a entender o contexto e o


significado dos dados, o que, por sua vez, melhora a precisão da busca e a interpretação das informações na web. Tim Berners-Lee


é um dos pioneiros na promoção da web semântica e do uso de metadados para tornar a internet mais inteligente e significativa


**(Correto).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


27


164



<!-- Página 28 -->

**24**


## Camadas da Web


**INCIDÊNCIA EM PROVA: MÉDIA**


A web pode ser dividida em camadas que refletem diferentes níveis de acessibilidade, funcionalidade e


infraestrutura. Vejamos:


### Surface Web


## SURFACE WEB


Trata-se da parte da internet que está indexada por mecanismos de busca tradicionais, tais como: Google,


Bing e Yahoo. A Surface Web é a parte da web que pode ser acessada livremente por qualquer pessoa


usando navegadores comuns. Trata-se da camada visível da web, composta por páginas públicas, que


não exigem autenticação especial (como login e senha) para serem acessadas.


A Surface Web (também chamada de Web Navegável) é a parte da internet que é visível, acessível


publicamente e indexada por motores de busca tradicionais (Ex: Google, Bing e Yahoo) sem a


necessidade de autenticação (Ex: Login e Senha). Esses buscadores possuem rastreadores, isto é,


pequenos programas que percorrem a internet e adicionam páginas ao índice de pesquisa, tornando-as


acessíveis a qualquer pessoa que faça uma busca.


**Saiba mais:**


Imagine a internet como um enorme iceberg: a ponta do iceberg, aquela parte visível acima do


mar, é a Surface Web. É onde estão os sites que qualquer pessoa pode ver facilmente. Já a parte


submersa, escondida debaixo da água, é a Deep Web (e uma parte menor ainda dela é a Dark


Web). Assim como a maior parte do iceberg está oculta, a maior parte da internet também não é


visível para buscadores comuns.


Por exemplo, se você pesquisar sobre um site como o Estratégia, ele aparecerá nos resultados porque foi


indexado pelo buscador. Isso significa que ele está na Surface Web, a parte da web navegável e aberta,


que qualquer pessoa pode acessar diretamente por um navegador tradicional sem precisar de login,


senha, permissão ou navegador especial – ela é como uma vitrine pública. Apesar de parecer enorme, a


Surface Web representa apenas cerca de 4% de toda a internet. A maior parte da informação online (como


arquivos protegidos, áreas internas de sites, bases acadêmicas e bancos de dados) está na Deep Web.


**SURFACE WEB**


**DESCRIÇÃO**


**ACESSIBILIDADE**


Facilmente acessível por meio de mecanismos de busca e navegadores padrão de forma


**direta e sem login obrigatório.**


**CONTEÚDO**


**PÚBLICO**


**Compreende sites, páginas e conteúdo que são acessíveis ao público em geral.**


**INDEXAÇÃO Os motores de busca, como Google e Bing, indexam e exibem o conteúdo da Surface**


Web em resultados de pesquisa.


**INFORMAÇÕES**


**VISÍVEIS**


Notícias, blogs, lojas online, fóruns públicos e outros tipos de sites podem ser


encontrados na Surface Web.


**SEM RESTRIÇÕES**


**SIGNIFICATIVAS**


Os usuários podem navegar e acessar conteúdo sem a necessidade de credenciais ou


permissões especiais.


**EXEMPLOS**


**Páginas de notícias, blogs, lojas online e outros sites acessíveis ao público em geral.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


28


164



<!-- Página 29 -->

**25**


**(UECE-CEV / DETRAN-CE – 2018) A zona obscura na Internet, inacessível através dos**


mecanismos mais populares de busca como o Google e o Bing é denominada:


a) Gray web.


b) Deep web.


c) Surface Web.


d) Navegação anônima.


**_______________________**


**Comentários: (a) Errado, esse termo sequer existe; (b) Errado, a zona obscura fica na Dark Web; (c) Errado, essa é a web navegável**


e acessível aos mecanismos de buscas; (d) Errado, a navegação anônima apenas impede que o browser salve alguns dados de


navegação. A questão foi anulada sob a seguinte justificativa:


“A questão pergunta como se denomina a zona obscura da Internet, inacessível ao Google e aos demais motores de busca. A resposta


dada como correta no gabarito é “Deep Web”. Os requerentes alegam que a zona obscura da grande rede é conhecida como “Dark


Web” e não “Deep Web”. De fato, nem todos os sites têm suas informações acessíveis ao Google. Dados como extrato bancário,


conteúdo de e-mails, histórico escolar etc não são normalmente indexados pelos motores de busca tradicionais, formando a assim


chamada “Deep Web”. Já a zona obscura da Internet, onde dizem estar o submundo da rede, e que normalmente só é acessível por


**meio de ferramentas especiais de anonimato como o navegador Tor, é realmente conhecida como “Dark Web” (Anulada).**


### Deep Web


## DEEP WEB


Trata-se da parte da internet que não está indexada pelos mecanismos de busca convencionais, como


Google, Bing ou Yahoo. São páginas e conteúdos que não aparecem nas pesquisas e que geralmente


exigem alguma forma de autenticação, como login e senha, para serem acessados. Apesar da fama, a


Deep Web é composta, em sua maioria, por conteúdos legítimos, como bancos de dados acadêmicos,


sistemas internos de empresas, contas bancárias online, e arquivos privados.


A Deep Web é a parte da internet que não é indexada pelos motores de busca comuns como Google,


Bing ou Yahoo. Trata-se do conjunto de páginas, bases de dados e conteúdos online que não aparecem


em pesquisas tradicionais, mas que ainda são legítimos e utilizados no dia a dia. Ela é invisível para todos


aqueles que não tenham autorização para acessá-la. Muito cuidado: é comum vermos manchetes em


jornais associando crimes ou atividades ilegais à Deep Web, sendo que o correto seria Dark Web.


**Saiba mais:**


Voltando à analogia do iceberg: se a Surface Web é a ponta visível do iceberg acima da água, a


Deep Web é a parte submersa, bem maior e que abriga documentos, registros e informações


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


29


164



<!-- Página 30 -->

**26**


protegidas. Assim como a maior parte do iceberg está debaixo d'água e é invisível sem


mergulhar, a maior parte da internet real está escondida na Deep Web, longe dos motores de


busca.


A maior parte da Deep Web é composta por conteúdos normais, que estão protegidos porque exigem


autenticação (login e senha) ou simplesmente porque não foram "rastreados" por buscadores. Você


acessa a Deep Web toda vez que acessa seu e-mail pessoal, toda vez que você entra na área de aluno do


Estratégia, toda vez que você acessa sua conta corrente no banco, toda vez que você acessa a intranet da


empresa em que trabalha — não há nada de ilegal!


**DEEP WEB**


**DESCRIÇÃO**


**CONTEÚDO NÃO**


**INDEXADO**


O conteúdo da Deep Web não é indexado pelos mecanismos de busca tradicionais, o


que o torna invisível nas pesquisas comuns.


**REQUER**


**AUTENTICAÇÃO**


Muitos sites da Deep Web exigem credenciais ou autenticação para acessar, tornando


o conteúdo acessível apenas a usuários autorizados.


**INFORMAÇÕES**


**CONFIDENCIAIS**


Inclui informações privadas, como dados de empresas, registros médicos, sistemas de


gerenciamento de bibliotecas e muito mais.


**NÃO ACESSÍVEL POR**


**LINKS COMUNS**


Você não pode simplesmente clicar em um link para acessar o conteúdo da Deep Web;


geralmente, precisa de informações de login ou URLs específicas.


**VARIEDADE DE**


**CONTEÚDO**


A Deep Web abrange uma ampla gama de informações, desde bancos de dados


privados a sistemas de gerenciamento de conteúdo corporativo.


A Deep Web é, portanto, necessária e legítima para proteger informações privadas e confidenciais. No


entanto, não é uma garantia inquebrável de privacidade. Toda vez que acessamos uma página por meio


de um navegador comum, nosso computador se comunica com o servidor que armazena a página que


desejamos acessar. Essa conexão entre computador e servidor percorre uma rota que passa por diversos


intermediários ao redor do planeta, deixando rastros quem podem ser utilizados para descobrir quem


está acessando e o que está acessando.


### Dark Web


## DARK WEB


Trata-se da parte da Deep Web que só pode ser acessada por meio de softwares e redes específicas,


como o Navegador Tor. Ela foi projetada para garantir anonimato completo tanto para quem acessa


quanto para quem hospeda os conteúdos. A Dark Web é conhecida por abrigar conteúdos e serviços que


não estão disponíveis na internet comum, podendo incluir desde fóruns privados e troca de informações


sigilosas até atividades ilegais, como comércio de drogas, armas e dados roubados.


A Dark Web é uma parte da Deep Web que foi deliberadamente oculta e só pode ser acessada usando


softwares, configurações ou autorizações específicas, como o navegador Tor. Ela é projetada para


oferecer anonimato total tanto para quem hospeda os sites quanto para quem os acessa. Enquanto a


Deep Web é simplesmente "não indexada", a Dark Web é propositalmente escondida para proteger


identidades e garantir anonimato.


Ela foi criada originalmente para permitir a comunicação segura e privada (por exemplo, para jornalistas


em regimes autoritários ou para proteger dissidentes políticos). No entanto, como o anonimato é


garantido, a Dark Web também acabou atraindo atividades ilegais, como venda de drogas e armas,


hackers oferecendo serviços ilícitos, comércio de documentos falsificados, fóruns criminosos, entre


outros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


30


164



<!-- Página 31 -->

**27**


**Saiba mais:**


Usando a analogia do iceberg, a Surface Web é a ponta visível; Deep Web é o que está submerso


e protegido; e a Dark Web é como cavernas escondidas dentro do iceberg — lugares difíceis de


encontrar, que exigem equipamento especial para serem acessados. É como se existisse um


mundo subterrâneo secreto, acessível só para quem sabe exatamente como chegar lá.


Apesar disso, nem tudo na Dark Web é criminoso. Existem usos legítimos: ativistas, jornalistas e cidadãos


vivendo sob censura utilizam a Dark Web para se comunicar livremente e com segurança. A Dark Web


não é indexada por mecanismos de busca comuns e nem possuem um endereço comum2, logo é


basicamente invisível e praticamente impossível de ser rastreada. Para acessá-la, é necessário se conectar


a uma rede específica – a mais famosa se chama Tor.


Essa rede foi inicialmente um projeto militar americano para se comunicar sem que outras nações


pudessem descobrir informações confidenciais. A Dark Web não é acessível por meio de navegadores


tradicionais como Chrome, Firefox, entre outros (exceto com configurações específicas de proxy). Para


acessar a Rede Tor, é necessário utilizar um navegador específico – também chamado de Tor – que


permite acessar qualquer página da web.


Na China, o Google e muitos de seus serviços, como Gmail, Google Maps e YouTube, são


bloqueados pelo Grande Firewall do governo. No entanto, algumas pessoas conseguem


contornar essa restrição usando VPNs (Redes Privadas Virtuais) e a Deep Web. Na China, existem


fóruns e plataformas específicas na Dark Web (Ex: Deepmix e o Chang’na) que são populares


entre os usuários chineses. Esses espaços permitem discussões anônimas e até transações,


muitas vezes envolvendo criptomoedas


**(CEBRASPE / ABIN – 2018) O uso de domínios web de final .on e de roteadores em formato de**


proxy são características da dark web.


**_______________________**


**Comentários: na dark web, os domínios geralmente terminam com .onion, e o acesso é feito por meio de redes específicas, como a**


rede Tor, que utiliza roteamento em camadas (e não simplesmente proxies comuns) para garantir o anonimato (Errado).


O Navegador Tor direciona as requisições de uma página através de uma rota que passa por uma série


de servidores proxy da Rede Tor operados por milhares de voluntários em todo o mundo, tornando o


endereço IP não identificável e não rastreável3. Vocês não precisam entender como isso funciona, vocês


só precisam entender que os dados passam por uma série de camadas de encriptação de modo que seja


praticamente impossível identificar de onde veio a requisição.


2 Na Dark Web, as páginas não usam os domínios tradicionais como .com, .org, .net, ou domínios nacionais como .br (para o Brasil). Em vez disso,


**muitos sites da Dark Web usam o domínio .onion (Exemplo: http://3g2upl4pq6kufc4m.onion ou http://msydqstlz2kzerdg.onion).**


**3 O nome Tor vem de The Onion Router (O Roteador Cebola) porque os dados passam por diversas camadas de encriptação como em uma cebola.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


31


164



<!-- Página 32 -->

**28**


Como exige-se todo esse processo, a Rede Tor é considerada lenta. Não ache que utilizá-la será igual


quando você navega em seus sites normais por meio de navegadores tradicionais. Vejam só:


- Cada pacote de dados passa por pelo menos três servidores em diferentes locais do mundo antes de


chegar ao destino final e cada salto adiciona atraso (latência);


- Cada vez que seu dado passa por um servidor, ele é descriptografado parcialmente e depois reenviado.


Esse processo de criptografar e descriptografar camadas adiciona um tempo de processamento;


- Os servidores da rede são, em sua maioria, mantidos por voluntários, logo nem sempre eles têm banda


larga muito rápida ou servidores potentes;


- O número de pessoas querendo usar a rede é muito maior do que a quantidade de nós disponíveis. Por


conta de tudo isso, há grande lentidão na rede.


**DARK WEB**


**DESCRIÇÃO**


**ACESSIBILIDADE**


A Dark Web é acessada por meio de redes criptografadas, como o Tor (The Onion


Router), que requerem software especial para acesso.


**CONTEÚDO ILEGAL**


**E OBSCURO**


Inclui sites que hospedam atividades ilegais, como tráfico de drogas, armas, venda de


informações roubadas e outros conteúdos obscuros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


32


164



<!-- Página 33 -->

**29**


**ANONIMATO É**


**VALORIZADO**


Os usuários da Dark Web muitas vezes valorizam o anonimato, pois os serviços são


frequentemente anônimos e transações são criptografadas.


**RISCOS À**


**SEGURANÇA**


A Dark Web é um ambiente de alto risco, onde os usuários podem ser vítimas de fraudes


e ataques cibernéticos.


**NÍVEIS DE**


**ANONIMATO**


Diferentemente da Deep Web, a Dark Web oferece um nível mais profundo de


anonimato e criptografia, tornando difícil rastrear usuários.


**(CEBRASPE / ABIN – 2018) O aplicativo TOR permite o acesso a sítios na deep web, isto é, sítios**


que não possuem conteúdo disponibilizado em mecanismos de busca.


**_______________________**


**Comentários: vamos analisar por partes. O aplicativo Tor permite o acesso a sítios na Deep Web? Sim, ele permite o acesso a sítios**


da Surface Web, Deep Web e Dark Web. Sítios da Deep Web não possuem conteúdo disponibilizado em mecanismos de busca?


Perfeito, eles não podem ser indexados por mecanismos de busca! (Correto).


Quando utilizamos o Navegador Tor, é possível acessar tanto páginas da Surface Web quanto páginas


exclusivas da Dark Web. Ao acessar uma página da Surface Web, o seu anonimato é preservado, ou seja,


ninguém consegue identificar quem está fazendo o acesso (porque não sabem o seu IP verdadeiro), mas


é possível identificar qual site você está acessando. Isso acontece porque o endereço do site ainda é


público e visível, mesmo que o usuário permaneça oculto por trás da Rede Tor.


Por outro lado, existem sites que só existem dentro da Dark Web, e são acessíveis exclusivamente através


da Rede Tor. Esses sites possuem endereços especiais terminados em .onion, que não são encontrados


nos navegadores comuns nem nos mecanismos de busca convencionais. Nesses casos, o anonimato é


total: não é possível saber quem está acessando; não é possível saber qual site está sendo acessado; não


é possível saber quando o acesso ocorreu; e não é possível saber quais dados estão sendo transmitidos.


**(COPEVE / UFAL – 2016) A Web Profunda (do inglês, Deep Web) permite que usuários**


naveguem em sites e acessem conteúdos de forma anônima. A Deep Web é organizada através


de redes totalmente independentes entre si, tais como Onion (TOR), I2P, Freenet, Loky, Clos,


Osiris etc. Nesse contexto, dadas as seguintes afirmativas,


I. Tor é um browser web que permite navegar na rede TOR.


II. Para navegar na rede TOR, pode-se utilizar quaisquer browsers web, tais como Firefox e


Chrome, configurando propriedades de proxy.


III. Existe a possibilidade de trafegar dados na rede TOR de forma criptografada.


Verifica-se que está(ão) correta(s):


a) I, apenas.


b) II, apenas.


c) I e III, apenas.


d) II e III, apenas.


e) I, II e III.


**_______________________**


**Comentários: (I) Correto, ele permite navegar na Rede Tor; (II) Correto, é possível navegar na Rede Tor por meio de navegadores**


comuns, no entanto é necessário fazer diversas configurações de proxy – isso é exceção, não deveria ser cobrado em prova. Para


mim, o item está incorreto; (III) Correto, essa rede funciona de forma criptografada e anônima – o gabarito definitivo mudou para


Letra D, mas eu não vejo nada errado no Item I, portanto discordo veementemente dessa questão (Letra D).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


33


164



<!-- Página 34 -->

**30**


Dentro da Dark Web, existem fóruns, marketplaces e comunidades clandestinas onde são encontrados


conteúdos extremamente ilícitos e perturbadores, como: tráfico de drogas e armas; contratação de


matadores de aluguel; planejamento de atentados terroristas; compartilhamento de fotos/vídeos de


pornografia infantil; vazamento de documentos sigilosos; violência extrema; conteúdos de ódio;


esquisitices macabras, como canibalismo; falsificação de documentos; dentre vários outros.


**(CEBRASPE / TJDFT – 2015) Deep Web é o conjunto de conteúdos da Internet não acessível**


diretamente por sítios de busca, o que inclui, por exemplo, documentos hospedados em sítios


que exigem login e senha. A origem e a proposta original da Deep Web são legítimas, afinal nem


todo material deve ser acessado por qualquer usuário. O problema é que, longe da vigilância


pública, essa enorme área secreta foi tomada pelo desregramento, e está repleta de atividades


ilegais.


**_______________________**


**Comentários: Deep Web é, de fato, composta por conteúdos não acessíveis diretamente por motores de busca, e isso inclui**


documentos que requerem login e senha, bem como dados que não são públicos ou não estão indexados nos mecanismos de busca


convencionais. No entanto, afirmar que a Deep Web está repleta de atividades ilegais é uma generalização imprecisa. Embora a Deep


Web seja usada por pessoas em busca de privacidade, não se pode concluir que todas as atividades lá sejam ilegais. Há uma


variedade de conteúdos legítimos e privados na Deep Web, como informações de empresas, intranets corporativas, bancos de dados


acadêmicos e muito mais.


A parte mais obscura da Internet é a Dark Web, onde atividades ilegais podem ocorrer, mas essa é apenas uma pequena fração da


Deep Web como um todo. Logo, em minha visão, a questão caberia recurso (Correto).


Para terminar, vamos apenas falar um pouco sobre a relação entre a Dark Web e Criptomoedas. Em 2013,


existia um site na Rede Tor denominado Silk Road, no qual eram comercializados diversos produtos,


desde substâncias ilícitas, como metanfetaminas, até itens comuns, como a discos e vinis. Para garantir o


anonimato dos usuários, as transações não eram realizadas com cartões de crédito, mas sim por meio de


uma criptomoeda: Bitcoin.


O Bitcoin é uma moeda digital que não transita pelo sistema financeiro tradicional dos países, dificultando


o rastreamento das transações. Dentro da Rede Tor, o uso de criptomoedas torna praticamente


impossível identificar quem realizou uma compra ou venda, o que favoreceu a popularização de


plataformas como o Silk Road para a comercialização de bens e serviços – tanto legais quanto ilegais. Ele


se tornou tão popular que virou uma espécie de Amazon do submundo da ilegalidade da internet.


Apesar do alto nível de anonimato, o administrador do Silk Road cometeu um erro que levou à sua


captura. Ele utilizou seu nome verdadeiro ao fazer uma pergunta em um fórum público de programadores


na Surface Web. O FBI, que já conduzia investigações sobre suas atividades ilícitas, conseguiu cruzar as


informações, identificar o responsável e efetuar sua prisão. Como resultado, ele foi condenado a duas


penas de prisão perpétua, acrescidas de 40 anos, sem possibilidade de liberdade condicional.


Esse episódio ilustra que, mesmo em ambientes projetados para preservar o anonimato, uma falha


mínima pode comprometer toda a segurança.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


34


164



<!-- Página 35 -->

**31**


**(VUNESP / PC-SP – 2022) No mundo da Internet, mais recentemente têm vindo à tona dois**


termos a ela relativos, ou seja, deepweb e darkweb, sobre os quais é correto afirmar que:


a) os sites da deepweb utilizam o domínio .onion.


b) deepweb e darkweb são duas denominações que endereçam ao mesmo conteúdo da Internet.


c) o site Silk Road tinha seu acesso por meio da deepweb.


d) não há navegadores que consigam acessar a darkweb.


e) a darkweb não tem seus sites indexados por navegadores convencionais como Google


Chrome ou Firefox.


**_______________________**


**Comentários: (a) Errado. Sites da Dark Web (e, não, da deepweb) podem utilizar o domínio .onion, que é um domínio de nível**


superior específico para sites acessíveis na rede Tor. Isso geralmente é usado para sites que desejam ocultar seu local e operar


anonimamente; (b) Errado. A Deep Web refere-se a conteúdos que não são indexados pelos mecanismos de busca convencionais,


mas ainda podem ser acessados com navegadores comuns. A Dark Web é uma parte obscura da Deep Web que é intencionalmente


oculta e acessada por meio de redes criptografadas, como o Tor; (c) Errado. O Silk Road era um mercado ilegal online que operava


na Dark Web – que é uma parte da Deep Web, logo caberia recurso; (d) Errado. Existem navegadores, como o Tor Browser, que são


projetados para acessar a Dark Web. Esses navegadores usam redes criptografadas para permitir o acesso a sites na Dark Web; (e)


Correto. Os sites na Dark Web não são indexados por navegadores convencionais, como o Google Chrome ou o Firefox. Eles são


acessados por meio de navegadores especializados, como o Tor Browser, que roteiam o tráfego por redes criptografadas para ocultar


a identidade do usuário (Letra E).


**Saiba mais:**


Um outro caso que vocês devem estar familiarizados é o Massacre de Suzano. Em 2019, dois ex-


alunos de uma escola entraram armados nessa escola, mataram cinco estudantes e duas


funcionárias – depois um dos atiradores matou o comparsa e, em seguida, cometeu suicídio. Os


dois atiradores organizaram o crime em um fórum da Dark Web chamado Dogolochan – eles


foram incitados por outros usuários e entraram na “Galeria de Ídolos” do fórum com outros


criminosos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


35


164



<!-- Página 36 -->

**32**


Luiz tinha 25 anos e era conhecido no fórum como “luhkrcher666”; Guilherme tinha 17 anos e era


conhecido no fórum como "1guY-55chaN". Bem, esse é um assunto ainda bastante incipiente em


concurso público, mas que deve ganhar importância nos próximos anos. Quem estiver curioso e


quiser descobrir mais detalhes sobre esse assunto, recomendo dois documentários: Dark Web


(2015) e Don't F**k With Cats (2019) – esse segundo está na Netflix.


Por fim, vamos resumir tudo o que vimos na tabela apresentada a seguir e, por fim, uma analogia para


finalmente consolidar o entendimento sobre esse conteúdo.


**CARACTERÍSTICAS**


**SURFACE WEB**


**DEEP WEB**


**DARK WEB**


**ACESSIBILIDADE**


Acessível por mecanismos


de busca e navegadores


**comuns.**


Requer credenciais


específicas ou URLs


**exclusivas.**


Acessível apenas por


redes criptografadas,


**como o Tor.**


**CONTEÚDO**


**COMUM**


Contém informações e sites


**disponíveis publicamente.**


Inclui conteúdo não


indexado por mecanismos


de busca, como bancos de


dados privados.


Contém conteúdo


obscuro e frequentemente


**ilegal.**


**ANONIMATO**


Não oferece anonimato


**especial para usuários.**


Pode exigir credenciais de


login, mas não enfatiza o


**anonimato.**


Valoriza altos níveis de


**anonimato e segurança.**


**CONTEÚDO**


**COMERCIAL**


Amplamente usado para


negócios, educação,


entretenimento e


informações públicas.


Inclui recursos protegidos


por senha, como e-mails,


serviços bancários online e


redes corporativas.


Muitas vezes associada a


atividades ilegais e


**conteúdo obscuro.**


**EXEMPLOS**


Sites de notícias, blogs,


redes sociais, sites de


**compras online.**


E-mails privados, intranets


corporativas, bancos de


**dados de bibliotecas.**


Sites de venda de drogas,


mercados negros, fóruns


**de hackers.**


**(IESES / IGP-SC – 2017) Analise as seguintes definições e assinale a INCORRETA:**


a) A Dark Web é uma parte não indexada e restrita da Deep Web e é normalmente utilizada para


comércio ilegal e pornografia infantil.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


36


164



<!-- Página 37 -->

**33**


b) A computação em nuvem refere-se a um modelo de computação que fornece acesso a um


pool compartilhado de recursos de computação (computadores, armazenamento, aplicativos e


serviços) em uma rede.


c) A Deep Web refere-se ao conteúdo da World Wide Web que não é indexada pelos


mecanismos de busca padrão, ou seja, não faz parte da Surface Web.


d) Moedas virtuais, como o Bitcoin, são moedas criptografadas. Trata-se de uma forma de


dinheiro que existe apenas digitalmente. O Banco Mundial define as regras e efetua o


monitoramento do comércio deste tipo de moeda.


**_______________________**


**Comentários: (a) Correto, tudo perfeito; (b) Correto, definição impecável de computação em nuvem – apesar de não ser o tema da**


nossa aula; (c) Correto, definição perfeita de Deep Web; (d) Errado, o Banco Mundial não define nenhuma regra! Primeiro: quem


define regras bancárias são as autoridades monetárias (Bancos Centrais) dos respectivos países e, não, o Banco Mundial. Segundo:


bitcoin é uma moeda virtual que não obedece a regras de autoridades monetárias – trata-se de um sistema monetário alternativo cujo


controle é descentralizado e sem intermediários (Letra D).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


37


164



<!-- Página 38 -->

**34**


## Internet das Coisas (IoT)


**INCIDÊNCIA EM PROVA: BAIXA**


## INTERNET DAS COISAS


Trata-se da conexão de dispositivos físicos e objetos do mundo real à internet. Esses dispositivos, também


chamados de "coisas" na IoT, são integrados com sensores, software e outras tecnologias para coletar e


trocar dados com outros dispositivos e sistemas pela internet.


A ideia de conectar objetos à internet surgiu nos anos 1980, com experiências iniciais como uma máquina


de refrigerantes capaz de informar se as bebidas estavam geladas. O termo Internet of Things (IoT) só foi


formalmente criado em 1999. Ele propôs o conceito ao trabalhar com identificação por radiofrequência


(RFID) para rastreamento de produtos. A partir da popularização da internet e da miniaturização de


sensores e processadores, a IoT começou a ganhar força em larga escala, principalmente a partir de 2010.


A IoT é o conceito que descreve a capacidade de objetos físicos estarem conectados à internet, trocando


informações entre si ou com servidores, de maneira automática, sem a necessidade constante de


intervenção humana. Ela transforma itens do cotidiano em dispositivos inteligentes, capazes de coletar


dados, processá-los e agir com base em informações recebidas. Esses dispositivos estão ficando cada vez


mais comuns em nosso dia a dia.


Atualmente nós temos lâmpadas inteligentes, câmeras de segurança controladas por smartphone, carros


configurados por aplicativo, agricultura inteligente, semáforos adaptativos, televisões acessadas via


celular, relógios que monitoram batimentos cardíacos, entre outros. Isso porque estamos no Brasil! Em


outros países mais desenvolvidos, já existem outras coisas: geladeiras, máquina de lavar roupa, forno de


micro-ondas, termostato, alarme de incêndio, sistema de som e iluminação, entre outros.


Dispositivos IoT usam sensores, software e outras tecnologias embarcadas para se comunicar e interagir


tanto com outros dispositivos quanto com sistemas de gerenciamento. Essa conexão cria redes de


dispositivos inteligentes que melhoram a eficiência, otimizam processos e tornam a vida mais prática —


seja em casas, cidades ou indústrias. Esses dispositivos podem funcionar de maneira local (apenas em


uma rede interna) ou conectados a servidores remotos, usando computação em nuvem para processar


dados e enviar comandos.


**Saiba mais:**


Imagine que a Internet das Coisas é como criar uma grande “rede social” não de pessoas, mas


de coisas. Você chega em casa e vai abrir a porta da frente – já existem fechaduras inteligentes


que podem abrir portas por meio do smartphone, senha ou impressão digital. Caso outra pessoa


chegue na porta da sua casa, uma campainha com câmera pode avisar no seu celular quando


alguém se aproximou - você pode ver quem é, falar com a pessoa e até abrir a porta


remotamente.


Você entra em casa e vai para a sala de estar: luzes se acendem e mudam de cor e intensidade


por meio de comandos de voz (Ex: Alexa). Aliás, você pode utilizar a voz para pedir para tocar


ligar a televisão e colocar vídeo musical específico para tocar. Estamos no verão e quando a


temperatura ultrapassa os 30ºC, as cortinas são fechadas e o ar-condicionado é ligado


automaticamente em 15ºC. Aqui mencionei apenas uma casa, mas isso tem aplicabilidades na


agricultura, pecuária, hospitais, escolas, fábricas, transporte público, logística, entre outros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


38


164



<!-- Página 39 -->

**35**


**(QUADRIX / CRT4 – 2022) Na Internet das coisas, o termo “coisas” pode ser compreendido**


como qualquer dispositivo que possa ser incorporado com eletrônicos, software, ou sensores


**para se comunicar com outro dispositivo.**


**_______________________**


**Comentários: na Internet das Coisas (IoT), o termo "coisas" refere-se a qualquer dispositivo ou objeto que pode ser equipado com**


eletrônicos, software e sensores para coletar, processar e compartilhar dados com outros dispositivos, sistemas ou a nuvem. Esses


dispositivos podem variar desde eletrodomésticos inteligentes, veículos, sensores ambientais, máquinas industriais até wearables e


muitos outros. O objetivo é permitir que essas "coisas" se comuniquem, coletem dados e tomem ações com base nessas informações,


**criando um ambiente conectado e inteligente (Correto).**


### IoT no Serviço Público


No contexto do serviço público, a IoT oferece ao setor público inúmeras possibilidades para aumentar


eficiência, reduzir custos, melhorar serviços prestados e ampliar a transparência.


**EXEMPLOS NO**


**SERVIÇO PÚBLICO**


**DESCRIÇÃO**


**MONITORAMENTO**


**INTELIGENTE**


Sensores em iluminação pública, trânsito, estacionamentos água e esgoto podem reduzir


custos, melhorar a manutenção preventiva e aumentar a qualidade de vida.


**TRANSPORTE**


**PÚBLICO**


Integração de ônibus com sensores para acompanhamento em tempo real, reduzindo


atrasos e melhorando a eficiência da mobilidade urbana.


**MONITORAMENTO**


**AMBIENTAL**


Sensores instalados em rios, florestas e áreas urbanas identificam poluição, alertam sobre


riscos ambientais (enchentes, incêndios) e ajudam no planejamento sustentável.


**EFICIÊNCIA**


**ENERGÉTICA**


Prédios públicos inteligentes que otimizam automaticamente iluminação, climatização e


consumo de energia elétrica.


**HOSPITAIS**


**CONECTADOS**


Dispositivos de saúde conectados para monitoramento remoto de pacientes, gestão


automatizada de medicamentos e equipamentos médicos.


**MONITORAMENTO**


**EPIDEMIOLÓGICO**


Sensores para coleta e análise rápida de dados sobre epidemias, permitindo ações mais


rápidas e assertivas.


**MONITORAMENTO**


**INTELIGENTE**


Câmeras conectadas com reconhecimento facial e análise em tempo real para prevenção


e combate ao crime.


**SEGURANÇA**


**COMUNITÁRIA**


Alarmes comunitários conectados à polícia, sensores de ruídos de tiros, identificação


automática de acidentes de trânsito.


**AMBIENTES**


**ESCOLARES**


**Salas conectadas para gestão eficiente de energia, segurança e acessibilidade.**


**MONITORAMENTO**


**DE FREQUÊNCIA**


**Sensores para controle automatizado da presença escolar e alertas em casos de evasão.**


### Principais Componentes


A IoT não é uma tecnologia monolítica: seus componentes principais podem variar bastante. No entanto,


em regra, incluem:


**COMPONENTES**


**DE IOT**


**DESCRIÇÃO**


**DISPOSITIVOS**


São os elementos físicos que compõem a IoT, como sensores, atuadores e outros


dispositivos


conectados,


como


câmeras,


medidores


inteligentes,


veículos


e


eletrodomésticos. Eles coletam dados do mundo real e podem executar ações com base


nesses dados.


**TECNOLOGIAS DE**


**COMUNICAÇÃO**


São os meios pelos quais os dispositivos IoT se comunicam entre si e com a nuvem. Isso


pode incluir Wi-Fi, Bluetooth, 3G/4G/5G, Zigbee, LoRa, entre outros. As redes de


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


39


164



<!-- Página 40 -->

**36**


comunicação são responsáveis pela transferência de dados dos dispositivos para a nuvem


e vice-versa.


**SENSORES E**


**ATUADORES**


Os sensores coletam informações do ambiente, como temperatura, umidade, localização,


movimento e muito mais. Os atuadores são responsáveis por tomar ações, como ligar ou


**desligar um dispositivo. Eles são os olhos e as mãos da IoT.**


**NUVEM (CLOUD)**


A nuvem é onde os dados coletados pelos dispositivos IoT são processados, armazenados


e disponibilizados para acesso. Plataformas de nuvem fornecem recursos de computação,


armazenamento e análise de dados em grande escala, tornando possível o


processamento de grandes volumes de informações.


### Interação com Nuvem


Os dispositivos IoT geram uma quantidade gigantesca de dados constantemente. Esses dispositivos


muitas vezes têm capacidade limitada de processamento e armazenamento local. Como esses


dispositivos sozinhos não conseguem armazenar ou processar todos os dados que geram, eles enviam


essas informações para servidores de nuvem. A nuvem oferece capacidade virtualmente ilimitada para


armazenar, analisar, processar e distribuir esses dados de forma eficiente.


Ao integrar IoT com a nuvem, é possível acessar e controlar dispositivos de qualquer lugar do mundo.


Por exemplo, você pode verificar as câmeras de segurança da sua casa ou ajustar o ar-condicionado pelo


celular, mesmo estando em outra cidade. A nuvem também permite aplicar análises avançadas e


inteligência artificial sobre os dados coletados. Assim, sistemas conseguem identificar padrões, prever


problemas, automatizar decisões ou alertar o usuário sobre algo importante.


Um ponto importante para essa realidade ser possível é o surgimento do IPv6: a nova versão do protocolo


de endereçamento da internet. Diferente da versão anterior (IPv4), que já enfrenta escassez de endereços,


o IPv6 oferece uma quantidade quase ilimitada de endereços IP. Isso significa que, mesmo com a conexão


de bilhões de dispositivos e sensores no mundo, ainda teremos endereços suficientes por muito tempo.


### Tecnologias de Comunicação


Além disso, para que todos esses equipamentos possam "conversar" entre si e com o sistema central, a


comunicação é fundamental. Existem diversas tecnologias e protocolos criados especialmente para a


Internet das Coisas (IoT), cada um adequado a diferentes necessidades, como consumo de energia,


velocidade de transmissão ou alcance de sinal. A seguir, vamos conhecer algumas dessas principais


tecnologias de comunicação utilizadas em projetos de IoT.


**TECNOLOGIAS DE**


**IOT**


**DESCRIÇÃO**


**WI-FI**


**(802.11)**


Trata-se de uma das tecnologias de comunicação sem fio mais amplamente utilizadas e


oferece alta largura de banda. É adequado para dispositivos que têm acesso a redes locais


de alta velocidade e energia suficiente.


**BLUETOOTH**


**(802.15)**


Trata-se de uma tecnologia de comunicação sem fio de curto alcance, adequada para


dispositivos pessoais, como fones de ouvido sem fio e dispositivos vestíveis. O Bluetooth


Low Energy (BLE) é uma variante de baixo consumo de energia.


**ZIGBEE**


Trata-se de um padrão de comunicação sem fio de baixa potência projetado para redes


**de sensores e dispositivos IoT em ambientes domésticos e industriais.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


40


164



<!-- Página 41 -->

**37**


**(QUADRIX / CRECI-GO – 2018) A evolução do endereçamento IPv4 de 32 bits para o**


**endereçamento IPv6 de 128 bits vai de encontro às necessidades e tendências IoT.**


**_______________________**


**Comentários: a evolução do endereçamento de IPv4 para IPv6, que se caracteriza pelo aumento significativo da capacidade de**


endereçamento, indo de 32 bits para 128 bits, é uma resposta às necessidades da IoT (Internet das Coisas). A IoT envolve a conexão


de bilhões de dispositivos e objetos à internet, e cada um deles requer um endereço IP único para a comunicação. O IPv6 fornece


um espaço de endereçamento muito maior em comparação com o IPv4, o que o torna mais adequado para suportar a crescente


demanda de endereços gerada pela IoT. No entanto, o examinador vacilou na língua portuguesa porque a evolução do IPv4 para o


**IPv6 vai ao encontro das tendências da IoT e, não, de encontro à. Logo, caberia recurso! (Correto).**


### Vantagens e Desvantagens


Por fim, vejamos agora as vantagens e desvantagens dessa tecnologia:


**VANTAGENS DO IOT**


**DESVANTAGENS DO IOT**


Varejistas podem fornecer bônus de fidelidade para


clientes preferenciais.


A dependência de compras online pode custar


empregos.


As cidades podem avaliar as necessidades futuras de


transporte.


Os varejistas podem saber tudo o que você está


comprando.


Indivíduos podem reduzir os custos de energia e dos


sistemas de aquecimento residenciais.


**Os indivíduos podem receber mais e-mails de spam.**


Fabricantes podem reduzir a inatividade prevendo as


necessidades de manutenção dos equipamentos.


**Uma falha da rede pode ser catastrófica.**


**Os governos podem monitorar o ambiente.**


As empresas que criam dispositivos vestíveis têm


muitas informações pessoais sobre os usuários.


É importante mencionar que a IoT – em geral – utiliza uma tecnologia chamada Long-Range Low-Power


Wide Area Network, isto é, um tipo de rede sem fio de longa distância que permite comunicações com


baixa taxa de transmissão de dados e baixo consumo de energia. A ideia do IoT é transmitir dados a


grandes distâncias e, inclusive, a partir de dispositivos à bateria. Apenas para comparação, o Bluetooth é


uma tecnologia Short-Range Low-Power Personal Area Network.


Finalmente, a IoT poderia ser definida, portanto, como uma tecnologia que permite que uma malha de


dispositivos – tais como dispositivos móveis, wearables (tecnologias para vestir), sensores, aparelhos


eletrônicos de consumo e domésticos, dispositivos automotivos e dispositivos ambientais – possam ser


integrados para acessar aplicativos e informações ou para a interação com pessoas, redes sociais,


governos e empresas.


**(CEBRASPE / ABIN – 2018) Em uma residência, caracteriza uma solução de IoT a instalação de**


um detector de fumaças capaz de gerar alertas em caso de fumaça e ser acionado, a partir de um


**smartphone, para iniciar um mecanismo de reação.**


**_______________________**


**Comentários: a instalação de um detector de fumaça em uma residência, que pode gerar alertas em caso de fumaça e ser acionado**


por meio de um smartphone para iniciar um mecanismo de reação, caracteriza uma solução de Internet das Coisas (IoT). Nesse


cenário, o detector de fumaça está conectado à internet e pode ser controlado remotamente, tornando-se parte de uma rede de


dispositivos interconectados, o que é uma das características fundamentais da IoT. Essa tecnologia permite monitorar e controlar


**objetos do cotidiano de forma mais eficiente e conveniente (Correto).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


41


164



<!-- Página 42 -->

**38**


## Tecnologias de Acesso


## TECNOLOGIAS DE ACESSO À INTERNET


Referem-se aos métodos e infraestruturas utilizados para conectar dispositivos, como computadores,


smartphones e outros equipamentos, à Internet. Essas tecnologias permitem que os dispositivos acessem


os serviços e recursos disponíveis na World Wide Web e em outros serviços online. Existem várias


tecnologias de acesso à Internet (Ex: Dial-Up, ADSL, HFC, Fibra Óptica, PLC, Rádio, Satélite e Telefonia


Móvel), e a escolha depende das necessidades e da disponibilidade em uma determinada região.


Até o início da década de 1990, o uso da internet era restrito a um grupo seleto de pessoas:


pesquisadores de universidades, instituições governamentais e grandes corporações industriais. Era uma


rede com fins eminentemente acadêmicos, científicos e militares, sem qualquer propósito comercial ou


de entretenimento para o grande público. No entanto, essa realidade começou a mudar radicalmente


quando foi criada a World Wide Web (WWW).


A criação da Web possibilitou a popularização da internet como conhecemos hoje, tornando seu acesso


e utilização muito mais intuitivos e acessíveis para o cidadão comum. Ela introduziu uma nova forma de


organização da informação: páginas interligadas por hiperlinks, possibilitando que, com apenas um


clique, o usuário fosse direcionado de uma página para outra.


Ao lado da Web, surgiu também o primeiro navegador da história, chamado WorldWideWeb


(posteriormente renomeado para Nexus), que permitia a visualização de documentos contendo textos,


imagens, áudio e, futuramente, vídeos. Essa combinação de navegação fácil e conteúdo multimídia


impulsionou o rápido crescimento do número de páginas e, consequentemente, de usuários conectados.


Esse crescimento exponencial da internet foi impulsionado, em grande parte, por empresas denominadas


ISPs (Internet Service Providers) – Provedores de Serviço de Internet. Essas empresas passaram a oferecer


ao público em geral a possibilidade de se conectar à internet de forma prática, segura e acessível. Com


isso, milhões de novos usuários ingressaram na rede, alterando o perfil típico de utilização — que deixou


de ser estritamente acadêmico para se tornar cada vez mais popular, comercial e voltado para a


comunicação e o entretenimento. A internet transformou-se, então, em um serviço essencial, comparável


a outros serviços públicos como a telefonia e a energia elétrica.


Para disponibilizar o acesso à internet em escala mundial, é necessária uma vasta infraestrutura de


comunicação. Essa infraestrutura é composta por satélites, antenas de rádio e, principalmente, por uma


imensa rede de cabos de fibra óptica terrestres e submarinos que conectam diferentes países e


continentes. Estima-se que cerca de 80% da comunicação global de dados trafegue por meio dessas


redes de fibra óptica. Essa estrutura crítica é chamada de Backbone — a "espinha dorsal" da internet. O


backbone interliga grandes redes de dados em alta velocidade, garantindo o fluxo de informações


através de vastas distâncias geográficas.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


42


164



<!-- Página 43 -->

**39**


A construção e manutenção dos backbones são tarefas realizadas por grandes corporações ou entidades


governamentais. No Brasil, por exemplo, temos backbones construídos por empresas como a Embratel


(operadora de longa distância) e pela Rede Nacional de Ensino e Pesquisa (RNP), que conecta


universidades, institutos de pesquisa e outras entidades públicas. Esses backbones formam a base sobre


a qual os ISPs se conectam para oferecer acesso aos usuários finais. De forma prática: os grandes


backbones fornecem acesso aos grandes provedores de internet (Ex: NET/CLARO, GVT/VIVO e SKY), que


por sua vez oferecem o serviço diretamente aos clientes domésticos ou a pequenos provedores regionais.


A interligação global dos backbones pode ser visualizada em


mapas que mostram verdadeiras redes de cabos submarinos


e terrestres espalhados pelos oceanos e continentes. Esses


cabos são responsáveis por manter a comunicação fluída


entre países e possibilitar, por exemplo, que um usuário no


Brasil possa acessar um servidor nos Estados Unidos ou na


Europa em questão de milissegundos. É essa complexa e


robusta infraestrutura que sustenta a internet como a


conhecemos hoje — um sistema descentralizado, resiliente e


capaz de conectar bilhões de dispositivos em todo o planeta.


Nem todos os ISPs têm o mesmo papel ou alcance: existem diferentes níveis de provedores, classificados


conforme sua capacidade de infraestrutura, cobertura e dependência de outras redes4. Vejamos:


**NÍVEIS DE ISP**


**DESCRIÇÃO**


**ISP NÍVEL 1**


São os provedores de backbone mundial. Não precisam comprar trânsito IP de ninguém.


Se conectam diretamente entre si (acordos de peering). Apresentam características como:


cobertura global; alta capacidade de infraestrutura própria; e conectam redes sem custo


de trânsito (peering). ISP Nível 1 são como aviões de grande porte que fazem voos


internacionais e controlam as principais rotas aéreas globais (Exemplos: AT&T,


CenturyLink (Lumen), NTT, Telia)


**ISP NÍVEL 2**


Compram acesso de ISPs Nível 1 e fazem peering com outros ISPs Nível 2. Atendem a


grandes regiões, países ou continentes. Apresentam características como: têm alguma


infraestrutura; dependem parcialmente de Nível 1; buscam acordos de peering para


reduzir custos. ISP Nível 2 são como companhias nacionais que compram o direito de usar


**parte dessas rotas para conectar cidades e países (Exemplos: Embratel, Vivo, TIM, Claro).**


**ISP NÍVEL 3**


São provedores locais ou regionais. Compram completamente o acesso à Internet de ISPs


Nível 2 ou Nível 1. Apresentam características como: pouco ou nenhuma infraestrutura


própria; conexão limitada a clientes locais; dependem totalmente de ISPs superiores. ISP


4 A classificação em Níveis 1, 2 e 3 é suficiente para entender como a internet se organiza mundialmente. Alguns autores chegam a detalhar ainda


mais e mencionam subdivisões (como Nível 2,5 para provedores regionais maiores), mas oficialmente só existem três níveis reconhecidos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


43


164



<!-- Página 44 -->

**40**


Nível 3 são como empresas de transporte local, que compram serviços das grandes


companhias para levar passageiros até bairros e pequenas localidades (Exemplos:


provedores de bairro, pequenos provedores locais).


**(CEBRASPE / Correios – 2011) Redes de acesso situadas na borda da Internet são conectadas**


ao restante da rede segundo uma hierarquia de níveis de ISPs (Internet service providers). Os


ISPs de nível 1 estão no nível mais alto dessa hierarquia.


**_______________________**


**Comentários: ISPs de Nível 1 estão no topo da hierarquia de ISPs da Internet. Esses provedores de serviços de Internet não compram**


largura de banda de nenhum outro ISP, mas sim interconectam suas próprias redes em uma escala global. Eles formam a espinha


dorsal da Internet e estão envolvidos no roteamento do tráfego entre redes autônomas. A hierarquia de ISPs da Internet é organizada


em camadas, e os ISPs de Nível 1 são a camada mais alta, responsável por rotear o tráfego global da Internet. ISPs de Nível 2 e Nível


3 geralmente se conectam aos de Nível 1 e servem áreas geográficas menores (Correto).


Dito isso, os enlaces que conectam as redes de acesso residenciais aos ISP Nível 3 ou Locais podem ser


de diferentes tecnologias, vamos conhecê-las a seguir:


**TECNOLOGIAS DE**


**ACESSO**


**DESCRIÇÃO**


**DIAL-UP**


Uma tecnologia de acesso discado à internet que utiliza a linha telefônica tradicional. É


lenta e está em desuso na maioria das áreas.


**ADSL**


Uma tecnologia de acesso de banda larga que utiliza a linha telefônica para fornecer


velocidades mais rápidas do que o dial-up.


**HFC**


Uma tecnologia que combina fibra óptica e cabos coaxiais para fornecer serviços de


internet de alta velocidade e TV a cabo.


**FTTH**


Uma tecnologia de alta velocidade que utiliza cabos de fibra óptica para transmitir dados


em alta velocidade por meio de pulsos de luz até o usuário final.


**PLC**


Utiliza a rede elétrica para transmitir dados, tornando a fiação elétrica existente uma rede


de comunicação.


**RÁDIO**


Utiliza ondas de rádio para transmitir dados. Pode incluir tecnologias como Wi-Fi e redes


celulares.


**SATÉLITE**


Acesso à internet via satélite – os dados são enviados e recebidos por meio de satélites


em órbita terrestre.


**TELEFONIA**


**MÓVEL**


Acesso à internet usando redes móveis (3G, 4G, 5G), permitindo a conexão em


movimento a partir de dispositivos móveis.


### Dial-Up


**INCIDÊNCIA EM PROVA: MÉDIA**


O Dial-Up foi uma das primeiras formas de acesso residencial à Internet e funcionava por meio da linha


telefônica convencional. Para se conectar, o computador utilizava um modem que discava (literalmente


fazia uma chamada telefônica) para o número de um provedor de Internet (ISP). Uma vez estabelecida a


conexão, os dados eram transmitidos em formato analógico através da rede telefônica. A taxa de


transmissão era bastante limitada, com velocidades máximas de 56 Kbps, o que tornava atividades como


carregar páginas pesadas, baixar arquivos ou assistir vídeos bastante lentas e demoradas.


Essa tecnologia tinha diversas limitações: enquanto o usuário estava conectado à Internet, a linha


telefônica ficava ocupada, impedindo a realização de chamadas comuns. Além disso, a conexão podia


ser instável e facilmente interrompida. Apesar disso, o Dial-Up foi essencial nos primeiros anos da


popularização da Internet, principalmente entre usuários domésticos, por ser relativamente barato e


aproveitar uma infraestrutura de telefonia que já existia. Com o tempo, foi substituído por tecnologias


mais rápidas, como ADSL e fibra óptica.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


44


164



<!-- Página 45 -->

**41**


**DIAL-UP**


**DESCRIÇÃO**


**CONEXÃO POR**


**LINHA**


A conexão Dial-Up utiliza a linha telefônica convencional para estabelecer a conexão


com a Internet. Isso significa que o acesso à Internet é estabelecido por meio de uma


chamada telefônica.


**BAIXA VELOCIDADE**


Uma das principais desvantagens da conexão Dial-Up é a baixa velocidade de


transmissão de dados. As velocidades típicas variam de 56 kbps a 128 kbps, o que é


significativamente mais lento do que tecnologias mais recentes.


**CONEXÃO DISCADA**


Os usuários precisam discar para o Provedor de Serviços de Internet (ISP) toda vez que


desejam se conectar à web. Isso envolve o uso de um modem Dial-Up para criar a


conexão, o que pode levar um tempo considerável.


**LINHA OCUPADA**


Uma das desvantagens mais notáveis é que, enquanto você está conectado via Dial-Up,


a linha telefônica fica ocupada. Isso significa que você não pode fazer ou receber


chamadas telefônicas ao mesmo tempo em que está conectado à Internet.


**CUSTOS DE**


**CHAMADA**


**TELEFÔNICA**


A conexão Dial-Up requer uma chamada telefônica para o ISP. Dependendo do plano


telefônico, isso pode resultar em custos adicionais. Em alguns lugares, as chamadas


telefônicas locais eram gratuitas, enquanto em outros lugares eram tarifadas.


**DESCONEXÕES**


**FREQUENTES**


A conexão Dial-Up é vulnerável a quedas frequentes devido a interferências na linha


telefônica ou outras questões técnicas. Isso pode ser frustrante para os usuários, pois


eles precisam se reconectar repetidamente.


**INCOMPATIBILIDADE**


**COM CONTEÚDO**


**RICO**


Devido à baixa velocidade, a conexão Dial-Up não é adequada para acessar conteúdo


rico em multimídia, como vídeos de alta qualidade ou jogos online. O streaming de


mídia pode ser lento e de baixa qualidade.


**OBSOLETA**


A tecnologia Dial-Up é considerada obsoleta na maioria das regiões do mundo, com


provedores de serviços migrando para tecnologias de banda larga mais rápidas, como


DSL, cabo, fibra óptica e redes móveis 3G/4G/5G.


**BAIXA LARGURA DE**


**BANDA**


A largura de banda limitada da conexão Dial-Up torna o uso de aplicativos intensivos


em largura de banda, como videoconferências ou transferências de arquivos grandes,


uma tarefa lenta e complicada.


**ADEQUADA PARA**


**TAREFAS BÁSICAS**


Embora seja inadequada para muitas atividades online modernas, a conexão Dial-Up


ainda pode ser adequada para tarefas básicas, como envio e recebimento de e-mails,


navegação na web com páginas leves e chat online.


**(QUADRIX / CRECI-GO – 2018) Assim como a Internet, a dial‐up é considerada como uma rede**


de computadores. A única diferença é que a dial‐up é uma rede pequena, com pouca


abrangência, e, por isso, extremamente rápida.


**_______________________**


**Comentários: dial-up é uma forma de acesso à Internet usando linhas telefônicas e modems, sendo caracterizada por baixa**


velocidade de conexão, e não por alta velocidade; além disso, não é considerada uma rede de computadores, mas sim um meio de


acesso à rede (Errado).


### ADSL


**INCIDÊNCIA EM PROVA: MÉDIA**


O ADSL (Asymmetric Digital Subscriber Line) é uma tecnologia de acesso à Internet que utiliza a linha


telefônica comum, mas de forma diferente do antigo Dial-Up. Em vez de ocupar toda a linha para


transmissão de dados, o ADSL divide a linha em três faixas de frequência: uma para voz (ligações


telefônicas) e duas para dados (upload e download), permitindo que o usuário navegue na Internet e faça


ligações telefônicas simultaneamente. Como o próprio nome diz, a conexão é assimétrica, ou seja, a


velocidade de download é maior que a de upload — o que atende à maioria dos usuários, que geralmente


baixam mais dados do que enviam.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


45


164



<!-- Página 46 -->

**42**


O ADSL trouxe um grande avanço para o acesso residencial e comercial à Internet, oferecendo


velocidades muito superiores ao Dial-Up, variando de 256 Kbps a vários Mbps dependendo da qualidade


da linha e da distância até a central telefônica. Além de permitir conexão contínua (sem necessidade de


discagem), o ADSL foi fundamental para a popularização de novos serviços como streaming de vídeos,


jogos online e VoIP. Com o tempo, no entanto, foi sendo substituído por tecnologias ainda mais rápidas,


como VDSL e fibra óptica.


Vejam no exemplo seguinte que a taxa de download à esquerda é de 200 mbps e a taxa de upload é de


100 mbps; a taxa de download à direita é de 200 mbps e a taxa de upload é 60 mbps. Isso faz diferença?


Dependerá do seu perfil de utilização! Se você costuma apenas fazer navegar na web, assistir um filme,


baixar aulas – não há nenhum problema; mas se você tem um canal no Youtube e precisa fazer uploads


de vídeos grandes – pode ser inconveniente.


**ADSL**


**DESCRIÇÃO**


**ASSIMÉTRICA**


O "A" em ADSL significa assimétrico, o que indica que a taxa de upload (envio de dados)


é diferente da taxa de download (recebimento de dados). Geralmente, a taxa de


download é significativamente mais rápida do que a de upload.


**UTILIZAÇÃO DAS**


**LINHAS**


**TELEFÔNICAS**


O ADSL utiliza as linhas telefônicas convencionais para transmitir dados. Ele é compatível


com a infraestrutura de telefone existente, permitindo que os usuários acessem a


Internet e façam chamadas telefônicas simultaneamente.


**FREQUÊNCIAS**


**DIFERENTES**


Linhas telefônicas transmitem dados em diferentes frequências. As frequências mais


baixas são reservadas para voz, enquanto as frequências mais altas são usadas para


transmitir dados. Isso permite que a Internet e as chamadas coexistam na mesma linha.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


46


164



<!-- Página 47 -->

**43**


**VELOCIDADE**


**VARIÁVEL**


A velocidade da conexão ADSL pode variar de acordo com a distância entre o usuário e


a central telefônica. Quanto mais longa a linha telefônica, mais lenta é a conexão. Isso


ocorre porque o sinal ADSL enfraquece à medida que viaja por distâncias maiores.


**TAXA DE UPLOAD**


**LIMITADA**


A taxa de upload no ADSL é geralmente menor do que a de download. Isso significa que


o envio de dados, como o carregamento de arquivos ou o envio de e-mails com anexos


grandes, é mais lento do que o download.


**LARGURA DE**


**BANDA**


**COMPARTILHADA**


A largura de banda em uma linha ADSL é compartilhada entre todos os usuários


conectados a essa linha. Isso significa que, em horários de pico, a velocidade da conexão


pode diminuir devido à concorrência por largura de banda.


**ADEQUADA PARA**


**APLICAÇÕES**


**RESIDENCIAIS**


O ADSL é frequentemente usado em ambientes residenciais. É adequado para


atividades como navegação na web, streaming de vídeos em qualidade padrão e jogos


online.


**AMPLA**


**DISPONIBILIDADE**


Devido à utilização das linhas telefônicas existentes, o ADSL é amplamente disponível


em muitas áreas urbanas e rurais. No entanto, a velocidade da conexão pode variar


dependendo da localização geográfica.


**REQUER UM**


**MODEM ADSL**


Os usuários precisam de um modem ADSL para estabelecer a conexão. Esse modem é


**fornecido pelo provedor de serviços de Internet ou pode ser adquirido separadamente.**


**SUPERADO POR**


**TECNOLOGIAS**


**MAIS RÁPIDAS**


Embora ainda seja utilizado, o ADSL foi superado por tecnologias de banda larga mais


rápidas, como a fibra óptica e o cabo, que oferecem velocidades mais altas e uma


experiência de Internet mais fluida.


**(FUNDEP / UFVJM-MG – 2017) Assinale a alternativa que apresenta a sigla que representa uma**


tecnologia com finalidade de permitir o uso de linha telefônica para transmissão digital de dados


em alta velocidade.


a) ADSL


b) AUP


c) IP


d) FTP


**_______________________**


**Comentários: (a) Correto. ADSL é uma tecnologia que permite a transmissão digital de dados em alta velocidade por meio de linhas**


telefônicas comuns, sem interferir nas chamadas telefônicas; (b) Errado. AUP (Acceptable Use Policy) refere-se a políticas de uso


aceitável, não a uma tecnologia de transmissão; (c) Errado. IP (Internet Protocol) é um protocolo de comunicação para identificação


e localização de dispositivos na rede, não uma tecnologia de transmissão telefônica; (d) Errado. FTP (File Transfer Protocol) é um


protocolo para transferência de arquivos, também não relacionado ao uso de linha telefônica para transmissão de dados (Letra A).


### HFC


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


O HFC (Hybrid Fiber-Coaxial) é uma tecnologia de acesso à Internet que combina dois tipos de cabos:


fibra óptica e cabo coaxial. A fibra óptica é usada da central do provedor até um ponto próximo à


residência ou empresa do usuário (chamado de nó óptico). A partir desse nó, o sinal é convertido e


transmitido por cabo coaxial até o modem do usuário final. Essa combinação aproveita a alta capacidade


de transmissão da fibra para grandes distâncias e o custo mais baixo do coaxial nas últimas conexões. É


comum que empresas de TV a cabo também ofereçam acesso à Internet usando a infraestrutura HFC.


Essa tecnologia trouxe velocidades muito superiores às do ADSL, atingindo facilmente centenas de


megabits por segundo, além de possibilitar a oferta simultânea de televisão por assinatura, Internet e


telefone na mesma infraestrutura, o chamado serviço "triple-play". Uma limitação do HFC, porém, é que


o cabo coaxial é compartilhado entre vários usuários em uma mesma região, o que pode gerar quedas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


47


164



<!-- Página 48 -->

**44**


de desempenho nos horários de pico. Ainda assim, o HFC foi (e continua sendo) fundamental para a


expansão do acesso rápido à Internet em áreas urbanas.


É interessante mencionar que esses cabos coaxiais que saem do receptor para distribuir o sinal entre as


casas funciona como um barramento compartilhado, logo com transmissão em broadcast.


**HFC**


**DESCRIÇÃO**


**HÍBRIDA**


A sigla significa "Híbrido de Fibra-Coaxial". Essa tecnologia combina o uso de cabos de


fibra óptica e cabos coaxiais para a transmissão de dados. A fibra óptica é utilizada na


infraestrutura principal, enquanto os cabos coaxiais são usados para a distribuição local.


**CANAIS**


**SEPARADOS**


No HFC, os dados são transmitidos em canais separados. Isso permite a transmissão


simultânea de vários serviços, como Internet, TV a cabo e voz sobre IP (VoIP), sem


interferência.


**VELOCIDADE DE**


**DOWNLOAD E**


**UPLOAD**


O HFC geralmente oferece uma largura de banda significativa, permitindo altas


velocidades de download e upload. Isso é adequado para atividades que requerem


largura de banda, como streaming de vídeo em alta definição e jogos online.


**BAIXA LATÊNCIA**


A tecnologia HFC tende a ter baixa latência, o que a torna adequada para aplicações em


**tempo real, como chamadas de vídeo e jogos online.**


**ADEQUADO P/**


**REDES DE TV A**


**CABO**


Além do acesso à Internet, o HFC é frequentemente usado para fornecer serviços de


televisão a cabo. Os provedores de TV a cabo aproveitam a alta capacidade da fibra


óptica para transmitir uma grande variedade de canais de TV.


**MODENS E**


**ROTEADORES**


**ESPECÍFICOS**


Os usuários de HFC precisam de modems e roteadores específicos para se conectarem


à Internet. Esses dispositivos são fornecidos pelos provedores de serviços ou podem ser


adquiridos separadamente.


**AMPLA**


**DISPONIBILIDADE**


**URBANA**


A tecnologia HFC é amplamente disponível em áreas urbanas e suburbanas, onde a


**infraestrutura de cabo coaxial já está estabelecida.**


**OFERECE PACOTES**


**DE SERVIÇOS**


Os provedores de serviços de HFC geralmente oferecem pacotes que incluem acesso à


Internet, TV a cabo e serviços de voz. Isso permite que os usuários escolham o que


desejam com base em suas necessidades.


**CONCORRÊNCIA**


**NO MERCADO**


Em muitas áreas, o HFC enfrenta concorrência de outras tecnologias de acesso à


Internet, como fibra óptica, DSL e conexões sem fio. Isso muitas vezes leva a preços


competitivos e opções variadas para os consumidores.


**(PROF. DIEGO / INÉDITA – 2025) HFC é uma tecnologia que utiliza tanto fibra óptica quanto**


cabos coaxiais para fornecer serviços de internet e TV a cabo.


**_______________________**


**Comentários: na verdade, as redes HFC têm uma parte inicial de fibra óptica, que é usada para transmitir dados a longas distâncias,**


e uma parte final de cabos coaxiais, que levam os dados diretamente para as casas dos assinantes. É uma solução híbrida que combina


as vantagens de ambas as tecnologias (Correto).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


48


164



<!-- Página 49 -->

**45**


### FTTH


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


O FTTH (Fiber To The Home) é basicamente uma fibra óptica vai diretamente da central do provedor até


a casa do usuário, sem utilizar nenhum outro meio intermediário, como cabos metálicos (coaxiais ou de


cobre). Essa abordagem permite oferecer altíssimas velocidades de transmissão (podendo chegar a


vários gigabits por segundo), além de garantir maior estabilidade, baixa latência e resistência a


interferências eletromagnéticas.


Como o meio óptico é mantido integralmente até o usuário final, o FTTH é hoje considerado a tecnologia


mais moderna e eficiente para acesso à Internet residencial e corporativo. Uma das grandes vantagens


do FTTH é que, ao contrário do ADSL ou do HFC, o sinal não é compartilhado no último trecho da rede.


Cada usuário possui sua própria conexão direta em fibra, o que mantém a velocidade contratada mesmo


em horários de pico.


Além disso, a fibra óptica é altamente durável e tem capacidade de expansão para suportar novas


demandas futuras sem necessidade de substituição da infraestrutura básica. No entanto, o FTTH exige


investimento mais alto em sua implantação inicial, o que explica por que ele é mais comum em grandes


centros urbanos e ainda está em expansão em áreas mais afastadas.


**FTTH**


**DESCRIÇÃO**


**FIBRA DIRETA À**


**RESIDÊNCIA**


Diferente do HFC, a fibra óptica vai diretamente até a residência do usuário, sem


transição para cabos coaxiais.


**CANAL DEDICADO**


No FTTH, cada usuário pode ter um canal dedicado, o que elimina o compartilhamento


do meio de transmissão e reduz a concorrência de banda com vizinhos.


**VELOCIDADES**


**MUITO ALTAS**


O FTTH proporciona velocidades extremamente altas de download e upload, com


planos que podem ultrapassar 1 Gbps, ideal para grandes transferências, jogos, vídeos


4K/8K e aplicações profissionais.


**BAIXÍSSIMA**


**LATÊNCIA**


A tecnologia de fibra direta oferece latência muito baixa, fundamental para aplicações


em tempo real, como videoconferências, cirurgias remotas, e jogos online competitivos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


49


164



<!-- Página 50 -->

**46**


**APENAS INTERNET**


**(OU COM TV/IPTV)**


Embora o FTTH seja focado principalmente na Internet de alta velocidade, também é


possível adicionar serviços de IPTV (TV pela Internet) e VoIP, dependendo do provedor.


**ONT E**


**ROTEADORES**


**ESPECÍFICOS**


No FTTH, utiliza-se um ONT (Optical Network Terminal) para converter o sinal óptico em


dados de rede. É necessário equipamento específico, fornecido ou indicado pelo


provedor.


**MAIOR**


**DISPONIBILIDADE**


**EM ÁREAS NOVAS**


O FTTH está crescendo principalmente em novos bairros urbanos, condomínios e


cidades inteligentes, em que a instalação de fibra é mais fácil e econômica.


**PACOTES DE ULTRA-**


**VELOCIDADE**


Provedores de FTTH oferecem planos premium, como internet simétrica (velocidades


iguais de download e upload) e serviços para usuários de alta demanda.


**CUSTO DE**


**IMPLANTAÇÃO E**


**MANUTENÇÃO**


O investimento inicial para instalação é mais alto que o HFC, mas, em compensação, a


manutenção é mais barata e a rede é mais escalável para o futuro.


**(FUNCERN / Prefeitura de Carnaúba dos Dantas-RN – 2024) Um aluno de graduação de rede**


de computadores foi convidado para assistir uma palestra sobre tecnologia FTTH. Essa


tecnologia está relacionada com:


a) CAT6.


b) WiMax.


c) Fibra óptica.


d) Cabo Coaxial.


**_______________________**


**Comentários: (a) Errado. CAT6 é um tipo de cabo de par trançado utilizado em redes Ethernet, não relacionado diretamente à**


tecnologia FTTH; (b) Errado. WiMax é uma tecnologia de comunicação sem fio de longa distância, não ligada diretamente ao conceito


de FTTH; (c) Correto. FTTH (Fiber To The Home) refere-se à tecnologia de entrega de conexões de fibra óptica diretamente até as


residências dos usuários, proporcionando alta velocidade de acesso à Internet; (d) Errado. Cabo coaxial é utilizado em redes antigas


de TV a cabo e internet, mas não caracteriza a tecnologia FTTH (Letra C).


### PLC


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


O PLC (Power Line Communication) é uma técnica que permite a transmissão de dados digitais utilizando


a própria fiação elétrica já existente nos edifícios e residências. Em vez de instalar cabos de rede


separados, os dados são "injetados" nas tomadas elétricas através de adaptadores especiais (Modems


PLC), permitindo que qualquer ponto da casa com uma tomada elétrica se torne um ponto de acesso à


rede. Essa tecnologia surgiu como uma solução prática e econômica para melhorar a cobertura da


internet em locais onde o Wi-Fi apresenta dificuldades de alcance ou onde a instalação de cabos


estruturados seria inviável ou muito onerosa.


O PLC é bastante utilizado em ambientes domésticos para estender redes de internet de forma simples,


mas também possui aplicações industriais e comerciais. Apesar da facilidade de uso, a qualidade da


conexão pode ser afetada por interferências elétricas, como motores de geladeiras ou furadeiras, e pela


qualidade da rede elétrica interna. Ainda assim, para muitos usuários, o PLC representa uma solução


eficiente para garantir acesso à internet em todos os cômodos, utilizando simplesmente as tomadas


elétricas já disponíveis.


**PLC**


**DESCRIÇÃO**


**USO DE**


**INFRAESTRUTURA**


**ELÉTRICA**


O PLC utiliza a rede elétrica preexistente para transmitir dados. Isso significa que não


são necessários cabos de rede adicionais, como os usados em conexões Ethernet


tradicionais.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


50


164



<!-- Página 51 -->

**47**


**FACILIDADE DE**


**INSTALAÇÃO**


A instalação é relativamente simples. Em geral, usuários precisam de um adaptador PLC


que é conectado a uma tomada elétrica e ao roteador. Outros adaptadores podem ser


conectados a tomadas em diferentes partes da residência para estender a cobertura.


**VELOCIDADE**


**VARIÁVEL**


A velocidade da conexão pode variar dependendo de vários fatores, como a qualidade


da fiação elétrica e a distância entre os adaptadores. Em comparação com outras


tecnologias (Ex: fibra óptica ou DSL), o PLC tende a oferecer velocidades mais baixas.


**ALCANCE LIMITADO**


A eficácia do PLC pode diminuir à medida que a distância entre os adaptadores


aumenta. Isso pode limitar a sua utilidade em residências maiores ou edifícios com fiação


elétrica mais antiga.


**CONEXÃO ESTÁVEL**


Em condições ideais, a conexão PLC pode ser bastante estável. No entanto, a presença


de ruídos na rede elétrica ou dispositivos elétricos que geram interferências pode afetar


a qualidade da conexão.


**SEGURANÇA**


Os adaptadores PLC geralmente oferecem recursos de segurança, como criptografia,


**para proteger a comunicação de dados transmitida pela rede elétrica.**


**CUSTO ACESSÍVEL**


O PLC é geralmente considerado uma opção de custo acessível para fornecer acesso à


**internet, pois aproveita a infraestrutura elétrica existente.**


**COMPATIBILIDADE**


**UNIVERSAL**


A tecnologia PLC é compatível com a maioria dos dispositivos que podem ser


conectados à rede por meio de uma conexão com fio, como computadores,


impressoras, TVs inteligentes e sistemas de segurança.


**DESAFIOS**


**AMBIENTAIS**


A qualidade da conexão PLC pode ser afetada por interferências causadas por


**dispositivos elétricos e circuitos elétricos ruidosos.**


**(CEBRASPE / FUB – 2011) A tecnologia Power Line Communication (PLC) possibilita a**


transmissão de dados através das redes de energia elétrica, utilizando-se uma faixa de frequência


diferente da normalmente utilizada na rede elétrica para a distribuição de energia.


**_______________________**


**Comentários: PLC realmente possibilita a transmissão de dados através das redes de energia elétrica, utilizando-se uma faixa de**


frequência diferente da normalmente utilizada na rede elétrica para a distribuição de energia (Correto).


### Rádio


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


A tecnologia de acesso via rádio é uma forma de conexão sem fio que utiliza ondas de rádio para


transmitir dados entre um ponto de acesso (geralmente uma torre ou antena) e os usuários finais. Essa


tecnologia é bastante utilizada em áreas onde o cabeamento de redes (como fibra óptica ou HFC) é


inviável, seja por custo elevado ou pela dificuldade de infraestrutura, como em zonas rurais ou regiões


afastadas. As conexões por rádio podem oferecer velocidades variadas, dependendo da tecnologia


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


51


164



<!-- Página 52 -->

**48**


empregada (como WiMAX ou rádio ponto-a-ponto) e da qualidade da linha de visada entre a antena do


provedor e a antena do cliente.


Apesar de ser uma solução prática e relativamente rápida de implementar, o acesso via rádio pode sofrer


com limitações como interferências climáticas (chuvas fortes, por exemplo), barreiras físicas (montanhas,


prédios) e limitações de alcance. Para um bom desempenho, é importante que exista uma linha de visada


clara (sem obstáculos) entre o transmissor e o receptor. Ainda assim, a tecnologia é uma alternativa


importante para levar internet a locais onde outras formas de acesso não chegaram ou são muito custosas.


Vejamos as principais características de redes de rádio:


**RÁDIO**


**DESCRIÇÃO**


**TRANSMISSÃO POR**


**ONDAS DE RÁDIO**


A transmissão de dados é realizada por meio de ondas de rádio, que são transmitidas


por uma estação base para receptores localizados nas residências ou empresas dos


usuários.


**SEM FIOS**


A rádio é uma tecnologia sem fio, o que significa que não requer cabos físicos para


conectar os usuários à internet. Isso a torna especialmente útil em áreas


geograficamente desafiadoras.


**AMPLA COBERTURA**


As redes de rádio podem oferecer uma cobertura mais ampla em comparação com


outras tecnologias sem fio, como redes de celular. Isso as torna adequadas para áreas


rurais e afastadas.


**PROVEDORES DE**


**SERVIÇO**


**ESPECÍFICOS**


A maioria dos serviços de rádio de internet é fornecida por provedores de serviço


**específicos que possuem e operam a infraestrutura de transmissão de rádio.**


**EQUIPAMENTO DO**


**CLIENTE**


Os usuários precisam de equipamentos receptores, como antenas ou roteadores


específicos para se conectarem à rede de rádio. Esses equipamentos podem ser


instalados em telhados, torres ou locais elevados para melhorar a recepção do sinal.


**LATÊNCIA E**


**VELOCIDADE**


A latência e a velocidade da conexão de rádio podem variar dependendo da qualidade


do sinal e do congestionamento da rede. Em alguns casos, a latência pode ser mais alta


do que em tecnologias com fio, como fibra óptica.


**LARGURA DE**


**BANDA LIMITADA**


As redes de rádio podem ter largura de banda limitada, o que pode afetar a capacidade


**de suportar múltiplos dispositivos e aplicativos simultaneamente.**


**CUSTOS VARIÁVEIS**


Os custos de assinatura de serviços de rádio podem variar dependendo da localização


do usuário e do provedor de serviço específico. Além disso, os custos de equipamento


inicial também podem ser relevantes.


**NECESSIDADE DE**


**LINHA DE VISÃO**


**DIRETA**


Em algumas configurações de rádio, pode ser necessário ter uma linha de visão direta


**entre a antena receptora e a torre de transmissão para obter uma boa qualidade de sinal.**


**USOS DIVERSOS**


Além de fornecer acesso à internet, a tecnologia de rádio é usada em comunicações de


rádio em duas direções, como rádio por satélite, que pode ser usada para acesso à


internet e transmissão de conteúdo de áudio e vídeo.


**(FUNIVERSA / CEB – 2010) A transmissão de sinais está condicionada à qualidade do meio de**


comunicação, que pode variar de acordo com as condições físicas a que esteja sujeito.


Parâmetros como velocidade de transmissão, atraso e variação no atraso de pacotes, taxa de erro


são afetados quando há perda na qualidade do meio físico. Assinale a alternativa que apresenta


o meio físico que sofre maiores interferências das variações climáticas, como acúmulo de nuvens


e precipitações.


a) Fibra óptica


b) Cabo de par trançado


c) Enlace de rádio


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


52


164



<!-- Página 53 -->

**49**


d) Cabo coaxial


e) Rede elétrica


**_______________________**


**Comentários: (a) Errado. A fibra óptica é bastante resistente a interferências externas, incluindo variações climáticas, pois transmite**


sinais de luz internamente; (b) Errado. O cabo de par trançado é suscetível a interferências eletromagnéticas, mas não diretamente a


variações climáticas como nuvens e chuva; (c) Correto. Enlaces de rádio, especialmente em comunicações via satélite ou ponto a


ponto, são bastante afetados por condições climáticas, como acúmulo de nuvens, chuvas e tempestades, prejudicando a qualidade


do sinal; (d) Errado. O cabo coaxial é relativamente protegido contra interferências externas e menos impactado por mudanças


climáticas; (e) Errado. A rede elétrica é mais sensível a variações de carga e interferências elétricas internas, não diretamente a


variações de clima como nuvens e precipitação (Letra C).


### Satélite


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


A tecnologia de acesso via satélite permite que usuários se conectem à Internet


utilizando sinais enviados e recebidos por satélites orbitando a Terra. Esse tipo de


acesso é especialmente útil para regiões muito remotas, como zonas rurais isoladas,


áreas montanhosas ou locais sem infraestrutura terrestre de telecomunicações (fibra


óptica, cabos, rádio). O funcionamento básico envolve uma antena parabólica


instalada na casa ou empresa do usuário, que se comunica diretamente com o satélite,


que, por sua vez, se conecta aos pontos da rede global de Internet.


Embora o acesso por satélite tenha a grande vantagem de cobertura praticamente global, ele também


apresenta algumas limitações importantes. A latência (atraso de resposta) é geralmente mais alta do que


em outras tecnologias, devido à distância que os sinais precisam percorrer até o satélite e voltar. Isso


pode prejudicar aplicações que exigem resposta rápida, como jogos online e chamadas de vídeo em


tempo real. Ademais, o serviço pode ser afetado por condições climáticas adversas (Ex: chuvas fortes) e,


tradicionalmente, o custo de instalação e manutenção tende a ser mais elevado do que outras alternativas.


**SATÉLITE**


**DESCRIÇÃO**


**TRANSMISSÃO VIA**


**SATÉLITE**


A tecnologia de satélite envolve o uso de satélites de comunicação em órbita da Terra.


Esses satélites atuam como retransmissores de sinais, permitindo que os provedores de


serviço transmitam dados de internet para os usuários e vice-versa.


**COBERTURA**


**GLOBAL**


Uma das principais vantagens da tecnologia de satélite é sua capacidade de fornecer


cobertura global. Isso significa que ela pode ser usada em áreas rurais, remotas ou em


locais onde a infraestrutura terrestre é limitada.


**EQUIPAMENTO DO**


**USUÁRIO**


Os usuários precisam de equipamentos específicos para se conectarem à internet via


satélite. Isso inclui uma antena parabólica e um modem via satélite. A antena parabólica


é instalada no local do usuário e aponta para o satélite de comunicação.


**LATÊNCIA**


Possui latência relativamente alta, porque os sinais de internet devem viajar para o


satélite e depois retornar à Terra. Embora a latência venha sendo reduzida, ainda pode


ser notada em aplicações sensíveis à latência, como jogos online em tempo real.


**VELOCIDADE**


**VARIÁVEL**


A velocidade da conexão via satélite pode variar dependendo da oferta do provedor de


serviço e das condições atmosféricas. Em geral, as conexões de satélite podem oferecer


velocidades que variam de moderadas a muito altas, dependendo do plano escolhido.


**CUSTO**


Os custos de assinatura de serviços de satélite podem variar e tendem a ser mais caros


do que os de tecnologias de acesso à internet por cabo ou DSL. O equipamento inicial,


como a antena parabólica e o modem, também tem um custo associado.


**USO EM LOCAIS**


**REMOTOS**


A tecnologia de satélite é especialmente útil em locais remotos, onde outras opções de


**banda larga não estão disponíveis.**


**REDES VSAT**


Em algumas configurações empresariais, a tecnologia de satélite é usada em redes de


satélite de pequena abertura de terminal de terra (VSAT). Isso permite a conectividade


de dados de alta velocidade para empresas e locais em áreas remotas.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


53


164



<!-- Página 54 -->

**50**


**APLICAÇÕES**


**DIVERSAS**


Além do acesso à internet, a tecnologia de satélite é usada em comunicações globais,


TV via satélite e comunicações por satélite em locais sem infraestrutura de


telecomunicações.


**(FUNRIO / IFBA – 2014) Qual o meio de comunicação importante para o Ensino à Distância em**


razão da possibilidade de realizar cobertura global, de possuir elevada largura de banda e de


possibilitar transmissões de difusão?


a) Cabo coaxial


b) Canal de HF


c) Fibra Óptica


d) Par trançado


e) Satélite


**_______________________**


**Comentários: (a) Errado. O cabo coaxial é usado para transmissões locais (como TV a cabo) e não oferece cobertura global; (b)**


Errado. O canal de HF (alta frequência) é usado para comunicações de longa distância em rádio, mas com baixa largura de banda,


inadequada para transmissões intensivas como ensino à distância; (c) Errado. A fibra óptica oferece alta largura de banda, mas


depende de cabeamento físico, não proporcionando cobertura global; (d) Errado. O par trançado é usado em redes locais (LANs) e


possui alcance e largura de banda limitados, sem cobertura global; (e) Correto. O satélite é ideal para o ensino à distância, pois


proporciona cobertura global, alta largura de banda e capacidade de transmissões de difusão (broadcast), alcançando regiões


remotas (Letra E).


### Telefonia Móvel


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


A tecnologia de acesso à Internet via telefonia móvel utiliza as redes celulares para conectar dispositivos


como smartphones, tablets e até computadores à Internet. Essa conexão é realizada por meio de torres


de transmissão (antenas) que se comunicam com dispositivos móveis utilizando padrões de comunicação


como 3G, 4G e, mais recentemente, 5G. À medida que a tecnologia evoluiu, as velocidades de conexão


aumentaram drasticamente, permitindo hoje acesso a vídeos em alta definição, videoconferências e jogos


online diretamente pelo celular, com alta mobilidade e em qualquer lugar que tenha cobertura de sinal.


Apesar da praticidade e da ampla cobertura urbana, o acesso móvel apresenta algumas limitações. A


qualidade da conexão pode variar bastante dependendo da densidade de usuários (como em grandes


eventos), da distância até a torre e de obstáculos físicos (prédios, montanhas). Além disso, muitos planos


de telefonia impõem limites de dados ou reduzem a velocidade após certo consumo mensal. Mesmo com


essas limitações, o acesso à Internet pela rede móvel é hoje uma das principais formas de conexão no


mundo, especialmente em países em desenvolvimento. Vejamos as principais gerações de telefonia:


▪


**Primeira Geração (1G): a primeira geração foi projetada para comunicação de voz usando sinais**


analógicos. Introduzida em 1982 e encerrada em 1990, era usada apenas para serviços de voz e


baseado em tecnologia chamada Advanced Mobile Phone System (AMPS).


▪


**Segunda Geração (2G): a segunda geração de redes móveis foi a primeira a utilizar a tecnologia**


digital para transmissão de voz. As principais tecnologias 2G incluíam o GSM (Sistema Global


para Comunicações Móveis) e o CDMA (Acesso Múltiplo por Divisão de Código).


▪


**Segunda Geração (2,5G): também chamada de GPRS (Serviço de Rádio Geral), essa geração**


representou uma melhoria nas redes 2G com maior capacidade de transferência de dados e


suporte limitado à internet móvel.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


54


164



<!-- Página 55 -->

**51**


▪


**Terceira Geração (3G): as redes 3G introduziram a transmissão de voz e vídeo digital, bem como**


a capacidade de acesso à internet móvel em alta velocidade. Tecnologias como o UMTS (Sistema


Universal de Telecomunicações Móveis) e o CDMA2000 foram comuns.


▪


**Quarta Geração (4G): o 4G foi projetado para oferecer velocidades de internet móvel**


significativamente mais rápidas em comparação com as gerações anteriores. Tecnologias, como


o LTE (Evolução a Longo Prazo) e o WiMAX, foram amplamente utilizadas.


▪


**Quinta Geração (5G): baseado na tecnologia OFDM, trata-se da geração atual de telefonia**


celular. Começou a ser implantada em alguns lugares ao final de 2018 e possuem uma largura


de banda maior, proporcionando maiores velocidades de download.


**TELEFONIA MÓVEL**


**DESCRIÇÃO**


**REDES DE**


**COMUNICAÇÃO**


**SEM FIO**


A tecnologia de telefonia móvel é baseada em redes de comunicação sem fio, como 3G,


4G (LTE) e 5G. Essas redes são projetadas para fornecer conectividade à internet em


áreas urbanas e rurais, bem como em movimento.


**SMARTPHONES E**


**DISPOSITIVOS**


**MÓVEIS**


Os dispositivos móveis, como smartphones e tablets, são usados para acessar a internet


por meio de redes móveis. Eles são equipados com módulos de comunicação que


suportam diferentes gerações de redes, como 3G, 4G e 5G.


**COBERTURA AMPLA**


As redes de telefonia móvel geralmente oferecem uma ampla cobertura geográfica. Isso


significa que os usuários podem acessar a internet em uma variedade de locais, desde


áreas urbanas densamente povoadas até áreas rurais remotas.


**VELOCIDADE**


**VARIÁVEL**


A velocidade da conexão à internet por telefonia móvel pode variar dependendo da


geração da rede e das condições locais. As redes 4G e 5G oferecem velocidades mais


altas em comparação com as redes 3G.


**PLANOS DE DADOS**


**MÓVEIS**


Os usuários normalmente adquirem planos de dados móveis de seus provedores de


serviços. Esses planos podem variar em termos de dados disponíveis, velocidade e


preço.


**WI-FI**


Além da conectividade de rede móvel, muitos dispositivos móveis também suportam


conexões Wi-Fi. Isso permite que os usuários se conectem a redes locais de alta


velocidade, como as disponíveis em residências, cafés, aeroportos e locais públicos.


**APLICAÇÕES**


**MÓVEIS**


Os smartphones e tablets executam uma variedade de aplicativos que facilitam o acesso


à internet. Isso inclui navegadores da web, aplicativos de mídia social, serviços de e-mail,


aplicativos de streaming de vídeo e muito mais.


**ROAMING**


**INTERNACIONAL**


Alguns planos de telefonia móvel oferecem a capacidade de acessar a internet enquanto


**viajam internacionalmente. Isso pode ser útil para turistas e viajantes de negócios.**


**ACESSO EM**


**MOVIMENTO**


A capacidade de acessar a internet em movimento é uma das principais vantagens da


tecnologia de telefonia móvel. Os usuários podem acessar informações, navegar na


web, verificar e-mails e muito mais enquanto estão em trânsito.


**5G E O FUTURO**


A introdução da tecnologia 5G representa um avanço significativo na velocidade e


capacidade de conexão da telefonia móvel. Isso possibilita uma variedade de novas


aplicações, como Internet das Coisas (IoT) e realidade aumentada (AR).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


55


164



<!-- Página 56 -->

**52**


## PROTOCOLOS DE COMUNICAÇÃO


## Conceitos Básicos


**INCIDÊNCIA EM PROVA: BAIXA**


**PROTOCOLOS DE COMUNICAÇÃO**


Protocolos são conjuntos de regras e convenções que especificam como os dispositivos em uma rede devem se


comunicar. Eles definem os formatos dos dados, a sequência de mensagens, a detecção e correção de erros, o


controle de acesso e muitos outros aspectos necessários para a comunicação eficaz entre computadores em uma


rede. Esses protocolos desempenham um papel fundamental na garantia de que diferentes dispositivos de rede,


com hardware e software diversos, possam se comunicar e trocar informações de maneira consistente.


Existe um renomado autor – chamado Andrew Tanenbaum – que afirma que “um protocolo é um acordo


entre as partes que se comunicam, estabelecendo como se dará a comunicação”. Outro grande autor –


chamado Behrouz Forouzan – declara que um “protocolo é um conjunto de regras que controlam a


**comunicação de dados”. Já esse que vos escreve – chamado Diego Carvalho – gosta de pensar em**


**protocolos simplesmente como um idioma.**


**(QUADRIX / CRM-TO – 2023) Um protocolo pode ser definido como um conjunto de regras e**


padrões que governa a comunicação entre os dispositivos em uma rede.


**_______________________**


**Comentários: em redes de computadores, um protocolo é um conjunto de regras, padrões e convenções que define como os**


dispositivos devem se comunicar, trocar dados e se comportar durante a comunicação (Correto).


**Imagine que você está em um país estrangeiro e deseja se comunicar com os habitantes locais.**


Considere que você não conhece o idioma deles, e eles não conhecem o seu idioma. Para se entenderem,


é necessário seguir regras específicas. Em uma rede de computadores, o idioma é como os dados são


representados e organizados para a comunicação. Isso inclui a estrutura e a gramática usadas para


transmitir informações de um dispositivo para outro.


**(FUNDEPES / CISSUL-MG – 2013) As regras e convenções usadas na comunicação das redes de**


computadores são conhecidas como:


a) conectores


b) idiomas


c) protocolos


d) tradutores


**_______________________**


**Comentários: (a) Errado. Conectores são componentes físicos; (b) Errado. Idiomas não são usados para reger comunicação em redes;**


(c) Correto. Protocolos são as regras formais da comunicação entre dispositivos; (d) Errado. Tradutores atuam em linguagens humanas


ou de programação, não em redes (Letra C).


Os protocolos de comunicação são como as regras que você segue para interagir com os habitantes


**locais. Eles definem como os dados são formatados, transmitidos e interpretados em uma rede. Cada**


**protocolo tem regras específicas, assim como diferentes idiomas têm suas próprias gramáticas e**


**vocabulários. Os dispositivos de rede, como computadores, roteadores e servidores, são como as**


pessoas que desejam se comunicar.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


56


164



<!-- Página 57 -->

**53**


Eles precisam seguir as regras do protocolo para trocar informações com outros dispositivos na rede, da


mesma forma que você segue as regras do idioma local para se comunicar com os habitantes locais.


**Assim como você pode usar um intérprete ou um dicionário para traduzir seu idioma para o idioma**


**local, os dispositivos de rede usam software e hardware para traduzir os dados do formato em que**


**estão para o formato que os outros dispositivos entendem.**


Isso permite que diferentes dispositivos em uma rede se comuniquem, independentemente de suas


**diferenças de hardware ou software. Em resumo, os protocolos de comunicação são como os idiomas**


**que os dispositivos de rede usam para se entender. Eles definem as regras para a transmissão de dados**


e permitem que diferentes dispositivos em uma rede se comuniquem, assim como seguir as regras de


um idioma permite que você se comunique em um país estrangeiro.


**(ZAMBINI / PRODESP – 2010) Como são chamadas as regras da comunicação entre computadores**


em uma rede local?


a) Tipos.


b) Limites.


c) Postagem.


d) Pilha.


e) Protocolos.


**_______________________**


**Comentários: (a) Errado. "Tipos" não se refere a regras de comunicação; (b) Errado. "Limites" não descreve esse conceito; (c) Errado.**


"Postagem" não tem relação com redes de computadores; (d) Errado. "Pilha" pode se referir à pilha de protocolos, mas não é o nome


das regras individualmente; (e) Correto. Protocolos são exatamente as regras de comunicação entre computadores em redes (Letra E).


**Hoje em dia, existe um conjunto de protocolos padrão da internet chamado TCP/IP! Ele é a base da**


comunicação de redes na internet e fornece as regras e convenções que permitem que dispositivos em


redes diferentes se comuniquem entre si de maneira eficaz. Não importa se é um notebook, um tablet ou


um computador, também não importa se utiliza Linux ou Windows ou se possui arquitetura x86 ou x64.


Se estiver conectado à Internet, estará utilizando o TCP/IP!


**(IBGP / Prefeitura de Belo Horizonte-MG – 2015) Um _____________ define as regras que o**


remetente, o destinatário e todos os demais dispositivos devem seguir para que seja possível a


comunicação em uma rede de computadores. Assinale a alternativa que completa CORRETAMENTE


a lacuna.


a) Comutador.


b) Demodulador.


c) Protocolo.


d) Roteador.


**_______________________**


**Comentários: um protocolo define as regras que o remetente, o destinatário e todos os demais dispositivos devem seguir para que seja**


possível a comunicação em uma rede de computadores. Comutadores são dispositivos que encaminham dados, demoduladores são


responsáveis por converter sinais analógicos em digitais e roteadores são dispositivos que direcionam pacotes entre redes (Letra C).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


57


164



<!-- Página 58 -->

**54**


## Modelo OSI/ISO


**INCIDÊNCIA EM PROVA: MÉDIA**


**MODELO OSI/ISO**


O Modelo OSI/ISO (Open Systems Interconnection / International Organization for Standardization) é um modelo


de referência utilizado para entender como os protocolos de rede funcionam e interagem. Ele divide as funções


de comunicação em uma rede de computadores em sete camadas, cada uma com um propósito específico. Essas


camadas são organizadas hierarquicamente e servem como um guia para o desenvolvimento e a compreensão


de protocolos de comunicação em redes.


Nós já sabemos que uma rede é uma combinação de hardware e software que envia dados de uma


**localidade para outra. Para que dados possam trafegar de um ponto a outro, é necessário que tanto**


**hardware quanto software realizem algumas tarefas. Pessoal, vocês já se perguntaram como um e-**


mail enviado para um amigo que mora do outro lado do mundo consegue chegar até o computador dele?


Tudo acontece tão rápido que até parece simples, mas não é!


**Falando especificamente do contexto de softwares, a atividade de enviar um e-mail pode ser**


**dividida em várias tarefas, cada uma das quais realizada por uma camada de software diferente.**


Professor, não estou entendendo bulhufas! Imaginem dois amigos se comunicando por cartas! O processo


de enviar uma carta a um amigo seria complexo se não existisse nenhum serviço disponível das agências


dos correios, concordam? Vejamos...


**Na imagem anterior, temos um remetente, um destinatário e um transportador – provavelmente um**


**carteiro. Olhando apenas para o lado do remetente, nós temos três tarefas que podem ser divididas em**


camadas; durante o transporte, a carta se encontra a caminho de seu destinatário (nesse momento, não


nos interessa analisar as tarefas realizadas pelo transporte); por fim, ocorre de forma similar do lado


**direito, mas em ordem inversa.**


De acordo com nossa análise, há três tarefas distintas no lado do remetente e outras três do destinatário,


**sendo que elas devem ser realizadas na sequência correta. Note que cada camada no lado do**


**remetente usa os serviços da camada imediatamente inferior. O remetente na camada mais alta utiliza**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


58


164



<!-- Página 59 -->

**55**


os serviços da camada intermediária; a camada intermediária usa os serviços da camada mais baixa; e a


camada mais baixa utiliza os serviços do transportador.


A passagem de dados pelas camadas do dispositivo entre emissor e receptor é possível graças a uma


interface entre cada par de camadas adjacentes. Cada interface define as informações e serviços que uma


**camada deve fornecer para a camada superior. Desde que uma camada forneça os serviços esperados**


**para a camada superior, a implantação específica de suas funções pode ser modificada ou**


**substituída, sem exigir mudanças nas camadas adjacentes.**


**(CESPE / PC-DF – 2021) No modelo OSI (Open Systems Interconnection), os dados trafegam entre**


sete camadas que se comunicam entre si por meio de serviços existentes nas interfaces entre


camadas adjacentes. Quando são alterados, os serviços obrigam que as respectivas camadas


adjacentes (superior e inferior) também sejam modificadas.


**_______________________**


**Comentários: no Modelo OSI, as camadas são projetadas de forma que mudanças em uma camada não afetem as camadas adjacentes,**


garantindo assim a independência das camadas. As interfaces entre camadas são definidas e padronizadas para evitar que as mudanças


em uma camada causem impacto nas camadas vizinhas. O objetivo é garantir a modularidade e a capacidade de atualização de cada


camada de forma independente (Errado).


**Galera, dividir um problema em camadas com tarefas e serviços específicos é uma excelente**


**estratégia para reduzir a complexidade de um problema. Pois bem... e se eu dissesse para vocês que**


os engenheiros e cientistas pioneiros no estudo de redes de computadores decidiram utilizar essa mesma


ideia? A ISO (International Standards Organization) criou um modelo conceitual para auxiliar a


compreender e projetar um modelo de redes de computadores:


# Modelo OSI


# (Open Systems Interconnection)


**Esse modelo é considerado um modelo de sistema aberto. Ele foi projetado para promover a**


interoperabilidade entre diferentes sistemas de rede e fabricantes, permitindo que sistemas de diferentes


origens se comuniquem de maneira eficaz. A ideia por trás de um sistema aberto é que ele não é restrito


a uma única entidade ou fabricante, mas segue padrões abertos que são amplamente aceitos e seguidos


pela indústria de tecnologia.


**(QUADRIX / CAU-AP – 2021) Em redes de computadores, o modelo OSI é conhecido como sendo**


um “sistema fechado”. É um modelo composto por três camadas e definido como um padrão que


apenas um determinado fabricante pode utilizar.


**_______________________**


**Comentários: o Modelo OSI é considerado um "sistema aberto" e não é limitado a um único fabricante. Ele é um modelo de referência**


que foi desenvolvido para padronizar a comunicação de redes de computadores e permitir a interoperabilidade entre diferentes


fabricantes e sistemas. Além disso, ele consiste em sete camadas e, não, em três. Cada camada desempenha um papel específico na


comunicação de rede e é projetada para ser independente de implementações específicas. Isso garante que várias empresas possam


seguir esse modelo e criar sistemas de rede compatíveis entre si (Errado).


Isso possibilita a criação de redes em que dispositivos de diferentes fabricantes possam funcionar em


conjunto de forma harmoniosa, seguindo as especificações do Modelo OSI.


**(CESPE / PC-DF – 2021) O modelo OSI (Open Systems Interconnection) possibilita a conexão de**


diferentes redes de computadores com sistemas operacionais Windows; para acessar máquinas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


59


164



<!-- Página 60 -->

**56**


ligadas à rede com sistema Linux, é necessário instalar, nelas, um sistema operacional Windows,


conforme modelo OSI implantado.


**_______________________**


**Comentários: o Modelo OSI não requer a instalação de um sistema operacional Windows nas máquinas para acessar sistemas Linux ou**


vice-versa. O Modelo OSI é uma estrutura de referência que define as camadas de comunicação em uma rede de computadores e não


está diretamente relacionado ao sistema operacional que está sendo executado nas máquinas (Errado).


**#**


**CAMADA**


**DESCRIÇÃO**


**PROTOCOLOS**


# 7


**APLICAÇÃO**


Camada responsável por habilitar o usuário, seja ele


humano ou software, a estabelecer a comunicação entre


aplicações e a acessar a rede.


HTTP, SMTP, FTP,


SSH, TELNET, SNMP,


POP3, IMAP, DNS.


# 6


**APRESENTAÇÃO**


Camada responsável por definir o formato para troca de


**dados entre computadores, como se fosse um tradutor.**


AFP, ICA, LPP, NCP,


NDR, TOX, XDR,


PAD.


# 5


**SESSÃO**


Camada responsável por permitir que duas ou mais


aplicações em computadores diferentes possam abrir, usar


e fechar uma conexão, chamada sessão.


**NETBIOS.**


# 4


**TRANSPORTE**


Camada responsável por organizar dados em segmentos e


que eles cheguem ao destino livre de erros (sem perdas,


sem duplicações e na ordem correta).


**TCP, UDP, NETBEUI.**


# 3


**REDE**


Camada responsável pelo endereçamento, roteamento e


entrega de pacotes individuais de dados desde sua origem


até o seu destino, provavelmente através de várias redes.


IP, ICMP, ARP RARP,


**NAT.**


# 2


**ENLACE**


Camada responsável por organizar os dados em frames (ou


quadros) e por estabelecer uma conexão nó-a-nó entre dois


dispositivos físicos que compartilham o mesmo meio físico.


Ethernet, Token


Ring, Bluetooth, Wi-


Fi.


# 1


**FÍSICA**


Camada responsável por definir as especificações elétricas


**e físicas da conexão de dados.**


**USB, DSL.**


**(CESPE / PC-AL – 2012) O modelo OSI (Open Systems Interconnection), um conjunto de protocolos**


destinados ao projeto de sistemas de redes, possibilita a comunicação entre todos os tipos de


sistemas de computadores.


**_______________________**


**Comentários: Modelo OSI é uma referência conceitual, uma abstração teórica sobre o projeto de sistemas de redes. Ele não é um**


conjunto de protocolos, apesar de ser possível encontrar os protocolos correspondentes à função de cada camada (Errado).


**MNEMÔNICO DAS CAMADAS5**


# F E R T S


# A


# A


**FÍSICA**


**ENLACE**


**REDE**


**TRANSPORTE**


**SESSÃO**


**APRESENTAÇÃO APLICAÇÃO**


**FLAMENGO**


**ENSACOU NA**


**REDE**


**TRÊS**


**SAPECADAS NO**


**ATLÉTICO E**


**AVAÍ**


**O Modelo OSI é basicamente um modelo de referência para conexão e projetos de sistemas de**


**redes que se baseia em camadas sobrepostas. Sendo bem rigoroso, esse modelo não é uma**


5 Se vocês quiserem, podem memorizar na ordem inversa das camadas também: Aplicação > Apresentação > Sessão > Transporte > Rede > Enlace


> Física – Mnemônico: Até A Sua Tia Ri Enquanto Fofoca


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


60


164



<!-- Página 61 -->

**57**


arquitetura de rede, dado que não especifica serviços e protocolos exatos que devem ser utilizados em


cada camada. Em outras palavras, nem sempre será possível “encaixar” um protocolo em uma camada


específica do Modelo OSI (Ex: X.25 é um protocolo que atua nas três primeiras camadas).


**Saiba mais:**


Esse modelo é apenas uma abstração teórica – uma referência conceitual – usado pela academia


para representar o que seria um modelo perfeito de rede com suas respectivas descrições de


camadas. Ele tem uma função mais didática do que pragmática. Não se trata de um modelo utilizado


atualmente em redes de computadores – na prática, a arquitetura utilizada atualmente é o TCP/IP.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


61


164



<!-- Página 62 -->

**58**


## Arquitetura TCP/IP


**INCIDÊNCIA EM PROVA: ALTA**


**ARQUITETURA TCP/IP**


A arquitetura TCP/IP (Transmission Control Protocol / Internet Protocol) é um conjunto de protocolos de


comunicação que são amplamente utilizados na internet e em redes locais. Ela fornece um conjunto de regras e


especificações que permitem que diferentes dispositivos se comuniquem em redes de computadores,


independentemente do fabricante ou sistema operacional.


Nós acabamos de ver em detalhes o Modelo OSI e descobrimos que – apesar de ser um modelo


conceitual bastante interessante e de facilitar o entendimento da comunicação entre redes – ele é apenas


um modelo teórico utilizado didaticamente para mostrar o funcionamento ideal da comunicação de


**dados em uma rede de computadores. Ele não é uma tecnologia, nem um conjunto de protocolos,**


**nem um software e só tem utilidade pedagógica.**


Na prática, o que é utilizado é a Arquitetura ou Pilha TCP/IP. Essa arquitetura foi desenvolvida – na verdade


– antes do Modelo OSI. Dessa forma, as camadas que nós veremos a seguir não correspondem


exatamente àquelas do Modelo OSI. A Arquitetura TCP/IP é o conjunto de protocolos e camadas


**utilizados para conectar várias redes diferentes de maneira uniforme – trata-se do conjunto padrão de**


**protocolos da Internet.**


**A quantidade e nome das camadas apresentada a seguir para a Arquitetura TCP/IP foi baseada na**


**documentação oficial (RFC 1122)6. No entanto, alguns autores modelam essa arquitetura com três,**


quatro ou cinco camadas de nomes bastante diversos. Observem que ela condensa as camadas de


aplicação, apresentação e sessão na camada de aplicação. Ademais, ela condensa a camada física e de


enlace na camada de enlace e chama a camada de rede de internet.


6 O projeto original do TCP/IP prevê quatro camadas (conforme a RFC 1122). Apesar disso, como os modelos TCP/IP e OSI não combinam, há autores que defendem


uma arquitetura híbrida de cinco camadas: física, enlace, rede, transporte e aplicação.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


62


164



<!-- Página 63 -->

**59**


**Saiba mais:**


Eventualmente, quando um servidor – uma máquina especializada – fornece os serviços de um


protocolo, é comum chamar esse servidor pelo nome do protocolo que ele implementa. Isso facilita


a compreensão e a identificação de servidores e seus propósitos. Logo, temos que:


**- Servidor que fornece serviços de páginas web pode ser chamado de: Servidor HTTP;**


**- Servidor que fornece serviços de envio de e-mails pode ser chamado de: Servidor SMTP;**


**- Servidor que fornece serviços de tradução de domínios pode ser chamado de: Servidor DNS;**


**- Servidor que fornece serviços de transferência de arquivos pode ser chamado de: Servidor FTP.**


**(CESPE / PF – 2009) Na tecnologia TCP/IP, usada na Internet, um arquivo, ao ser transferido, é**


transferido inteiro (sem ser dividido em vários pedaços), e transita sempre por uma única rota entre


os computadores de origem e de destino, sempre que ocorre uma transmissão.


**_______________________**


**Comentários: na verdade, os dados são divididos em pacotes antes de serem transmitidos. Além disso, os pacotes de dados podem**


seguir várias rotas possíveis na Internet, dependendo do tráfego da rede, dos saltos intermediários (roteadores) e das condições da rede


no momento da transmissão (Errado).


**(FAPEC / UFMS – 2020) Sobre a arquitetura TCP/IP, assinale a alternativa correta.**


a) É um modelo de referência distribuído em 7 camadas.


b) A camada 7 do modelo TCP/IP é a camada de Aplicação.


c) Possui apenas 4 camadas.


d) No modelo TCP/IP, a camada de Sessão serve para endereçar os pacotes.


e) A camada 1 do modelo TCP/IP é a camada de transporte.


**_______________________**


**Comentários: (a) Errado, esse item se refere ao Modelo OSI. A Arquitetura TCP/IP não é um modelo de referência e não possui 7**


camadas; (b) Errado, ele não possui 7 camadas; (c) Correto; (d) Errado, a camada de sessão não é parte do Modelo TCP/IP; (e) Errado,


trata-se da camada de Enlace (Acesso a Rede/Host) (Letra C).


**(QUADRIX / CRECI11 – 2022) O TCP/IP é um protocolo não hierárquico, que se constitui de um**


conjunto de protocolos organizados em diferentes camadas, as quais compartilham serviços entre


si, uma vez que estão no mesmo nível.


**_______________________**


**Comentários: TCP/IP é uma arquitetura e, não, um protocolo. Eles são organizados em camadas hierárquicas e, não, em um único nível.**


Cada camada possui funções específicas e se comunica com as camadas adjacentes para fornecer serviços de rede (Errado).


**(CESPE / TELEBRÁS – 2022) O conjunto de protocolos TCP/IP, também conhecidos como**


protocolos de Internet, são os principais responsáveis pelo envio e recebimento de dados na


comunicação dos computadores na Internet.


**_______________________**


**Comentários: o conjunto de protocolos TCP/IP é fundamental para a comunicação na Internet, sendo responsável pelo envio e**


recebimento de dados entre computadores na rede. Esses protocolos desempenham um papel essencial na transmissão de informações


e na garantia de que os dados sejam entregues com sucesso, proporcionando a base para o funcionamento da Internet. Logo, o conjunto


de protocolos TCP/IP é fundamental para a comunicação na Internet (Correto).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


63


164



<!-- Página 64 -->

**60**


**(QUADRIX / CRC-PR – 2022) Aplicação, Transporte e Internet são camadas da arquitetura TCP/IP.**


**_______________________**


**Comentários: a Arquitetura TCP/IP consiste em quatro camadas principais: a camada de Aplicação, a camada de Transporte, a camada**


de Internet (também chamada de Rede), e a camada de Acesso à Rede (Correto).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


64


164



<!-- Página 65 -->

**61**


## Principais Protocolos


### Protocolos da Camada de Rede


IP (Internet Protocol)


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


**INTERNET PROTOCOL (IP)**


O IP é a base da comunicação na Internet, sendo responsável por rotear pacotes de dados de origem para destino


em uma rede. Cada dispositivo conectado à Internet recebe um endereço IP exclusivo, que é usado para


identificar e encaminhar dados para o destinatário correto. Quando um dispositivo deseja enviar dados para


outro, ele divide os dados em pacotes. Cada pacote contém informações sobre o remetente, destinatário, dados


reais e outros metadados – esses pacotes são então enviados pela rede. O roteamento é o processo pelo qual os


pacotes são direcionados do remetente para o destinatário através de vários dispositivos intermediários, como


roteadores.


**O que significa essa sigla? Essa sigla significa Internet Protocol (em português, Protocolo de Internet).**


**Vamos traduzir também Internet? Inter significa entre e net significa rede, logo Internet significa entre**


redes. Agora vamos juntar tudo isso e dar um significado! IP é um protocolo – um conjunto de normas,


**padrões e convenções – para comunicação entre redes. O endereço IP define de forma única e**


**universal a conexão de um dispositivo (Ex: um computador ou um roteador).**


**(CESGRANRIO / BB – 2023) A rede global de computadores, conhecida como internet, foi**


difundida ao longo dos últimos anos entre vários países ao redor do mundo e revolucionou a forma


como as pessoas vivem. A internet é formada por redes de comunicação de dados interligadas


globalmente que trocam dados entre si, utilizando um protocolo de comunicação comum chamado:


a) Earth Protocol (EP)


b) World Protocol (WP)


c) Global Protocol (GP)


d) Internet Protocol (IP)


e) Neutral Protocol (NP)


**_______________________**


**Comentários: a internet é uma rede global de computadores interconectados, e o protocolo de comunicação comum que permite a**


troca de dados entre esses computadores é chamado de Internet Protocol (IP). O IP é essencial para a comunicação e roteamento de


dados na internet. As outras alternativas, como Earth Protocol (EP), World Protocol (WP), Global Protocol (GP) e Neutral Protocol (NP),


não representam protocolos de comunicação comumente utilizados na internet (Letra D).


**Eles são exclusivos no sentido de que cada endereço deﬁne uma única conexão com a Internet –**


**dois dispositivos jamais podem ter o mesmo endereço ao mesmo tempo na mesma rede. Além disso,**


eles são universais no sentido de que o sistema de endereçamento tem de ser aceito por qualquer host


(máquina) que queira se conectar à Internet.


IP: Características


O IP possui duas características importantes que podem cair em prova. Trata-se de um protocolo de


**distribuição de pacotes não confiável (ou de melhor esforço) e sem conexão. Vejamos:**


**a) Não confiável**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


65


164



<!-- Página 66 -->

**62**


O IP é considerado um protocolo de comunicação "não confiável" porque não fornece garantias de


**entrega de dados, confirmação de recebimento ou controle de fluxo. Ele é projetado para fornecer**


**roteamento eficiente de pacotes de dados pela rede, mas não inclui mecanismos embutidos para**


**verificar se os pacotes realmente chegam ao destino.**


**b) Sem Conexão**


O IP é considerado um protocolo "sem conexão" porque não estabelece uma conexão prévia antes de


**enviar dados. Em vez disso, cada pacote de dados contém dados suficientes para serem tratados**


**independentemente e roteados separadamente pelos dispositivos de rede. Dessa forma, eles**


podem seguir caminhos diferentes pela rede e chegar ao destino em ordens diferentes daquela em que


foram enviados.


IP: Versionamento


Agora vamos falar um pouquinho sobre versões do Protocolo IP. Nós temos basicamente duas versões:


**IPv4 (Versão 4) e IPv6 (Versão 6). Vamos iniciar nosso papo falando sobre o IPv4!**


**a) IPv4 (Versão 4)**


Esse protocolo utiliza endereços de 32 bits, que podem ser representados por meio de duas notações:


**Notação de Octetos Binários ou Notação Decimal Pontuada. Ambas as notações são comumente**


utilizadas, mas a Notação Decimal Pontuada é mais intuitiva para os humanos, facilitando a leitura e


compreensão dos endereços IP. No entanto, antes de prosseguir, vamos falar um pouco sobre


numeração...


**Saiba mais:**


Existem diversos sistemas de numeração! Seres humanos utilizam um sistema de numeração


decimal, isto é, nós fazemos contas utilizando dez dígitos (0, 1, 2, 3, 4, 5, 6, 7, 8 e 9). Já os


computadores utilizam um sistema de numeração binária, isto é, eles fazem contas utilizando apenas


dois dígitos (0 e 1) – o nome desse dígito binário é Bit (do inglês, Binary Digit). É possível converter


números de um sistema para outro sem nenhum inconveniente. Vejam abaixo o número 123 em


outros sistemas numéricos:


Na notação de octetos binários, os 32 bits são representados por meio de quatro conjuntos de oito bits,


sendo que esse conjunto de 8 bits (ou 1 byte) é chamado de octeto:


**ENDEREÇO IP COM NOTAÇÃO DE OCTETOS BINÁRIOS**


**10101010**


**01010101**


**11100111**


**10111101**


Ocorre que utilizar endereço em bits pode acabar incorrendo em erros. Como só temos os dígitos 0 e 1,


**se você tem miopia, pode acabar errando. Por conta disso, alguém teve a brilhante ideia de converter**


**esses números do sistema binário para o sistema decimal. Dessa forma, cada octeto em binário pode**


ir de 0 a 255 em decimal (você nunca vai encontrar um número que esteja fora dessa extensão). Se


convertermos os números da notação anterior para notação decimal, teremos:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


66


164



<!-- Página 67 -->

**63**


**ENDEREÇO IP COM NOTAÇÃO DECIMAL PONTUADA**


**170**


**.**


**85**


**.**


**231**


**.**


**189**


**(FCC / PC-SP – 2017) Assinale a sequência numérica abaixo que pode representar o Endereço IP**


(Internet Protocol) válido de um microcomputador em uma rede:


a) 10.260.25.200


b) 10.35.29.129


c) 10.0.40.290


d) 10.0.290.129


e) 10.35.260.290


**_______________________**


**Comentários: Endereços IP válidos no padrão IPv4 são compostos por quatro partes numéricas separadas por pontos (por exemplo,**


192.168.1.1), e cada parte deve estar dentro do intervalo de 0 a 255. Portanto, um endereço IP válido não pode ter partes numéricas


maiores que 255.ele varia de 0 a 255. Com base nisso, nós podemos analisar: (a) Errado, 260 > 255; (b) Correto; (c) 290 > 255; (d) 290 >


255; (e) 260 e 290 > 255 (Letra B).


Professor, está tudo muito abstrato! Você pode dar um exemplo? Claro! Para tal, eu vou propor um


exercício para vocês: eu quero que vocês pressionem simultaneamente as teclas Windows + R.


Quando vocês fizerem isso, aparecerá essa imagem da esquerda. Eu quero, então, que vocês escrevam


**o comando cmd e cliquem em OK.**


Notem que será exibida essa janela da esquerda. Em seguida, eu quero que vocês escrevam o comando


**ipconfig e aperte ENTER. No meu caso, foi exibido:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


67


164



<!-- Página 68 -->

**64**


**Eu destaquei em branco uma informação importante: meu Endereço IPv4 é 192.168.0.17! Lembrando**


que esse é o meu IP privado e, não, público.


**b) IPv6 (Versão 6):**


O IPv4 foi implementado em 1983, quando a internet ainda estava engatinhando. Nenhum engenheiro


de redes imaginou que teríamos em pouco tempo uma quantidade tão absurda de equipamentos no


mundo acessando a internet. Nós estávamos avançando em máxima velocidade ao esgotamento total de


**endereços IP. Era evidente: endereços não são infinitos – eles são recursos escassos como qualquer**


**outro...**


Conforme acabamos de ver, surgiram soluções de curto prazo para ajudar a resolver o problema de


esgotamento de endereços (Ex: NAT). No entanto, a escassez de endereços não era o único problema!


Havia outros, tais como a falta de tratamento específico para transmissão de áudio/vídeo em tempo real


e a criptografia/autenticação de dados para algumas aplicações. Tudo isso serviu de motivação para a


**criação de uma nova versão do Protocolo IP: IPv6 (Versão 6).**


**(FCC / MPE-RN – 2010) A Internet não foi originalmente projetada para lidar com um número**


extremamente grande de usuários. Como o número de pessoas com acesso à Internet aumentou


de maneira explosiva, o mundo está ficando sem endereços IP disponíveis. Para resolver esse


problema está sendo implantado o:


a) IPv4


b) IPvPLUS


c) IPMAX


d) IPv6


e) IPv8


**_______________________**


**Comentários: o IPv6 é a próxima geração do Protocolo da Internet (IP) e foi projetado para resolver o problema de esgotamento de**


endereços IP do IPv4, que ocorreu devido ao crescimento explosivo da Internet e ao aumento do número de dispositivos conectados. O


IPv6 fornece um espaço de endereço muito maior, com 128 bits, o que permite um número virtualmente ilimitado de endereços IP,


garantindo que haja endereços suficientes para atender às crescentes demandas da Internet (Letra D).


**A nova versão possui 128 Bits, logo temos até 2¹²8 possíveis endereços ou 340 undecilhões de**


endereços ou 340.282.366.920.938.000.000.000.000.000. 000.000.000 de endereços!


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


68


164



<!-- Página 69 -->

**65**


No IPv4, decidiu-se utilizar uma representação decimal de 32 bits para facilitar a configuração! Ainda que


**fizéssemos isso com o IPv6, teríamos uma quantidade imensa de números. Dessa forma, optou-se por**


**utilizar uma representação com hexadecimal, que necessita de todos os números e mais algumas**


letras: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F. Dividem-se 128 Bits em 8 grupos de 16 Bits (seção de 4


hexadecimais), separados por dois-pontos.


**(FCC / AL-AP – 2020) Com o advento do IPv6, os Desenvolvedores de Sistemas terão que se**


acostumar com a nova representação dos endereços. Por exemplo, um endereço IPv6


a) apresenta a mesma representação do IPv4, porém com 16 grupos de 8 bits, em vez dos 4 grupos


de 8 bits do IPv4.


b) possui oito grupos de 16 bits.


c) utiliza apenas caracteres minúsculos, não sendo aceitos os maiúsculos.


d) utiliza mais dígitos do que o IPv4, porém, ambas as representações separam os grupos de bits


com um ponto (“.”).


e) utiliza o sistema octal para representar os dígitos.


**_______________________**


**Comentários: (a) Errado. Enquanto o IPv4 utiliza 4 grupos de 8 bits (totalizando 32 bits) representados em decimais, o IPv6 utiliza 128**


bits, divididos em 8 grupos de 16 bits, e é representado em hexadecimal, não em grupos de 8 bits; (b) Correto. O IPv6 é composto por


128 bits, divididos em 8 grupos de 16 bits cada. Cada grupo é representado por 4 dígitos hexadecimais; (c) Errado. Não há distinção


entre maiúsculas e minúsculas na representação de endereços IPv6; (d) Errado. Os grupos em um endereço IPv6 são separados por dois-


pontos (:) e não por pontos; (e) Errado. O IPv6 usa o sistema hexadecimal para representar os dígitos, não o sistema octal. Hexadecimal


é uma base-16, que inclui os dígitos de 0 a 9 e as letras de A a F (Letra B).


**O IPv6 não possui o conceito de classes e nem endereço de broadcast. Além disso, como o endereço**


ainda fica grande com o hexadecimal, há algumas formas de abreviar: zeros não significativos de uma


seção (quatro dígitos entre dois-pontos) podem ser omitidos, sendo que apenas os zeros não


significativos podem ser omitidos e, não, os zeros significativos. Na tabela abaixo, temos um exemplo:


**ENDEREÇO ORIGINAL**


FDEC:0074:0000:0000:0000:B0FF:0000:FFF0


**ENDEREÇO ABREVIADO**


FDEC:74:0:0:0:B0FF:0:FFF0


**ENDEREÇO MAIS ABREVIADO**


FDEC:74::B0FF:0:FFF0


**Usando-se essa forma de abreviação, 0074 pode ser escrito como 74, 000F como F e 0000 como 0.**


**Observe que se tivéssemos o número 3210, por exemplo, não poderia ser abreviado. Outras formas de**


**abreviações são possíveis se existirem seções consecutivas formadas somente por zeros. Podemos**


**eliminar todos os zeros e substituí-los por um dois-pontos duplo. Note que esse tipo de abreviação é**


**permitido apenas uma vez por endereço (Ex: não pode 2001:C00::5400::9).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


69


164



<!-- Página 70 -->

**66**


**Se existirem duas ocorrências de seções de zeros, apenas uma delas pode ser abreviada. A**


reexpansão do endereço abreviado é muito simples: devemos alinhar as partes não abreviadas e inserir


zeros para obter o endereço original expandido. É interessante notar também que o IPv6 permite também


o endereçamento local, isto é, endereços usados em redes privadas. Por fim, o IPv6 não pode se


comunicar diretamente com o IPv4, mas existem diversas estratégias indiretas.


**ENDEREÇO ORIGINAL**


2001:0C00:0000:0000:5400:0000:0000:0009


**ENDEREÇO ABREVIADO**


2001:C00:0:0:5400:0:0:9


**ENDEREÇO MAIS ABREVIADO**


2001:C00::5400:0:0:9 ou 2001:C00:0:0:5400::9


**NÃO PODE SER ABREVIADO**


2001:C00::5400::9


**Para finalizar com o IP: não o confundam com IMEI (International Mobile Equipment Identity). Esse é**


um número único composto por 15 a 17 dígitos, utilizado para identificar dispositivos móveis, como


smartphones e tablets, na rede global. Cada dispositivo móvel possui um IMEI único, que pode ser usado


por operadoras de telefonia para bloquear o aparelho em caso de roubo, evitar a utilização de


equipamentos não homologados e auxiliar em serviços de localização e segurança.


**(QUADRIX / CRP-PE – 2018) Os computadores em redes IPv6 são identificados por um conjunto**


de algarismos conhecidos como endereços IP. Considerando essa informação, assinale a alternativa


que apresenta um endereço IPv6 incorreto.


a) 2001:0DH8:000:000:130G:000:000:140B


b) 2001:DB8:0:54::


c) 2001:DB8:0:0:130F::140B


d) 2001:DB8:0:54:0:0:0:0


**e) 2001:DB8::130F:0:0:140B**


**_______________________**


**Comentários: os endereços IPv6 devem consistir apenas em dígitos hexadecimais (0-9, A-F) e os caracteres válidos são dois-pontos**


(simples ou duplos). Logo, não admite letras como "G" ou “H” (Letra A).


### Protocolos da Camada de Transporte


TCP (Transmission Control Protocol)


**INCIDÊNCIA EM PROVA: ALTA**


**TRANSMISSION CONTROL PROTOCOL (TCP)**


Protocolo da camada de transporte, considerado confiável e orientado à conexão. Ele utiliza portas para


estabelecer conexões, utiliza controle de fluxo para evitar congestionamento na rede, permite a transferência de


dados bidirecional e confirma o recebimento de pacotes, retransmitindo os que não são confirmados. Além disso,


ele garante que os pacotes cheguem na ordem correta e utiliza a soma de verificação para detectar erros nos


dados recebidos. O TCP é amplamente utilizado em aplicações que requerem entrega garantida de dados, como


navegadores web e e-mail.


Nós já sabemos que o Protocolo IP é classificado como não-confiável porque não oferece garantias de


**entrega de pacotes, sequenciamento de pacotes ou proteção contra duplicatas. Para resolver esse**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


70


164



<!-- Página 71 -->

**67**


**problema de confiabilidade, nós temos um outro protocolo na camada de transporte chamado TCP**


**(Transmission Control Protocol). Por meio dele, é possível superar as limitações do Protocolo IP e**


oferecer uma comunicação confiável.


TCP: Funcionamento


**O Protocolo de Controle de Transmissão (TCP) é um protocolo confiável, pois garante que os dados**


**serão entregues íntegros e em ordem. Logo, se eu quero garantir que meu pacote chegará ao seu**


destino final, eu devo usar tanto o IP (protocolo que vai levar o pacote por várias redes) quanto o TCP


(que vai garantir a entrega do pacote). Para tal, encapsula-se o TCP dentro do pacote IP. Como é, Diego?


Isso mesmo! O TCP vai dentro do IP controlando e monitorando tudo...


**(CESPE / ABIN – 2018) Ainda que o TCP (Transmission Control Protocol) seja guiado por conexões**


confiáveis, é possível que ocorram erros no fluxo de baites de um computador específico para outro


na internet.


**_______________________**


**Comentários: questão polêmica! É óbvio que é possível que ocorram erros no fluxo de baites, no entanto o TCP os corrigirá e realizará**


a entrega do fluxo de bytes sem erros. O TCP é um protocolo confiável e robusto, mas não é infalível. Lembrando que erros podem ser


causados por vários fatores, como condições de rede instáveis, sobrecarga de rede, falhas de hardware, ou até mesmo falhas de software.


Logo, é possível que ocorram erros no fluxo de baites de um computador específico para outro na internet? Claro que é possível, mas o


TCP tentará evitá-los e, caso ocorram, ele fará a correção. No entanto, a questão infelizmente foi considerada como incorreta (Errado).


O IP não estabelece um contato com o destino antes de enviar os pacotes, não é capaz de garantir a


entrega dos dados, não é capaz de predizer quão congestionada estará uma rede e não é capaz controlar


**o fluxo de pacotes enviados para o destinatário. Já o TCP é um protocolo orientado à conexão e**


**confiável que faz o controle de congestionamento/fluxo e ainda permite a comunicação fim-a-fim.**


TCP: Portas


**Para finalizar esse protocolo, vamos falar sobre portas. Para tal, vamos fazer uma analogia: imaginem**


que moram cinco pessoas na sua casa. Para que um carteiro lhe entregue um pacote, ele precisa do seu


endereço. No entanto, esse endereço é compartilhado por toda a sua família. O carteiro não vai entrar na


sua casa, procurar qual é o seu quarto, bater na sua porta e entregar um pacote diretamente para você.


Nesse sentido, podemos dizer que a sua casa possui um único endereço, mas ela possui diversos quartos,


**cada um com uma porta de modo que cada morador pode utilizar o serviço dos Correios. Agora me**


**acompanhem: imaginem que um pacote de dados viajou o planeta e, por meio do seu endereço IP,**


**ele finalmente chegou ao seu computador. Só que o seu computador possui dezenas de processos**


diferentes em execução. E aí, qual deles é o dono do pacote?


Processos, professor? Sim, vamos fazer um teste! Pressionem de forma simultânea as teclas CTRL + SHIFT


**+ ESC! Esse atalho abrirá o Gerenciador de Tarefas do Windows. Observem que várias abas serão**


**exibidas, sendo que a primeira delas é a aba de processos. Nessa aba, estarão listados diversos**


processos que estão sendo executados atualmente em seu computador. No exemplo seguinte, no meu


computador, há dez aplicativos abertos em primeiro plano no momento em que eu escrevo essa aula –


cada um executando um ou mais processos. Logo, um processo é uma instância de uma aplicação em


execução em determinado momento.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


71


164



<!-- Página 72 -->

**68**


Quando nós falamos que a camada de transporte é fim-a-fim ou processo-a-processo, significa que ela


pode garantir a entrega de segmentos entre processos rodando em máquinas diferentes – ignorando nós


intermediários. Se chegam dados a uma máquina, ela não consegue saber quem é o remetente sem saber


**o número da porta. Por meio do número da porta, ela consegue entregar os segmentos de dados**


**diretamente ao destinatário correto.**


**Na camada de enlace de dados, nós utilizamos o Endereço MAC; na camada de rede, nós utilizamos**


**o Endereço IP; já na camada de transporte, nós utilizamos o Número da Porta para entregar dados**


**para um entre vários processos que estejam em execução no destino. Logo, o pacote percorreu o**


mundo inteiro em rotas terrestres e submarinas, chegou no meu computador e agora precisa saber qual


processo deve recebê-lo. Para tal, ele precisa do número da porta!


**O número da porta de destino é necessário para entrega e o número da porta de origem é**


**necessário para resposta. Professor, como são esses números? Cara, são apenas números que variam**


entre zero e 65535. Cada uma pode ser usada por um programa ou serviço diferente, de forma que – em


tese – poderíamos ter até 65536 serviços diferentes ativos simultaneamente em um mesmo servidor (tudo


isso em um único Endereço IP)7.


Por exemplo: quando você está acessando uma página web por meio de um navegador, essa página web


**está armazenada em um servidor em algum lugar do mundo, e o navegador está no seu computador. O**


**navegador é utilizado para acessar a web, e o protocolo padrão da web é o HTTP! Logo, para que o**


seu computador troque dados com o servidor que armazena a página do Estratégia Concursos, você


precisará de uma porta. Vocês se lembram do porquê?


Porque um pacote encontrará o computador ou o servidor, mas não saberá qual processo é o dono do


pacote. No caso do HTTP, a porta padrão é a 80! Por que exatamente esse número? Galera, tem uma


7 A combinação do Protocolo + Endereço IP + Número da Porta é também chamada de Socket.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


72


164



<!-- Página 73 -->

**69**


organização chamada IANA (Internet Assigned Number Authority) responsável por definir e controlar


algumas portas – ela definiu que a porta do HTTP é a 80! Logo, vamos fazer um último teste! Tentem


**acessar o endereço: http://www.estrategiaconcursos.com.br:80.**


Notem que a página do Estratégia Concursos abrirá normalmente. Agora tentem com um número de


**porta diferente – por exemplo: http://www.estrategiaconcursos.com.br:21.**


**Vejam que retornará um erro chamado ERR_UNSAFE_PORT. Esse erro é retornado quando você tenta**


acessar dados utilizando uma porta não recomendada pelo navegador. Em outras palavras, você está


**utilizando a porta errada! Agora para fechar a nossa analogia: o endereço IP contém o endereço da**


**sua casa, mas é a porta que determinará a qual quarto (processo) pertence o pacote.**


UDP (User Datagram Protocol)


**INCIDÊNCIA EM PROVA: BAIXÍSSIMA**


**USER DATAGRAM PROTOCOL (UDP)**


Protocolo da camada de transporte, considerado sem conexão e utiliza portas para comunicação de forma similar


ao TCP. Ele não possui controle de fluxo e permite a transferência de dados rápida, mas sem garantias de entrega,


ordem ou integridade. Esse protocolo é considerado não confiável porque não é capaz de confirmar o


recebimento de pacotes e não retransmite os pacotes perdidos. Ele também não reordena pacotes e realiza


apenas verificações básicas de erros nos dados recebidos (mas não os corrige). Por fim, ele não requer


estabelecimento de conexão antes da transferência de dados, sendo ideal para aplicações que requerem


transmissão rápida, como streaming de vídeo e jogos online.


**Protocolo da Camada de Transporte, ele fornece um serviço de entrega sem conexão e não-**


**confiável (sem controle de fluxo e de congestionamento). Esse protocolo é praticamente o inverso do**


anterior – ele não adiciona nenhum controle adicional aos serviços de entrega do IP, exceto pelo fato de


implementar a comunicação entre processos, em vez da comunicação entre hosts. Ele até realiza alguma


verificação de erros, mas de forma muito limitada.


Professor, se esse protocolo é tão simples assim, por que um processo iria querer usá-lo? Com as


desvantagens vêm algumas vantagens! Por ser muito simples, ele tem um baixo overhead (tráfego


**adicional). Se um processo quiser enviar uma pequena mensagem e não se preocupar muito com a**


**confiabilidade, o UDP é uma boa escolha. Ele exige menor interação entre o emissor e o receptor**


**do que quando utilizamos o TCP.**


**Alguns contextos específicos não se preocupam se um pacote eventualmente for perdido,**


**duplicado ou chegar fora de ordem. Se eu estou conversando com outra pessoa por áudio ou vídeo,**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


73


164



<!-- Página 74 -->

**70**


perder um ou outro pacote de dados não causa problemas significativos – talvez eu perca uma palavra ou


outra quando estou conversando por áudio com alguém; se eu estiver conversando por vídeo, pode ser


que eu perca alguns quadros.


No entanto, não faz nenhum sentido tentar reenviar esses pacotes perdidos – como ocorre com o TCP.


Por quê? Porque nesses serviços real-time (tempo real), essas pequenas perdas são insignificantes.


**Bacana? TCP e UDP possuem algumas vantagens e desvantagens em relação ao outro dependendo**


**do contexto de utilização. Para não ter mais confusão, vamos ver uma tabela comparativa entre TCP e**


UDP...


**TCP**


**UDP**


É comparativamente mais lento que o UDP


É comparativamente mais rápido que o TCP


Entregas confiáveis


Entregas não confiáveis (melhor esforço)


Orientado à conexão


Não orientado à conexão


Dados perdidos são retransmitidos


Dados perdidos não são retransmitidos.


Realiza controle de fluxo e congestionamento Não realiza controle de fluxo e congestionamento


Tolera atrasos, mas não tolera perdas


Tolera perdas, mas não tolera atrasos


Envia dados em unicast


Envia dados em unicast, multicast ou broadcast


Oferece conexão ponto a ponto


Oferece conexão ponto a ponto ou ponto-multiponto


Bastante utilizada em e-mail, navegação, etc.


Bastante utilizada em VoIP, streaming, etc.


### Protocolos da Camada de Aplicação


Protocolos de E-Mail


**INCIDÊNCIA EM PROVA: ALTA**


**Correio Eletrônico (E-Mail) é uma forma de comunicação digital que permite aos usuários enviar e**


**receber mensagens através de redes eletrônicas. O serviço de correio eletrônico é baseado em uma**


arquitetura cliente/servidor, isto é, uma arquitetura composta de máquinas responsáveis por oferecer


serviços (por essa razão, é chamada de servidor) e de máquinas responsáveis por consumir serviços (por


essa razão, é chamada de cliente).


No decorrer desse tema, vamos ver diversos termos que vocês estão acostumados, mas que podem gerar


dúvidas. Dessa forma, vamos parar um pouquinho para detalhá-los:


**CLIENTE DE E-**


**MAIL**


**Trata-se de uma aplicação instalada em uma máquina local que permite enviar/receber**


e-mails (Ex: Mozilla Thunderbird, Microsoft Outlook, etc);


**SERVIDOR DE E-**


**MAIL**


**Trata-se de uma máquina especializada que recebe e-mails de um cliente de e-mail ou**


de um webmail, e os envia para o servidor de e-mail de destino;


**PROVEDOR DE E-**


**MAIL**


**Trata-se de uma empresa ou serviço que hospeda e disponibiliza serviços de e-mail para**


outras empresas ou usuários finais (Ex: Gmail, Outlook, Yahoo, Uol, etc);


**WEBMAIL**


**Trata-se de uma aplicação hospedada em um servidor remoto que permite**


enviar/receber e-mails (Ex: Outlook.com, Gmail.com, Yahoo.com, Uol.com, etc).


Os principais protocolos de correio eletrônico são: SMTP, POP e IMAP. Vamos vê-los resumidamente na


tabela a seguir e depois entraremos nos detalhes de cada um:


**PROTOCOLOS**


**DE E-MAIL**


**DESCRIÇÃO**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


74


164



<!-- Página 75 -->

**71**


**SMTP**


Protocolo utilizado basicamente para enviar e-mails. Ele transfere mensagens de e-mail de um


cliente para um servidor ou entre servidores. Funciona bem para a entrega de mensagens, mas


**não para recuperá-las.**


**POP**


Protocolo projetado para recuperar e-mails de um servidor. Quando você o utiliza, os e-mails


são baixados para o seu dispositivo e geralmente são excluídos do servidor. Isso é útil para


acessar e-mails offline, mas pode ser limitante se você usar vários dispositivos, pois as


mensagens estão disponíveis apenas no dispositivo onde foram baixadas inicialmente.


**IMAP**


Também usado para recuperar e-mails de um servidor, mas – diferentemente do anterior – ele


mantém as mensagens no servidor. Isso permite que você acesse seus e-mails de vários


dispositivos, mantendo tudo sincronizado. As mudanças feitas em um dispositivo (como ler ou


excluir uma mensagem) são refletidas em todos os outros dispositivos.


# SMTP


# POP3


# IMAP


**ENVIAR**


**RECEBER E COPIAR**


**RECEBER E ACESSAR**


**(FGV / Prefeitura de Manaus-AM – 2022) Os termos POP3, IMAP e SMTP estão associados aos**


mecanismos de funcionamento para:


a) arquivos de áudio.


b) arquivos de imagens.


c) correio eletrônico.


d) editores de textos.


e) planilhas eletrônicas.


**_______________________**


**Comentários: (a) Errado, esses termos não se aplicam a arquivos de áudio; (b) Errado, esses termos não se aplicam a imagens; c) Correto,**


esses termos diretamente ligados ao funcionamento do correio eletrônico; (d) Errado, esses termos não têm relação com editores de


texto; (e) Errado. Esses termos não se referem a planilhas (Letra C).


**(FAT / CEETEPS – 2023) Protocolos são regras definidas e precisas de uso da internet. Dessa forma,**


representam o conjunto de regras de como as coisas devem acontecer quando estamos


navegando, recebendo ou enviando e-mail. São exemplos de protocolos:


I. Protocolo HTML, responsável pela navegação da internet.


II. Protocolos POP3 e IMAP, responsáveis pela recepção dos e-mails.


III. Protocolo SMTP, responsável pelo envio de e-mails.


É correto afirmar que:


a) as afirmativas I, II e III estão corretas.


b) somente a afirmativa I está correta.


c) somente a afirmativa II está correta.


d) somente a afirmativa III está correta.


e) somente as afirmativas II e III estão corretas.


**_______________________**


**Comentários: (I) Errado. HTML (Hypertext Markup Language) não é um protocolo, mas sim uma linguagem de marcação usada para criar**


e estruturar páginas na web. O protocolo responsável pela navegação na internet é o HTTP (Hypertext Transfer Protocol); (II) Correto.


POP3 (Post Office Protocol version 3) e IMAP (Internet Message Access Protocol) são protocolos usados para receber e-mails de um


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


75


164



<!-- Página 76 -->

**72**


servidor de e-mail; (III) Correto. SMTP (Simple Mail Transfer Protocol) é o protocolo padrão usado para enviar e-mails de um cliente para


um servidor de e-mail e entre servidores de e-mail (Letra E).


E-Mail: SMTP


**SIMPLE MAIL TRANSFER PROTOCOL (SMTP)**


Protocolo da camada de aplicação responsável pelo envio de e-mails de um cliente para um servidor ou entre


servidores de e-mail. Ele é bastante utilizado por clientes de e-mail e servidores de e-mail para a transmissão de


mensagens de correio eletrônico, funcionando por meio de uma arquitetura cliente/servidor. Além disso, é


interoperável com outros protocolos de e-mail (Ex: POP3 e IMAP) para uma funcionalidade de e-mail completa.


**O SMTP é um protocolo da camada de aplicação utilizado para enviar mensagens de e-mail de um**


**cliente de e-mail para um servidor de e-mail e entre servidores de e-mail em uma rede de**


**computadores. Quando um usuário envia um e-mail, o SMTP cuida de encaminhar essa mensagem do**


servidor de e-mail do remetente para o servidor de e-mail do destinatário. O SMTP é eficaz para enviar


mensagens, mas não para recuperá-las ou armazená-las.


# S


# M


# T


# P


**SUA**


**MENSAGEM**


**TÁ**


**PARTINDO**


Ele também é utilizado para a comunicação entre servidores de e-mail, permitindo que eles passem e-


mails de um para o outro até que a mensagem alcance o servidor de e-mail do destinatário final (veremos


**esse caso específico mais à frente). O SMTP – em seu uso moderno – inclui mecanismos de**


**autenticação para aumentar a segurança, ajudando a prevenir o abuso do sistema de e-mail, como**


**o envio de spam. Vejamos alguns cenários de utilização:**


**a) Cenário 1: troca de e-mails em um mesmo provedor**


Vamos supor que Diego deseja enviar um e-mail para Renato e ambos possuem uma conta no mesmo


provedor de e-mail, logo utilizarão o mesmo servidor de e-mail. Considere que o e-mail de Diego é


**diego@gmail.com e o e-mail de Renato é renato@gmail.com. Notem que o domínio é o mesmo**


**(gmail.com), logo se trata do mesmo provedor de e-mail, portanto ambos acessam o mesmo**


**servidor de e-mail.**


Quando Diego quiser enviar um e-mail para Renato, a mensagem não será encaminhada diretamente de


um para o outro. Por quê? Porque o serviço de correio eletrônico é baseado em um modelo


cliente/servidor, logo o remetente e o destinatário não se comunicam de forma direta. Dessa forma, a


mensagem de Diego deve passar pelo servidor de e-mail antes de chegar a Renato. E o que o servidor


**faz? Ele armazena a mensagem! Onde ele armazena? Na caixa postal de Renato!**


**Saiba mais:**


Vamos fazer uma analogia: suponha que você trabalha viajando o país e não possui um endereço


físico. Ainda assim, você pode precisar receber correspondências ou encomendas eventualmente.


E agora, o que fazer? Você pode ir aos Correios e contratar um serviço de Caixa Postal. O que é


isso? É um recipiente para receber correspondências e encomendas de maneiras prática, sem


precisar ter um endereço fixo ou alguém em casa para recebê-los. No contexto de e-mails, a caixa


postal tem o mesmo sentido.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


76


164



<!-- Página 77 -->

**73**


**A caixa postal de e-mail funciona exatamente assim: o servidor de e-mail armazenará a mensagem**


**enviada por Diego na caixa postal de Renato. Professor, quando o Renato vai ler o e-mail enviado? Isso**


é irrelevante porque o serviço de e-mail é assíncrono, isto é, a comunicação não exige uma sincronia para


ocorrer – ela pode ocorrer de maneira simplesmente dessincronizada. Ainda não entendi muito bem,


professor...


Galera, um exemplo de serviço síncrono é um chat ou um telefonema: quando um fala, o outro deve estar


disponível no mesmo momento para que possa responder à mensagem; caso contrário, a conversa não


fluirá. Você não vai ligar para alguém, falar “alô” para ela responder só daqui duas horas! Um serviço


assíncrono permite que o destinatário leia e responda quando bem entender (como nós fazemos com


mensagem e áudio no Whatsapp). Então, vamos resumir...


Diego compõe uma mensagem no Gmail e a envia para Renato. O SMTP é


utilizado para enviar esta mensagem do cliente de e-mail de Diego para o


servidor de e-mail do Gmail. Uma vez que o servidor do Gmail recebe a


mensagem, ele identifica que o destinatário, Renato, também está no Gmail. O


servidor então processa a mensagem internamente, sem a necessidade de


enviar a mensagem para outro servidor. A mensagem é colocada na caixa postal


de Renato no Gmail, que pode acessá-la posteriormente.


**b) Cenário 2: troca de e-mails em provedores diferentes**


Suponha agora que o e-mail de Diego é diego@gmail.com e o e-mail de Renato é renato@yahoo.com.


Nesse caso, temos domínios diferentes, logo teremos provedores (e servidores) diferentes entre os


usuários. Quando Diego enviar uma mensagem para Renato, a mensagem sai do seu programa cliente


de e-mail e chega até o servidor de correio de origem (também chamado de servidor de saída).


O servidor de correio de origem analisa apenas o segmento que se encontra após o símbolo de @ para


**identificar o endereço de domínio de destino (renato@yahoo.com). O servidor de saída – ainda por meio**


do SMTP – envia a mensagem para o servidor de correio de destino (também chamado de servidor de


entrada). O servidor de correio de destino identifica a informação existente antes do símbolo @


**(renato@yahoo.com) e deposita a mensagem em sua respectiva caixa postal.**


Quando Renato quiser, ele utiliza seu programa cliente de e-mail ou webmail para – por meio do POP3


ou IMAP – recuperar a mensagem e/ou armazená-la na máquina local. Vamos resumir...


Diego escreve e envia um e-mail para Renato por meio do Gmail. O SMTP transfere a mensagem para o


servidor de e-mail do Gmail. Esse servidor também utiliza o SMTP para enviar a mensagem para o servidor


de e-mail do Yahoo, que é o provedor de Renato. Este processo pode envolver a mensagem passando


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


77


164



<!-- Página 78 -->

**74**


por vários servidores e redes de computadores na internet. Uma vez que o servidor do Yahoo receba a


mensagem, ele a processa e entrega na caixa de Renato no Yahoo.


**(OBJETIVA / Prefeitura de Canoas-RS – 2023) O serviço de correio eletrônico, ou Electronic Mail**


(E-Mail), é um dos serviços mais antigos e utilizados atualmente na rede. Para o envio de mensagens


entre os servidores, o protocolo utilizado é o:


a) Simple Mail Transfer Protocol (SMTP).


b) Transmission Control Protocol (TCP).


c) Hypertext Transfer Protocol (HTTP).


d) Hypertext Transfer Protocol Secure (HTTPS).


e) File Transfer Protocol (FTP).


**_______________________**


**Comentários: (a) Correto. O SMTP é o protocolo padrão usado para o envio de mensagens de e-mail entre servidores. Ele opera na**


camada de aplicação e é essencial no fluxo de saída de e-mails; (b) Errado. O TCP é um protocolo de transporte que dá suporte ao SMTP,


mas não é usado diretamente para envio de e-mails; (c) Errado. O HTTP é utilizado para navegação na web, não para envio de e-mails;


(d) Errado. O HTTPS é a versão segura do HTTP, usada em sites com criptografia, sem relação direta com o envio de e-mails entre


servidores; (e) Errado. O FTP é utilizado para transferência de arquivos, não para serviços de e-mail (Letra A).


E-Mail: POP


**POST OFFICE PROTOCOL (POP)**


Protocolo da camada de aplicação responsável por recuperar e-mails de um servidor de e-mail. Em regra, ele


baixa os e-mails do servidor para o cliente local e os deleta do servidor, mas há outros modos de funcionamento.


O POP3 suporta criptografia via SSL/TLS e autenticação através de usuário/senha, além de permitir a leitura de e-


mails offline e controle limitado sobre as mensagens no servidor. Por outro lado, ele não sincroniza o estado da


mensagem entre múltiplos dispositivos (lido/não lido, marcado/não marcado). Ele é menos flexível que IMAP,


sendo ideal para usuários que acessam e-mail de um único dispositivo.


**O POP3 é um protocolo da camada de aplicação criado como uma forma simplificada para fazer o**


**download de mensagens da caixa postal de um servidor de correio eletrônico para a máquina do**


**usuário. Por meio desse protocolo, Renato poderá acessar a caixa postal no servidor de correio remoto**


e baixar seus e-mails para a sua máquina local. Galera, o POP já foi mais popular (piada infame), mas é


bem menos utilizado hoje em dia. Por quê, professor?


Antigamente, o espaço de armazenamento dos servidores de correio eletrônico era bastante pequeno.


Hoje em dia, qualquer provedor oferece uma conta gratuita com 15Gb de espaço de armazenamento.


Há muito tempo, nem se você pagasse, você teria tanto espaço assim disponível. Era comum, inclusive,


que os usuários tivessem que acessar seus e-mails todos os dias para evitar que a caixa de e-mails ficasse


lotada e futuros e-mails não fossem recebidos.


**O POP era extremamente útil porque ele permitia apagar a mensagem do servidor de correio**


**eletrônico após a leitura pelo destinatário e armazená-la em sua máquina local. Dessa forma, o**


espaço de armazenamento era liberado para a chegada de novos e-mails no servidor. Na verdade, esse


é o modo padrão de funcionamento desse protocolo, mas possui duas maneiras distintas de trabalhar


com correio eletrônico.


**No modo Delete/Download, ele remove as mensagens da caixa postal após a realização do**


**download para a máquina local. Esse modo tem como vantagens poder organizar as mensagens**


recebidas e abrir espaço no servidor para o recebimento de novas mensagens. No entanto, o


gerenciamento de e-mails se tornava complexo se o usuário utilizasse mais de um computador – além do


risco de sua máquina ser infectada por um malware ou simplesmente ser furtada.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


78


164


==3d76e4==



<!-- Página 79 -->

**75**


**No modo Keep/Notification, ele permanece realizando o download dos e-mails para a máquina**


**local, porém ele não os remove da caixa postal. Esse modo tem como vantagens manter um**


gerenciamento centralizado dos e-mails e não correr o risco de perda de dados porque os e-mails eram


mantidos no servidor. No entanto, o armazenamento de e-mails poderia ultrapassar o espaço de


armazenamento, resultando em um descarte de novos e-mails recebidos.


**(CESPE / CODEVASF – 2021) O POP3 é um protocolo utilizado para serviços de correio eletrônico**


e tem a função de transporte no envio de emails do cliente para o destinatário.


**_______________________**


**Comentários: esse protocolo é – de fato – um protocolo utilizado para serviços de correio eletrônico, mas sua função principal não é o**


transporte de e-mails do cliente para o destinatário. Em vez disso, o POP3 é usado para recuperar e-mails de um servidor de e-mail para


o cliente de e-mail do usuário. O protocolo utilizado para o envio de e-mails do cliente para o destinatário é o SMTP (Errado).


**(VUNESP / Câmara de Monte Alto – 2019) Na Internet, diversos protocolos são utilizados, como o**


que permite recuperar o correio localizado em algum servidor afastado, permitindo que um usuário


descarregue as suas mensagens desse servidor. Esse protocolo é o:


a) FTP


b) LDAP


c) POP3


d) SMTP


e) TelNet


**_______________________**


**Comentários: (a) Errado. O FTP (File Transfer Protocol) é usado para transferência de arquivos, não para recuperação de e-mails; (b)**


Errado. O LDAP (Lightweight Directory Access Protocol) é utilizado para acesso a serviços de diretório, como listas de usuários, e não


para acesso a mensagens de e-mail; (c) Correto. O POP3 (Post Office Protocol version 3) é um protocolo utilizado para recuperar


mensagens de e-mail de um servidor remoto, permitindo que o usuário baixe as mensagens para seu computador local; (d) Errado. O


SMTP é usado para envio de mensagens de e-mail, não para recuperação; (e) Errado. O Telnet é um protocolo para acesso remoto a


sistemas, e não tem relação com correio eletrônico (Letra C).


O POP3 era indicado para as pessoas que não possuíam acesso fácil à Internet, para poderem consultar


**os e-mails recebidos de forma offline. Lembrem-se que – até um tempo atrás – o acesso à Internet era**


**algo bastante raro e muitas pessoas não podiam ficar sem acesso aos seus e-mails quando não**


**estivessem conectadas à Internet. A verdade é que o tempo foi passando e o POP3 foi se mostrando**


ineficiente em algumas situações.


Por exemplo, ele não permite ao usuário organizar mensagens ou criar pastas no servidor; não permite


que o usuário verifique parte do conteúdo da mensagem antes de fazer o download; possui problemas


**quando configurado em mais de um computador; etc. Já o IMAP permite que você acesse todos os**


**seus correios eletrônicos a qualquer momento.**


**(OBJETIVA / Prefeitura de Canoas-RS – 2023) O sistema de e-mail convencional é baseado na**


arquitetura cliente/servidor. As mensagens e os dados dos usuários que são utilizados para sua


autenticação ficam no servidor. Os usuários utilizam uma interface (cliente) para criar, enviar e


receber novas mensagens. Para um cliente ler as mensagens, pode ser usado o protocolo:


a) Simples File Transfer Protocol (SFTP)


b) Post Office Protocol (POP3).


c) Secure Shell (SSH).


d) Dynamic Host Configuration Protocol (DHCP).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


79


164



<!-- Página 80 -->

**76**


e) Hypertext Transfer Protocol (HTTP).


**_______________________**


**Comentários: (a) Errado. O SFTP (SSH File Transfer Protocol) é utilizado para transferência segura de arquivos, não é utilizado para leitura**


de e-mails; (b) Correto. O POP3 (Post Office Protocol version 3) é o protocolo responsável por permitir que o cliente de e-mail acesse e


leia mensagens armazenadas no servidor, sendo amplamente usado em arquiteturas cliente/servidor de e-mail; (c) Errado. O SSH (Secure


Shell) é usado para acesso remoto seguro a sistemas, não para leitura de mensagens de e-mail; (d) Errado. O DHCP é responsável por


atribuir dinamicamente endereços IP na rede, sem relação com correio eletrônico; (e) Errado. O HTTP é usado para navegação na web,


e embora possa ser usado em webmail, não é um protocolo nativo para leitura de e-mails em clientes tradicionais de e-mail (Letra B).


E-Mail: IMAP


**INTERNET MESSAGE ACCESS PROTOCOL (IMAP)**


Protocolo da camada de aplicação responsável pelo acesso, gerenciamento e sincronização de e-mails


armazenados em um servidor de e-mail. Ele permite ao usuário visualizar e manipular mensagens diretamente


no servidor, além de sincronizar o estado das mensagens (lido/não lido, marcado/não marcado) entre múltiplos


dispositivos. Ele suporta criptografia via SSL/TLS e autenticação através de usuário e senha. Esse protocolo é mais


flexível que o POP3, sendo ideal para usuários que acessam e-mail de múltiplos dispositivos. As mensagens


geralmente permanecem no servidor, permitindo acesso a partir de qualquer dispositivo.


Um usuário pode verificar o cabeçalho de um e-mail antes de baixá-lo; pode procurar pelo conteúdo de


um e-mail antes de baixá-lo; pode baixar parcialmente um e-mail – isso é útil se a largura de banda for


limitada e o e-mail tiver conteúdos com grandes exigências de largura de banda; um usuário pode criar,


eliminar ou renomear caixas de correio no servidor de e-mail; e pode criar uma hierarquia de caixas de


correio em pastas para armazenamento de e-mails.


O IMAP é equivocadamente associado a webmails pelo caráter de repositório central que esses serviços


oferecem ao permitir amplo acesso a e-mails (mobilidade). No entanto, navegadores (e


**consequentemente webmails) não suportam IMAP – eles utilizam o HTTP/HTTPS! O IMAP possui uma**


**versão mais segura chamada IMAPS (IMAP Secure). Nesse caso, ele utilizará a Porta 993 e, não, 143.**


Vamos ver uma tabela comparativa:


**POP3**


**IMAP**


Post Office Protocol (Version 3)


Internet Message Access Protocol


Não recomendado para múltiplos dispositivos


Recomendado para acesso em múltiplos dispositivos


Não permite criar e organizar pastas no servidor


Permite criar e organizar pastas no servidor


Não permite verificar o cabeçalho antes de baixá-lo


Permite verificar o cabeçalho antes de baixá-lo


Modificações em dispositivo não refletidas em outros


Modificações em um dispositivo refletidas em outros


Não permite baixar parcialmente um e-mail


Permite baixar parcialmente um e-mail


Por padrão, mensagens de e-mail são lidas offline


Por padrão, mensagens de e-mail são lidas online


Não permite múltiplas caixas postais


Permite múltiplas caixas postais


Porta 110


Porta 143


**(FADENOR / Prefeitura de Nova Porteirinha-MG – 2023) Sobre os protocolos de e-mail, há**


um que permite que o usuário acesse o seu e-mail de diferentes dispositivos (smartphone,


computador ou computador de um amigo), em qualquer lugar do mundo. Ao ler uma


mensagem de e-mail usando-o, o usuário não a baixa ou armazena a mensagem em seu


dispositivo; em vez disso, ele a lê a partir do serviço de e-mail. Ele só baixa uma mensagem


quando se clica sobre ela para tal e os anexos não são baixados automaticamente. Dessa


forma, o usuário pode verificar suas mensagens muito mais rapidamente do que através do


protocolo POP, por exemplo. O trecho descrito refere-se ao protocolo:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


80


164



<!-- Página 81 -->

**77**


a) TCP.


b) IMAP.


c) HTTP.


d) SMTP.


e) SSL.


**_______________________**


**Comentários: o trecho se refere ao IMAP, que é projetado para permitir o acesso a e-mails de diferentes dispositivos, em**


qualquer lugar, sem a necessidade de baixar ou armazenar as mensagens localmente. Ele permite que o usuário leia mensagens


diretamente do serviço de e-mail, baixando-as apenas quando necessário. Este comportamento contrasta com o protocolo POP,


que geralmente baixa todas as mensagens para o dispositivo local. Além disso, ele fornece uma experiência de e-mail mais rápida


e flexível, especialmente útil para quem acessa e-mails de múltiplos dispositivos (Letra B).


E-Mail: WebMail


**WEBMAIL**


Um webmail é um serviço de e-mail que pode ser acessado e usado através de um navegador da web, em vez


de um cliente de e-mail dedicado. Ele funciona como uma interface baseada na web para enviar, receber e


gerenciar mensagens de e-mail (Ex: Gmail, Yahoo, Outlook, Hotmail, etc).


**Agora vamos falar sobre um Webmail! Trata-se de um sistema web que faz a interface com um serviço**


**de e-mail hospedado em um Servidor Web! Armaria, professor... entendi foi nada! Galera, quando**


vocês acessam a página do Estratégia Concursos, vocês estão acessando – por meio de um browser –


uma página que está hospedada (armazenada) em uma máquina especializada chamada Servidor Web.


Ocorre de maneira semelhante com e-mail...


**Quando vocês acessam – por meio de um navegador – um serviço de e-mail, temos um... webmail! É como**


**se o cliente de e-mail apresentado no esquema anterior estivesse hospedado em um servidor web**


**e você utilizasse um browser para acessá-lo. Logo, a comunicação entre a máquina do remetente e o**


servidor web de origem se dá por meio do HTTP! Ao final, para recuperar o e-mail do servidor web para


a máquina do destinatário também se utiliza o HTTP.


Algumas questões não primam pelo rigor técnico e acabam omitindo o servidor web e tratando ambos –


servidor web e servidor de correio eletrônico – apenas como servidor de correio eletrônico.


**(CESPE / CET – 2011) No serviço de emails por meio de browsers web, o protocolo HTTP é usado**


para acessar uma mensagem na caixa postal, e o protocolo SMTP, necessariamente, para enviar


uma mensagem para a caixa postal.


**_______________________**


**Comentários: o serviço de e-mails por meio de browsers web é o webmail. A questão afirma que o HTTP é utilizado para acessar uma**


mensagem na caixa postal (isto é, no servidor de correio) – isso não é verdade! Vejam no esquema anterior que quem acessa a mensagem


na caixa postal é o POP ou IMAP. O HTTP é utilizado apenas para transferir a mensagem do servidor web para o browser do destinatário


(Errado).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


81


164



<!-- Página 82 -->

**78**


**CARACTERÍSTICAS**


**DE WEBMAIL**


**DESCRIÇÃO**


**ACESSIBILIDADE**


Webmails podem ser acessados de qualquer dispositivo com uma conexão à internet e


**um navegador web, oferecendo grande conveniência e mobilidade.**


**NÃO REQUER**


**INSTALAÇÃO DE**


**SOFTWARE**


Ao contrário dos clientes de e-mail que requerem instalação, como Microsoft Outlook


**ou Mozilla Thunderbird, o webmail opera inteiramente no navegador.**


**ARMAZENAMENTO**


**NA NUVEM**


As mensagens de e-mail são armazenadas no servidor do provedor de e-mail, não no


**dispositivo local. Isso facilita o acesso a e-mails de diferentes dispositivos.**


**INTERFACE DO**


**USUÁRIO**


Webmails geralmente têm interfaces de usuário ricas, semelhantes a aplicações


**desktop, com recursos como arrastar e soltar, pastas, e ferramentas de busca avançada.**


**SEGURANÇA E**


**MANUTENÇÃO**


A segurança e a atualização de software são gerenciadas pelo provedor do serviço,


**reduzindo a necessidade de manutenção por parte do usuário.**


**INTEGRAÇÃO COM**


**OUTROS SERVIÇOS**


Muitos webmails são integrados com outros serviços online, como calendários,


**gerenciamento de contatos, armazenamento em nuvem e aplicações de escritório.**


**(OBJETIVA / Prefeitura de Lavras do Sul-RS – 2023) O correio eletrônico (E-mail ou Electronic**


Mail) é um dos serviços mais utilizados na Internet. Considerando-se os principais conceitos de


correios eletrônicos, assinalar a alternativa que preenche as lacunas abaixo CORRETAMENTE:


Um ___________ é um sistema que permite aos seus usuários acessar suas mensagens utilizando


apenas um navegador Internet, sem que haja a necessidade de se instalar e configurar programas


clientes de e-mail. Um ___________ pode ser uma solução para empresas que desejam permitir que


seus funcionários acessem suas contas de e-mail fora da empresa.


a) webmail


b) spool


c) mail transport agent


d) IMAP


**_______________________**


**Comentários: a questão trata do Webmail, responsável por oferecer acesso a e-mails por meio de um navegador web, sem a necessidade**


de instalar um cliente de e-mail dedicado – ideal para acesso remoto e uso em diferentes dispositivos (Letra A).


Protocolo DHCP


**INCIDÊNCIA EM PROVA: BAIXA**


**DYNAMIC HOST CONFIGURATION PROTOCOL (DHCP)**


Protocolo da camada de aplicação responsável por atribuir automaticamente endereços IP e outras


configurações de rede a dispositivos em uma rede. Ele funciona com um modelo cliente-servidor em que o


Servidor DHCP atribui IPs dinamicamente aos clientes da rede e suporta alocação dinâmica, alocação automática


e alocação estática de endereços IP. O DHCP simplifica o gerenciamento de endereços IP (especialmente em


redes grandes), sendo amplamente utilizado em redes domésticas, corporativas e públicas para simplificar a


configuração de rede.


**DHCP é um protocolo cliente/servidor da camada de aplicação que permite a alocação estática ou**


**dinâmica de endereços lógicos de forma manual ou automática. O que é um endereço lógico? É o**


Endereço IP! Não confundam com o endereço físico (Endereço MAC). Em contraste com o endereço


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


82


164



<!-- Página 83 -->

**79**


físico, que está sempre associado a um hardware e jamais pode mudar, o endereço lógico pode mudar


sem problemas.


Todo dispositivo na internet precisa ter um endereço lógico único. Você pode simplesmente chutar algum


endereço lógico aleatório para acessar à internet? Não, diversos endereços lógicos já estão sendo


utilizados, outros possuem proprietários, outros são reservados, etc. Você precisa contratar um endereço


**lógico através de algum Provedor de Serviço de Internet (Ex: Net, Claro, Vivo, etc). No entanto, é**


**importante notar que existem dois tipos de Endereço IP: Estático e Dinâmico.**


**Como o próprio nome sugere, o endereço estático é fixo e somente pode ser modificado**


**manualmente pelo próprio provedor de internet ou pelo administrador da rede. Ele geralmente é**


atribuído aos servidores, visto que se espera que esse endereço não seja modificado. Galera, já pensaram


se o endereço lógico do Estratégia Concursos fosse dinâmico? Todo dia você teria que descobrir qual era


o novo endereço para acessar a página e ler os livros ou assistir aos vídeos.


Hoje é muito raro encontrar usuários que possuam endereços estáticos, já que a maioria das operadoras


preferiram adotar o sistema de endereços dinâmicos para usuários domésticos, por ele ser mais seguro


**e eficiente. Já o endereço dinâmico é alocado em tempo de conexão, sendo configurado**


**automaticamente por meio do protocolo DHCP. Ele geralmente é atribuído aos clientes, visto que seu**


endereço poder ser modificado a cada nova conexão.


É o padrão ideal para uso doméstico, já que não requer equipamentos de melhor performance, é mais


barato e não depende de conhecimentos um pouco mais avançados para configuração e manutenção.


Por falar nisso, a configuração de uma rede pode ser feita de maneira manual (inclusive fazer reserva).


**Dessa forma, a configuração tem que ser feita máquina a máquina a partir das propriedades de**


**conexão local. Já imaginaram uma rede com 500 computadores?**


**(QUADRIX / CRA-PR – 2019) Pelo fato de o DHCP ser um serviço que possibilita ao administrador**


distribuir endereços IP automaticamente aos computadores, não é possível, por meio dele, fazer


reserva de endereço IP específico para determinado equipamento.


**_______________________**


**Comentários: ele não apenas permite a distribuição automática de endereços IP, mas também oferece a funcionalidade de reserva de**


endereço IP para equipamentos específicos. Esta reserva é feita associando um Endereço IP específico ao Endereço MAC de um


dispositivo de rede. Logo, sempre que esse dispositivo específico solicita um endereço IP, o servidor DHCP atribui a ele o endereço IP


reservado, garantindo que ele sempre receba o mesmo endereço IP naquela rede (Errado).


Essa configuração pode ser trabalhosa, exigindo uma equipe técnica e ocasionando erros importantes


quando temos uma rede com muitos computadores para configurar. No entanto, essa configuração


**também pode ser feita de forma automática. Nesse caso, utiliza-se um servidor para obtenção de um**


**Endereço IP. O nome desse servidor capaz de encontrar um endereço IP é Servidor DHCP – é importante**


relembrar que se trata de um protocolo cliente/servidor...


Protocolo DNS


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


**DOMAIN NAME SYSTEM (DNS)**


Protocolo da camada de aplicação responsável por traduzir (também chamado de resolver) nomes de domínio


legíveis por humanos para Endereços IP. Ele funciona em um modelo de consulta e resposta, sendo estruturado


de maneira hierárquica com vários níveis de Servidores DNS. Esse protocolo armazena as respostas recentes para


reduzir o tempo de resposta e o tráfego na rede, incluindo extensões de segurança para proteger contra ataques.


O DNS é essencial para a navegação na internet, permitindo o uso de URLs em vez de endereços IP numéricos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


83


164



<!-- Página 84 -->

**80**


# D


# N


# S


# DÁ


# NOME AO


# SITE


DNS: Funcionamento


Galera, quantos números vocês sabem decorados? Eu, por exemplo, tenho uma péssima memória! Eu sei


meu CPF, RG, Conta Bancária e Telefone. Fora isso, eu já começo a ter dificuldades de lembrar. Nós


sabemos que os computadores na Internet são identificados utilizando endereços IP (Exemplo:


**192.168.10.15). Uma vez que é mais fácil decorar nomes que números, foi criado um sistema capaz**


**de traduzir números em nomes e vice-versa.**


Vamos fazer mais um teste! Dessa vez, eu quero que vocês abram um navegador web qualquer, digitem


**216.58.211.14 e vejam o que acontece! Pois é, abrirá a página do Google! Professor, como isso é**


possível? Galera, toda página web está armazenada em algum servidor e nós já sabemos que todo


dispositivo na internet precisa ter um endereço lógico exclusivo. Logo, um servidor também precisa de


um endereço para ser acessado.


O servidor que armazena o Google tem o endereço lógico 216.58.211.14. Agora vocês já imaginaram se


nós tivéssemos que decorar todos os endereços IP de todos os sites que nós acessamos diariamente? Seria


**completamente inviável! Para resolver esse problema, surgiu o Domain Name System (DNS). Trata-se de**


**um protocolo cliente/servidor da camada de aplicação responsável por atribuir endereços léxicos**


**aos recursos da rede – ele é como uma agenda de contatos da Internet!**


Professor, falou difícil agora! Galera, endereço léxicos são aqueles formados por palavras ou vocábulos


de um idioma, em vez de um número. Em outras palavras, ele busca transformar endereços numéricos


em nomes amigáveis, mais compreensíveis para humanos e mais fáceis de memorizar. O que é mais fácil


**de decorar: 216.58.211.14 ou Google.com? Pois é! Notem que, apesar de ser mais fácil para você**


**memorizar, o computador entende apenas Endereço IP.**


Imaginem que um dia você sai de uma balada de madrugada, chama um taxi e simplesmente diz ao


motorista: “Parceiro, me leva na casa do João”! Ué, galera... o taxista lá sabe quem é João? Taxista conhece


**endereços e, não, nomes de pessoas. Nessa analogia, o taxista seria o seu navegador – ele só**


**reconhece endereços e, não, nomes de pessoas. Professor, como o DNS consegue fazer essa tradução**


de nome para endereço e vice-versa?


Vocês sabem decorados todos os números de telefone armazenados no smartphone? Eu duvido! Quando


vocês querem ligar para alguém, vocês procuram o nome de um contato e o celular disca o número


armazenado. E se vocês, por algum acaso, souberem o número, ele faz o caminho inverso e identifica o


**nome. O DNS funciona exatamente como a agenda telefônica de um smartphone. A tabela seguinte**


**mostra a correspondência entre URL e Endereço IP:**


**DNS (DOMAIN NAME SYSTEM)**


**URL**


**IP**


www.google.com


216.58.211.14


**(SELECON / Prefeitura de Campo Verde-MT – 2023) Na Internet, o servidor que fornece o serviço**


de conversão de nomes de computadores para endereços IP é o chamado:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


84


164



<!-- Página 85 -->

**81**


a) FTP


b) TCP


c) POP


d) DNS


**_______________________**


**Comentários: (a) Errado. O FTP é utilizado para transferência de arquivos, e não realiza conversão de nomes em**


endereços IP; (b) Errado. O TCP é um protocolo de transporte orientado à conexão, sem função de resolução de nomes;


(c) Errado. O POP é um protocolo utilizado para receber e-mails, e não está relacionado à conversão de nomes; (d) Correto.


O DNS (Domain Name System) é o serviço responsável por converter nomes de domínio (como www.exemplo.com) em


endereços IP, permitindo que usuários acessem recursos na Internet de forma amigável (Letra D).


**(IADES / Polícia Científica-GO – 2023) Os usuários humanos comumente conhecer os recursos da**


rede por meio de seus nomes de domínio, e não de seus endereços físicos. O serviço que permite


o mapeamento de endereços de máquina por nomes de domínio denomina-se:


a) DNS.


b) CRM.


c) Intranet.


d) HTML.


e) TCP/IP.


**_______________________**


**Comentários: (a) Correto. O DNS (Domain Name System) é o serviço responsável por mapear nomes de domínio para endereços IP,**


permitindo que usuários acessem sites usando nomes amigáveis como www.site.com, ao invés de endereços numéricos; (b) Errado. CRM


é um sistema de gestão de relacionamento com clientes, sem relação com redes ou endereçamento; (c) Errado. Intranet é uma rede


interna corporativa, não um serviço de resolução de nomes; (d) Errado. HTML é uma linguagem de marcação usada para construir páginas


web, não realiza mapeamento de endereços; (e) Errado. TCP/IP é o conjunto de protocolos que permite a comunicação na internet, mas


não faz o mapeamento de nomes de domínio para IPs (Letra A).


**(QUADRIX / CREF5 – 2022) Em uma rede de computadores, o serviço de DNS realiza a conversão**


de um endereço físico em um endereço IP.


**_______________________**


**Comentários: muuuuuuito cuidado para não confundir DNS com ARP. O DNS não realiza a conversão de um endereço físico em um**


endereço IP. Em vez disso, ele é responsável pela tradução (ou resolução) de nomes de domínio, que são endereços legíveis por


humanos, em endereços IP numéricos, que são utilizados pelos computadores para identificar uns aos outros na rede. Em redes locais, a


tarefa de converter Endereço Físico (MAC) em Endereço Lógico (IP) é realizada pelo ARP (Errado).


DNS: URL


**Antes de prosseguir, vamos entender o que é uma URL (Uniform Resouce Locator)! Trata-se do endereço**


**de um recurso em uma rede de computadores. Todo recurso computacional (página web, arquivo,**


servidor, impressora, computador, documento, entre outros) deve possuir um endereço para que possa


ser localizado. Ela oferece uma maneira uniforme e padronizada de localizar recursos na rede. Uma URL


é formada pela seguinte estrutura:


**URL - SINTAXE ABSTRATA**


### PROTOCOLO://IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO


**COMPONENTES**


**DESCRIÇÃO**


**PROTOCOLO**


Também chamado de esquema, trata-se do protocolo utilizado para acessar um recurso.


**IP**


Número de IP do Servidor (Host) que hospeda um recurso.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


85


164



<!-- Página 86 -->

**82**


**DOMÍNIO**


Nome do Domínio do Servidor (Host) que hospeda um recurso.


**PORTA**


Ponto lógico que permite criar uma conexão em um processo.


**CAMINHO**


Estrutura de diretórios dentro do servidor que armazena um recurso.


**RECURSO**


Componente físico ou lógico disponível em um sistema computacional.


**(VUNESP / TJ-SP – 2023) Assinale a alternativa correta relacionada a URL (Uniform Resource**


Locator).


a) O Esquema refere-se a um protocolo de rede, e corresponde ao primeiro grupo de caracteres de


uma URL, que ficam antes do “:”.


b) A Query String é uma parte obrigatória da URL, e que corresponde a um conjunto de perguntas


e respostas que permitem encontrar os assuntos pesquisados por um usuário na Internet.


c) O Caminho especifica o local no qual se encontra o protocolo que se vai executar.


d) O Fragmento é uma parte obrigatória da URL, que especifica o caminho para um recurso.


e) O Domínio de uma URL é o protocolo que se está considerando em um dado momento, como


FTP e HTTP.


**_______________________**


**Comentários: (a) Correto. O esquema em uma URL especifica o protocolo de rede utilizado para acessar um recurso na Internet, como**


"http", "https", "ftp", entre outros. Ele é seguido por ":", como em "http://"; (b) Errado. A Query String não é uma parte obrigatória de


uma URL, mas sim opcional. Ela é usada para passar parâmetros adicionais para o recurso solicitado, geralmente em formato de chave-


valor – é precedida por um "?"; (c) Errado. O Caminho em uma URL especifica o recurso específico no servidor ao qual a URL está


direcionando, como um caminho de arquivo ou diretório. Não está relacionado à localização do protocolo; (d) Errado. O Fragmento,


também conhecido como âncora, não é uma parte obrigatória de uma URL e geralmente é usado para direcionar a uma seção específica


dentro de um documento – é precedido por um "#"; (e) Errado. O Domínio em uma URL identifica o servidor ou o espaço dentro da


Internet onde o recurso reside. O protocolo, como mencionado na opção A, é o esquema e não o domínio (Letra A).


Pessoal, os componentes de um endereço funcionam para ajudar a encontrar o recurso desejado. Vamos


pensar em um endereço fictício: SQN 115 Bloco A Apt 208 – Asa Norte – Brasília/DF (sim, os endereços


em Brasília são meio malucos). Eu estou dizendo que – para encontrar esse endereço – você deve ir até o


Distrito Federal, localizar Brasília, se deslocar até a Asa Norte, seguir até a SQN 115, procurar o Bloco A e


chegar no Apt 208.


**A URL é o endereço virtual de um recurso em uma rede, logo ela está informando que para encontrar**


o recurso desejado, você deve utilizar um determinado protocolo, informar o endereço lógico ou nome


do domínio para encontrar o servidor, depois procurar em uma porta específica, seguir um caminho nos


diretórios no disco que armazena esse recurso até finalmente encontrá-lo. Então vamos ver um exemplo:


**HTTPS://WWW.ESTRATEGIACONCURSOS.COM.BR/APP/DASHBOARD/CURSOS/AULAS/AULA1.PDF**


**COMPONENTES**


**DESCRIÇÃO**


**PROTOCOLO**


https


**DOMÍNIO**


estrategiaconcursos.com.br (www é apenas um prefixo que pode ser omitido)


**PORTA**


443 (apesar de ter sido omitida, essa é a porta padrão desse protocolo)


**CAMINHO**


/app/dashboard/cursos/aulas


**RECURSO**


Aula1.pdf


**(FGV / PC-RJ – 2021) Observe o endereço (URL) de um recurso na Internet.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


86


164



<!-- Página 87 -->

**83**


https://www.mercado.com.br/Informatica/?Filtro=C56


De acordo com a estrutura padrão de um(a) URL, o componente que NÃO foi explicitamente


especificado é:


a) caminho (path);


b) domínio;


c) esquema ou protocolo;


d) porta;


e) query string.


**_______________________**


**Comentários: (a) Errado. O caminho (path) está presente: /Informatica/ representa o caminho dentro do site; (b) Errado. O domínio foi**


especificado: www.mercado.com.br; (c) Errado. O esquema ou protocolo também está presente: https://; (d) Correto. A porta não foi


explicitamente especificada na URL. Embora implicitamente seja usada a porta 443 (por ser HTTPS), ela não aparece de forma explícita;


(e) Errado. A query string está presente: ?Filtro=C56) (Letra D).


Existe uma confusão entre URL e Domínio! Observem que – se eu modifico o nome do recurso da URL


anterior para “Aula2.pdf”, eu terei uma URL diferente, no entanto o domínio permanecerá o mesmo!


Pessoal, nós vimos na página anterior a sintaxe abstrata de uma URL! Por que dizemos que se trata de uma


**sintaxe abstrata? Porque a sintaxe completa pode conter vários outros componentes como**


**apresentado abaixo:**


**URL – SINTAXE COMPLETA**


**PROTOCOLO://NOME-DE-USUÁRIO@IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO?QUERY#FRAGMENTO**


**Dos componentes apresentados, apenas dois são obrigatórios: Protocolo e Domínio. Porta, Caminho e**


Recurso são bastante comuns, mas opcionais. Já na sintaxe completa, é possível ver mais três


componentes opcionais bem mais raros: Query (ou QueryString), Fragmento e Nome de Usuário. O


primeiro é usado para passar parâmetros de pesquisa; o segundo para ir diretamente para uma parte


específica de uma página web; e o terceiro para autenticação de usuários.


**COMPONENTES**


**EXTRAS**


**DESCRIÇÃO**


**QUERY /**


**QUERYSTRING**


**Utilizado para passar parâmetros adicionais para o servidor em formato chave-valor.**


**FRAGMENTO**


**Utilizado para navegar diretamente para uma seção específica de uma página da web.**


**NOME DE**


**USUÁRIO**


**Utilizado em contextos em que é necessária a autenticação para acessar os recursos.**


**A Query String permite passar parâmetros adicionais para o servidor. Isso inclui dados de formulários,**


filtros para pesquisas, informações de paginação, ou qualquer outro dado que precise influenciar a


resposta do servidor. Ela é iniciada por um ponto de interrogação (?) e é seguida por uma ou mais pares


de chave-valor, que são separados por e comercial (&)8. Cada par chave-valor é composto pela chave, um


sinal de igual (=), e o valor associado.


8 Note que a URL não permite acentuação gráfica e possui alguns caracteres reservados (Ex: ?, /, $, :, etc). A codificação de URL converte os


caracteres reservados em um formato inteligível por navegadores (Ex: espaço em branco é codificado como “%20”).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


87


164



<!-- Página 88 -->

**84**


**Já o fragmento (ou âncora) é uma parte da URL que segue o caractere cerquilha (#) e é usada para**


**identificar e direcionar para uma parte específica dentro de um documento. O fragmento não é**


enviado ao servidor durante uma solicitação HTTP; ele é processado exclusivamente pelo navegador. Por


exemplo, em uma página com múltiplos títulos ou seções, é possível acessar diretamente uma seção


específica.


**(QUADRIX / CRM-TO – 2023) URL (Uniform Resource Locators) é um endereço que fornece uma**


maneira lógica de acessar informações presentes em computadores remotos, como, por exemplo,


um servidor da web ou um site de armazenamento em nuvem.


**_______________________**


**Comentários: URL é realmente um endereço usado na Internet para identificar e acessar recursos. Ela fornece um meio de localizar um**


recurso na rede, que pode ser qualquer coisa, desde uma página da web até um arquivo em um servidor de armazenamento em nuvem


(Correto).


**(IDIB / Ministério da Economia – 2021) Assinale a alternativa com a correta complementação: URL,**


Universal Resource Locator, é o nome dado a um:


a) endereço Web utilizado para acessar e identificar páginas eletrônicas na Web.


b) protocolo de rede para acesso às páginas eletrônicas.


c) aplicativo utilizado para buscar as páginas eletrônicas na Web.


d) endereço de e-mail utilizado para acessar e identificar a caixa postal eletrônica dos usuários.


e) aplicativo que identifica os arquivos criados com o navegador Mozilla.


**_______________________**


**Comentários: (a) Correto. Uma URL é um endereço na web que é usado para acessar e identificar recursos na Internet, incluindo páginas**


eletrônicas; (b) Errado. Uma URL não é um protocolo de rede; ela pode incluir um protocolo de rede em sua estrutura (como HTTP ou


HTTPS), mas a URL em si é um endereço que aponta para um recurso na web; (c) Errado. Uma URL não é um aplicativo; é um endereço


que pode ser usado em um navegador web (ou outro cliente de rede) para acessar páginas eletrônicas; (d) Errado. Uma URL é usa da


para localizar recursos na Internet, não para identificar endereços de e-mail. Endereços de e-mail têm um formato diferente e servem a


um propósito distinto; (e) Errado. Uma URL não é um aplicativo e não está limitada a identificar arquivos criados com qualquer navegador


específico, incluindo o Mozilla. Ela é um endereço universal usado para acessar recursos na Internet (Letra A).


DNS: Hierarquia


O domínio é o principal componente de uma URL e, por isso, dizemos que o DNS traduz, transforma,


resolve um Nome/Domínio em um Endereço IP e vice-versa. Agora vamos falar mais detalhadamente


**sobre domínios. O DNS é um protocolo cliente/servidor que apresenta uma estrutura hierárquica e**


**distribuída, em que seu espaço de nomes é dividido em vários servidores de domínio baseado em**


**níveis. Vejam a imagem seguinte...**


**.br**


**.gov**


**tesouro**


**.com**


**estrategiaconcursos**


**.org**


**lbv**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


88


164



<!-- Página 89 -->

**85**


Diego, o que é um espaço de nomes? Para evitar ambiguidades, os nomes atribuídos às máquinas devem


ser cuidadosamente selecionados a partir de um espaço de nomes – que nada mais é que um conjunto


**organizado de possíveis nomes. Em outras palavras, os nomes devem ser exclusivos, uma vez que os**


**endereços IP também o são. A entidade que controla o registro e manutenção de domínios em nível**


global é chamada de ICANN.


Essa entidade define que o domínio .br pertence ao Brasil9; o domínio .pt pertence à Portugal; o domínio


**.jp pertence ao Japão; o domínio .es pertence à Espanha; entre outros. Já em nível nacional, existe uma**


**outra entidade responsável pelo registro e manutenção de domínios brasileiros chamada**


**Registro.br. Caso algum dia vocês queiram adquirir e registrar um domínio próprio, vocês**


provavelmente terão que acessar a página seguinte:


**WWW.REGISTRO.BR**


Professor, eu não tenho grana para isso não! Galera, fiquem tranquilos porque é bem baratinho. Em um


plano de 10 anos, custaria pouco mais de R$3/Mês.


**Além disso, existem algumas subcategorias de domínio .br. Como assim, professor? Se você exerce uma**


**atividade comercial, você poderá ter um domínio .com.br; se você possui uma organização não-**


**governamental sem fins lucrativos, você poderá ter um domínio .org.br. Algumas categorias possuem**


ainda restrições adicionais por serem direcionadas a empresas de setores específicos, sendo necessária


comprovação por meio de envio de documentos. Vejamos...


Existem algumas regras que devem ser observadas em um nome de domínio registrado no Registro.br:


(1) deve possuir entre 2 e 26 caracteres, não incluindo a categoria. Logo, o domínio www.x.com.br é


9 Isso significa que um site .br está registrado no Brasil e, não, que ele está hospedado fisicamente no Brasil.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


89


164



<!-- Página 90 -->

**86**


inválido porque possui apenas 1 caractere; (2) deve ser composto por caracteres alfanuméricos. Logo, o


domínio www.123.com.br é inválido porque não contém letras; (3) não pode começar ou terminar com


hífen, mas pode ter acentuação e cedilha desde 2008.


**(CESPE / PO-AL – 2023) O DNS (Domain Naming System) utiliza um esquema hierárquico de**


atribuição de nomes com base no domínio e um sistema de bancos de dados distribuídos para


mapear nomes de hosts em endereços IP.


**_______________________**


**Comentários: ele realmente opera com um esquema hierárquico de atribuição de nomes e utiliza um sistema de bancos de dados**


distribuídos para mapear nomes de hosts (como "www.exemplo.com") em endereços IP. O sistema de bancos de dados distribuídos


permite que os usuários acessem recursos na internet usando nomes de domínio fáceis de lembrar (Correto).


Protocolos Web


INCIDÊNCIA EM PROVA: Altíssima


Web: HTTP


**HYPERTEXT TRANSFER PROTOCOL (HTTP)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros. Trata-se de um protocolo baseado em um modelo de requisição-resposta


entre um cliente (Navegador Web) e um servidor (Servidor Web): mensagens enviadas pelo cliente são chamadas


de solicitações ou requisições (Requests) e as mensagens enviadas pelo servidor são chamadas de respostas


(Responses).


**O HTTP (HyperText Transfer Protocol) é um protocolo cliente/servidor da camada de aplicação**


**utilizado por programas de navegação (browsers) para acessar dados na web. Em português, seria**


traduzido como Protocolo de Transferência de Hipertexto10, sendo responsável pela transferência,


formatação e apresentação de páginas web com conteúdo multimídia (textos, áudio, imagens, vídeos,


etc) entre um servidor e um cliente na Internet.


**A imagem anterior ilustra uma transação típica entre um Cliente HTTP e um Servidor HTTP. O cliente**


inicializa uma transação enviando uma mensagem de solicitação. O servidor responde enviando uma


mensagem de resposta. Como assim, Diego? Galera, toda página web está armazenada em um servidor


web. Logo, quando você acessa qualquer página pelo navegador, você está fazendo uma solicitação ao


**servidor para acessar aquela página.**


10 Hipertexto é basicamente um texto que possui links para outros textos em páginas web. Antigamente, uma página web possuía apenas textos,


mas atualmente ela possui texto, áudio, imagem, vídeo, etc. Logo, o termo mais preciso atualmente é hipermídia = hipertexto + multimídia.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


90


164



<!-- Página 91 -->

**87**


**(CESPE / CRM-TO – 2023) O protocolo HTTP é utilizado para a transmissão de páginas web na**


Internet e, também, define como as mensagens são formatadas e transmitidas, permitindo, dessa


forma, a recuperação de recursos, como, por exemplo, as páginas HTML.


**_______________________**


**Comentários: o HTTP é fundamental para a transmissão de dados na web. Ele é utilizado para a comunicação entre servidores web e**


clientes (navegadores), permitindo a transferência de páginas web (normalmente escritas em HTML) e outros recursos. O HTTP define a


maneira como as mensagens são formatadas e transmitidas, e como os servidores e navegadores devem responder a essas mensagens.


Isso inclui solicitar uma página HTML, enviar formulários, carregar imagens e outros conteúdos embutidos nas páginas web (Correto).


Se você conseguir acessá-la, significa que o servidor web autorizou e te devolveu como resposta a página


**que você desejava acessar. Por falar em servidor web, esse é o nome dado ao servidor que hospeda**


**ou armazena páginas ou recursos web – assim como o servidor que armazena e-mails é chamado de**


servidor de e-mail. Prosseguindo... toda solicitação ou requisição a um servidor web retorna um código


de status de três dígitos e divididos em cinco categorias:


**CÓDIGO**


**CATEGORIA**


**SIGNIFICADO**


**1XX**


**INFORMAÇÃO**


**100 significa que o servidor concorda em atender à requisição.**


**2XX**


**SUCESSO**


200 significa que a requisição foi bem-sucedida e 204 significa que a


página está sem conteúdo.


**3XX**


**REDIRECIONAMENTO**


301 significa que a página foi movida e 304 significa que a página em


cache ainda é válida.


**4XX**


**ERRO DO CLIENTE**


403 significa que a página é proibida e 404 significa que a página não


foi encontrada.


**5XX**


**ERRO DO SERVIDOR**


500 significa que houve um erro interno e 503 significa que você deve


tentar novamente mais tarde.


Professor, há como explicar melhor o que você quis dizer? Claro que sim! Façam um teste: abram um


navegador e digitem: www.estrategiaconcursos.com.br/euamopinkfloyd.


Vocês viram que retornou um erro? Pois é, Erro 404! Esse erro é da categoria Erro do Cliente e significa


que uma determinada página não foi encontrada. Por quê, professor? Cara, essa página não foi


encontrada basicamente porque ela não existe – eu acabei de inventar apenas para mostrar um código


**de retorno! Esse código sempre existirá para qualquer requisição, mas nem sempre será exibido**


**para os usuários (se houve sucesso, não faz sentido exibir).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


91


164



<!-- Página 92 -->

**88**


Vocês se lembram quando o Whatsapp, Instagram e Facebook caíram por um dia inteiro? Ao tentar acessar


**essas páginas, aparecia um ERRO 5XX. Ele significa que o problema está sendo ocasionado por uma**


falha nos servidores. Na prática, ele ocorre quando o servidor (computador central) não consegue


completar a solicitação do usuário e, por isso, não tem como exibir a informação desejada. Há, inclusive


um site que ajuda a verificar se um servidor está fora do ar:


**HTTPS://WWW.DOWNDETECTOR.COM**


**(AVANÇA / Prefeitura de Louveira-SP – 2021) O que descreve a mensagem HTTP 404?**


a) problema de resolução do DNS.


b) problema de vírus no computador.


c) página solicitada não foi encontrada pelo servidor.


d) problema de segurança no navegador.


e) problema de endereçamento UJG.


**_______________________**


**Comentários: (a) Errado. Problemas de resolução do DNS normalmente resultam em erros diferentes do Erro 404; (b) Errado. presença**


de vírus no computador pode causar vários problemas, mas o erro HTTP 404 não está diretamente relacionado a vírus; (c) Correto. Essa


mensagem é exibida quando uma página ou recurso não pode ser encontrado no servidor – isto pode acontecer se a página foi removida,


mudou de nome, ou nunca existiu; (d) Errado. Problemas de segurança no navegador são normalmente indicados por mensagens de


erro diferentes, relacionadas a questões de certificados, por exemplo; (e) Errado. essa mensagem não é reconhecida no contexto de


erros HTTP (Letra C).


**Saiba mais:**


HTTP é um protocolo para transferência ou acesso de hipertexto e HTML é uma linguagem para


**criação de páginas web. HTTP é Protocolo e HTML é Linguagem.**


**(QUADRIX / CRA-PE – 2023) O HTTP (HyperText Transfer Protocol) é o protocolo que permite ao**


usuário acessar diversos sites na web. Ele tem a função de transferir páginas escritas em HTML


(HyperText Markup Language) para o navegador instalado no computador do usuário.


**_______________________**


**Comentários: HTTP é um protocolo de comunicação na Internet que é utilizado para a transferência de dados, principalmente páginas**


web escritas em HTML (HyperText Markup Language). Este protocolo define como mensagens são formatadas e transmitidas, e como


servidores e navegadores da web devem responder a essas mensagens. Quando um usuário acessa um site, o navegador envia uma


solicitação HTTP ao servidor do site, que responde enviando os arquivos da página web, normalmente em HTML, para serem renderizados


e exibidos pelo navegador (Correto).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


92


164



<!-- Página 93 -->

**89**


**(IFTO / IFTO – 2018) Os protocolos de comunicação, em redes de computadores, são o conjunto de**


regras que governam a interação entre sistemas de computadores distribuídos em rede. Os


protocolos são usados para permitir a comunicação entre dois ou mais computadores. Os


navegadores de internet utilizam um protocolo que é a base de comunicação de dados da world


wide web, específico para a transferência e apresentação de páginas com conteúdo multimídia


(informações de textos, áudio, imagens e vídeos). Assinale a opção correta que identifica o protocolo


usado pelos browsers que permitem os usuários a navegar na internet.


a) File Transfer Protocol (FTP)


b) Internet Message Access Protocol (IMAP)


c) Simple Mail Transfer Protocol (SMTP)


d) Post Office Protocol (POP)


e) HyperText Transfer Protocol (HTTP)


**_______________________**


**Comentários: HTTP é o protocolo de comunicação usado para transferir páginas da web entre navegadores e servidores web. Ele é**


responsável por definir como os navegadores solicitam páginas da web aos servidores web e como os servidores web respondem às


solicitações dos navegadores. Os outros protocolos listados são usados para outras finalidades. O FTP é usado para transferir arquivos, o


IMAP é usado para acessar e-mails em um servidor remoto, o SMTP é usado para enviar e-mails e o POP é usado para baixar e-mails de um


servidor remoto (Letra E).


Web: HTTPS


**HYPERTEXT TRANSFER PROTOCOL SECURE (HTTPS)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros, porém com uma camada adicional de segurança entre o cliente e o servidor.


Possui recursos para criptografar a comunicação, protegendo a troca de dados contra interceptação e alteração.


Esse protocolo requer certificados digitais para autenticar a identidade do servidor e garante que os dados


transferidos sejam acessíveis apenas para o destinatário pretendido. Além disso, ele verifica se os dados enviados


não foram alterados ou corrompidos durante a transferência e confirma a identidade do site para o usuário.


**O HTTPS é um protocolo que tem a mesma finalidade**


**do HTTP. Em outras palavras, ele é responsável pela**


transferência, formatação e apresentação de páginas web


com conteúdo multimídia (textos, áudio, imagens, entre


outros) entre um servidor e um cliente. No entanto, ele


realiza transferências de forma segura, oferecendo


criptografia, autenticação e integridade às transferências


**de dados de/para um servidor web. Trata-se de uma**


**implementação do HTTP sobre uma camada adicional**


**de segurança que utiliza um outro protocolo chamado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


93


164



<!-- Página 94 -->

**90**


**SSL/TLS11. Esses protocolos possuem propriedades criptográficas que permitem assegurar**


confidencialidade e integridade à comunicação. Dessa forma, é possível que os dados sejam transmitidos


por meio de uma conexão criptografada e que se verifique a autenticidade do servidor web por meio de


certificados digitais.


**(FGV / SEFAZ-ES – 2022) Sites cujos endereços são iniciados por “HTTPS://” garantem maior grau**


de segurança no acesso à Internet, quando comparados com aqueles iniciados por “HTTP://”.


Assinale a opção que apresenta um fator relevante para a disseminação do protocolo HTTPS.


a) Criptografia das mensagens.


b) Rapidez no acesso.


c) Suporte a diferentes navegadores.


d) Suporte a idiomas estrangeiros.


e) Suporte a múltiplas plataformas de hardware.


**_______________________**


**Comentários: (a) Correto. A criptografia das mensagens é um dos fatores primordiais para a disseminação do protocolo HTTPS. Este**


protocolo adiciona uma camada de segurança (SSL/TLS) ao HTTP, garantindo a confidencialidade e integridade dos dados durante a


transmissão; (b) Errado. Apesar de desejável, a rapidez no acesso não é um fator diretamente relacionado com a disseminação do


HTTPS. A segurança adicional oferecida pelo HTTPS pode, em algumas situações, até implicar em uma ligeira redução na velocidade


de carregamento das páginas; (c) Errado. O suporte a diferentes navegadores é uma característica importante, mas não é um fator


específico para a disseminação do HTTPS, visto que tanto o HTTP quanto o HTTPS são suportados pela maioria dos navegadores


modernos; (d) Errado. O suporte a idiomas estrangeiros é uma característica relacionada ao conteúdo dos sites e não tem relação direta


com o protocolo de transmissão (HTTP ou HTTPS); (e) Errado. O suporte a múltiplas plataformas de hardware está mais relacionado ao


design e desenvolvimento de sites e aplicações web, não sendo um fator decisivo para a escolha entre HTTP e HTTPS (Letra A).


Imagine que você está em um Coffee Shop, tomando seu cafezinho com seu notebook e decide comprar


um presente para sua mãe online em um site que utiliza apenas o HTTP e, não, HTTPS. Uma pessoa na


mesa ao lado pode utilizar métodos maliciosos para interceptar sua transação e descobrir os dados do


**seu cartão de crédito, uma vez que seus dados estão trafegando em claro (sem criptografia). Por meio**


**da utilização do HTTPS, a mensagem será criptografada e permanecerá ilegível mesmo que seja**


**interceptada por usuários não autorizados.**


Agora imaginemos outro cenário: você procura no Google um site bacana para comprar o presente. Entre


os links encontrados, você lê rápido e não percebe que, na verdade, acessou a amason.com em vez da


amazon.com. Esse primeiro site é igualzinho ao original, mas foi feito por um hacker para você pensar


que se trata do mesmo site e roubar os dados do seu cartão de crédito. E agora, professor?


Nesse momento, seu navegador solicitará ao site um documento chamado Certificado Digital. Esse


documento é simplesmente uma maneira de validar se um site é realmente quem diz ser, isto é, de uma


11 SSL (Secure Sockets Layer) é mais antigo e o TLS (Transport Layer Security) é mais novo.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


94


164



<!-- Página 95 -->

**91**


**empresa legítima. Um site legítimo envia as informações da empresa a uma autoridade certificadora**


**registrada para criar um certificado digital e permitir que usuários acessem sua página de forma**


**segura.**


Após recebê-lo, o navegador consulta diversas autoridades públicas e privadas para verificar se esse


certificado é válido – é como se alguém enviasse uma assinatura e você fosse a vários cartórios para


conferir se aquela assinatura era legítima ou não. Sabe quando você tenta acessar uma página e o


**navegador avisa que o certificado é inválido? Pois é, isso significa geralmente que o certificado não foi**


**encontrado, expirou ou foi revogado. Logo, tomem cuidado com esse tipo de mensagem!**


Exemplo: se você entrar em um site de um Internet Banking, você visualizará o endereço começando com


**https:// e um pequeno cadeado do lado esquerdo da barra de endereço indicando que a conexão a essa**


página é segura. Por quê? Porque veja que é informado que o certificado já foi recebido, já foi verificado


e foi considerado válido. Galera, é claro que isso não é uma garantia absoluta, é apenas uma forma de


garantir que a informação trafegada estará segura.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


95


164



<!-- Página 96 -->

**92**


**(CESPE / Telebrás – 2022) https://www.telebras.com.br/ é uma URL em que HTTPS indica o**


protocolo de comunicação, com uma camada de proteção na transmissão de dados, entre o


computador de um usuário e o servidor, que permite a obtenção de recursos textuais do sítio da


TELEBRAS.


**_______________________**


**Comentários: essa URL utiliza o protocolo HTTPS. Este protocolo é uma versão segura do HTTP e inclui uma camada adicional de**


segurança (SSL/TLS) para proteger os dados durante a transmissão entre o computador do usuário e o servidor. Isso garante a integridade


e a confidencialidade dos dados enviados e recebidos, prevenindo a interceptação ou alteração por terceiros. O HTTPS é especialmente


importante para a transferência de informações sensíveis, como dados pessoais e financeiros. A referência a "recursos textuais do sítio


da TELEBRAS" se alinha com a função do protocolo de transferir diversos tipos de dados e recursos da web, como páginas HTML, imagens


e arquivos (Correto).


**(IBFC / MGS – 2019) O protocolo mais popular de transferência de dados na internet, HTTP (do**


inglês Hypertext Transfer Protocol) teve desenvolvida, ao longo da última década, uma variação com


maior segurança, o chamado HTTPS. O HTTPS utiliza uma combinação dos protocolos de


comunicação criptografados TLS (Transport Layer Security) ou SSL (Secure Sockets Layers, em


inglês). Sobre esse assunto, analise as afrmativas abaixo, dê valores Verdadeiro (V) ou Falso (F).


( ) Os sites que são acessados a partir de um protocolo de transferência de hipertexto seguro,


aparecem com o código “https://” antes da URL.


( ) No HTTPS há uma conexão de dados segura entre o computador do usuário e o servidor, usando


criptografa, que procura dificultar a interceptação das informações durante a transmissão dos dados


entre o computador do usuário e os servidores dos sites.


( ) Hipertexto é implementado na linguagem html que é uma linguagem de programação de sites e


que possibilita programar técnicas de criptografa.


( ) No Google Chrome, desde a versão de 2018, sites HTTP sem a camada de segurança aparecem


marcados em vermelho com a advertência “Inseguro”.


Assinale a alternativa que apresenta, de cima para baixo, a sequência correta.


a) V, F, F, V


b) F, F, V, F


c) F, V, V, F


d) V, V, F, V


**_______________________**


**Comentários: (I) Correto. Sites que utilizam HTTPS mostram "https://" antes da URL, indicando que a conexão é segura; (II) Correto. O**


HTTPS cria uma conexão segura entre o navegador do usuário e o servidor, utilizando criptografia para proteger os dados transmitidos;


(III) Errado. HTML (Hypertext Markup Language) é uma linguagem de marcação usada para criar páginas na Web. Ela não é uma


linguagem de programação e não possui funcionalidades inerentes para programar criptografia; (IV) Correto. Desde 2018, o Google


Chrome começou a marcar sites HTTP como "Inseguros", incentivando a adoção do HTTPS para uma navegação mais segura (Letra D).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


96


164



<!-- Página 97 -->

**93**


Protocolo FTP


**INCIDÊNCIA EM PROVA: ALTÍSSIMA**


**FILE TRANSFER PROTOCOL (FTP)**


Protocolo da camada de aplicação baseado no modelo cliente/servidor utilizado para a transferência de arquivos


entre sistemas. Ele pode transferir uma variedade de tipos de dados (incluindo arquivos binários e de texto), além


de permitir upload e download de arquivos, além de suporte a comandos para manipulação de diretórios.


Ademais, requer autenticação (nome de usuário e senha) para acesso, embora possa ter acesso anônimo. O FTP


é amplamente utilizado para distribuição de arquivos, backup e transferência de dados entre sistemas.


**O FTP (File Transfer Protocol) é o protocolo responsável pela realização de transferências de**


**arquivos entre um Cliente FTP e um Servidor FTP. Definições que já encontrei em prova:**


**- FTP é o protocolo de transferência de arquivos entre computadores;**


**- FTP é o protocolo para transferência de arquivos entre dois computadores conectados à Internet;**


**- FTP é o protocolo responsável pela transferência de arquivos remotos;**


**- FTP é o protocolo que permite a cópia de arquivos entre dois computadores;**


**- FTP é o protocolo responsável pelo download/upload de arquivos;**


**- FTP é o protocolo que permite fazer upload de arquivos para um servidor remoto.**


**Esse protocolo difere de outros por estabelecer duas conexões entre cliente e servidor: uma para a**


**transferência dos dados em si (Porta TCP 20) e a outra para a troca de informações de controle**


**(Porta TCP 21). Essa divisão ocorre para tornar o protocolo mais eficiente, visto que as informações de**


controle utilizam uma conexão mais simples, enquanto a transferência de dados possui uma conexão mais


complexa, permitindo o envio de múltiplos arquivos, etc.


É comum que empresas disponibilizem um Servidor FTP e as máquinas dos usuários possuam Clientes


**FTP. Dessa forma, diversos clientes podem fazer o upload de arquivos para o servidor, que**


**funcionará como um repositório central de arquivos. Da mesma forma, clientes poderão fazer o**


download dos arquivos do repositório. O FTP permite fazer download, upload, renomeação, exclusão de


arquivos de forma geralmente autenticada. Existem diferentes modos de transmissão:


**MODO DE**


**TRANSMISSÃO**


**DESCRIÇÃO**


**FLUXO CONTÍNUO**


**(STREAM)**


O arquivo é enviado, por um fluxo contínuo de bytes, ao TCP. Quando chega nesse


protocolo, ele separa os dados recebidos em porções com um tamanho apropriado para


o transporte – trata-se do modo-padrão.


**BLOCADO**


Os dados são entregues do FTP para o TCP em blocos. Nesse caso, cada bloco é


precedido por um cabeçalho de três bytes. O primeiro byte é chamado de descritor de


blocos; os dois seguintes deﬁnem o tamanho do bloco em bytes.


**COMPRIMIDO**


No caso de arquivos muito grandes, os dados podem ser comprimidos, antes de serem


**enviados, usando um algoritmo.**


**(IFSP / IFSP – 2012) Assinale a alternativa que informa o protocolo usado para transferência de**


arquivos entre computadores ligados na Internet.


a) IMAP


b) FTP


c) SMTP


d) DHCP


e) SNMP


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


97


164



<!-- Página 98 -->

**94**


**_______________________**


**Comentários: FTP é o protocolo de comunicação usado para transferir arquivos entre computadores ligados na Internet. Ele é um**


protocolo de camada de aplicação que usa o TCP como protocolo de transporte. O FTP fornece um conjunto de comandos para controlar


a transferência de arquivos, incluindo comandos para conectar a um servidor FTP, navegar pelos diretórios de um servidor FTP, transferir


arquivos para um servidor FTP e transferir arquivos de um servidor FTP. Os outros protocolos listados são usados para outras finalidades.


O IMAP é usado para acessar e-mails em um servidor remoto, o SMTP é usado para enviar e-mails, o DHCP é usado para atribuir


endereços IP a dispositivos em uma rede e o SNMP é usado para monitorar e gerenciar dispositivos em uma rede (Letra B).


Galera, por que nós utilizamos a internet? Basicamente para nos comunicar! E para haver comunicação,


são necessárias duas partes: um emissor e um receptor. Quando você acessa um portal da web, quando


você faz o download de um arquivo, quando você joga um jogo na internet, quando você acessa uma


**rede social ou quando você vê um vídeo no Youtube, sempre haverá transferência (envio ou**


**recebimento) de informações.**


Por falar nisso, há dois termos que eu tenho certeza de que vocês estão bastante familiarizados porque já


fazem parte do nosso vocabulário em português: Download e Upload! Nós já sabemos que a Internet


funciona por meio de uma arquitetura ou modelo chamado Cliente/Servidor! O que é isso, professor?


**Grosso modo, isso significa que ela é baseada em um conjunto de computadores que exercem a**


**função de clientes ou servidores. Relembrando...**


**Os computadores servidores são aqueles que fornecem um serviço e os computadores clientes são**


**aqueles que consomem um serviço. Sabe aquele domingo à noite em que quer ver um filme maneiro?**


Você liga sua televisão, acessa a página web da Netflix, escolhe um filme e começa a assisti-lo! Nesse


momento, sua televisão funciona como um cliente que está consumindo um serviço. Esse serviço é


disponibilizado por quem? Pela Netflix!


**A Netflix possui um bocado de computadores servidores que hospedam ou armazenam os filmes,**


**então a sua televisão está consumindo um serviço de um servidor da Netflix. E quase tudo na internet**


é assim: você acessa o servidor do Estratégia para ver uma videoaula; você acessa o servidor do Spotify


para ouvir uma música; você acessa o servidor do Google para acessar sua página e fazer alguma busca;


e assim por diante. Dito isso, vamos ver o que é download e upload...


Ambos os termos são utilizados para referenciar a transmissão de dados de um dispositivo para outro


**através de um canal de comunicação previamente estabelecido. O termo download está relacionado**


**com a obtenção de conteúdo da Internet, em que um servidor hospeda dados que são acessados**


**pelos clientes através de aplicativos específicos que se comunicam com o servidor por meio de**


**protocolos preestabelecidos (Ex: HTTP, FTP, etc).**


De forma análoga, o termo upload faz referência a operação inversa à do download, isto é, refere-se ao


**envio de conteúdo à internet. Do ponto de vista da participação do dispositivo que iniciou a**


**transmissão de dados, a obtenção de dados de um dispositivo é chamada de download e a**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


98


164



<!-- Página 99 -->

**95**


**disponibilização de dados para um dispositivo é chamada de upload. Tudo certo? Então, vamos**


prosseguir...


**(AOCP / ITEP-RN – 2021) É necessário transferir um arquivo, via internet, para outro computador.**


Entretanto você não tem acesso a nenhum navegador e precisará fazer isso utilizando um software


utilitário por meio de um protocolo de comunicação. Assinale a alternativa que apresenta


corretamente o nome do tipo de conexão necessária para que você transfira o arquivo via internet.


a) HTML.


b) XML.


c) URL.


d) RJ45.


e) FTP.


**_______________________**


**Comentários: (a) Errado. HTML é uma linguagem de marcação usada para estruturar páginas web, não um protocolo de transferência**


de arquivos; (b) Errado. XML é uma linguagem de marcação utilizada para a criação de documentos com dados organizados


hierarquicamente, não serve para transferência de arquivos; (c) Errado. URL é um endereço de um recurso na internet, mas não especifica


um protocolo de transferência de arquivos; (d) Errado. RJ45 é um conector usado em cabos de rede, não um protocolo de transferência


de arquivos; (e) Correto. FTP é um protocolo específico para a transferência de arquivos pela internet (Letra E).


**Saiba mais:**


Eu já recebi essa dúvida no fórum dezenas de vezes, portanto vamos tentar deixar bastante claro


para não haver margem para questionamentos! O objetivo principal do FTP é transferir arquivos, no


entanto nem toda transferência de arquivos ocorrerá por FTP. É possível transferir arquivos por e-


mail? Sim, nesse caso estaremos utilizando SMTP/MIME. É possível transferir arquivos por uma


página web? Sim, nesse caso estaremos utilizando HTTP/HTTPS.


Quando você faz o download de uma aula ou vídeo em nosso site, você está utilizando o HTTP para


transferência de arquivos do servidor web para a sua máquina local. Em suma: HTTP é utilizado para


transferência de hipertexto, mas pode ser utilizado alternativamente para transferência de arquivos;


SMTP é utilizando para transferência de e-mails, mas pode ser utilizado alternativamente para


transferência de arquivos; e existem dezenas de outros exemplos.


Diversos outros protocolos possuem seus objetivos principais, mas alternativamente também


permitem enviar arquivos – já o objetivo principal do FTP é a transferência de arquivos. A grande


verdade é que o FTP tem sido cada vez menos utilizado – principalmente após a popularização do


armazenamento em nuvem (Cloud Storage). Eu arrisco dizer que a maioria de vocês nunca usou


esse protocolo em toda vida, apesar de fazer transferência de arquivos há anos na internet.


Há algum tempo, esse protocolo permanecia sendo utilizado para transferência de arquivos muito


grandes. Hoje em dia, eu faço o upload do arquivo grande para nuvem e envio o link para quem eu


quiser – sem precisar configurar um Cliente/Servidor FTP. Apesar de estar em desuso, ele continua


sendo bastante cobrado em prova. Por essa razão, muito cuidado para não achar que toda


transferência de arquivos ocorre por meio do FTP.


**(CESPE / SEFAZ-ES – 2011) O FTP, protocolo de transferência de arquivos, é utilizado toda vez que**


o usuário baixa um arquivo armazenado em um sítio web ou, então, quando anexa arquivo a


mensagem de correio eletrônico.


**_______________________**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


99


164



<!-- Página 100 -->

**96**


**Comentários: a afirmação de que o FTP é utilizado toda vez que o usuário baixa um arquivo armazenado em um sítio web ou, então,**


quando anexa arquivo a mensagem de correio eletrônico é falsa. O protocolo HTTP é usado para baixar arquivos de sítios web, e o


protocolo MIME é usado para anexar arquivos a mensagens de correio eletrônico (Errado).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


100


164



<!-- Página 101 -->

**97**


## Serviço VoIP


**INCIDÊNCIA EM PROVA: MÉDIA**


**VOIP**


VoIP (Voice over Internet Protocol) é uma tecnologia que permite a transmissão de voz e comunicações multimídia


(como chamadas telefônicas, videotelefonia e sessões de conferência) através da Internet ou de outras redes


baseadas em protocolos IP. Essencialmente, o VoIP transforma sinais de voz em dados digitais que podem ser


enviados pela internet, como qualquer outro tipo de dado.


Nas últimas décadas, popularizou-se a tecnologia de VoIP – também chamada de Voz sobre IP ou


Telefonia IP12. Essa tecnologia permitiu sair de uma transmissão analógica para transmissão digital. A voz


que era convertida em sinais elétricos, agora era convertida em sinais digitais (0’s e 1’s) e viajava sobre a


infraestrutura da Internet. Como é? Pois é, nada de utilizar a infraestrutura de redes telefônicas


convencionais e sua antiga comutação por circuitos.


**(IBFC / TRE-PA – 2020) Quanto à comunicação por voz baseada no Protocolo de Internet, assinale**


a alternativa correta.


a) Intranet


b) TCP/IP


c) VoIP


d) Outlook


**_______________________**


**Comentários: (a) Errado. Intranet é uma rede privada interna, usada para comunicação e compartilhamento de informações dentro de**


uma organização, não é específica para voz sobre IP; (b) Errado. TCP/IP é a pilha de protocolos usada na internet, mas não representa


diretamente o serviço de comunicação por voz; (c) Correto. VoIP é a tecnologia que permite a transmissão de voz por meio da Internet,


utilizando o protocolo IP para comunicação em tempo real entre dispositivos; (d) Errado. Outlook é um cliente de e-mail da Microsoft,


usado para envio e recebimento de mensagens, sem função principal relacionada a comunicação por voz baseada em IP (Letra C).


**(CESPE / FUB – 2022) VoIP é uma tecnologia que utiliza a Internet para realizar chamadas**


telefônicas.


**_______________________**


**Comentários: ele realmente é uma tecnologia que permite realizar chamadas telefônicas através da Internet. Ela converte sinais de voz**


em pacotes de dados digitais que podem ser transmitidos por redes baseadas em IP, como a Internet. Isso permite que os usuários façam


e recebam chamadas usando a Internet, em vez de usar as redes telefônicas tradicionais (Correto).


**Vamos detalhar isso melhor: as redes telefônicas convencionais são chamadas de PSTN (Public Switched**


**Telephone Network). Trata-se de redes que utilizam comutação por circuitos, em que é estabelecido um**


caminho dedicado e contínuo entre dois pontos para a duração da chamada. Este método é menos


eficiente em termos de largura de banda do que a comutação por pacotes, sendo progressivamente


substituído por tecnologias baseadas em IP, como o VoIP.


**Já o VoIP utiliza a infraestrutura da Internet e a comutação por pacotes – também conhecido como**


**Roteamento de Conversação de Voz! A comutação por pacotes é mais eficiente para redes modernas,**


pois permite o uso mais flexível e eficiente da largura de banda disponível, além de suportar uma


12 Sendo rigoroso, há diferenças entre VoIP e Telefonia IP. O primeiro é um serviço e o segundo é mais amplo – englobando também a infraestrutura


que suporta esse serviço. Além disso, o primeiro não requer nenhum equipamento específico (apenas a instalação de um software) e se dá geralmente


entre dois computadores; já o segundo requer a instalação de um hardware específico e se dá geralmente entre telefones.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


101


164



<!-- Página 102 -->

**98**


variedade de outros serviços. A voz é convertida em pacotes de dados e transmitida pela internet ou


outras redes baseadas no Internet Protocol (IP).


**(IGEDUC / Prefeitura de Surubim-PE – 2023) A tecnologia VoIP (Voz sobre IP) é uma forma de**


comunicação telefônica que utiliza redes de computadores e a Internet para transmitir chamadas de


voz, tornando-as mais econômicas do que as chamadas telefônicas tradicionais.


**_______________________**


**Comentários: de fato, é uma forma de comunicação telefônica que utiliza redes de computadores, incluindo a Internet, para transmitir**


chamadas de voz. Essa tecnologia converte sinais de voz em pacotes de dados digitais, que são então transmitidos através de redes IP.


Uma das vantagens significativas do VoIP é a redução de custos, especialmente notável em chamadas de longa distância e internacionais,


comparativamente às chamadas telefônicas tradicionais que utilizam redes de telefonia convencionais (Correto).


**(CESPE / Polícia Federal – 2013) As redes de telefonia modernas estão migrando em grande parte**


para a tecnologia VoIP, em que é empregada comutação por circuitos, diferentemente das redes


PSTN (Public Switched Telephone Network) tradicionais, que empregam comutação por pacotes.


**_______________________**


**Comentários: a tecnologia VoIP (Voice over IP) utiliza comutação por pacotes, transmitindo a voz em pequenos blocos de dados sobre**


redes IP. Já as redes tradicionais de telefonia PSTN utilizam comutação por circuitos, estabelecendo um caminho fixo entre origem e


destino (Errado).


Quando falamos sobre infraestrutura da Internet, estamos nos referindo aos dispositivos, aos


cabeamentos, aos algoritmos, às técnicas, às ferramentas, aos paradigmas e, por fim, à pilha de


**protocolos que rege toda a comunicação entre dispositivos da Internet – também chamada de**


**Arquitetura TCP/IP. Agora vocês devem estar se perguntando como exatamente tudo isso funciona.**


Então vejam só...


**Nós já sabemos que a telefonia digital transforma a voz em sinais digitais. Esses sinais digitais são**


**encapsulados pelo Protocolo IP em milhares de pequenos pacotinhos contendo entre 10 e 30**


**milissegundos de áudio. Nós sabemos também que os principais protocolos utilizados para transporte**


na Internet são o TCP e o UDP. Agora eu tenho uma pergunta: vocês acham que o VoIP utiliza qual desses


protocolos?


Lembrem-se que o TCP é aquele protocolo que realiza uma conexão prévia antes de transferir os dados


e que realiza um controle para garantir que as informações sejam entregues em perfeito estado, logo ele


**é um protocolo confiável e orientado à conexão. Já o UDP é aquele protocolo que não realiza conexão**


**prévia antes de transferir os dados e nem garante a entrega ao destinatário, logo ele é um protocolo**


**não confiável e não orientado à conexão.**


Agora vamos imaginar um cenário em que eu desejo te enviar um áudio que eu gravei tocando sanfona.


Se eu te enviar esse áudio por meio do Protocolo UDP e houver uma perda de pacotes no meio do


caminho, você receberá o áudio faltando partes. Imagine só... vai perder a introdução da música, por


A voz é encapsulada em pacotes e


preparada para transporte


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


102


164



<!-- Página 103 -->

**99**


**exemplo, que eu toquei com todo carinho. Nesse caso, é importante que você receba os dados, logo**


**é mais interessante utilizar o Protocolo TCP em vez do Protocolo UDP.**


Agora vamos imaginar outro cenário em que você deseja me ligar para avisar que passou no concurso


público dos seus sonhos. Eu atendo sua ligação, mas volta e meia há um corte ou uma pequena


interrupção. Ora, faz sentido eu receber depois essas partes que foram perdidas? Não, perdeu, já era!


**Nesse caso, é mais interessante utilizar o Protocolo UDP em vez do Protocolo TCP. E em qual contexto**


se encaixa o uso do VoIP? No segundo, porque ele utiliza o UDP!


**(CESPE / STF – 2013) Entre os diferentes protocolos da camada de transporte, o UDP (User**


Datagram Protocol) é o mais adequado para a transmissão de sinais de voz sobre IP.


**_______________________**


**Comentários: O UDP (User Datagram Protocol) é frequentemente preferido para a transmissão de sinais de voz sobre IP (VoIP), devido**


às suas características específicas que o tornam adequado para esse tipo de aplicação (Correto).


Professor Diego... eu posso afirmar que ele utiliza um serviço com conexão não confiável e não orientado


à conexão? Não! Como não? Aqui há um detalhe: VoIP utiliza outro protocolo (SIP13 ou H.323) junto com


o UDP para garantir o estabelecimento de uma conexão com o destinatário. Logo, podemos afirmar que


**uma aplicação VoIP é orientada à conexão e não-confiável. O foco aqui é na simplicidade e na agilidade**


**da comunicação.**


**(CESPE / FUB – 2015) Em aplicações de voz sobre IP (VoIP), é necessário garantir que nenhum**


pacote seja perdido entre a fonte e o destino.


**_______________________**


**Comentários: não é necessária nenhuma garantia – perdas são assumidas e a comunicação continua. Aplicações de VoIP são projetadas**


para tolerar uma certa quantidade de perda de pacotes, já que o foco principal é manter a fluidez da comunicação em tempo real (Errado).


**VANTAGENS DO VOIP**


Permite fazer e receber ligações telefônicas tanto em uma rede local (LAN/Interna) quanto em uma rede pública


(WAN/Externa).


Permite fazer e receber ligações para telefones fixos ou telefones celulares da telefonia convencional ou da


telefonia digital por meio da utilização de um conjunto de dispositivos (adaptadores, gateways, etc).


Permite compartilhar o canal de comunicação de dados com outros serviços, podendo transmitir – além da voz –


vídeos, imagens, entre outros.


Permite uma instalação extremamente escalável, podendo expandir com facilidade sem a necessidade de novas


linhas dedicadas e aproveitando a infraestrutura de Redes IP14.


**No entanto, a maior vantagem é a redução de custos de ligação. Na telefonia convencional, a cobrança**


se dá por tempo e pelo tipo de ligação, com valores diferentes, dependendo da distância (ligações locais,


interurbanas e internacionais), operadora (mesma operadora ou concorrente), horários (chamadas


diurnas ou noturnas) e dos dias (dia de semana ou final de semana). Já por meio do VoIP, é possível


reduzir valores de ligações em até 70%.


**DESVANTAGENS DO VOIP**


13 O SIP é um protocolo aberto utilizado para controlar sessões de comunicação multimídia, como chamadas de voz via Internet, possibilitando


estabelecer, alterar e encerrar conexões. Funciona sobre TCP/UDP e opera com um mecanismo de requisição-resposta, semelhante ao HTTP,


facilitando a interação em tempo real entre usuários.


14 Em geral, há duas alternativas: (1) substituir o telefone convencional por um telefone IP conectado por meio de um conector RJ-45; (2) ou utilizar


um ATA (Adaptador de Terminal Analógico), que converte um sinal analógico em um sinal digital e vice-versa.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


103


164



<!-- Página 104 -->

**100**


**Pode oscilar e perder a qualidade da ligação caso não esteja disponível uma conexão eficiente com a Internet.**


**Menos confiável que a telefonia convencional em relação a quedas de energia.**


**Podem ocorrer problemas de latência, atraso, interrupção e cortes na comunicação, além de perdas de dados.**


**Apresenta menor disponibilidade do canal de comunicação, uma vez que não possui um canal dedicado.**


**(VUNESP / PC-SP – 2018) Uma das vantagens da telefonia IP (VoIP), se comparada com a telefonia**


tradicional (fixa e analógica), é a:


a) melhor qualidade da ligação sem interrupção ou cortes.


b) maior confiabilidade devido ao uso de uma conexão permanente entre os interlocutores.


c) maior disponibilidade do canal de comunicação, pois o canal é dedicado.


d) ausência de atrasos na conversação, ou seja, a comunicação é instantânea.


e) possibilidade de compartilhar o canal de comunicação de dados com outros serviços.


**_______________________**


**Comentários: (a) Errado, isso depende da banda de internet disponível; (b) Errado, é menos confiável visto que a comunicação pode ter**


perdas, atrasos e interrupções; (c) Errado, quem possui um canal dedicado é a telefonia convencional; (d) Errado, pode haver atrasos,


latências, cortes, entre outros; (e) Correto, permite compartilhar o canal de comunicação com outros serviços, podendo transmitir


imagens, vídeos, entre outros (Letra E).


### Convergência de Redes


Nós vimos que uma das vantagens dessa tecnologia era a capacidade de transmitir outros dados além da


voz. Aqui é importante destacar um conceito fundamental chamado Convergência de Rede. O que é isso,


**Diego? Trata-se de uma tendência tecnológica atual que visa unificar a infraestrutura de duas ou**


**mais redes distintas em uma única rede de computadores capaz de prover os serviços prestados**


**antes pelas outras redes.**


Antigamente, havia a ideia de que as redes de comunicação deveriam ser segmentadas de acordo com


o tipo de serviço. Logo, deveríamos ter uma rede de comunicação para envio de voz, outra rede para


envio de imagens, outra rede para envio de vídeos, outra rede para envio de documentos em geral, e


**assim por diante. A convergência de redes nos trouxe a ideia de utilizar uma única rede de**


**comunicação compartilhada com o objetivo de oferecer diferentes tipos de serviços.**


**Uma rede convergente permite o tráfego de voz, imagem e dados em uma mesma rede digital,**


**atuando de forma integrada, o que possibilita uma melhor gestão da tecnologia, a um custo mais**


**reduzido. O maior exemplo de convergência de redes é o VoIP! Empresas podem integrar melhor a**


equipe com desvio de chamadas, conferências, trabalho remoto, utilização de URA, fila de chamadas em


espera com música, caixa postal, identificação da transferência, entre outros.


**(AOCP / TCE-PA – 2012) Uma convergência de redes de comunicação é:**


a) a unificação de duas ou mais redes distintas em uma única, que provê os serviços prestados antes


pelas outras redes.


b) a regulação específica sobre os serviços de redes de modo a permitir uma maior competição dos


provedores de serviços.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


104


164



<!-- Página 105 -->

**101**


c) o encontro de protocolos de duas ou mais redes distintas quando há uma interconectividade de


dados.


d) um tratado, denominado Serviço de Comunicação Multimídia, que explora comercialmente as


redes VoIP e o Serviço Telefônico Fixo Comutado.


e) a tentativa de comunicação entre redes distintas que operam com diferentes protocolos.


**_______________________**


**Comentários: (a) Correto. A convergência de redes refere-se à unificação de redes distintas (voz, dados, vídeo, etc.) em uma única**


infraestrutura, capaz de prover os serviços que anteriormente eram oferecidos separadamente. É um conceito central nas redes


modernas, especialmente com o avanço da tecnologia IP; (b) Errado. Trata de regulação e competição, mas não define o conceito técnico


de convergência de redes; (c) Errado. Fala de encontro de protocolos, o que se refere mais à interoperabilidade, não à convergência de


redes como conceito; (d) Errado. O SCM (Serviço de Comunicação Multimídia) é uma categoria regulatória da Anatel, não é a definição


de convergência de redes; (e) Errado. Isso caracteriza interoperabilidade ou integração de sistemas, não convergência (Letra A).


### Videoconferências


**Por fim, vamos falar sobre conferências! Galera, o período de Pandemia do COVID-19 fez com que a**


utilização de recursos e tecnologias de conferências virtuais virassem uma tendência mundial. Quem não


viu as imagens seguintes circulando por aí? Na primeira, o Ministro do STJ que apareceu com um tubarão


no fundo da tela inserido por seu neto e que ele não conseguiu tirar. Na segunda, um padre italiano foi


celebrar uma missa pelo Instagram e – sem querer – inseriu filtros engraçados.


Pois é, esse assunto deve se tornar uma constante em concursos futuros na medida em que órgãos


**públicos já vinham há anos implantando modalidades de teletrabalho para seus servidores. A ideia é**


**promover reuniões entre equipes, parceiros e clientes ou ações específicas de comunicação interna.**


Essa solução reduz custos e agiliza esses processos – as equipes não precisam se deslocar até o local da


reunião e as empresas economizam com o transporte/passagens dos colaboradores.


De modo geral, a videoconferência pode ser definida como a tecnologia que permite a interação visual


e sonora entre pessoas que estão em locais diferentes, dando a sensação – na medida do possível – de


**que os interlocutores se encontram em um mesmo local. Sendo mais rigoroso, há diferenças entre**


**webconferências e videoconferências. Quais, Diego? A primeira geralmente é mais simples e utilizada**


em ambientes domésticos e a segunda em ambientes corporativos.


A primeira geralmente utiliza equipamentos básicos como smartphones, notebooks e webcams e a


segunda geralmente utiliza equipamentos mais sofisticados como câmeras específicas para apresentação


**de documentos e geralmente ocorrem em salas equipadas para esse tipo de reunião. Por fim, a primeira**


**geralmente utiliza softwares como Hangouts, Skype, Messenger e Whatsapp; e a segunda**


**geralmente utiliza softwares como Zoom e Teams.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


105


164



<!-- Página 106 -->

**102**


Com a pandemia, todas essas diferenças têm desaparecido, mas é interessante saber que já houve essa


diferenciação. Por fim, é importante mencionar que – quando duas câmeras estão conectadas – esse


sistema é chamado de ponto-a-ponto; e quando três ou mais câmeras estão conectadas, o sistema é


**chamado multiponto. Nesse último, geralmente há um equipamento ou software chamado MCU**


**(Unidade de Controle Multiponto) utilizado para conectar as câmeras.**


**Também há dois modos de funcionamento da videoconferência: no Modo VAS (Switch Ativado por**


Voz), a janela de vídeo que fica em destaque é a da pessoa que estiver falando no momento; já no Modo


Presença Contínua, as janelas de todas as câmeras conectadas são exibidas simultaneamente. É isso,


galera... tópico tranquilo e pouco cobrado em prova! Espero que tenham entendido e, qualquer coisa,


perguntem no fórum!


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


106


164



<!-- Página 107 -->

**103**


## RESUMO


**CLASSIFICAÇÃO DE REDES: QUANTO À DIMENSÃO**


**TIPO**


**SIGLA**


**DESCRIÇÃO**


**DISTÂNCIA**


**PERSONAL**


**AREA**


**NETWORK**


**PAN**


Rede de computadores pessoal (celular,


tablet, notebook, entre outros).


De alguns centímetros a alguns


poucos metros.


**LOCAL**


**AREA**


**NETWORK**


**LAN**


Rede de computadores de lares, escritórios,


prédios, entre outros.


De algumas centenas de metros a


alguns quilômetros.


**METROPOLITAN**


**AREA**


**NETWORK**


**MAN**


Rede de computadores entre uma matriz e


filiais em uma cidade.


Cerca de algumas dezenas de


quilômetros.


**WIDE**


**AREA**


**NETWORK**


**WAN**


Rede de computadores entre cidades, países


ou até continentes.


De algumas dezenas a milhares


de quilômetros.


**INTERNET**


**INTERNET**


A Internet é basicamente um vasto conjunto de redes de computadores diferentes que utilizam um padrão


comum de comunicação e oferece um determinado conjunto de serviços.


**COMUTAÇÃO POR**


**CIRCUITOS**


**DESCRIÇÃO**


**CONEXÃO**


Estabelecida antes da transmissão de dados.


**EXCLUSIVIDADE**


Circuito dedicado durante toda a comunicação.


**EFICIÊNCIA**


Pode ser baixa, pois a linha fica ocupada mesmo em silêncio.


**LATÊNCIA**


Baixa, ideal para voz em tempo real.


**ROBUSTEZ**


Menos flexível, difícil de redirecionar em caso de falha.


**EXEMPLOS**


Ligações telefônicas tradicionais.


**COMUTAÇÃO POR**


**PACOTES**


**DESCRIÇÃO**


**DIVISÃO DE DADOS**


Dados são divididos em pacotes menores.


**ROTAS**


Cada pacote pode seguir um caminho diferente.


**EFICIÊNCIA**


Uso mais dinâmico dos recursos da rede.


**REORGANIZAÇÃO**


Pacotes são remontados na ordem correta no destino.


**ROBUSTEZ**


Se um caminho falhar, os pacotes são redirecionados.


**UTILIZAÇÃO**


Base das redes modernas (Internet, VPNs, etc).


**VANTAGENS DA COMUTAÇÃO POR PACOTES**


**DESVANTAGENS DA COMUTAÇÃO POR PACOTES**


**Maior eficiência no uso da rede**


Pode haver atraso (latência) na entrega dos pacotes


**Melhor tolerância a falhas e congestionamentos**


Pacotes podem chegar fora de ordem


**Reduz custos de transmissão**


Necessita de protocolos de controle para reorganizar


pacotes


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


107


164



<!-- Página 108 -->

**104**


Suporte para múltiplos tipos de comunicação


simultânea


Exige maior capacidade de processamento dos


dispositivos


**SERVIÇOS DA**


**INTERNET**


**DESCRIÇÃO**


**WORLD WIDE WEB**


**(WWW)**


Trata-se do serviço de visualização de páginas web organizadas em sites em que milhares


de pessoas possuem acesso instantâneo a uma vasta gama de informação online em


hipermídia que podem ser acessadas via navegador – é o serviço mais utilizado na


Internet. Em geral, esse serviço utiliza protocolos como HTTP e HTTPS.


**CORREIO**


**ELETRÔNICO**


Trata-se do serviço de composição, envio e recebimento de mensagens eletrônicas entre


partes de uma maneira análoga ao envio de cartas – é anterior à criação da Internet. Utiliza


tipicamente um modo assíncrono de comunicação que permite a troca de mensagens


dentro de uma organização. Esse serviço utiliza protocolos como POP3, IMAP e SMTP.


**ACESSO REMOTO**


Trata-se do serviço que permite aos usuários facilmente se conectarem com outros


computadores, mesmo que eles estejam em localidades distantes no mundo. Esse acesso


remoto pode ser feito de forma segura, com autenticação e criptografia de dados, se


necessário. Em geral, esse serviço utiliza protocolos como SSH, RDP, VNC.


**TRANSFERÊNCIA**


**DE ARQUIVOS**


Trata-se do serviço de tornar arquivos disponíveis para outros usuários por meio de


downloads e uploads. Um arquivo de computador pode ser compartilhado ou transferido


com diversas pessoas através da Internet, permitindo o acesso remoto aos usuários. Em


geral, esse serviço utiliza protocolos como FTP e P2P.


**COMPONENTES**


**DA WEB**


**DESCRIÇÃO**


**HIPERTEXTO**


A Web é baseada em documentos que contêm links (hiperlinks) para outros documentos


relacionados. Isso permite que os usuários naveguem de uma página para outra,


seguindo os links.


**URL**


Cada documento ou recurso na Web é identificado por um URL exclusivo, que é um


**endereço usado para acessar o recurso em um navegador.**


**NAVEGADORES DA**


**WEB**


São aplicativos que permitem aos usuários visualizar e interagir com documentos da


Web. Exemplos populares de navegadores incluem o Google Chrome, Mozilla Firefox,


Microsoft Edge e Safari.


**PROTOCOLOS DE**


**COMUNICAÇÃO**


A Web utiliza protocolos de comunicação, como HTTP (Hypertext Transfer Protocol) e


**HTTPS (HTTP Secure), para transferir dados entre navegadores e servidores web.**


**SERVIDORES WEB**


São computadores que hospedam documentos e recursos da Web. Eles respondem às


**solicitações dos navegadores e fornecem os conteúdos solicitados.**


**PÁGINAS DA WEB**


São documentos criados usando linguagens de marcação, como HTML (Hypertext


Markup Language). As páginas da web podem conter texto, imagens, links e outros


elementos interativos.


**MOTORES DE**


**BUSCA**


São ferramentas que ajudam os usuários a encontrar informações na Web, indexando e


**classificando páginas da web com base em palavras-chave.**


**GERAÇÕES DA WEB**


**WEB 1.0**


**WEB 2.0**


**WEB 3.0**


**INTERATIVIDADE**


**Baixa**


**Alta**


**Muito Alta**


**CONTEÚDO**


Estático e somente leitura


Dinâmico, com feedback


do usuário


**Inteligente, com semântica**


**USUÁRIOS**


**Consumidores passivos**


**Produtores de conteúdos**


**Participantes ativos**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


108


164



<!-- Página 109 -->

**105**


**SOCIALIZAÇÃO**


Ausente


Integração de redes


**sociais**


Integração com IA e


Internet das Coisas


**EXPERIÊNCIA DO**


**USUÁRIO**


Limitada


Melhorada e


personalizada


**Altamente personalizada**


**TECNOLOGIA**


HTML


AJAX, APIs e RSS


IA e Aprendizado de


Máquina


**EXEMPLOS**


Sites estáticos de início da


web


Redes sociais, blogs e


wikis


**Assistentes virtuais**


**PRINCIPAIS**


**APLICAÇÕES**


Sites informativos e


institucionais


Redes sociais e


colaboração online


Assistentes virtuais e


Internet das Coisas


**DEEP WEB E DARK WEB**


**CARACTERÍSTICAS**


**SURFACE WEB**


**DEEP WEB**


**DARK WEB**


**ACESSIBILIDADE**


Acessível por mecanismos


de busca e navegadores


**comuns.**


Requer credenciais


específicas ou URLs


**exclusivas.**


Acessível apenas por redes


**criptografadas, como o Tor.**


**CONTEÚDO**


**COMUM**


Contém informações e sites


**disponíveis publicamente.**


Inclui conteúdo não


indexado por mecanismos


de busca, como bancos de


dados privados.


Contém conteúdo obscuro


**e frequentemente ilegal.**


**ANONIMATO**


Não oferece anonimato


**especial para usuários.**


Pode exigir credenciais de


login, mas não enfatiza o


**anonimato.**


Valoriza altos níveis de


**anonimato e segurança.**


**CONTEÚDO**


**COMERCIAL**


Amplamente usado para


negócios, educação,


entretenimento e


informações públicas.


Inclui recursos protegidos


por senha, como e-mails,


serviços bancários online e


redes corporativas.


Muitas vezes associada a


atividades ilegais e


**conteúdo obscuro.**


**EXEMPLOS**


Sites de notícias, blogs,


redes sociais, sites de


**compras online.**


E-mails privados, intranets


corporativas, bancos de


**dados de bibliotecas.**


Sites de venda de drogas,


mercados negros, fóruns de


**hackers.**


**INTERNET DAS COISAS**


**INTERNET DAS COISAS**


Trata-se de uma revolução tecnológica que se refere à conexão de dispositivos físicos e objetos do mundo real à


internet. Esses dispositivos, também chamados de "coisas" na IoT, são integrados com sensores, software e outras


tecnologias para coletar e trocar dados com outros dispositivos e sistemas pela internet.


**COMPONENTES**


**DE IOT**


**DESCRIÇÃO**


**DISPOSITIVOS**


São os elementos físicos que compõem a IoT, como sensores, atuadores e outros


dispositivos


conectados,


como


câmeras,


medidores


inteligentes,


veículos


e


eletrodomésticos. Eles coletam dados do mundo real e podem executar ações com base


nesses dados.


**TECNOLOGIAS DE**


**COMUNICAÇÃO**


São os meios pelos quais os dispositivos IoT se comunicam entre si e com a nuvem. Isso


pode incluir Wi-Fi, Bluetooth, 3G/4G/5G, Zigbee, LoRa, entre outros. As redes de


comunicação são responsáveis pela transferência de dados dos dispositivos para a nuvem


e vice-versa.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


109


164



<!-- Página 110 -->

**106**


**SENSORES E**


**ATUADORES**


Os sensores coletam informações do ambiente, como temperatura, umidade, localização,


movimento e muito mais. Os atuadores são responsáveis por tomar ações, como ligar ou


**desligar um dispositivo. Eles são os olhos e as mãos da IoT.**


**NUVEM (CLOUD)**


A nuvem é onde os dados coletados pelos dispositivos IoT são processados, armazenados


e disponibilizados para acesso. Plataformas de nuvem fornecem recursos de computação,


armazenamento e análise de dados em grande escala, tornando possível o


processamento de grandes volumes de informações.


**TECNOLOGIAS DE**


**IOT**


**DESCRIÇÃO**


**WI-FI**


**(802.11)**


Trata-se de uma das tecnologias de comunicação sem fio mais amplamente utilizadas e


oferece alta largura de banda. É adequado para dispositivos que têm acesso a redes locais


de alta velocidade e energia suficiente.


**BLUETOOTH**


**(802.15)**


Trata-se de uma tecnologia de comunicação sem fio de curto alcance, adequada para


dispositivos pessoais, como fones de ouvido sem fio e dispositivos vestíveis. O Bluetooth


Low Energy (BLE) é uma variante de baixo consumo de energia.


**ZIGBEE**


Trata-se de um padrão de comunicação sem fio de baixa potência projetado para redes


**de sensores e dispositivos IoT em ambientes domésticos e industriais.**


**VANTAGENS DO IOT**


**DESVANTAGENS DO IOT**


Varejistas podem fornecer bônus de fidelidade para


clientes preferenciais.


A dependência de compras online pode custar


empregos.


As cidades podem avaliar as necessidades futuras de


transporte.


Os varejistas podem saber tudo o que você está


comprando.


Indivíduos podem reduzir os custos de energia e dos


sistemas de aquecimento residenciais.


**Os indivíduos podem receber mais e-mails de spam.**


Fabricantes podem reduzir a inatividade prevendo as


necessidades de manutenção dos equipamentos.


**Uma falha da rede pode ser catastrófica.**


**Os governos podem monitorar o ambiente.**


As empresas que criam dispositivos vestíveis têm


muitas informações pessoais sobre os usuários.


**TECNOLOGIAS DE ACESSO**


**TECNOLOGIAS DE ACESSO À INTERNET**


Referem-se aos métodos e infraestruturas utilizados para conectar dispositivos, como computadores,


smartphones e outros equipamentos, à Internet. Essas tecnologias permitem que os dispositivos acessem os


serviços e recursos disponíveis na World Wide Web e em outros serviços online. Existem várias tecnologias de


acesso à Internet (Ex: Dial-Up, ADSL, HFC, Fibra Óptica, PLC, Rádio, Satélite e Telefonia Móvel), e a escolha


depende das necessidades e da disponibilidade em uma determinada região.


**NÍVEIS DE ISP**


**DESCRIÇÃO**


**ISP NÍVEL 1**


São os provedores de backbone mundial. Não precisam comprar trânsito IP de ninguém.


Se conectam diretamente entre si (acordos de peering). Apresentam características como:


cobertura global; alta capacidade de infraestrutura própria; e conectam redes sem custo


de trânsito (peering). ISP Nível 1 são como aviões de grande porte que fazem voos


internacionais e controlam as principais rotas aéreas globais (Exemplos: AT&T,


CenturyLink (Lumen), NTT, Telia)


**ISP NÍVEL 2**


Compram acesso de ISPs Nível 1 e fazem peering com outros ISPs Nível 2. Atendem a


grandes regiões, países ou continentes. Apresentam características como: têm alguma


infraestrutura; dependem parcialmente de Nível 1; buscam acordos de peering para


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


110


164



<!-- Página 111 -->

**107**


reduzir custos. ISP Nível 2 são como companhias nacionais que compram o direito de usar


parte dessas rotas para conectar cidades e países (Exemplos: Embratel, Vivo, TIM, Claro)


**ISP NÍVEL 3**


São provedores locais ou regionais. Compram completamente o acesso à Internet de ISPs


Nível 2 ou Nível 1. Apresentam características como: pouco ou nenhuma infraestrutura


própria; conexão limitada a clientes locais; dependem totalmente de ISPs superiores. ISP


Nível 3 são como empresas de transporte local, que compram serviços das grandes


companhias para levar passageiros até bairros e pequenas localidades (Exemplos:


provedores de bairro, pequenos provedores locais).


**TECNOLOGIAS DE**


**ACESSO**


**DESCRIÇÃO**


**DIAL-UP**


Uma tecnologia de acesso discado à internet que utiliza a linha telefônica tradicional. É


lenta e está em desuso na maioria das áreas.


**ADSL**


Uma tecnologia de acesso de banda larga que utiliza a linha telefônica para fornecer


velocidades mais rápidas do que o dial-up.


**HFC**


Uma tecnologia que combina fibra óptica e cabos coaxiais para fornecer serviços de


internet de alta velocidade e TV a cabo.


**FTTH**


Uma tecnologia de alta velocidade que utiliza cabos de fibra óptica para transmitir dados


em alta velocidade por meio de pulsos de luz até o usuário final.


**PLC**


Utiliza a rede elétrica para transmitir dados, tornando a fiação elétrica existente uma rede


de comunicação.


**RÁDIO**


Utiliza ondas de rádio para transmitir dados. Pode incluir tecnologias como Wi-Fi e redes


celulares.


**SATÉLITE**


Acesso à internet via satélite – os dados são enviados e recebidos por meio de satélites


em órbita terrestre.


**TELEFONIA**


**MÓVEL**


Acesso à internet usando redes móveis (3G, 4G, 5G), permitindo a conexão em


movimento a partir de dispositivos móveis.


**PROTOCOLOS DE COMUNICAÇÃO**


Protocolos são conjuntos de regras e convenções que especificam como os dispositivos em uma rede devem se


comunicar. Eles definem os formatos dos dados, a sequência de mensagens, a detecção e correção de erros, o


controle de acesso e muitos outros aspectos necessários para a comunicação eficaz entre computadores em uma


rede. Esses protocolos desempenham um papel fundamental na garantia de que diferentes dispositivos de rede,


com hardware e software diversos, possam se comunicar e trocar informações de maneira consistente.


**MODELO OSI/ISO**


O Modelo OSI/ISO (Open Systems Interconnection / International Organization for Standardization) é um modelo


de referência utilizado para entender como os protocolos de rede funcionam e interagem. Ele divide as funções


de comunicação em uma rede de computadores em sete camadas, cada uma com um propósito específico. Essas


camadas são organizadas hierarquicamente e servem como um guia para o desenvolvimento e a compreensão


de protocolos de comunicação em redes.


**#**


**CAMADA**


**DESCRIÇÃO**


**PROTOCOLOS**


# 7


**APLICAÇÃO**


Camada responsável por habilitar o usuário, seja ele


humano ou software, a estabelecer a comunicação entre


aplicações e a acessar a rede.


HTTP, SMTP, FTP,


SSH, TELNET, SNMP,


POP3, IMAP, DNS.


# 6


**APRESENTAÇÃO**


Camada responsável por definir o formato para troca de


**dados entre computadores, como se fosse um tradutor.**


AFP, ICA, LPP, NCP,


NDR, TOX, XDR,


PAD.


# 5


**SESSÃO**


Camada responsável por permitir que duas ou mais


aplicações em computadores diferentes possam abrir, usar


e fechar uma conexão, chamada sessão.


**NETBIOS.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


111


164



<!-- Página 112 -->

**108**


# 4


**TRANSPORTE**


Camada responsável por organizar dados em segmentos e


que eles cheguem ao destino livre de erros (sem perdas,


sem duplicações e na ordem correta).


**TCP, UDP, NETBEUI.**


# 3


**REDE**


Camada responsável pelo endereçamento, roteamento e


entrega de pacotes individuais de dados desde sua origem


até o seu destino, provavelmente através de várias redes.


IP, ICMP, ARP RARP,


**NAT.**


# 2


**ENLACE**


Camada responsável por organizar os dados em frames (ou


quadros) e por estabelecer uma conexão nó-a-nó entre dois


dispositivos físicos que compartilham o mesmo meio físico.


Ethernet, Token


Ring, Bluetooth, Wi-


Fi.


# 1


**FÍSICA**


Camada responsável por definir as especificações elétricas


**e físicas da conexão de dados.**


**USB, DSL.**


**MNEMÔNICO DAS CAMADAS15**


# F


# E


# R


# T


# S


# A


# A


**FÍSICA**


**ENLACE**


**REDE**


**TRANSPORTE**


**SESSÃO**


**APRESENTAÇÃO APLICAÇÃO**


**FLAMENGO**


**ENSACOU NA**


**REDE**


**TRÊS**


**SAPECADAS NO**


**ATLÉTICO E**


**AVAÍ**


**ARQUITETURA TCP/IP**


A arquitetura TCP/IP (Transmission Control Protocol / Internet Protocol) é um conjunto de protocolos de


comunicação que são amplamente utilizados na internet e em redes locais. Ela fornece um conjunto de regras e


especificações que permitem que diferentes dispositivos se comuniquem em redes de computadores,


independentemente do fabricante ou sistema operacional.


**INTERNET PROTOCOL (IP)**


O IP é a base da comunicação na Internet, sendo responsável por rotear pacotes de dados de origem para destino


em uma rede. Cada dispositivo conectado à Internet recebe um endereço IP exclusivo, que é usado para


identificar e encaminhar dados para o destinatário correto. Quando um dispositivo deseja enviar dados para


outro, ele divide os dados em pacotes. Cada pacote contém informações sobre o remetente, destinatário, dados


reais e outros metadados – esses pacotes são então enviados pela rede. O roteamento é o processo pelo qual os


pacotes são direcionados do remetente para o destinatário através de vários dispositivos intermediários, como


roteadores.


15 Se vocês quiserem, podem memorizar na ordem inversa das camadas também: Aplicação > Apresentação > Sessão > Transporte > Rede > Enlace


> Física – Mnemônico: Até A Sua Tia Ri Enquanto Fofoca


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


112


164



<!-- Página 113 -->

**109**


**CARACTERÍSTICAS**


**DO IP**


**DESCRIÇÃO**


**SEM**


**CONFIRMAÇÃO**


**DE ENTREGA**


IP não possui um mecanismo integrado para confirmar se um pacote de dados chegou ao


**destino. Após enviar um pacote, não há garantia de que ele será recebido com sucesso.**


**SEM CONTROLE**


**DE FLUXO**


IP não gerencia o controle de fluxo, o que significa que não ajusta automaticamente a taxa


de transmissão de dados com base na capacidade da rede ou na capacidade de


processamento do destinatário. Isso pode levar a congestionamentos e perda de pacotes.


**SEM**


**REORDENAÇÃO**


**DE PACOTES**


IP não reordena automaticamente pacotes fora de ordem. Se os pacotes forem recebidos


fora de sequência, cabe às camadas superiores, como o protocolo de transporte (como


TCP), lidar com a reordenação.


**SEM GARANTIA DE**


**INTEGRIDADE**


IP não verifica a integridade dos dados dentro dos pacotes. Se houver corrupção nos


**dados durante a transmissão, o IP não detectará ou corrigirá automaticamente.**


**CARACTERÍSTICA**


**IPV4**


**IPV6**


**TAMANHO DO**


**ENDEREÇO**


32 bits


128 bits


**FORMATO DO**


**ENDEREÇO**


Decimal, dividido em 4 blocos (ex:


192.168.0.1)


Hexadecimal, dividido em 8 blocos (ex:


2001:0db8::1)


**ENDEREÇOS**


**POSSÍVEIS**


Aproximadamente 4,3 bilhões


Aproximadamente 340 undecilhões (2¹²⁸)


**NOTAÇÃO**


Decimal separado por pontos


Hexadecimal separado por dois-pontos


**CONFIGURAÇÃO DE**


**ENDEREÇO**


Manual ou via DHCP


Auto-configuração (stateless) ou DHCPv6


**SEGURANÇA**


**EMBUTIDA**


Não obrigatória (opcional com IPsec)


Segurança nativa com IPsec integrada


**TRANSMISSION CONTROL PROTOCOL (TCP)**


Protocolo da camada de transporte, considerado confiável e orientado à conexão. Ele utiliza portas para


estabelecer conexões, utiliza controle de fluxo para evitar congestionamento na rede, permite a transferência de


dados bidirecional e confirma o recebimento de pacotes, retransmitindo os que não são confirmados. Além disso,


ele garante que os pacotes cheguem na ordem correta e utiliza a soma de verificação para detectar erros nos


dados recebidos. O TCP é amplamente utilizado em aplicações que requerem entrega garantida de dados, como


navegadores web e e-mail.


**USER DATAGRAM PROTOCOL (UDP)**


Protocolo da camada de transporte, considerado sem conexão e utiliza portas para comunicação de forma


similar ao TCP. Ele não possui controle de fluxo e permite a transferência de dados rápida, mas sem garantias


de entrega, ordem ou integridade. Esse protocolo é considerado não confiável porque não é capaz de


confirmar o recebimento de pacotes e não retransmite os pacotes perdidos. Ele também não reordena pacotes


e realiza apenas verificações básicas de erros nos dados recebidos (mas não os corrige). Por fim, ele não requer


estabelecimento de conexão antes da transferência de dados, sendo ideal para aplicações que requerem


transmissão rápida, como streaming de vídeo e jogos online.


**TCP**


**UDP**


É comparativamente mais lento que o UDP


É comparativamente mais rápido que o TCP


Entregas confiáveis


Entregas não confiáveis (melhor esforço)


Orientado à conexão


Não orientado à conexão


Dados perdidos são retransmitidos


Dados perdidos não são retransmitidos.


Realiza controle de fluxo e congestionamento Não realiza controle de fluxo e congestionamento


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


113


164



<!-- Página 114 -->

**110**


Tolera atrasos, mas não tolera perdas


Tolera perdas, mas não tolera atrasos


Envia dados em unicast


Envia dados em unicast, multicast ou broadcast


Oferece conexão ponto a ponto


Oferece conexão ponto a ponto ou ponto-multiponto


Bastante utilizada em e-mail, navegação, etc.


Bastante utilizada em VoIP, streaming, etc.


**CLIENTE DE E-**


**MAIL**


Trata-se de uma aplicação instalada em uma máquina local que permite enviar/receber e-


mails (Ex: Mozilla Thunderbird, Microsoft Outlook, etc);


**SERVIDOR DE E-**


**MAIL**


Trata-se de uma máquina especializada que recebe e-mails de um cliente de e-mail ou de


um webmail, e os envia para o servidor de e-mail de destino;


**PROVEDOR DE E-**


**MAIL**


Trata-se de uma empresa ou serviço que hospeda e disponibiliza serviços de e-mail para


outras empresas ou usuários finais (Ex: Gmail, Outlook, Yahoo, Uol, etc);


**WEBMAIL**


Trata-se de uma aplicação hospedada em um servidor remoto que permite enviar/receber


e-mails (Ex: Outlook.com, Gmail.com, Yahoo.com, Uol.com, etc).


**PROTOCOLOS**


**DE E-MAIL**


**DESCRIÇÃO**


**SMTP**


Protocolo utilizado basicamente para enviar e-mails. Ele transfere mensagens de e-mail de um


cliente para um servidor ou entre servidores. Funciona bem para a entrega de mensagens, mas


**não para recuperá-las.**


**POP**


Protocolo projetado para recuperar e-mails de um servidor. Quando você o utiliza, os e-mails


são baixados para o seu dispositivo e geralmente são excluídos do servidor. Isso é útil para


acessar e-mails offline, mas pode ser limitante se você usar vários dispositivos, pois as


mensagens estão disponíveis apenas no dispositivo onde foram baixadas inicialmente.


**IMAP**


Também usado para recuperar e-mails de um servidor, mas – diferentemente do anterior – ele


mantém as mensagens no servidor. Isso permite que você acesse seus e-mails de vários


dispositivos, mantendo tudo sincronizado. As mudanças feitas em um dispositivo (como ler ou


excluir uma mensagem) são refletidas em todos os outros dispositivos.


# SMTP


# POP3


# IMAP


**ENVIAR**


**RECEBER E COPIAR**


**RECEBER E ACESSAR**


**SIMPLE MAIL TRANSFER PROTOCOL (SMTP)**


Protocolo da camada de aplicação responsável pelo envio de e-mails de um cliente para um servidor ou entre


servidores de e-mail. Ele é bastante utilizado por clientes de e-mail e servidores de e-mail para a transmissão de


mensagens de correio eletrônico, funcionando por meio de uma arquitetura cliente/servidor. Além disso, é


interoperável com outros protocolos de e-mail (Ex: POP3 e IMAP) para uma funcionalidade de e-mail completa.


# S


# M


# T


# P


**SUA**


**MENSAGEM**


**TÁ**


**PARTINDO**


**POST OFFICE PROTOCOL (POP)**


Protocolo da camada de aplicação responsável por recuperar e-mails de um servidor de e-mail. Em regra, ele


baixa os e-mails do servidor para o cliente local e os deleta do servidor, mas há outros modos de funcionamento.


O POP3 suporta criptografia via SSL/TLS e autenticação através de usuário/senha, além de permitir a leitura de e-


mails offline e controle limitado sobre as mensagens no servidor. Por outro lado, ele não sincroniza o estado da


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


114


164



<!-- Página 115 -->

**111**


mensagem entre múltiplos dispositivos (lido/não lido, marcado/não marcado). Ele é menos flexível que IMAP,


sendo ideal para usuários que acessam e-mail de um único dispositivo.


**INTERNET MESSAGE ACCESS PROTOCOL (IMAP)**


Protocolo da camada de aplicação responsável pelo acesso, gerenciamento e sincronização de e-mails


armazenados em um servidor de e-mail. Ele permite ao usuário visualizar e manipular mensagens diretamente


no servidor, além de sincronizar o estado das mensagens (lido/não lido, marcado/não marcado) entre múltiplos


dispositivos. Ele suporta criptografia via SSL/TLS e autenticação através de usuário e senha. Esse protocolo é mais


flexível que o POP3, sendo ideal para usuários que acessam e-mail de múltiplos dispositivos. As mensagens


geralmente permanecem no servidor, permitindo acesso a partir de qualquer dispositivo.


**POP3**


**IMAP**


Post Office Protocol (Version 3)


Internet Message Access Protocol


Não recomendado para múltiplos dispositivos


Recomendado para acesso em múltiplos dispositivos


Não permite criar e organizar pastas no servidor


Permite criar e organizar pastas no servidor


Não permite verificar o cabeçalho antes de baixá-lo


Permite verificar o cabeçalho antes de baixá-lo


Modificações em dispositivo não refletidas em outros


Modificações em um dispositivo refletidas em outros


Não permite baixar parcialmente um e-mail


Permite baixar parcialmente um e-mail


Por padrão, mensagens de e-mail são lidas offline


Por padrão, mensagens de e-mail são lidas online


Não permite múltiplas caixas postais


Permite múltiplas caixas postais


Porta 110


Porta 143


**WEBMAIL**


Um webmail é um serviço de e-mail que pode ser acessado e usado através de um navegador da web, em vez


de um cliente de e-mail dedicado. Ele funciona como uma interface baseada na web para enviar, receber e


gerenciar mensagens de e-mail (Ex: Gmail, Yahoo, Outlook, Hotmail, etc).


**CARACTERÍSTICAS**


**DE WEBMAIL**


**DESCRIÇÃO**


**ACESSIBILIDADE**


Webmails podem ser acessados de qualquer dispositivo com uma conexão à internet e


**um navegador web, oferecendo grande conveniência e mobilidade.**


**NÃO QUERER**


**INSTALAÇÃO DE**


**SOFTWARE**


Ao contrário dos clientes de e-mail que requerem instalação, como Microsoft Outlook


**ou Mozilla Thunderbird, o webmail opera inteiramente no navegador.**


**ARMAZENAMENTO**


**NA NUVEM**


As mensagens de e-mail são armazenadas no servidor do provedor de e-mail, não no


**dispositivo local. Isso facilita o acesso a e-mails de diferentes dispositivos.**


**INTERFACE DO**


**USUÁRIO**


Webmails geralmente têm interfaces de usuário ricas, semelhantes a aplicações


**desktop, com recursos como arrastar e soltar, pastas, e ferramentas de busca avançada.**


**SEGURANÇA E**


**MANUTENÇÃO**


A segurança e a atualização de software são gerenciadas pelo provedor do serviço,


**reduzindo a necessidade de manutenção por parte do usuário.**


**INTEGRAÇÃO COM**


**OUTROS SERVIÇOS**


Muitos webmails são integrados com outros serviços online, como calendários,


**gerenciamento de contatos, armazenamento em nuvem e aplicações de escritório.**


**DYNAMIC HOST CONFIGURATION PROTOCOL (DHCP)**


Protocolo da camada de aplicação responsável por atribuir automaticamente endereços IP e outras


configurações de rede a dispositivos em uma rede. Ele funciona com um modelo cliente-servidor em que o


Servidor DHCP atribui IPs dinamicamente aos clientes da rede e suporta alocação dinâmica, alocação automática


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


115


164



<!-- Página 116 -->

**112**


e alocação estática de endereços IP. O DHCP simplifica o gerenciamento de endereços IP (especialmente em


redes grandes), sendo amplamente utilizado em redes domésticas, corporativas e públicas para simplificar a


configuração de rede.


**DOMAIN NAME SYSTEM (DNS)**


Protocolo da camada de aplicação responsável por traduzir (também chamado de resolver) nomes de domínio


legíveis por humanos para Endereços IP. Ele funciona em um modelo de consulta e resposta, sendo estruturado


de maneira hierárquica com vários níveis de Servidores DNS. Esse protocolo armazena as respostas recentes para


reduzir o tempo de resposta e o tráfego na rede, incluindo extensões de segurança para proteger contra ataques.


O DNS é essencial para a navegação na internet, permitindo o uso de URLs em vez de endereços IP numéricos.


# D


# N


# S


## DÁ


## NOME AO


## SITE


**DNS (DOMAIN NAME SYSTEM)**


**URL**


**IP**


www.google.com


216.58.211.14


**URL - SINTAXE ABSTRATA**


### PROTOCOLO://IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO


**COMPONENTES**


**DESCRIÇÃO**


**PROTOCOLO**


Também chamado de esquema, trata-se do protocolo utilizado para acessar um recurso.


**IP**


Número de IP do Servidor (Host) que hospeda um recurso.


**DOMÍNIO**


Nome do Domínio do Servidor (Host) que hospeda um recurso.


**PORTA**


Ponto lógico que permite criar uma conexão em um processo.


**CAMINHO**


Estrutura de diretórios dentro do servidor que armazena um recurso.


**RECURSO**


Componente físico ou lógico disponível em um sistema computacional.


**URL – SINTAXE COMPLETA**


**PROTOCOLO://NOME-DE-USUÁRIO@IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO?QUERY#FRAGMENTO**


**HYPERTEXT TRANSFER PROTOCOL (HTTP)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros. Trata-se de um protocolo baseado em um modelo de requisição-resposta


entre um cliente (Navegador Web) e um servidor (Servidor Web): mensagens enviadas pelo cliente são chamadas


de solicitações ou requisições (Requests) e as mensagens enviadas pelo servidor são chamadas de respostas


(Responses).


**HYPERTEXT TRANSFER PROTOCOL SECURE (HTTPS)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros, porém com uma camada adicional de segurança entre o cliente e o servidor.


Possui recursos para criptografar a comunicação, protegendo a troca de dados contra interceptação e alteração.


Esse protocolo requer certificados digitais para autenticar a identidade do servidor e garante que os dados


transferidos sejam acessíveis apenas para o destinatário pretendido. Além disso, ele verifica se os dados enviados


não foram alterados ou corrompidos durante a transferência e confirma a identidade do site para o usuário.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


116


164



<!-- Página 117 -->

**113**


**FILE TRANSFER PROTOCOL (FTP)**


Protocolo da camada de aplicação baseado no modelo cliente/servidor utilizado para a transferência de arquivos


entre sistemas. Ele pode transferir uma variedade de tipos de dados (incluindo arquivos binários e de texto), além


de permitir upload e download de arquivos, além de suporte a comandos para manipulação de diretórios.


Ademais, requer autenticação (nome de usuário e senha) para acesso, embora possa ter acesso anônimo. O FTP


é amplamente utilizado para distribuição de arquivos, backup e transferência de dados entre sistemas.


**MODO DE**


**TRANSMISSÃO**


**DESCRIÇÃO**


**FLUXO CONTÍNUO**


**(STREAM)**


O arquivo é enviado, por um fluxo contínuo de bytes, ao TCP. Quando chega nesse


protocolo, ele separa os dados recebidos em porções com um tamanho apropriado para


o transporte – trata-se do modo-padrão.


**BLOCADO**


Os dados são entregues do FTP para o TCP em blocos. Nesse caso, cada bloco é


precedido por um cabeçalho de três bytes. O primeiro byte é chamado de descritor de


blocos; os dois seguintes deﬁnem o tamanho do bloco em bytes.


**COMPRIMIDO**


No caso de arquivos muito grandes, os dados podem ser comprimidos, antes de serem


**enviados, usando um algoritmo.**


**VOIP**


VoIP (Voice over Internet Protocol) é uma tecnologia que permite a transmissão de voz e comunicações multimídia


(como chamadas telefônicas, videotelefonia e sessões de conferência) através da Internet ou de outras redes


baseadas em protocolos IP. Essencialmente, o VoIP transforma sinais de voz em dados digitais que podem ser


enviados pela internet, como qualquer outro tipo de dado.


**VANTAGENS DO VOIP**


Permite fazer e receber ligações telefônicas tanto em uma rede local (LAN/Interna) quanto em uma rede pública


(WAN/Externa).


Permite fazer e receber ligações para telefones fixos ou telefones celulares da telefonia convencional ou da


telefonia digital por meio da utilização de um conjunto de dispositivos (adaptadores, gateways, etc).


Permite compartilhar o canal de comunicação de dados com outros serviços, podendo transmitir – além da voz –


vídeos, imagens, entre outros.


Permite uma instalação extremamente escalável, podendo expandir com facilidade sem a necessidade de novas


linhas dedicadas e aproveitando a infraestrutura de Redes IP16.


**DESVANTAGENS DO VOIP**


**Pode oscilar e perder a qualidade da ligação caso não esteja disponível uma conexão eficiente com a Internet.**


**Menos confiável que a telefonia convencional em relação a quedas de energia.**


**Podem ocorrer problemas de latência, atraso, interrupção e cortes na comunicação, além de perdas de dados.**


**Apresenta menor disponibilidade do canal de comunicação, uma vez que não possui um canal dedicado.**


**PARA MAIS DICAS: WWW.INSTAGRAM.COM/PROFESSORDIEGOCARVALHO**


16 Em geral, há duas alternativas: (1) substituir o telefone convencional por um telefone IP conectado por meio de um conector RJ-45; (2) ou utilizar


um ATA (Adaptador de Terminal Analógico), que converte um sinal analógico em um sinal digital e vice-versa.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


117


164



<!-- Página 118 -->

**114**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


118


164



<!-- Página 119 -->

**115**


## MAPA MENTAL


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


119


164



<!-- Página 120 -->

**116**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


120


164



<!-- Página 121 -->

**117**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


121


164



<!-- Página 122 -->

**118**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


122


164



<!-- Página 123 -->

**119**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


123


164



<!-- Página 124 -->

**120**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


124


164



<!-- Página 125 -->

**121**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


125


164



<!-- Página 126 -->

**122**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


126


164



<!-- Página 127 -->

**123**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


127


164



<!-- Página 128 -->

**124**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


128


164



<!-- Página 129 -->

**125**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


129


164



<!-- Página 130 -->

**126**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


130


164



<!-- Página 131 -->

**1**


**PROTOCOLOS DE COMUNICAÇÃO**


Protocolos são conjuntos de regras e convenções que especificam como os dispositivos em uma rede devem se


comunicar. Eles definem os formatos dos dados, a sequência de mensagens, a detecção e correção de erros, o


controle de acesso e muitos outros aspectos necessários para a comunicação eficaz entre computadores em uma


rede. Esses protocolos desempenham um papel fundamental na garantia de que diferentes dispositivos de rede,


com hardware e software diversos, possam se comunicar e trocar informações de maneira consistente.


Existe um renomado autor – chamado Andrew Tanenbaum – que afirma que “um protocolo é um acordo


entre as partes que se comunicam, estabelecendo como se dará a comunicação”. Outro grande autor –


chamado Behrouz Forouzan – declara que um “protocolo é um conjunto de regras que controlam a


**comunicação de dados”. Já esse que vos escreve – chamado Diego Carvalho – gosta de pensar em**


**protocolos simplesmente como um idioma.**


**(QUADRIX / CRM-TO – 2023) Um protocolo pode ser definido como um conjunto de regras e**


padrões que governa a comunicação entre os dispositivos em uma rede.


**_______________________**


**Comentários: em redes de computadores, um protocolo é um conjunto de regras, padrões e convenções que define como os**


dispositivos devem se comunicar, trocar dados e se comportar durante a comunicação (Correto).


**Imagine que você está em um país estrangeiro e deseja se comunicar com os habitantes locais.**


Considere que você não conhece o idioma deles, e eles não conhecem o seu idioma. Para se entenderem,


é necessário seguir regras específicas. Em uma rede de computadores, o idioma é como os dados são


representados e organizados para a comunicação. Isso inclui a estrutura e a gramática usadas para


transmitir informações de um dispositivo para outro.


**(FUNDEPES / CISSUL-MG – 2013) As regras e convenções usadas na comunicação das redes de**


computadores são conhecidas como:


a) conectores


b) idiomas


c) protocolos


d) tradutores


**_______________________**


**Comentários: (a) Errado. Conectores são componentes físicos; (b) Errado. Idiomas não são usados para reger comunicação em redes;**


(c) Correto. Protocolos são as regras formais da comunicação entre dispositivos; (d) Errado. Tradutores atuam em linguagens humanas


ou de programação, não em redes (Letra C).


Os protocolos de comunicação são como as regras que você segue para interagir com os habitantes


**locais. Eles definem como os dados são formatados, transmitidos e interpretados em uma rede. Cada**


**protocolo tem regras específicas, assim como diferentes idiomas têm suas próprias gramáticas e**


**vocabulários. Os dispositivos de rede, como computadores, roteadores e servidores, são como as**


pessoas que desejam se comunicar.


Eles precisam seguir as regras do protocolo para trocar informações com outros dispositivos na rede, da


mesma forma que você segue as regras do idioma local para se comunicar com os habitantes locais.


**Assim como você pode usar um intérprete ou um dicionário para traduzir seu idioma para o idioma**


**local, os dispositivos de rede usam software e hardware para traduzir os dados do formato em que**


**estão para o formato que os outros dispositivos entendem.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


131


164



<!-- Página 132 -->

**2**


Isso permite que diferentes dispositivos em uma rede se comuniquem, independentemente de suas


**diferenças de hardware ou software. Em resumo, os protocolos de comunicação são como os idiomas**


**que os dispositivos de rede usam para se entender. Eles definem as regras para a transmissão de dados**


e permitem que diferentes dispositivos em uma rede se comuniquem, assim como seguir as regras de


um idioma permite que você se comunique em um país estrangeiro.


**(ZAMBINI / PRODESP – 2010) Como são chamadas as regras da comunicação entre computadores**


em uma rede local?


a) Tipos.


b) Limites.


c) Postagem.


d) Pilha.


e) Protocolos.


**_______________________**


**Comentários: (a) Errado. "Tipos" não se refere a regras de comunicação; (b) Errado. "Limites" não descreve esse conceito; (c) Errado.**


"Postagem" não tem relação com redes de computadores; (d) Errado. "Pilha" pode se referir à pilha de protocolos, mas não é o nome


das regras individualmente; (e) Correto. Protocolos são exatamente as regras de comunicação entre computadores em redes (Letra E).


**Hoje em dia, existe um conjunto de protocolos padrão da internet chamado TCP/IP! Ele é a base da**


comunicação de redes na internet e fornece as regras e convenções que permitem que dispositivos em


redes diferentes se comuniquem entre si de maneira eficaz. Não importa se é um notebook, um tablet ou


um computador, também não importa se utiliza Linux ou Windows ou se possui arquitetura x86 ou x64.


Se estiver conectado à Internet, estará utilizando o TCP/IP!


**(IBGP / Prefeitura de Belo Horizonte-MG – 2015) Um _____________ define as regras que o**


remetente, o destinatário e todos os demais dispositivos devem seguir para que seja possível a


comunicação em uma rede de computadores. Assinale a alternativa que completa CORRETAMENTE


a lacuna.


a) Comutador.


b) Demodulador.


c) Protocolo.


d) Roteador.


**_______________________**


**Comentários: um protocolo define as regras que o remetente, o destinatário e todos os demais dispositivos devem seguir para que seja**


possível a comunicação em uma rede de computadores. Comutadores são dispositivos que encaminham dados, demoduladores são


responsáveis por converter sinais analógicos em digitais e roteadores são dispositivos que direcionam pacotes entre redes (Letra C).


tenham entendido e, qualquer coisa, perguntem no fórum!


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


132


164



<!-- Página 133 -->

**3**


## RESUMO


**CLASSIFICAÇÃO DE REDES: QUANTO À DIMENSÃO**


**TIPO**


**SIGLA**


**DESCRIÇÃO**


**DISTÂNCIA**


**PERSONAL**


**AREA**


**NETWORK**


**PAN**


Rede de computadores pessoal (celular,


tablet, notebook, entre outros).


De alguns centímetros a alguns


poucos metros.


**LOCAL**


**AREA**


**NETWORK**


**LAN**


Rede de computadores de lares, escritórios,


prédios, entre outros.


De algumas centenas de metros a


alguns quilômetros.


**METROPOLITAN**


**AREA**


**NETWORK**


**MAN**


Rede de computadores entre uma matriz e


filiais em uma cidade.


Cerca de algumas dezenas de


quilômetros.


**WIDE**


**AREA**


**NETWORK**


**WAN**


Rede de computadores entre cidades, países


ou até continentes.


De algumas dezenas a milhares


de quilômetros.


**INTERNET**


**INTERNET**


A Internet é basicamente um vasto conjunto de redes de computadores diferentes que utilizam um padrão


comum de comunicação e oferece um determinado conjunto de serviços.


**COMUTAÇÃO POR**


**CIRCUITOS**


**DESCRIÇÃO**


**CONEXÃO**


Estabelecida antes da transmissão de dados.


**EXCLUSIVIDADE**


Circuito dedicado durante toda a comunicação.


**EFICIÊNCIA**


Pode ser baixa, pois a linha fica ocupada mesmo em silêncio.


**LATÊNCIA**


Baixa, ideal para voz em tempo real.


**ROBUSTEZ**


Menos flexível, difícil de redirecionar em caso de falha.


**EXEMPLOS**


Ligações telefônicas tradicionais.


**COMUTAÇÃO POR**


**PACOTES**


**DESCRIÇÃO**


**DIVISÃO DE DADOS**


Dados são divididos em pacotes menores.


**ROTAS**


Cada pacote pode seguir um caminho diferente.


**EFICIÊNCIA**


Uso mais dinâmico dos recursos da rede.


**REORGANIZAÇÃO**


Pacotes são remontados na ordem correta no destino.


**ROBUSTEZ**


Se um caminho falhar, os pacotes são redirecionados.


**UTILIZAÇÃO**


Base das redes modernas (Internet, VPNs, etc).


**VANTAGENS DA COMUTAÇÃO POR PACOTES**


**DESVANTAGENS DA COMUTAÇÃO POR PACOTES**


**Maior eficiência no uso da rede**


Pode haver atraso (latência) na entrega dos pacotes


**Melhor tolerância a falhas e congestionamentos**


Pacotes podem chegar fora de ordem


**Reduz custos de transmissão**


Necessita de protocolos de controle para reorganizar


pacotes


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


133


164



<!-- Página 134 -->

**4**


Suporte para múltiplos tipos de comunicação


simultânea


Exige maior capacidade de processamento dos


dispositivos


**SERVIÇOS DA**


**INTERNET**


**DESCRIÇÃO**


**WORLD WIDE WEB**


**(WWW)**


Trata-se do serviço de visualização de páginas web organizadas em sites em que milhares


de pessoas possuem acesso instantâneo a uma vasta gama de informação online em


hipermídia que podem ser acessadas via navegador – é o serviço mais utilizado na


Internet. Em geral, esse serviço utiliza protocolos como HTTP e HTTPS.


**CORREIO**


**ELETRÔNICO**


Trata-se do serviço de composição, envio e recebimento de mensagens eletrônicas entre


partes de uma maneira análoga ao envio de cartas – é anterior à criação da Internet. Utiliza


tipicamente um modo assíncrono de comunicação que permite a troca de mensagens


dentro de uma organização. Esse serviço utiliza protocolos como POP3, IMAP e SMTP.


**ACESSO REMOTO**


Trata-se do serviço que permite aos usuários facilmente se conectarem com outros


computadores, mesmo que eles estejam em localidades distantes no mundo. Esse acesso


remoto pode ser feito de forma segura, com autenticação e criptografia de dados, se


necessário. Em geral, esse serviço utiliza protocolos como SSH, RDP, VNC.


**TRANSFERÊNCIA**


**DE ARQUIVOS**


Trata-se do serviço de tornar arquivos disponíveis para outros usuários por meio de


downloads e uploads. Um arquivo de computador pode ser compartilhado ou transferido


com diversas pessoas através da Internet, permitindo o acesso remoto aos usuários. Em


geral, esse serviço utiliza protocolos como FTP e P2P.


**COMPONENTES**


**DA WEB**


**DESCRIÇÃO**


**HIPERTEXTO**


A Web é baseada em documentos que contêm links (hiperlinks) para outros documentos


relacionados. Isso permite que os usuários naveguem de uma página para outra,


seguindo os links.


**URL**


Cada documento ou recurso na Web é identificado por um URL exclusivo, que é um


**endereço usado para acessar o recurso em um navegador.**


**NAVEGADORES DA**


**WEB**


São aplicativos que permitem aos usuários visualizar e interagir com documentos da


Web. Exemplos populares de navegadores incluem o Google Chrome, Mozilla Firefox,


Microsoft Edge e Safari.


**PROTOCOLOS DE**


**COMUNICAÇÃO**


A Web utiliza protocolos de comunicação, como HTTP (Hypertext Transfer Protocol) e


**HTTPS (HTTP Secure), para transferir dados entre navegadores e servidores web.**


**SERVIDORES WEB**


São computadores que hospedam documentos e recursos da Web. Eles respondem às


**solicitações dos navegadores e fornecem os conteúdos solicitados.**


**PÁGINAS DA WEB**


São documentos criados usando linguagens de marcação, como HTML (Hypertext


Markup Language). As páginas da web podem conter texto, imagens, links e outros


elementos interativos.


**MOTORES DE**


**BUSCA**


São ferramentas que ajudam os usuários a encontrar informações na Web, indexando e


**classificando páginas da web com base em palavras-chave.**


**GERAÇÕES DA WEB**


**WEB 1.0**


**WEB 2.0**


**WEB 3.0**


**INTERATIVIDADE**


**Baixa**


**Alta**


**Muito Alta**


**CONTEÚDO**


Estático e somente leitura


Dinâmico, com feedback


do usuário


**Inteligente, com semântica**


**USUÁRIOS**


**Consumidores passivos**


**Produtores de conteúdos**


**Participantes ativos**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


134


164


==3d76e4==



<!-- Página 135 -->

**5**


**SOCIALIZAÇÃO**


Ausente


Integração de redes


**sociais**


Integração com IA e


Internet das Coisas


**EXPERIÊNCIA DO**


**USUÁRIO**


Limitada


Melhorada e


personalizada


**Altamente personalizada**


**TECNOLOGIA**


HTML


AJAX, APIs e RSS


IA e Aprendizado de


Máquina


**EXEMPLOS**


Sites estáticos de início da


web


Redes sociais, blogs e


wikis


**Assistentes virtuais**


**PRINCIPAIS**


**APLICAÇÕES**


Sites informativos e


institucionais


Redes sociais e


colaboração online


Assistentes virtuais e


Internet das Coisas


**DEEP WEB E DARK WEB**


**CARACTERÍSTICAS**


**SURFACE WEB**


**DEEP WEB**


**DARK WEB**


**ACESSIBILIDADE**


Acessível por mecanismos


de busca e navegadores


**comuns.**


Requer credenciais


específicas ou URLs


**exclusivas.**


Acessível apenas por redes


**criptografadas, como o Tor.**


**CONTEÚDO**


**COMUM**


Contém informações e sites


**disponíveis publicamente.**


Inclui conteúdo não


indexado por mecanismos


de busca, como bancos de


dados privados.


Contém conteúdo obscuro


**e frequentemente ilegal.**


**ANONIMATO**


Não oferece anonimato


**especial para usuários.**


Pode exigir credenciais de


login, mas não enfatiza o


**anonimato.**


Valoriza altos níveis de


**anonimato e segurança.**


**CONTEÚDO**


**COMERCIAL**


Amplamente usado para


negócios, educação,


entretenimento e


informações públicas.


Inclui recursos protegidos


por senha, como e-mails,


serviços bancários online e


redes corporativas.


Muitas vezes associada a


atividades ilegais e


**conteúdo obscuro.**


**EXEMPLOS**


Sites de notícias, blogs,


redes sociais, sites de


**compras online.**


E-mails privados, intranets


corporativas, bancos de


**dados de bibliotecas.**


Sites de venda de drogas,


mercados negros, fóruns de


**hackers.**


**INTERNET DAS COISAS**


**INTERNET DAS COISAS**


Trata-se de uma revolução tecnológica que se refere à conexão de dispositivos físicos e objetos do mundo real à


internet. Esses dispositivos, também chamados de "coisas" na IoT, são integrados com sensores, software e outras


tecnologias para coletar e trocar dados com outros dispositivos e sistemas pela internet.


**COMPONENTES**


**DE IOT**


**DESCRIÇÃO**


**DISPOSITIVOS**


São os elementos físicos que compõem a IoT, como sensores, atuadores e outros


dispositivos


conectados,


como


câmeras,


medidores


inteligentes,


veículos


e


eletrodomésticos. Eles coletam dados do mundo real e podem executar ações com base


nesses dados.


**TECNOLOGIAS DE**


**COMUNICAÇÃO**


São os meios pelos quais os dispositivos IoT se comunicam entre si e com a nuvem. Isso


pode incluir Wi-Fi, Bluetooth, 3G/4G/5G, Zigbee, LoRa, entre outros. As redes de


comunicação são responsáveis pela transferência de dados dos dispositivos para a nuvem


e vice-versa.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


135


164



<!-- Página 136 -->

**6**


**SENSORES E**


**ATUADORES**


Os sensores coletam informações do ambiente, como temperatura, umidade, localização,


movimento e muito mais. Os atuadores são responsáveis por tomar ações, como ligar ou


**desligar um dispositivo. Eles são os olhos e as mãos da IoT.**


**NUVEM (CLOUD)**


A nuvem é onde os dados coletados pelos dispositivos IoT são processados, armazenados


e disponibilizados para acesso. Plataformas de nuvem fornecem recursos de computação,


armazenamento e análise de dados em grande escala, tornando possível o


processamento de grandes volumes de informações.


**TECNOLOGIAS DE**


**IOT**


**DESCRIÇÃO**


**WI-FI**


**(802.11)**


Trata-se de uma das tecnologias de comunicação sem fio mais amplamente utilizadas e


oferece alta largura de banda. É adequado para dispositivos que têm acesso a redes locais


de alta velocidade e energia suficiente.


**BLUETOOTH**


**(802.15)**


Trata-se de uma tecnologia de comunicação sem fio de curto alcance, adequada para


dispositivos pessoais, como fones de ouvido sem fio e dispositivos vestíveis. O Bluetooth


Low Energy (BLE) é uma variante de baixo consumo de energia.


**ZIGBEE**


Trata-se de um padrão de comunicação sem fio de baixa potência projetado para redes


**de sensores e dispositivos IoT em ambientes domésticos e industriais.**


**VANTAGENS DO IOT**


**DESVANTAGENS DO IOT**


Varejistas podem fornecer bônus de fidelidade para


clientes preferenciais.


A dependência de compras online pode custar


empregos.


As cidades podem avaliar as necessidades futuras de


transporte.


Os varejistas podem saber tudo o que você está


comprando.


Indivíduos podem reduzir os custos de energia e dos


sistemas de aquecimento residenciais.


**Os indivíduos podem receber mais e-mails de spam.**


Fabricantes podem reduzir a inatividade prevendo as


necessidades de manutenção dos equipamentos.


**Uma falha da rede pode ser catastrófica.**


**Os governos podem monitorar o ambiente.**


As empresas que criam dispositivos vestíveis têm


muitas informações pessoais sobre os usuários.


**TECNOLOGIAS DE ACESSO**


**TECNOLOGIAS DE ACESSO À INTERNET**


Referem-se aos métodos e infraestruturas utilizados para conectar dispositivos, como computadores,


smartphones e outros equipamentos, à Internet. Essas tecnologias permitem que os dispositivos acessem os


serviços e recursos disponíveis na World Wide Web e em outros serviços online. Existem várias tecnologias de


acesso à Internet (Ex: Dial-Up, ADSL, HFC, Fibra Óptica, PLC, Rádio, Satélite e Telefonia Móvel), e a escolha


depende das necessidades e da disponibilidade em uma determinada região.


**NÍVEIS DE ISP**


**DESCRIÇÃO**


**ISP NÍVEL 1**


São os provedores de backbone mundial. Não precisam comprar trânsito IP de ninguém.


Se conectam diretamente entre si (acordos de peering). Apresentam características como:


cobertura global; alta capacidade de infraestrutura própria; e conectam redes sem custo


de trânsito (peering). ISP Nível 1 são como aviões de grande porte que fazem voos


internacionais e controlam as principais rotas aéreas globais (Exemplos: AT&T,


CenturyLink (Lumen), NTT, Telia)


**ISP NÍVEL 2**


Compram acesso de ISPs Nível 1 e fazem peering com outros ISPs Nível 2. Atendem a


grandes regiões, países ou continentes. Apresentam características como: têm alguma


infraestrutura; dependem parcialmente de Nível 1; buscam acordos de peering para


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


136


164



<!-- Página 137 -->

**7**


reduzir custos. ISP Nível 2 são como companhias nacionais que compram o direito de usar


parte dessas rotas para conectar cidades e países (Exemplos: Embratel, Vivo, TIM, Claro)


**ISP NÍVEL 3**


São provedores locais ou regionais. Compram completamente o acesso à Internet de ISPs


Nível 2 ou Nível 1. Apresentam características como: pouco ou nenhuma infraestrutura


própria; conexão limitada a clientes locais; dependem totalmente de ISPs superiores. ISP


Nível 3 são como empresas de transporte local, que compram serviços das grandes


companhias para levar passageiros até bairros e pequenas localidades (Exemplos:


provedores de bairro, pequenos provedores locais).


**TECNOLOGIAS DE**


**ACESSO**


**DESCRIÇÃO**


**DIAL-UP**


Uma tecnologia de acesso discado à internet que utiliza a linha telefônica tradicional. É


lenta e está em desuso na maioria das áreas.


**ADSL**


Uma tecnologia de acesso de banda larga que utiliza a linha telefônica para fornecer


velocidades mais rápidas do que o dial-up.


**HFC**


Uma tecnologia que combina fibra óptica e cabos coaxiais para fornecer serviços de


internet de alta velocidade e TV a cabo.


**FTTH**


Uma tecnologia de alta velocidade que utiliza cabos de fibra óptica para transmitir dados


em alta velocidade por meio de pulsos de luz até o usuário final.


**PLC**


Utiliza a rede elétrica para transmitir dados, tornando a fiação elétrica existente uma rede


de comunicação.


**RÁDIO**


Utiliza ondas de rádio para transmitir dados. Pode incluir tecnologias como Wi-Fi e redes


celulares.


**SATÉLITE**


Acesso à internet via satélite – os dados são enviados e recebidos por meio de satélites


em órbita terrestre.


**TELEFONIA**


**MÓVEL**


Acesso à internet usando redes móveis (3G, 4G, 5G), permitindo a conexão em


movimento a partir de dispositivos móveis.


**PROTOCOLOS DE COMUNICAÇÃO**


Protocolos são conjuntos de regras e convenções que especificam como os dispositivos em uma rede devem se


comunicar. Eles definem os formatos dos dados, a sequência de mensagens, a detecção e correção de erros, o


controle de acesso e muitos outros aspectos necessários para a comunicação eficaz entre computadores em uma


rede. Esses protocolos desempenham um papel fundamental na garantia de que diferentes dispositivos de rede,


com hardware e software diversos, possam se comunicar e trocar informações de maneira consistente.


**MODELO OSI/ISO**


O Modelo OSI/ISO (Open Systems Interconnection / International Organization for Standardization) é um modelo


de referência utilizado para entender como os protocolos de rede funcionam e interagem. Ele divide as funções


de comunicação em uma rede de computadores em sete camadas, cada uma com um propósito específico. Essas


camadas são organizadas hierarquicamente e servem como um guia para o desenvolvimento e a compreensão


de protocolos de comunicação em redes.


**#**


**CAMADA**


**DESCRIÇÃO**


**PROTOCOLOS**


# 7


**APLICAÇÃO**


Camada responsável por habilitar o usuário, seja ele


humano ou software, a estabelecer a comunicação entre


aplicações e a acessar a rede.


HTTP, SMTP, FTP,


SSH, TELNET, SNMP,


POP3, IMAP, DNS.


# 6


**APRESENTAÇÃO**


Camada responsável por definir o formato para troca de


**dados entre computadores, como se fosse um tradutor.**


AFP, ICA, LPP, NCP,


NDR, TOX, XDR,


PAD.


# 5


**SESSÃO**


Camada responsável por permitir que duas ou mais


aplicações em computadores diferentes possam abrir, usar


e fechar uma conexão, chamada sessão.


**NETBIOS.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


137


164



<!-- Página 138 -->

**8**


# 4


**TRANSPORTE**


Camada responsável por organizar dados em segmentos e


que eles cheguem ao destino livre de erros (sem perdas,


sem duplicações e na ordem correta).


**TCP, UDP, NETBEUI.**


# 3


**REDE**


Camada responsável pelo endereçamento, roteamento e


entrega de pacotes individuais de dados desde sua origem


até o seu destino, provavelmente através de várias redes.


IP, ICMP, ARP RARP,


**NAT.**


# 2


**ENLACE**


Camada responsável por organizar os dados em frames (ou


quadros) e por estabelecer uma conexão nó-a-nó entre dois


dispositivos físicos que compartilham o mesmo meio físico.


Ethernet, Token


Ring, Bluetooth, Wi-


Fi.


# 1


**FÍSICA**


Camada responsável por definir as especificações elétricas


**e físicas da conexão de dados.**


**USB, DSL.**


**MNEMÔNICO DAS CAMADAS1**


# F


# E


# R


# T


# S


# A


# A


**FÍSICA**


**ENLACE**


**REDE**


**TRANSPORTE**


**SESSÃO**


**APRESENTAÇÃO APLICAÇÃO**


**FLAMENGO**


**ENSACOU NA**


**REDE**


**TRÊS**


**SAPECADAS NO**


**ATLÉTICO E**


**AVAÍ**


**ARQUITETURA TCP/IP**


A arquitetura TCP/IP (Transmission Control Protocol / Internet Protocol) é um conjunto de protocolos de


comunicação que são amplamente utilizados na internet e em redes locais. Ela fornece um conjunto de regras e


especificações que permitem que diferentes dispositivos se comuniquem em redes de computadores,


independentemente do fabricante ou sistema operacional.


**INTERNET PROTOCOL (IP)**


O IP é a base da comunicação na Internet, sendo responsável por rotear pacotes de dados de origem para destino


em uma rede. Cada dispositivo conectado à Internet recebe um endereço IP exclusivo, que é usado para


identificar e encaminhar dados para o destinatário correto. Quando um dispositivo deseja enviar dados para


outro, ele divide os dados em pacotes. Cada pacote contém informações sobre o remetente, destinatário, dados


reais e outros metadados – esses pacotes são então enviados pela rede. O roteamento é o processo pelo qual os


pacotes são direcionados do remetente para o destinatário através de vários dispositivos intermediários, como


roteadores.


1 Se vocês quiserem, podem memorizar na ordem inversa das camadas também: Aplicação > Apresentação > Sessão > Transporte > Rede > Enlace


> Física – Mnemônico: Até A Sua Tia Ri Enquanto Fofoca


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


138


164



<!-- Página 139 -->

**9**


**CARACTERÍSTICAS**


**DO IP**


**DESCRIÇÃO**


**SEM**


**CONFIRMAÇÃO**


**DE ENTREGA**


IP não possui um mecanismo integrado para confirmar se um pacote de dados chegou ao


**destino. Após enviar um pacote, não há garantia de que ele será recebido com sucesso.**


**SEM CONTROLE**


**DE FLUXO**


IP não gerencia o controle de fluxo, o que significa que não ajusta automaticamente a taxa


de transmissão de dados com base na capacidade da rede ou na capacidade de


processamento do destinatário. Isso pode levar a congestionamentos e perda de pacotes.


**SEM**


**REORDENAÇÃO**


**DE PACOTES**


IP não reordena automaticamente pacotes fora de ordem. Se os pacotes forem recebidos


fora de sequência, cabe às camadas superiores, como o protocolo de transporte (como


TCP), lidar com a reordenação.


**SEM GARANTIA DE**


**INTEGRIDADE**


IP não verifica a integridade dos dados dentro dos pacotes. Se houver corrupção nos


**dados durante a transmissão, o IP não detectará ou corrigirá automaticamente.**


**CARACTERÍSTICA**


**IPV4**


**IPV6**


**TAMANHO DO**


**ENDEREÇO**


32 bits


128 bits


**FORMATO DO**


**ENDEREÇO**


Decimal, dividido em 4 blocos (ex:


192.168.0.1)


Hexadecimal, dividido em 8 blocos (ex:


2001:0db8::1)


**ENDEREÇOS**


**POSSÍVEIS**


Aproximadamente 4,3 bilhões


Aproximadamente 340 undecilhões (2¹²⁸)


**NOTAÇÃO**


Decimal separado por pontos


Hexadecimal separado por dois-pontos


**CONFIGURAÇÃO DE**


**ENDEREÇO**


Manual ou via DHCP


Auto-configuração (stateless) ou DHCPv6


**SEGURANÇA**


**EMBUTIDA**


Não obrigatória (opcional com IPsec)


Segurança nativa com IPsec integrada


**TRANSMISSION CONTROL PROTOCOL (TCP)**


Protocolo da camada de transporte, considerado confiável e orientado à conexão. Ele utiliza portas para


estabelecer conexões, utiliza controle de fluxo para evitar congestionamento na rede, permite a transferência de


dados bidirecional e confirma o recebimento de pacotes, retransmitindo os que não são confirmados. Além disso,


ele garante que os pacotes cheguem na ordem correta e utiliza a soma de verificação para detectar erros nos


dados recebidos. O TCP é amplamente utilizado em aplicações que requerem entrega garantida de dados, como


navegadores web e e-mail.


**USER DATAGRAM PROTOCOL (UDP)**


Protocolo da camada de transporte, considerado sem conexão e utiliza portas para comunicação de forma


similar ao TCP. Ele não possui controle de fluxo e permite a transferência de dados rápida, mas sem garantias


de entrega, ordem ou integridade. Esse protocolo é considerado não confiável porque não é capaz de


confirmar o recebimento de pacotes e não retransmite os pacotes perdidos. Ele também não reordena pacotes


e realiza apenas verificações básicas de erros nos dados recebidos (mas não os corrige). Por fim, ele não requer


estabelecimento de conexão antes da transferência de dados, sendo ideal para aplicações que requerem


transmissão rápida, como streaming de vídeo e jogos online.


**TCP**


**UDP**


É comparativamente mais lento que o UDP


É comparativamente mais rápido que o TCP


Entregas confiáveis


Entregas não confiáveis (melhor esforço)


Orientado à conexão


Não orientado à conexão


Dados perdidos são retransmitidos


Dados perdidos não são retransmitidos.


Realiza controle de fluxo e congestionamento Não realiza controle de fluxo e congestionamento


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


139


164



<!-- Página 140 -->

**10**


Tolera atrasos, mas não tolera perdas


Tolera perdas, mas não tolera atrasos


Envia dados em unicast


Envia dados em unicast, multicast ou broadcast


Oferece conexão ponto a ponto


Oferece conexão ponto a ponto ou ponto-multiponto


Bastante utilizada em e-mail, navegação, etc.


Bastante utilizada em VoIP, streaming, etc.


**CLIENTE DE E-**


**MAIL**


Trata-se de uma aplicação instalada em uma máquina local que permite enviar/receber e-


mails (Ex: Mozilla Thunderbird, Microsoft Outlook, etc);


**SERVIDOR DE E-**


**MAIL**


Trata-se de uma máquina especializada que recebe e-mails de um cliente de e-mail ou de


um webmail, e os envia para o servidor de e-mail de destino;


**PROVEDOR DE E-**


**MAIL**


Trata-se de uma empresa ou serviço que hospeda e disponibiliza serviços de e-mail para


outras empresas ou usuários finais (Ex: Gmail, Outlook, Yahoo, Uol, etc);


**WEBMAIL**


Trata-se de uma aplicação hospedada em um servidor remoto que permite enviar/receber


e-mails (Ex: Outlook.com, Gmail.com, Yahoo.com, Uol.com, etc).


**PROTOCOLOS**


**DE E-MAIL**


**DESCRIÇÃO**


**SMTP**


Protocolo utilizado basicamente para enviar e-mails. Ele transfere mensagens de e-mail de um


cliente para um servidor ou entre servidores. Funciona bem para a entrega de mensagens, mas


**não para recuperá-las.**


**POP**


Protocolo projetado para recuperar e-mails de um servidor. Quando você o utiliza, os e-mails


são baixados para o seu dispositivo e geralmente são excluídos do servidor. Isso é útil para


acessar e-mails offline, mas pode ser limitante se você usar vários dispositivos, pois as


mensagens estão disponíveis apenas no dispositivo onde foram baixadas inicialmente.


**IMAP**


Também usado para recuperar e-mails de um servidor, mas – diferentemente do anterior – ele


mantém as mensagens no servidor. Isso permite que você acesse seus e-mails de vários


dispositivos, mantendo tudo sincronizado. As mudanças feitas em um dispositivo (como ler ou


excluir uma mensagem) são refletidas em todos os outros dispositivos.


# SMTP


# POP3


# IMAP


**ENVIAR**


**RECEBER E COPIAR**


**RECEBER E ACESSAR**


**SIMPLE MAIL TRANSFER PROTOCOL (SMTP)**


Protocolo da camada de aplicação responsável pelo envio de e-mails de um cliente para um servidor ou entre


servidores de e-mail. Ele é bastante utilizado por clientes de e-mail e servidores de e-mail para a transmissão de


mensagens de correio eletrônico, funcionando por meio de uma arquitetura cliente/servidor. Além disso, é


interoperável com outros protocolos de e-mail (Ex: POP3 e IMAP) para uma funcionalidade de e-mail completa.


# S


# M


# T


# P


**SUA**


**MENSAGEM**


**TÁ**


**PARTINDO**


**POST OFFICE PROTOCOL (POP)**


Protocolo da camada de aplicação responsável por recuperar e-mails de um servidor de e-mail. Em regra, ele


baixa os e-mails do servidor para o cliente local e os deleta do servidor, mas há outros modos de funcionamento.


O POP3 suporta criptografia via SSL/TLS e autenticação através de usuário/senha, além de permitir a leitura de e-


mails offline e controle limitado sobre as mensagens no servidor. Por outro lado, ele não sincroniza o estado da


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


140


164



<!-- Página 141 -->

**11**


mensagem entre múltiplos dispositivos (lido/não lido, marcado/não marcado). Ele é menos flexível que IMAP,


sendo ideal para usuários que acessam e-mail de um único dispositivo.


**INTERNET MESSAGE ACCESS PROTOCOL (IMAP)**


Protocolo da camada de aplicação responsável pelo acesso, gerenciamento e sincronização de e-mails


armazenados em um servidor de e-mail. Ele permite ao usuário visualizar e manipular mensagens diretamente


no servidor, além de sincronizar o estado das mensagens (lido/não lido, marcado/não marcado) entre múltiplos


dispositivos. Ele suporta criptografia via SSL/TLS e autenticação através de usuário e senha. Esse protocolo é mais


flexível que o POP3, sendo ideal para usuários que acessam e-mail de múltiplos dispositivos. As mensagens


geralmente permanecem no servidor, permitindo acesso a partir de qualquer dispositivo.


**POP3**


**IMAP**


Post Office Protocol (Version 3)


Internet Message Access Protocol


Não recomendado para múltiplos dispositivos


Recomendado para acesso em múltiplos dispositivos


Não permite criar e organizar pastas no servidor


Permite criar e organizar pastas no servidor


Não permite verificar o cabeçalho antes de baixá-lo


Permite verificar o cabeçalho antes de baixá-lo


Modificações em dispositivo não refletidas em outros


Modificações em um dispositivo refletidas em outros


Não permite baixar parcialmente um e-mail


Permite baixar parcialmente um e-mail


Por padrão, mensagens de e-mail são lidas offline


Por padrão, mensagens de e-mail são lidas online


Não permite múltiplas caixas postais


Permite múltiplas caixas postais


Porta 110


Porta 143


**WEBMAIL**


Um webmail é um serviço de e-mail que pode ser acessado e usado através de um navegador da web, em vez


de um cliente de e-mail dedicado. Ele funciona como uma interface baseada na web para enviar, receber e


gerenciar mensagens de e-mail (Ex: Gmail, Yahoo, Outlook, Hotmail, etc).


**CARACTERÍSTICAS**


**DE WEBMAIL**


**DESCRIÇÃO**


**ACESSIBILIDADE**


Webmails podem ser acessados de qualquer dispositivo com uma conexão à internet e


**um navegador web, oferecendo grande conveniência e mobilidade.**


**NÃO QUERER**


**INSTALAÇÃO DE**


**SOFTWARE**


Ao contrário dos clientes de e-mail que requerem instalação, como Microsoft Outlook


**ou Mozilla Thunderbird, o webmail opera inteiramente no navegador.**


**ARMAZENAMENTO**


**NA NUVEM**


As mensagens de e-mail são armazenadas no servidor do provedor de e-mail, não no


**dispositivo local. Isso facilita o acesso a e-mails de diferentes dispositivos.**


**INTERFACE DO**


**USUÁRIO**


Webmails geralmente têm interfaces de usuário ricas, semelhantes a aplicações


**desktop, com recursos como arrastar e soltar, pastas, e ferramentas de busca avançada.**


**SEGURANÇA E**


**MANUTENÇÃO**


A segurança e a atualização de software são gerenciadas pelo provedor do serviço,


**reduzindo a necessidade de manutenção por parte do usuário.**


**INTEGRAÇÃO COM**


**OUTROS SERVIÇOS**


Muitos webmails são integrados com outros serviços online, como calendários,


**gerenciamento de contatos, armazenamento em nuvem e aplicações de escritório.**


**DYNAMIC HOST CONFIGURATION PROTOCOL (DHCP)**


Protocolo da camada de aplicação responsável por atribuir automaticamente endereços IP e outras


configurações de rede a dispositivos em uma rede. Ele funciona com um modelo cliente-servidor em que o


Servidor DHCP atribui IPs dinamicamente aos clientes da rede e suporta alocação dinâmica, alocação automática


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


141


164



<!-- Página 142 -->

**12**


e alocação estática de endereços IP. O DHCP simplifica o gerenciamento de endereços IP (especialmente em


redes grandes), sendo amplamente utilizado em redes domésticas, corporativas e públicas para simplificar a


configuração de rede.


**DOMAIN NAME SYSTEM (DNS)**


Protocolo da camada de aplicação responsável por traduzir (também chamado de resolver) nomes de domínio


legíveis por humanos para Endereços IP. Ele funciona em um modelo de consulta e resposta, sendo estruturado


de maneira hierárquica com vários níveis de Servidores DNS. Esse protocolo armazena as respostas recentes para


reduzir o tempo de resposta e o tráfego na rede, incluindo extensões de segurança para proteger contra ataques.


O DNS é essencial para a navegação na internet, permitindo o uso de URLs em vez de endereços IP numéricos.


# D


# N


# S


## DÁ


## NOME AO


## SITE


**DNS (DOMAIN NAME SYSTEM)**


**URL**


**IP**


www.google.com


216.58.211.14


**URL - SINTAXE ABSTRATA**


### PROTOCOLO://IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO


**COMPONENTES**


**DESCRIÇÃO**


**PROTOCOLO**


Também chamado de esquema, trata-se do protocolo utilizado para acessar um recurso.


**IP**


Número de IP do Servidor (Host) que hospeda um recurso.


**DOMÍNIO**


Nome do Domínio do Servidor (Host) que hospeda um recurso.


**PORTA**


Ponto lógico que permite criar uma conexão em um processo.


**CAMINHO**


Estrutura de diretórios dentro do servidor que armazena um recurso.


**RECURSO**


Componente físico ou lógico disponível em um sistema computacional.


**URL – SINTAXE COMPLETA**


**PROTOCOLO://NOME-DE-USUÁRIO@IP-OU-DOMÍNIO:PORTA/CAMINHO/RECURSO?QUERY#FRAGMENTO**


**HYPERTEXT TRANSFER PROTOCOL (HTTP)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros. Trata-se de um protocolo baseado em um modelo de requisição-resposta


entre um cliente (Navegador Web) e um servidor (Servidor Web): mensagens enviadas pelo cliente são chamadas


de solicitações ou requisições (Requests) e as mensagens enviadas pelo servidor são chamadas de respostas


(Responses).


**HYPERTEXT TRANSFER PROTOCOL SECURE (HTTPS)**


Protocolo da camada de aplicação utilizado para carregar páginas da web, enviar formulários, realizar transações


online, obter recursos, entre outros, porém com uma camada adicional de segurança entre o cliente e o servidor.


Possui recursos para criptografar a comunicação, protegendo a troca de dados contra interceptação e alteração.


Esse protocolo requer certificados digitais para autenticar a identidade do servidor e garante que os dados


transferidos sejam acessíveis apenas para o destinatário pretendido. Além disso, ele verifica se os dados enviados


não foram alterados ou corrompidos durante a transferência e confirma a identidade do site para o usuário.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


142


164



<!-- Página 143 -->

**13**


**FILE TRANSFER PROTOCOL (FTP)**


Protocolo da camada de aplicação baseado no modelo cliente/servidor utilizado para a transferência de arquivos


entre sistemas. Ele pode transferir uma variedade de tipos de dados (incluindo arquivos binários e de texto), além


de permitir upload e download de arquivos, além de suporte a comandos para manipulação de diretórios.


Ademais, requer autenticação (nome de usuário e senha) para acesso, embora possa ter acesso anônimo. O FTP


é amplamente utilizado para distribuição de arquivos, backup e transferência de dados entre sistemas.


**MODO DE**


**TRANSMISSÃO**


**DESCRIÇÃO**


**FLUXO CONTÍNUO**


**(STREAM)**


O arquivo é enviado, por um fluxo contínuo de bytes, ao TCP. Quando chega nesse


protocolo, ele separa os dados recebidos em porções com um tamanho apropriado para


o transporte – trata-se do modo-padrão.


**BLOCADO**


Os dados são entregues do FTP para o TCP em blocos. Nesse caso, cada bloco é


precedido por um cabeçalho de três bytes. O primeiro byte é chamado de descritor de


blocos; os dois seguintes deﬁnem o tamanho do bloco em bytes.


**COMPRIMIDO**


No caso de arquivos muito grandes, os dados podem ser comprimidos, antes de serem


**enviados, usando um algoritmo.**


**VOIP**


VoIP (Voice over Internet Protocol) é uma tecnologia que permite a transmissão de voz e comunicações multimídia


(como chamadas telefônicas, videotelefonia e sessões de conferência) através da Internet ou de outras redes


baseadas em protocolos IP. Essencialmente, o VoIP transforma sinais de voz em dados digitais que podem ser


enviados pela internet, como qualquer outro tipo de dado.


**VANTAGENS DO VOIP**


Permite fazer e receber ligações telefônicas tanto em uma rede local (LAN/Interna) quanto em uma rede pública


(WAN/Externa).


Permite fazer e receber ligações para telefones fixos ou telefones celulares da telefonia convencional ou da


telefonia digital por meio da utilização de um conjunto de dispositivos (adaptadores, gateways, etc).


Permite compartilhar o canal de comunicação de dados com outros serviços, podendo transmitir – além da voz –


vídeos, imagens, entre outros.


Permite uma instalação extremamente escalável, podendo expandir com facilidade sem a necessidade de novas


linhas dedicadas e aproveitando a infraestrutura de Redes IP2.


**DESVANTAGENS DO VOIP**


**Pode oscilar e perder a qualidade da ligação caso não esteja disponível uma conexão eficiente com a Internet.**


**Menos confiável que a telefonia convencional em relação a quedas de energia.**


**Podem ocorrer problemas de latência, atraso, interrupção e cortes na comunicação, além de perdas de dados.**


**Apresenta menor disponibilidade do canal de comunicação, uma vez que não possui um canal dedicado.**


**PARA MAIS DICAS: WWW.INSTAGRAM.COM/PROFESSORDIEGOCARVALHO**


2 Em geral, há duas alternativas: (1) substituir o telefone convencional por um telefone IP conectado por meio de um conector RJ-45; (2) ou utilizar


um ATA (Adaptador de Terminal Analógico), que converte um sinal analógico em um sinal digital e vice-versa.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


143


164



<!-- Página 144 -->

**14**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


144


164



<!-- Página 145 -->

## QUESTÕES COMENTADAS – CESPE


**1. (CESPE / ANTT – 2024) N, hacker mundialmente conhecido por sua atuação na Deep Web e na**


Dark Web e por cometer, sem deixar vestígios, crimes virtuais e atentar contra a cibersegurança


de diversos órgãos públicos em todo o mundo, acessou um programa computacional de


determinado ente federativo brasileiro que tem por objeto o estudo jurimétrico de infrações e


acidentes trânsito e obteve os dados de inúmeros condutores. De posse desses dados, acessou


os softwares dos veículos identificados em tal programa como detentores de tecnologia de


condução semiautônoma e os fraudou, com o intuito de gerar acidentes de trânsito. N também


instalou, no programa computacional, uma ferramenta de inteligência artificial que se vale de


algoritmos para automaticamente gerar uma série de notificações de infração de trânsito a


inúmeros condutores.


Deep Web e Dark Web são expressões sinônimas utilizadas para descrever uma parte da Internet


que, em contraposição à chamada Surface Web, é acessada para a realização de atividades


ilegais.


**Comentários:**


Deep Web e Dark Web não são expressões sinônimas. A Deep Web inclui conteúdos não indexados


por motores de busca, como e-mails e bancos de dados, a maioria legítimos. Já a Dark Web é um


subconjunto da Deep Web, acessado por navegadores específicos, que pode abrigar atividades


ilegais, mas não exclusivamente.


**Gabarito: Errado**


**2. (CESPE / PG-DF – 2021) Uma rede formada por dispositivos bluetooth é exemplo de PAN**


(Personal Area Network).


**Comentários:**


Uma rede formada por dispositivos Bluetooth é, de fato, um exemplo de PAN. Essas são redes de


curto alcance projetadas para conectar dispositivos pessoais, como smartphones, tablets, laptops,


fones de ouvido Bluetooth e outros dispositivos portáteis em um alcance próximo.


**Gabarito: Correto**


**3. CESPE / PC-AL – 2021) Rede metropolitana (MAN) é aquela que abrange uma grande área**


geográfica – com frequência um país ou continente – e contém um conjunto de máquinas cuja


finalidade é executar os programas (ou seja, as aplicações) do usuário.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


145


164



<!-- Página 146 -->

A rede metropolitana abrange a área de uma metrópole, logo não é da proporção de um país ou


continente – essa seria uma WAN (Wide Area Network).


**Gabarito: Errado**


**4. (CESPE / Polícia Federal – 2021) Uma LAN (local área network) fornece conectividade em tempo**


integral para os serviços de conexão da Internet.


**Comentários:**


Uma LAN (Local Area Network) é uma rede de computadores que permite a comunicação entre


dispositivos dentro de uma área geográfica limitada, como uma casa, escola, laboratório ou edifício


de escritórios. Embora uma LAN possa fornecer conectividade para acessar serviços de internet,


não é correto afirmar que sua função é fornecer conectividade em tempo integral para os serviços


de conexão da Internet. Uma LAN é projetada para redes locais e não depende de conectividade


com a Internet para operar, embora muitas LANs estejam conectadas à Internet para proporcionar


acesso aos seus usuários.


**Gabarito: Errado**


**5. (CESPE / MPC/PA – 2019) Considere que quatro empresas distintas, localizadas em países e**


continentes diferentes, tenham de acessar e compartilhar dados entre si. Essa demanda pode


ser atendida mediante a elaboração de projeto em que se conste a implementação de uma rede:


a) VoIP (voice over IP).


b) PGP (Pretty Good Privacy).


c) LAN (local area network).


d) SSL (secure sockets layer).


e) WAN (wide area network).


**Comentários:**


Se as empresas estão localizadas em continentes diferentes, trata-se uma Rede WAN.


**Gabarito: Letra E**


**6. (CESPE / Polícia Federal – 2018) As redes de computadores podem ser classificadas, pela sua**


abrangência, em LAN (Local Area Network), MAN (Metropolitan Area Network), e WAN (Wide


Area Network).


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


146


164



<!-- Página 147 -->

TIPO


SIGLA


DESCRIÇÃO


DISTÂNCIA


PERSONAL


AREA NETWORK


PAN


Rede de computadores pessoal (celular, tablet,


notebook, entre outros).


De alguns centímetros a alguns


poucos metros.


LOCAL


AREA NETWORK


LAN


Rede de computadores de lares, escritórios,


prédios, entre outros.


De algumas centenas de metros a


alguns quilômetros.


METROPOLITAN


AREA NETWORK


MAN


Rede de computadores entre uma matriz e filiais


em uma cidade.


Cerca de algumas dezenas de


quilômetros.


WIDE


AREA NETWORK


WAN


Rede de computadores entre cidades, países ou


até continentes.


De algumas dezenas a milhares de


quilômetros.


As redes de computadores realmente podem ser classificadas em LAN, MAN e WAN. Essa é a


classificação tradicional, apesar de nos últimos anos PAN ter ficado cada vez mais comum! Cuidado:


não é porque a questão não menciona PAN que a questão está errada!


**Gabarito: Correto**


**7. (CESPE / Polícia Federal – 2018) PAN (Personal Area Network) são redes de computadores**


destinadas a ambientes com acesso restrito, seja por limitações físicas ou por definições de


**segurança.**


**Comentários:**


Definições de Segurança? Não, apenas por limitações físicas – assim como todas as outras


classificações quanto à dimensão, tamanho ou área geográfica. Professor, é uma rede de


computadores? Sim, em sentido genérico, dispositivos são computadores capazes de processar


dados.


**Gabarito: Errado**


**8. (CESPE / Polícia Federal – 2018) Uma empresa tem unidades físicas localizadas em diferentes**


capitais do Brasil, cada uma delas com uma rede local, além de uma rede que integra a


comunicação entre as unidades. Essa rede de integração facilita a centralização do serviço de


email, que é compartilhado para todas as unidades da empresa e outros sistemas de informação.


Se as redes locais das unidades da empresa estiverem interligadas por redes de operadoras de


telecomunicação, então elas formarão a WAN (Wide Area Network) da empresa.


**Comentários:**


Se a empresa possui unidades físicas localizadas em diferentes capitais do Brasil, trata-se de uma


Wide Area Network (WAN).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


147


164



<!-- Página 148 -->

**Gabarito: Correto**


**9. (CESPE / EBSERH – 2018) Uma empresa que precise interligar suas filiais, em Brasília e no Rio**


de Janeiro, por meio de uma mesma rede de comunicação, deverá implantar uma rede do tipo


**WAN, que disponibiliza serviços de rede acessíveis de forma geograficamente distribuída.**


**Comentários:**


Perfeito! A rede que interliga capitais diferentes é considerada uma Rede WAN.


**Gabarito: Correto**


**10. (CESPE / Polícia Federal – 2014) Embora apresentem abrangência ampla e sejam utilizadas**


para interligar cidades distantes, as redes MAN (Metropolitan Area Network) não utilizam


tecnologias de transmissão sem fio.


**Comentários:**


**Redes de abrangência ampla são WAN (Wide Area Network) e, não, MAN (Metropolitan Area**


Network). Além disso, a rede apresentada no enunciado conecta regiões de uma mesma cidade ou


metrópole e, não, cidades distantes. Por fim, é possível ter redes MAN com transmissão sem fio.


**Gabarito: Errado**


**11. (CESPE / MJ – 2013) Uma rede local (LAN) permite conectar um número reduzido de**


computadores entre si, uma vez que ela é usada para comunicação em uma área


geograficamente pequena. A recomendação técnica é de que esse número não ultrapasse cem


computadores.


**Comentários:**


Esse item não faz o menor sentido! Primeiro, a classificação da rede como Rede Local trata de sua


abrangência geográfica e, não, quantidade de computadores. Além disso, não existe


recomendação técnica que limite a quantidade de computadores conectados em uma Rede Local.


**Gabarito: Errado**


**12. (CESPE / PC-PE – 2024) Assinale a opção que apresenta protocolo de aplicação que funciona ao**


nível mais elevado da pilha TCP/IP e que é um protocolo ASCII muito simples, utilizado para


**envio de emails transacionais.**


a) SIP (session initiation protocol)


b) FTP (file transfer protocol)


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


148


164



<!-- Página 149 -->

c) HTTP (hypertext transfer protocol)


d) SMTP (simple mail transfer protocol)


e) RTSP (real-time streaming protocol


**Comentários:**


(a) Errado. O SIP (Session Initiation Protocol) é utilizado para estabelecer, modificar e encerrar


sessões multimídia, como chamadas VoIP, não sendo um protocolo de e-mail;


(b) Errado. O FTP (File Transfer Protocol) é utilizado para transferência de arquivos entre


dispositivos em uma rede, não estando relacionado ao envio de e-mails;


(c) Errado. O HTTP (Hypertext Transfer Protocol) é usado para comunicação entre navegadores e


servidores web, não para envio de e-mails;


(d) Correto. O SMTP (Simple Mail Transfer Protocol) é um protocolo da camada de aplicação da


pilha TCP/IP, usado para o envio de e-mails. Ele é baseado em comandos ASCII simples;


(e) Errado. O RTSP (Real-Time Streaming Protocol) é utilizado para controle de transmissão de


mídia em tempo real, não para envio de e-mails.


**Gabarito: Letra D**


**13. (CESPE / PM SC – 2023) Considerando conceitos relacionados a Internet e intranet, assinale a**


opção correta.


a) SMTP (Simple Mail Transfer Protocol) é o protocolo padrão de navegação na Internet,


responsável pela estruturação do conteúdo e pela apresentação de páginas da Web.


b) Nas redes, denomina-se hashtag qualquer conjunto formado por palavra-chave posposta ao


sinal tipográfico da cerquilha (#), com o que se identificam conteúdos que se deseja ocultar.


c) Intranet é uma rede de equipamentos que permite acesso externo controlado, para negócios


específicos ou propósitos educacionais, sendo uma extensão da rede local de uma organização,


disponibilizada para usuários externos a ela.


d) O protocolo padrão da Internet é o TCP/IP (Transmission Control Protocol/Internet Protocol),


responsável por fornecer uma base confiável e eficiente para a comunicação entre dispositivos


em redes de computadores.


e) O protocolo padrão da Internet é o DHCP (Dynamic Host Configuration Protocol), responsável


por fornecer uma base confiável e eficiente para a comunicação entre dispositivos em redes de


computadores.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


149


164



<!-- Página 150 -->

**Comentários:**


(a) Errado. O SMTP é um protocolo usado para o envio de e-mails, não para navegação na internet.


O protocolo para estruturação de conteúdo e apresentação de páginas da Web é o HTTP.


(b) Errado. Hashtags são usadas para marcar palavras-chave ou tópicos em redes sociais e não têm


a função de ocultar conteúdos.


(c) Errado. Intranet é uma rede interna de uma organização que utiliza tecnologias de internet. O


acesso externo controlado, para fins específicos, é característica de uma extranet, não da intranet.


(d) Correto. O TCP/IP é de fato o conjunto de protocolos padrão da Internet, proporcionando


comunicação confiável e eficiente entre dispositivos em redes de computadores.


(e) Errado. O DHCP é um protocolo usado para atribuir automaticamente endereços IP aos


dispositivos em uma rede, mas não é considerado o protocolo padrão da Internet.


**Gabarito: Letra D**


**14. (CESPE / CBM TO – 2023) O TCP é:**


a) um número de 32 bits que define o endereço de uma rede ou de um computador.


b) um pacote enviado ao transmissor para informar-lhe que os pacotes foram recebidos com


sucesso.


c) um endereço exclusivo da placa de rede do computador.


d) um protocolo de controle de transmissão de dados em redes de computadores.


**Comentários:**


(a) Errado. Um número de 32 bits que define o endereço de uma rede ou de um computador refere-


se a um endereço IPv4, não ao TCP.


(b) Errado. Um pacote enviado ao transmissor para informar sobre o recebimento bem-sucedido de


pacotes é um mecanismo de confirmação do TCP, mas não define o TCP em si.


(c) Errado. Um endereço exclusivo da placa de rede do computador é conhecido como endereço


MAC, e não está relacionado diretamente com o TCP.


(d) Correto. TCP é um protocolo de controle de transmissão de dados em redes de computadores,


responsável por garantir a entrega confiável e na sequência correta de pacotes de dados.


**Gabarito: Letra D**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


150


164



<!-- Página 151 -->

**15. (CESPE / PO-AL - 2023) A internet é uma rede de computadores que interconecta sistemas**


finais por enlaces de comunicação e comutadores, em que o TCP (Transmission Control


Protocol) e o IP (Internet Protocol) são dois dos protocolos mais importantes.


**Comentários:**


Perfeito! TCP e o IP são de fato dois dos protocolos mais importantes na internet, sendo


responsáveis por garantir a comunicação confiável e o roteamento dos pacotes de dados entre os


sistemas finais conectados na rede.


**Gabarito: Correto**


**16. (CESPE / TELEBRAS – 2022) https://www.telebras.com.br/ é uma URL em que HTTPS indica o**


protocolo de comunicação, com uma camada de proteção na transmissão de dados, entre o


computador de um usuário e o servidor, que permite a obtenção de recursos textuais do sítio da


**TELEBRAS.**


**Comentários:**


Esse endereço é uma URL? Sim! HTTPS é o protocolo de comunicação? Sim! HTTPS possui uma


camada de proteção na transmissão de dados? Sim, trata-se do SSL sobre o HTTP! Esse protocolo


permite inserir uma camada de proteção sobre o HTTP! É possível obter recursos textuais do sítio da


Telebrás? Sim, é possível obter diversos tipos de recursos!


**Gabarito: Correto**


**17. (CESPE / APEX-Brasil – 2022) Para acessar a Internet, cada computador recebe uma**


identificação única e rastreável denominada:


a) WWW (world wide web).


b) IP (Internet Protocol).


c) HTTP (hypertext transfer protocol).


d) DNS (domain name system).


**Comentários:**


Essa identificação única e rastreável é chamada de Endereço IP (Internet Protocol).


**Gabarito: Letra B**


**18. (CESPE / ALE-CE - 2021) Na internet, para que os pacotes de rede de computadores sejam**


enviados ao sistema final de destino, deve haver uma definição do formato e da ordem das


mensagens trocadas entre duas ou mais entidades comunicantes, realizada por meio dos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


151


164



<!-- Página 152 -->

a) provedores de serviços de internet.


b) roteadores.


c) comutadores (switches) de pacotes.


d) protocolos.


e) enlaces de rede.


**Comentários:**


Um protocolo é o conjunto de regras que controla a comunicação de dados, ou seja, é um acordo


entre as partes que se comunicam, estabelecendo como se dará a comunicação.


**Gabarito: Letra D**


**19. (CESPE / PM-AL – 2021) Ao se fazer uso de um cliente de email para enviar um email em uma**


rede TCP/IP, o serviço de envio de email utiliza a camada de aplicação.


**Comentários:**


Perfeito! O envio de e-mail em uma Rede TCP/IP se dá por meio do Protocolo SMTP, que pertence


à camada de aplicação.


**Gabarito: Correto**


**20. (CESPE / PCDF – 2021) Por meio de configurações do IMAP e do SMTP, é possível ler as**


mensagens do Gmail em aplicativos tais como o Apple Mail e o Microsoft Outlook.


**Comentários:**


Nada melhor do que a justificativa da própria banca: “Configurar o IMAP e alterar as configurações


de SMTP permite ler as mensagens do Gmail em outros clientes de email, como o Microsoft Outlook e


o Apple Mail”.


Questão muito interessante! Observe que a questão fala em ler mensagens do Gmail em aplicativos


como Apple Mail e Microsoft Outlook. Esses dois últimos são clientes de e-mail e podem


tranquilamente ler mensagens do Gmail. Note também que o protocolo responsável por ler


mensagens de e-mail é o IMAP. No entanto, para utilizar um cliente de e-mail, é necessário também


configurar o SMTP para envio de e-mail.


**Gabarito: Correto**


**21. (CESPE / Polícia Federal – 2021) UDP (user datagram protocol) e TCP (transmission control**


protocol) são protocolos da camada de transporte do modelo ISO/OSI.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


152


164



<!-- Página 153 -->

Perfeito! Ambos são protocolos da camada de transporte.


**Gabarito: Correto**


**22. (CESPE / CODEVASF – 2021) O POP3 é um protocolo utilizado para serviços de correio**


eletrônico e tem a função de transporte no envio de emails do cliente para o destinatário.


**Comentários:**


O protocolo utilizado para envio de e-mails é o SMTP; POP3 é utilizado para recebimento.


**Gabarito: Errado**


**23. (CESPE / ME – 2020) Spam é uma funcionalidade do SMTP que permite o recebimento de emails**


**de clientes e a sua retransmissão para outro servidor SMTP.**


**Comentários:**


Não se trata de uma funcionalidade e, sim, de uma prática de enviar e-mails não solicitados – são


os famosos e-mails indesejados geralmente com alguma propaganda.


**Gabarito: Errado**


**24. (CESPE / MPC-PA – 2019) O protocolo TCP possui uma série de camadas que segmentam as**


funções de trabalho desse protocolo. A esse respeito, se o protocolo SMTP for consumido, ele


deverá operar na camada de:


a) rede.


b) enlace.


c) Internet.


d) aplicação.


e) transporte.


**Comentários:**


É estranha essa utilização do verbo “consumir”, mas o que a questão quer saber é em qual camada


funciona o SMTP. Logo, trata-se da camada de aplicação.


**Gabarito: Letra D**


**25. (CESPE / BNB – 2018) Diferentemente do SMTP, o protocolo IMAP permite que sejam utilizadas**


aplicações de acesso a terminal, como o Telnet.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


153


164


==3d76e4==



<!-- Página 154 -->

**Comentários:**


Tanto o SMTP quanto o IMAP permitem que sejam utilizadas aplicações de acesso a terminal via


Telnet.


**Gabarito: Errado**


**26. (CESPE / STJ – 2018) Uma das funções do DNS é resolver nomes para endereços IP e utilizar o**


UDP, que é um protocolo orientado à conexão, isto é, tem controle do estado das conexões.


**Comentários:**


UDP não é orientado à conexão, logo não tem controle do estado das conexões.


**Gabarito: Errado**


**27. (CESPE / STJ – 2018) No modelo OSI de redes de computadores, o TCP está localizado em uma**


**camada superior ao IP.**


**Comentários:**


Perfeito! TCP está na Camada 4 (Transporte) e o IP está na Camada 3 (Rede).


**Gabarito: Correto**


**28. (CESPE / Polícia Federal – 2018) No IPv4, um endereço IP é composto por 32 bites, enquanto**


no IPv6, um endereço IP tem 128 bites. Em comparação com o modelo de referência OSI, tanto


**o IPv4 quanto o IPv6 encontram-se na camada de rede.**


**Comentários:**


O IPv4 tem 32 bits/bites (divididos em 4 grupos de 8 bits representados em formato decimal) e o


IPv6 tem 128 bits/bites (divididos em 8 grupos de 16 bits representados em formato hexadecimal).


Além disso, ambos realmente se encontram na Camada de Rede do Modelo OSI.


**Gabarito: Correto**


**29. (CESPE / ABIN – 2018) As trocas de mensagens entre os componentes de hardware ou de**


software de dispositivos conectados em rede, como, por exemplo, smartphones e tablets, são


definidas por meio de protocolos, que, em última instância, envolvem as atividades de duas ou


mais entidades remotas comunicantes na Internet.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


154


164



<!-- Página 155 -->

**Comentários:**


Perfeito! Genericamente, protocolo pode ser definido como um conjunto de regras que controlam


a comunicação de dados. Logo, a comunicação entre dispositivos conectados em rede é definida


por meio de protocolos.


**Gabarito: Correto**


**30. (CESPE / UFBA – 2018) FTP é o protocolo de transferência de arquivos entre computadores.**


**Comentários:**


FTP realmente é um protocolo de transferência de arquivos entre computadores.


**Gabarito: Correto**


**31. (CESPE / SEDF – 2017) Protocolos de comunicação são regras de semântica, de sintaxe e do**


formato das estruturas de dados utilizadas por entidades pares de mesma camada de dois


**sistemas para se comunicarem visando à elaboração de algum serviço.**


**Comentários:**


Perfeito! Excepcional definição de um protocolo de comunicação...


**Gabarito: Correto**


**32. (CESPE / DPU – 2016) O principal protocolo que garante o funcionamento da Internet é o FTP,**


responsável por permitir a transferência de hipertexto e a navegação na Web.


**Comentários:**


O protocolo fundamental da Internet, que garante a transferência de hipertexto, é o HTTP (Hyper


Text Transfer Protocol). O FTP (File Transfer Protocol) é utilizado para transferência de arquivos


pela internet.


**Gabarito: Errado**


**33. (CESPE / INSS – 2016) Na Internet, os endereços IP (Internet Protocol) constituem recursos que**


podem ser utilizados para identificação de micro computadores que acessam a rede.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


155


164



<!-- Página 156 -->

O protocolo IP é responsável por identificar um dispositivo na rede através de um endereço lógico.


Logo, cada dispositivo na Internet é identificado por um atributo chamado endereço IP.


**Gabarito: Correto**


**34. (CESPE / TCE/PA – 2016) Navegador web é um programa que habilita o usuário para interagir**


com documentos HTML hospedados em servidores que respondem ao protocolo HTTP e(ou) ao


HTTPS.


**Comentários:**


O navegador é um programa que possibilita a troca de informação em hipertexto na internet, tais


como documentos HTML hospedados em servidores remotos por meio de requisições e respostas


dos protocolos HTTP e HTTPS.


**Gabarito: Correto**


**35. (CESPE / FUB – 2016) A camada de aplicação fica acima da camada de transporte e contém os**


**protocolos de nível mais alto.**


**Comentários:**


Perfeito! A Camada de Aplicação (7) fica acima da Camada de Transporte (4) e realmente contém


os protocolos de nível mais alto de abstração.


**Gabarito: Correto**


**36. (CESPE / TRE/GO – 2015) O endereço IPv6 tem 128 bits e é formado por dígitos hexadecimais**


(0-F) divididos em quatro grupos de 32 bits cada um.


**Comentários:**


O protocolo IP tem duas versões: IPv4 e IPv6.


No IPv4, cada endereço IP é formado por um número de 32 bits dividido em 4 blocos. Sua


representação é feita com seus blocos em decimal e separados por pontos, por exemplo,


192.168.0.1. Atualmente é o mais utilizado!


No IPv6, cada endereço IP é formado por um número de 128 bits dividido em 8 blocos. Sua


representação é feita com seus blocos em hexadecimal e separados por dois pontos, por exemplo,


2001:0DB8:AC10:FE01:0000:0000:0000:0000.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


156


164



<!-- Página 157 -->

**37. (CESPE / TELEBRAS – 2015) O uso do HTTPS (Hypertext Transfer Protocol Secure) aumenta a**


segurança de sítios da Internet, ao implementar segurança na comunicação mediante conexão


criptografada e uso de certificados digitais.


**Comentários:**


Ele realmente utiliza uma conexão criptografada e certificados digitais para verificação de


autenticidade dos servidores, ou seja, com ele podemos ter certeza de que o site é quem diz ser.


**Gabarito: Correto**


**38. (CESPE / MEC – 2015) A função básica do protocolo IP (camada de rede) é executar o**


**roteamento dos pacotes entre a fonte e o destino.**


**Comentários:**


Perfeito! O protocolo IP está localizado na Camada de Rede e permite fazer o roteamento de


pacotes entre fonte e destino.


**Gabarito: Correto**


**39. (CESPE / MEC – 2015) FTP, TELNET, SMTP e HTTP são protocolos da camada de transporte**


**TCP rodando sobre a camada IP.**


**Comentários:**


FTP, TELNET, SMTP e HTTP são protocolos da camada de transporte TCP aplicação rodando sobre


a camada IP de transporte TCP.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


157


164



<!-- Página 158 -->

## LISTA DE QUESTÕES COMENTADAS – CESPE


**1. (CESPE / ANTT – 2024) N, hacker mundialmente conhecido por sua atuação na Deep Web e na**


Dark Web e por cometer, sem deixar vestígios, crimes virtuais e atentar contra a cibersegurança


de diversos órgãos públicos em todo o mundo, acessou um programa computacional de


determinado ente federativo brasileiro que tem por objeto o estudo jurimétrico de infrações e


acidentes trânsito e obteve os dados de inúmeros condutores. De posse desses dados, acessou


os softwares dos veículos identificados em tal programa como detentores de tecnologia de


condução semiautônoma e os fraudou, com o intuito de gerar acidentes de trânsito. N também


instalou, no programa computacional, uma ferramenta de inteligência artificial que se vale de


algoritmos para automaticamente gerar uma série de notificações de infração de trânsito a


inúmeros condutores.


Deep Web e Dark Web são expressões sinônimas utilizadas para descrever uma parte da Internet


que, em contraposição à chamada Surface Web, é acessada para a realização de atividades


ilegais.


**2. (CESPE / PG-DF – 2021) Uma rede formada por dispositivos bluetooth é exemplo de PAN**


(Personal Area Network).


**3. CESPE / PC-AL – 2021) Rede metropolitana (MAN) é aquela que abrange uma grande área**


geográfica – com frequência um país ou continente – e contém um conjunto de máquinas cuja


finalidade é executar os programas (ou seja, as aplicações) do usuário.


**4. (CESPE / Polícia Federal – 2021) Uma LAN (local área network) fornece conectividade em tempo**


integral para os serviços de conexão da Internet.


**5. (CESPE / MPC/PA – 2019) Considere que quatro empresas distintas, localizadas em países e**


continentes diferentes, tenham de acessar e compartilhar dados entre si. Essa demanda pode


ser atendida mediante a elaboração de projeto em que se conste a implementação de uma rede:


a) VoIP (voice over IP).


b) PGP (Pretty Good Privacy).


c) LAN (local area network).


d) SSL (secure sockets layer).


e) WAN (wide area network).


**6. (CESPE / Polícia Federal – 2018) As redes de computadores podem ser classificadas, pela sua**


abrangência, em LAN (Local Area Network), MAN (Metropolitan Area Network), e WAN (Wide


Area Network).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


158


164



<!-- Página 159 -->

**7. (CESPE / Polícia Federal – 2018) PAN (Personal Area Network) são redes de computadores**


destinadas a ambientes com acesso restrito, seja por limitações físicas ou por definições de


**segurança.**


**8. (CESPE / Polícia Federal – 2018) Uma empresa tem unidades físicas localizadas em diferentes**


capitais do Brasil, cada uma delas com uma rede local, além de uma rede que integra a


comunicação entre as unidades. Essa rede de integração facilita a centralização do serviço de


email, que é compartilhado para todas as unidades da empresa e outros sistemas de informação.


Se as redes locais das unidades da empresa estiverem interligadas por redes de operadoras de


telecomunicação, então elas formarão a WAN (Wide Area Network) da empresa.


**9. (CESPE / EBSERH – 2018) Uma empresa que precise interligar suas filiais, em Brasília e no Rio**


de Janeiro, por meio de uma mesma rede de comunicação, deverá implantar uma rede do tipo


**WAN, que disponibiliza serviços de rede acessíveis de forma geograficamente distribuída.**


**10. (CESPE / Polícia Federal – 2014) Embora apresentem abrangência ampla e sejam utilizadas**


para interligar cidades distantes, as redes MAN (Metropolitan Area Network) não utilizam


tecnologias de transmissão sem fio.


**11. (CESPE / MJ – 2013) Uma rede local (LAN) permite conectar um número reduzido de**


computadores entre si, uma vez que ela é usada para comunicação em uma área


geograficamente pequena. A recomendação técnica é de que esse número não ultrapasse cem


computadores.


**12. (CESPE / PC-PE – 2024) Assinale a opção que apresenta protocolo de aplicação que funciona ao**


nível mais elevado da pilha TCP/IP e que é um protocolo ASCII muito simples, utilizado para


**envio de emails transacionais.**


a) SIP (session initiation protocol)


b) FTP (file transfer protocol)


c) HTTP (hypertext transfer protocol)


d) SMTP (simple mail transfer protocol)


e) RTSP (real-time streaming protocol


**13. (CESPE / PM SC – 2023) Considerando conceitos relacionados a Internet e intranet, assinale a**


opção correta.


a) SMTP (Simple Mail Transfer Protocol) é o protocolo padrão de navegação na Internet,


responsável pela estruturação do conteúdo e pela apresentação de páginas da Web.


b) Nas redes, denomina-se hashtag qualquer conjunto formado por palavra-chave posposta ao


sinal tipográfico da cerquilha (#), com o que se identificam conteúdos que se deseja ocultar.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


159


164



<!-- Página 160 -->

c) Intranet é uma rede de equipamentos que permite acesso externo controlado, para negócios


específicos ou propósitos educacionais, sendo uma extensão da rede local de uma organização,


disponibilizada para usuários externos a ela.


d) O protocolo padrão da Internet é o TCP/IP (Transmission Control Protocol/Internet Protocol),


responsável por fornecer uma base confiável e eficiente para a comunicação entre dispositivos


em redes de computadores.


e) O protocolo padrão da Internet é o DHCP (Dynamic Host Configuration Protocol), responsável


por fornecer uma base confiável e eficiente para a comunicação entre dispositivos em redes de


computadores.


**14. (CESPE / CBM TO – 2023) O TCP é:**


a) um número de 32 bits que define o endereço de uma rede ou de um computador.


b) um pacote enviado ao transmissor para informar-lhe que os pacotes foram recebidos com


sucesso.


c) um endereço exclusivo da placa de rede do computador.


d) um protocolo de controle de transmissão de dados em redes de computadores.


**15. (CESPE / PO-AL - 2023) A internet é uma rede de computadores que interconecta sistemas**


finais por enlaces de comunicação e comutadores, em que o TCP (Transmission Control


Protocol) e o IP (Internet Protocol) são dois dos protocolos mais importantes.


**16. (CESPE / TELEBRAS – 2022) https://www.telebras.com.br/ é uma URL em que HTTPS indica o**


protocolo de comunicação, com uma camada de proteção na transmissão de dados, entre o


computador de um usuário e o servidor, que permite a obtenção de recursos textuais do sítio da


**TELEBRAS.**


**17. (CESPE / APEX-Brasil – 2022) Para acessar a Internet, cada computador recebe uma**


identificação única e rastreável denominada:


a) WWW (world wide web).


b) IP (Internet Protocol).


c) HTTP (hypertext transfer protocol).


d) DNS (domain name system).


**18. (CESPE / ALE-CE - 2021) Na internet, para que os pacotes de rede de computadores sejam**


enviados ao sistema final de destino, deve haver uma definição do formato e da ordem das


mensagens trocadas entre duas ou mais entidades comunicantes, realizada por meio dos.


a) provedores de serviços de internet.


b) roteadores.


c) comutadores (switches) de pacotes.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


160


164


==3d76e4==



<!-- Página 161 -->

d) protocolos.


e) enlaces de rede.


**19. (CESPE / PM-AL – 2021) Ao se fazer uso de um cliente de email para enviar um email em uma**


rede TCP/IP, o serviço de envio de email utiliza a camada de aplicação.


**20. (CESPE / PCDF – 2021) Por meio de configurações do IMAP e do SMTP, é possível ler as**


mensagens do Gmail em aplicativos tais como o Apple Mail e o Microsoft Outlook.


**21. (CESPE / Polícia Federal – 2021) UDP (user datagram protocol) e TCP (transmission control**


protocol) são protocolos da camada de transporte do modelo ISO/OSI.


**22. (CESPE / CODEVASF – 2021) O POP3 é um protocolo utilizado para serviços de correio**


eletrônico e tem a função de transporte no envio de emails do cliente para o destinatário.


**23. (CESPE / ME – 2020) Spam é uma funcionalidade do SMTP que permite o recebimento de emails**


**de clientes e a sua retransmissão para outro servidor SMTP.**


**24. (CESPE / MPC-PA – 2019) O protocolo TCP possui uma série de camadas que segmentam as**


funções de trabalho desse protocolo. A esse respeito, se o protocolo SMTP for consumido, ele


deverá operar na camada de:


a) rede.


b) enlace.


c) Internet.


d) aplicação.


e) transporte.


**25. (CESPE / BNB – 2018) Diferentemente do SMTP, o protocolo IMAP permite que sejam utilizadas**


aplicações de acesso a terminal, como o Telnet.


**26. (CESPE / STJ – 2018) Uma das funções do DNS é resolver nomes para endereços IP e utilizar o**


UDP, que é um protocolo orientado à conexão, isto é, tem controle do estado das conexões.


**27. (CESPE / STJ – 2018) No modelo OSI de redes de computadores, o TCP está localizado em uma**


**camada superior ao IP.**


**28. (CESPE / Polícia Federal – 2018) No IPv4, um endereço IP é composto por 32 bites, enquanto**


no IPv6, um endereço IP tem 128 bites. Em comparação com o modelo de referência OSI, tanto


**o IPv4 quanto o IPv6 encontram-se na camada de rede.**


**29. (CESPE / ABIN – 2018) As trocas de mensagens entre os componentes de hardware ou de**


software de dispositivos conectados em rede, como, por exemplo, smartphones e tablets, são


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


161


164



<!-- Página 162 -->

definidas por meio de protocolos, que, em última instância, envolvem as atividades de duas ou


mais entidades remotas comunicantes na Internet.


**30. (CESPE / UFBA – 2018) FTP é o protocolo de transferência de arquivos entre computadores.**


**31. (CESPE / SEDF – 2017) Protocolos de comunicação são regras de semântica, de sintaxe e do**


formato das estruturas de dados utilizadas por entidades pares de mesma camada de dois


**sistemas para se comunicarem visando à elaboração de algum serviço.**


**32. (CESPE / DPU – 2016) O principal protocolo que garante o funcionamento da Internet é o FTP,**


responsável por permitir a transferência de hipertexto e a navegação na Web.


**33. (CESPE / INSS – 2016) Na Internet, os endereços IP (Internet Protocol) constituem recursos que**


podem ser utilizados para identificação de micro computadores que acessam a rede.


**34. (CESPE / TCE/PA – 2016) Navegador web é um programa que habilita o usuário para interagir**


com documentos HTML hospedados em servidores que respondem ao protocolo HTTP e(ou) ao


HTTPS.


**35. (CESPE / FUB – 2016) A camada de aplicação fica acima da camada de transporte e contém os**


**protocolos de nível mais alto.**


**36. (CESPE / TRE/GO – 2015) O endereço IPv6 tem 128 bits e é formado por dígitos hexadecimais**


(0-F) divididos em quatro grupos de 32 bits cada um.


**37. (CESPE / TELEBRAS – 2015) O uso do HTTPS (Hypertext Transfer Protocol Secure) aumenta a**


segurança de sítios da Internet, ao implementar segurança na comunicação mediante conexão


criptografada e uso de certificados digitais.


**38. (CESPE / MEC – 2015) A função básica do protocolo IP (camada de rede) é executar o**


**roteamento dos pacotes entre a fonte e o destino.**


**39. (CESPE / MEC – 2015) FTP, TELNET, SMTP e HTTP são protocolos da camada de transporte**


**TCP rodando sobre a camada IP.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


162


164



<!-- Página 163 -->

## GABARITO


**1. ERRADO**


**2. CORRETO**


**3. ERRADO**


**4. ERRADO**


**5. LETRA E**


**6. CORRETO**


**7. ERRADO**


**8. CORRETO**


**9. CORRETO**


**10. ERRADO**


**11. ERRADO**


**12. LETRA D**


**13. LETRA D**


**14. LETRA D**


**15. CORRETO**


**16. CORRETO**


**17. LETRA B**


**18. LETRA D**


**19. CORRETO**


**20. CORRETO**


**21. CORRETO**


**22. ERRADO**


**23. ERRADO**


**24. LETRA D**


**25. ERRADO**


**26. ERRADO**


**27. CORRETO**


**28. CORRETO**


**29. CORRETO**


**30. CORRETO**


**31. CORRETO**


**32. ERRADO**


**33. CORRETO**


**34. CORRETO**


**35. CORRETO**


**36. ERRADO**


**37. CORRETO**


**38. CORRETO**


**39. ERRADO**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 00**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


163


164

