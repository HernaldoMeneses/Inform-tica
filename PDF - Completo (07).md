# PDF - Completo (07)


<!-- Página 1 -->

# Aula 07


### INSS (Técnico do Seguro Social) Noções


### de Informática


### Autor:


### Diego Carvalho, Renato da Costa,


### Equipe Informática e TI


### 20 de Maio de 2025



<!-- Página 2 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


# Índice


..............................................................................................................................................................................................


1) Noções Iniciais sobre o Windows 10


3


..............................................................................................................................................................................................


2) Windows 10 - Área de Trabalho


17


..............................................................................................................................................................................................


3) Windows 10 - Janelas


30


..............................................................................................................................................................................................


4) Windows 10 - Painel de Controle


41


..............................................................................................................................................................................................


5) Windows 10 - Gerenciamento de Arquivos e Pastas


53


..............................................................................................................................................................................................


6) Windows 10 - Ferramentas Administrativas


73


..............................................................................................................................................................................................


7) Windows 10 - Programas Utilitários


81


..............................................................................................................................................................................................


8) Windows 10 - Conceitos Avançados


85


..............................................................................................................................................................................................


9) Windows 10 - Lista de Atalhos


102


..............................................................................................................................................................................................


10) Resumo - Windows 10


104


..............................................................................................................................................................................................


11) Mapas Mentais - Windows 10


108


..............................................................................................................................................................................................


12) Questões Comentadas - Windows 10 - CESPE


115


..............................................................................................................................................................................................


13) Lista de Questões - Windows 10 - CESPE


158


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


2


176



<!-- Página 3 -->

# APRESENTAÇÃO DA AULA


**Pessoal, o tema da nossa aula é Microsoft Windows! Sim... o sistema operacional mais utilizado no**


mundo. Esse assunto é absolutamente gigantesco! Nossa aula é bem grande e mesmo assim é


praticamente impossível cobrir tudo que pode cair em uma prova sobre esse tema. É ideal


acompanhar a nossa aula de hoje testando tudo que estamos mostrando no seu próprio


computador. A boa notícia é que não é difícil, é só decoreba...


## PROFESSOR DIEGO CARVALHO - www.instagram.com/professordiegocarvalho


**Galera, todos os tópicos da aula possuem Faixas de Incidência, que indicam se o assunto cai**


**muito ou pouco em prova. Diego, se cai pouco para que colocar em aula? Cair pouco não significa**


que não cairá justamente na sua prova! A ideia aqui é: se você está com pouco tempo e precisa ver


somente aquilo que cai mais, você pode filtrar pelas incidências média, alta e altíssima; se você tem


tempo sobrando e quer ver tudo, vejam também as incidências baixas e baixíssimas. Fechado?


INCIDÊNCIA EM PROVA: baixíssima


INCIDÊNCIA EM PROVA: baixa


INCIDÊNCIA EM PROVA: média


INCIDÊNCIA EM PROVA: ALTA


INCIDÊNCIA EM PROVA: Altíssima


Além disso, essas faixas não são por banca – é baseado tanto na quantidade de vezes que caiu em


prova independentemente da banca e também em minhas avaliações sobre cada assunto...


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


3


176



<!-- Página 4 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


4


176



<!-- Página 5 -->

## INTRODUÇÃO AO WINDOWS


## Contexto Histórico


INCIDÊNCIA EM PROVA: baixíssima


Em meados do século passado, computadores eram capazes de rodar apenas um programa por vez.


Eu não sei se vocês já ouviram falar nisso, mas antigamente os programadores – aqueles caras bem


esquisitos que constroem programas de computador em formato de códigos – escreviam softwares


**em um bocado de cartões perfurados! Como é, professor? Isso mesmo, eram dezenas ou centenas**


**de cartões com vários furinhos.**


Depois de escrever, eles entregavam essas centenas de cartões perfurados para um Operador de


Computador, que carregava os cartões em um computador gigantesco – geralmente do tamanho


**de uma sala – para processamento. O Operador de Computador era responsável por inserir os**


**cartões perfurados no computador toda vez que ele ficasse disponível. Como eu disse, ele só**


rodava um programa por vez, logo você tinha que esperar sua hora chegar.


**O computador geralmente rodava o programa, devolvia algum resultado para o programador**


**e desligava. Esse processo basicamente manual funcionava bem naquela época em que os**


computadores eram beeeeem lentos e demoravam horas, dias ou até semanas para terminar seu


processamento. No entanto, computadores foram ficando cada vez mais rápidos e potentes de


forma exponencial.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


5


176


==3d76e4==



<!-- Página 6 -->

**Em pouco tempo, não fazia mais sentido ter um operador de computador humano carregando**


**pilhas e pilhas de cartões perfurados para dentro do leitor de cartões do sistema operacional.**


Galera, chegou a um ponto em que o processo era mais demorado por conta do operador que


manipulava o computador do que por conta do processamento do programa em si. A qual conclusão


vocês acham que os engenheiros chegaram a partir disso?


A conclusão foi que era necessário inventar alguma maneira de fazer com que os computadores


operassem a si mesmos sem a necessidade de nenhum operador humano – foi assim que nasceram


**os Sistemas Operacionais! O que é isso, professor? Falando de maneira bem simples, ele é um**


**programa de computador. No entanto, esse programa possui alguns privilégios no hardware do**


seu computador que permitem que ele controle outros programas.


**Ele é tipicamente o primeiro programa a rodar quando um computador é ligado e todos os**


**programas subsequentes são iniciados pelo sistema operacional. Em vez de receber apenas um**


programa por vez – como ocorria anteriormente – computadores com sistemas operacionais eram


capazes de receber lotes de programas diferentes e de – ao finalizar o processamento de um


programa – imediatamente começar o processamento do seguinte.


**Galera, não havia nenhum período de inatividade entre o processamento de um programa e o**


**processamento do seguinte – isso era chamado Processamento em Lote (Batch Processing).**


Com o passar do tempo, computadores ficaram mais rápidos e mais baratos, sendo encontrados


cada vez mais em todo lugar do mundo – principalmente em órgãos governamentais e em


universidades públicas.


Em pouco tempo, as pessoas começaram a querer compartilhar seus programas de computador.


No entanto, havia um problema: naquela época, o programador só codificava seu software para ser


**executado em um computador específico. O processador desse computador, assim como seu**


**leitor de cartões perfurados e suas impressoras eram conhecidos pelo programador e**


**geralmente não eram modificados.**


Entretanto, à medida que computadores começaram a se espalhar, as suas configurações também


começaram a se modificar. Não saquei, professor! O que eu quero dizer é que com a popularização


de computadores, os fabricantes não se preocupavam com nenhuma padronização.


**Computadores podiam ter o mesmo processador, mas tinham impressoras diferentes ou**


**tinham a mesma impressora, mas tinham leitores de cartão perfurado diferentes.**


Isso era um pé no saco para os programadores, porque eles tinham que se preocupar não só com a


codificação do programa em si, mas também com a interface do programa com cada modelo de


impressora e outros dispositivos conectados ao computador – que chamamos atualmente de


**periféricos. No entanto, os programadores não tinham acesso aos detalhes de hardware de**


**cada modelo de cada periférico... enfim, a programação começou a ficar inviável!**


Então, os programadores tinham que escrever códigos da melhor maneira possível, geralmente


lendo os manuais de implementação de cada periférico e rezando para que os programas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


6


176



<!-- Página 7 -->

**funcionassem quando fossem compartilhados entre órgãos ou universidades. Dessa forma,**


**alguém teve a ideia genial de criar um software chamado sistema operacional que funcionaria**


**como um intermediário entre os programas (software) e os periféricos (hardware).**


E como ele saberia passar instruções para cada hardware específico? Para tal, havia a necessidade de


**um Driver. Quem aí já ouviu falar? Provavelmente você já pediu para aquele seu tio que manja de**


**computador consertar seu notebook alguma vez na vida e ele te disse que o problema era que**


**o driver não estava instalado ou que o driver estava desatualizado. Galera, o driver é capaz de**


traduzir instruções padronizadas para cada periférico específico.


**Por exemplo: se você quiser imprimir essa aula para estudá-la posteriormente, você vai no**


**botãozinho de imprimir. O sistema operacional entende que você quer imprimir algo, mas ele não**


tem condições de saber como exatamente pedir isso para a sua impressora, então ele pede para um


intermediário – chamado driver – interagir com a impressora e imprimir o que você deseja. É como


se ele terceirizasse o serviço de imprimir para o driver.


**Hoje em dia, quando você pluga a sua impressora no computador, o sistema operacional**


**automaticamente já a detecta, busca e instala o driver adequado para a sua impressora**


**específica. Antigamente era como, professor? Antigamente tudo era mais difícil: você tinha que**


pegar o CD que vinha junto da impressora e realizar diversos procedimentos para instalar o driver e


muitas vezes não dava certo...


Galera, notem uma coisa interessante: antigamente, havia poucas fabricantes de periféricos e


nenhum sistema operacional, logo o programador implementava o software específico para essas


**fabricantes. Com o passar do tempo, foram surgindo infinitas fabricantes com infinitos**


**periféricos, mas ainda hoje existem poucos sistemas operacionais, logo as fabricantes é que se**


**tornaram responsáveis por implementar seus drivers para todos os sistemas operacionais.**


Hoje em dia, quando a HP fabrica uma impressora, ela fabrica um driver para Windows, um para


MacOs e um para Unix. Bacana, não é? Voltando ao nosso contexto histórico: no fim da década de


sessenta, dois pesquisadores – Ken Thompson e Dennis Ritchie – decidiram construir um sistema


**operacional mais leve e ágil do que aqueles que existiam na época. Eles o batizaram de Unix (Não**


**é Linux, é Unix!) – esse foi o primeiro sistema operacional popular do mundo.**


**Além disso, eles dividiram o sistema operacional em duas partes: primeiro, as funcionalidades**


**principais, como gerenciamento de memória, gerenciamento de multitarefa e manipulação de**


**entrada/saída de dados – chamada Kernel; segundo, ferramentas úteis que vinham com o sistema**


operacional, mas que não faziam parte do Kernel – como programas e bibliotecas. Quem aí já ouviu


falar na famosa Blue Screen of Death (também conhecida como Tela Azul da Morte)?


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


7


176



<!-- Página 8 -->

Sabe quando o computador “dá pau”, simplesmente para de funcionar completamente e exibe uma


**tela azul? Geralmente acontece com o Windows – imagem acima! Isso significa que ocorreu um**


**erro no kernel do sistema operacional. Já aconteceu comigo enquanto eu escrevia uma aula –**


imaginem o medo de perder tudo! Enfim... o kernel é o componente que gerencia todos os recursos


computacionais. Bacana? Fim de papo...


**(DPE/MT – 2015) O sistema operacional é um conjunto de programas que interfaceia o**


hardware com o software. O componente desse sistema que gerencia todos os recursos


computacionais é denominado:


a) memória.


b) kernel.


c) shell.


d) ROM.


e) DOS


**_______________________**


**Comentários: o componente responsável por gerenciar recursos computacionais é o kernel (Letra B).**


**(INFRAERO – 2011) Um computador é constituído de um conjunto de periféricos. Para**


controlar cada um deles, o sistema operacional precisa de uma interface de software


entre ele e o hardware que é o:


a) link. b) eprom. c) drive. d) setup. e) driver.


**_______________________**


**Comentários: o artefato responsável por controlar dispositivos periféricos funcionando como uma interface é o driver (Letra E).**


**(CGE/MA – 2014) Os sistemas operacionais possuem um núcleo que oferece serviços aos**


usuários e suas aplicações e que representa a camada de software mais próxima ao


hardware. Esse núcleo recebe a seguinte denominação:


a) setup.


b) kernel.


c) swapper. d) firmware.


e) scheduler.


**_______________________**


**Comentários: o núcleo de um sistema operacional responsável por oferecer serviços aos usuários e suas aplicações e que**


representa a camada de software mais próxima ao hardware é o kernel (Letra B).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


8


176



<!-- Página 9 -->

## Conceitos Básicos


INCIDÊNCIA EM PROVA: baixíssima


**Galera, é praticamente impossível um ser humano nunca ter ouvido falar no Windows! Hoje em dia,**


**quase todos os novos computadores vendidos no mundo vêm com uma cópia pré-instalada**


**dele. Criado e vendido por uma empresa chamada Microsoft, ele não é um software usual como o**


Microsoft Office Word, que permite que você escreva seus trabalhos de faculdade ou o Spotify, que


permite que você escute aquela música maneira! Não, Windows é um Sistema Operacional!


**Criado por esse garoto simpático da foto abaixo, Bill Gates foi o criador do Windows! Esse sorriso**


**parece o sorriso de quem sabia que em poucos anos seria o homem mais rico do planeta! Galera,**


o Windows recebeu esse nome baseado em todas aquelas janelinhas que ele coloca em seu monitor


(Window significa Janela, em inglês). Cada janela mostra diversas informações, tais como uma


imagem ou um programa que esteja sendo executado. Compreendido?


Como uma mãe quando grita chamando seus filhos na hora do almoço, o Windows controla todas


as janelas e cada parte do seu computador. Ao ligar seu computador, o Windows pula para dentro


**da tela e supervisiona qualquer programa em execução. Durante toda essa ação, ele também**


**mantém tudo transcorrendo em perfeita paz, mesmo que os programas comecem a interferir**


**um no outro e não queiram compartilhar recursos. Viram como é parecido com uma mãe?**


Além de controlar seu computador e dar ordens aos seus programas, o Windows vem com vários


softwares gratuitos. Embora seu computador possa funcionar sem esses programas, é bom tê-los.


Esses programas permitem realizar diversas coisas, tais como escrever um e-mail, navegar na


internet, assistir um filminho, etc. Professor, não existem outros sistemas operacionais? Existem, sim!


**No entanto, hoje em dia, o Windows abocanha mais de 90% do mercado de computadores.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


9


176



<!-- Página 10 -->

NOME


INTERFACE


# Windows 1.0


# 1985


# Windows 2.0


# 1992


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


10


176



<!-- Página 11 -->

# Windows 95


# 1995


# Windows XP


# 2001


# Windows Vista


# 2007


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


11


176



<!-- Página 12 -->

# Windows 7


# 2009


# Windows 8


# 2012


# Windows 10


# 2015


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


12


176



<!-- Página 13 -->

## Windows 10


**O Windows 10 é uma versão do Microsoft Windows para uso em computadores pessoais,**


**incluindo computadores domésticos e empresariais, laptops, PCs, entre outros. O Windows 7**


começou a ser vendido para usuários no dia 22 de outubro de 2009, menos de 3 anos depois do


lançamento de seu predecessor, Windows Vista. Pouco mais de três anos depois, o seu sucessor,


Windows 8, foi lançado em 26 de outubro de 2012. E o Windows 10 em 29 de julho de 2015!


### Novidades


INCIDÊNCIA EM PROVA: baixa


**Novidade 01: Botão Iniciar**


**Depois de ter sido excluído do Windows 8, o**


**recurso faz um retorno glorioso. É o ponto**


central da experiência com o Windows 10. Os


apps estilo Metro ficam abrigados ali. O acesso


a


qualquer


outro


programa


ou


às


configurações também tem acesso rápido e


fácil. O seu tamanho – ocupando mais ou


menos espaço na tela – é ajustável.


**Novidade 02: Cortana**


**Um assistente pessoal ou agente digital**


**para realização de tarefas como o Siri da**


**Apple, mas com uma profundidade e**


**utilidade de informações mais próximos do**


**Google Now. É acionado por voz ou texto na**


barra de tarefas, ao lado do menu Iniciar.


Apresenta,


por


exemplo,


informações


relacionadas clima e localização e oferece


lembretes - além de fazer uma seleção de


notícias baseada nas preferências do usuário.


Depois de alguns anos, esse assistente foi


descontinuado.


**Novidade 03: Central de Notificações**


No lado direito da Barra de Tarefas, há uma


central de notificações, parecida com a de um


smartphone. Também dá acesso rápido a


recursos como "Modo Tablet" (que preenche


toda tela o menu Iniciar, deixando a interface


**parecida com a do Windows 8), Bluetooth,**


**Wi-fi, brilho da tela, modo avião, modo**


**noturno, notas e configurações do aparelho.**


**Novidade 04: Microsoft Hello e Passport**


Diga


adeus


às


senhas!


Você


poderá


desbloquear a tela do computador com


reconhecimento da face ou da íris ou leitura


digital. A tecnologia também será usada na


**autenticação de sites e apps. Para funcionar,**


**o hardware da máquina precisa oferecer**


**suporte à tecnologia.**


**Novidade 05: Áreas de Trabalho Virtuais**


O botão Visão de Tarefas na Barra de Tarefas


permite criar áreas de trabalho virtuais, que


poderão ter seus apps e widgets próprios,


como as páginas de apps de um smartphone.


O botão também funciona como um ALT +


TAB, que permite visualizar todos os apps e


**programas abertos. Deve ajudar quem**


**realiza muitas tarefas simultâneas.**


**Novidade 06: Novo Design de Apps**


Programas e apps tradicionais, como vídeo,


foto, música e e-mail ganharam uma reforma


no design. O resultado é uma bela interface


**que resulta em facilidade de uso. A maioria**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


13


176



<!-- Página 14 -->

**deles ganhou um menu vertical do lado**


**esquerdo, que permite executar tarefas**


**simples.**


**Novidade 07: Smartphones**


**Um app companheiro permite sincronizar o**


**smartphone com o computador, fazendo**


com que os aplicativos da Microsoft em


celulares estejam sempre atualizados com o


que acontece no computador e vice-versa.


Vale para Skype, Cortana, Office e outros.


Detalhe funciona não apenas com Windows


Phone, mas também com Android e iOS.


**Novidade 08: Mundo Xbox**


Com o app de Xbox, você terá acesso à Xbox


Live, o que permitirá manter o papo com os


amigos, procurar novos jogos e ficar de olho


**nas estatísticas diretamente no PC. Além**


**disso, você poderá fazer streaming de jogos**


**do**


**Xbox**


**One**


**diretamente**


**para**


**o**


**computador.**


**Novidade 09: Microsoft Edge**


**O Internet Explorer deu lugar a um**


**navegador novinho, o Microsoft Edge, que**


**está mais perto de navegadores modernos.**


Esse navegador apresenta um novo recurso


para


gerenciamento


de


abas,


oferece


bloqueio do Flash por padrão, oferece novas


opções ao baixar um arquivo, suporta o


Microsoft Pay, oferece uma ferramenta de


coleções de páginas web, possui leitor de e-


book, possui Jump Lists, oferece suporte a


extensões de outros navegadores, etc.


**Novidade 10: Organização da tela**


O recurso Snap permite dividir a tela até entre


quatro aplicativos, o que facilita a vida de


quem trabalha com muitas janelas abertas e


importantes ao mesmo tempo.


**Novidade 11: Fim dos Grupos Domésticos**


O Windows 10 não contempla mais os Grupos


Domésticos


(Home


Groups).


O


Grupo


Doméstico é um grupo de computadores em


uma rede doméstica que podem compartilhar


arquivos


e


impressoras.


Você


podia


compartilhar


imagens,


músicas,


vídeos,


documentos e impressoras com outras


pessoas do seu Grupo Doméstico. O Grupo


Doméstico estava disponível em outras


versões, mas foi retirado no Windows 10.


Ainda é possível compartilhar arquivos e


impressoras, porém não há mais esse


assistente.


**Novidade 12: Modo de Exibição**


O nome do modo de exibição Lado a Lado das


versões anteriores muda de nome para o


modo de exibição Blocos no Windows 10.


**(CIDASC – 2017) No contexto do Windows 10, o que é Cortana?**


a) É a central de notificações do Windows.


b) É um agente digital que ajuda o usuário a realizar tarefas.


c) É a central de configurações dos parâmetros do Windows.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


14


176



<!-- Página 15 -->

d) É a central de segurança do Windows, reunindo antivírus e firewall.


e) É a central do Windows que permite visualizar os aplicativos abertos e criar novas áreas


de trabalho.


**_______________________**


**Comentários: Cortana é um agente digital que ajuda o usuário a realizar tarefas (Letra B).**


**(AL/RO – 2018) João recebeu a tarefa de melhorar a administração das estações de**


trabalho sob sua responsabilidade. Essas estações possuem o sistema operacional


Windows 10 e, durante uma pesquisa, ele identificou um recurso chamado Windows


Hello, cuja funcionalidade é:


a) uma agente digital, que auxilia na realização de tarefas.


b) um navegador, que possibilita uma experiência de web mais rápida e segura de


realização de tarefas.


c) uma proteção abrangente, incluindo antivírus, firewall e Windows Defender.


d) a criação de desenhos, listas e notas autoadesivas.


e) uma credencial de acesso sem senha, que oferece um modo mais rápido e seguro de


desbloquear seus dispositivos.


**_______________________**


**Comentários: esse recurso funciona como uma credencial de acesso sem senha que oferece um modo mais rápido e seguro de**


desbloquear seus dispositivos Windows (Letra E).


**(FUNCABES – 2018) Analise as afirmações abaixo quanto às funcionalidades e**


aplicações presentes no Windows 10:


I Por ser um sistema operacional moderno, o Windows 10 só pode ser utilizado quando


está conectado à Internet;


II O painel de controle no Windows 10 foi substituído pela assistente virtual Cortana;


III O navegador de internet padrão no Windows 10 passou a ser o Google Chrome,


substituindo o Internet Explorer.


Estão corretas as afirmações:


a) I


b) I e III


c) II e III


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


15


176



<!-- Página 16 -->

d) Nenhuma das alternativas


**_______________________**


**Comentários: (I) Errado, ele pode ser utilizado sem conexão à Internet; (II) Errado, ambos coexistem; (III) Errado, foi substituído**


pelo Microsoft Edge (Letra D).


### Requisitos


INCIDÊNCIA EM PROVA: baixíssima


REQUISITOS MÍNIMOS


ARQUITETURA


x86 (32 Bits)


x64 (64 Bits)


PROCESSADOR


1 Ghz


1 Ghz


MEMÓRIA (RAM)


1 Gb


2 Gb


ESPAÇO LIVRE (HD)


16 Gb


20 Gb/32 Gb1


### Versões


INCIDÊNCIA EM PROVA: baixíssima


VERSÕES


DESCRIÇÃO


WINDOWS 10


HOME


O Windows 10 Home foi projetado para uso em PCs, tablets e PCs 2-em-1. Inclui todos os recursos


direcionados ao consumidor.


WINDOWS 10


PRO


O Windows 10 Pro inclui todos os recursos do Windows 10 Home, com recursos adicionais


voltados para ambientes de negócios, como o Active Directory, a Área de Trabalho Remota, o


BitLocker, o Hyper-V e o Windows Defender Device Guard.


WINDOWS 10


EDUCATION


O Windows 10 Education é distribuído através do Licenciamento por Volume Acadêmico. Essa


**versão possui alguns recursos a menos do que o Windows 10 Enterprise.**


WINDOWS 10


ENTERPRISE


O Windows 10 Enterprise fornece todos os recursos do Windows 10 Pro, com recursos adicionais


para ajudar com organizações baseadas em TI. O Windows 10 Enterprise é configurável em três


filiais, canal semestral, canal semestral (segmentado) e Windows Insider.


1 A partir da atualização 1903 de 19/05/2019, o requisito mínimo passou a ser 32Gb.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


16


176



<!-- Página 17 -->

# ÁREA DE TRABALHO


**INCIDÊNCIA EM PROVA: média**


Todo mundo tem sua mesa no trabalho! Tem aquela galera mais bagunceira que deixa a mesa com


pilhas e pilhas de documentos espalhados e tem aquela galera mais organizada que só coloca um


**porta-retrato da família e um ou outro recurso ou dispositivo mais utilizado. No Windows, nós**


**temos uma mesa de trabalho virtual que é o fundo da tela do seu monitor – também conhecido**


**como Área de Trabalho (ou Desktop).**


Você pode criar arquivos e pastas exatamente em cima de sua mesa de trabalho eletrônica,


**distribuí-los por toda a tela e eventualmente colocar uma foto da família no fundo. Cada programa**


**administra sua própria janela em cima da área de trabalho. O Windows inicia com uma área de**


**trabalho vazia, como se tivesse sido recentemente limpa. Algum tempo depois de você ter**


começado a trabalhar, sua área de trabalho começará a ser preenchida por ícones.


O que são ícones, professor? São pequenos botões que abrem seus arquivos ao clicar duas vezes


**sobre eles. Algumas pessoas deixam suas áreas de trabalho repletas de ícones para poderem ter**


**acesso mais fácil. Outras são mais organizadas: quando terminam de trabalhar em algo,**


armazenam em uma pasta ou deletam. Viram como a área de trabalho virtual é bem parecida com a


mesa do seu trabalho? A Área de Trabalho possui quatro componentes mostrados abaixo:


### PAPEL DE PAREDE


### BARRA DE TAREFAS


### ÍCONES E ATALHOS


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


17


176



<!-- Página 18 -->

### Papel de Parede


**INCIDÊNCIA EM PROVA: média**


**Um Plano de Fundo – também conhecido como Papel de Parede (Wallpaper) – é simplesmente a**


imagem que cobre a sua área de trabalho. Para alterá-lo, siga uma das instruções abaixo:


** Clique no Menu Iniciar e digite Painel de Controle. Selecione a categoria Aparência e**


**Personalização. Selecione Barra de Tarefas e Navegação e clique em Tela de Fundo.**


** Clique com o botão direito do mouse em uma área livre da Área de Trabalho e clique na opção**


**Personalizar. Após isso, escolha uma Tela de Fundo e selecione a opção desejada.**


** Clique no Menu Iniciar, depois em Configurações. Em seguida, clique em Personalização,**


**depois Tela de Fundo e escolha a imagem desejada.**


**(PC/SC – 2017) O MS Windows 10 Pro em português permite modificar itens de exibição**


como tela de fundo, tela de bloqueio e as cores do Windows. Esses itens podem ser


personalizados através das configurações do Windows (menu Iniciar ► Configurações),


selecionando a opção denominada:


a) Sistema.


b) Personalização.


c) Propriedades do Windows.


d) Resolução de tela.


e) Aparência.


**_______________________**


**Comentários: eles podem ser customizados por meio do caminho Iniciar > Configurações > Personalização (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


18


176



<!-- Página 19 -->

**A imagem abaixo mostra as opções de configuração e personalização: tela de fundo, cores, tela**


de bloqueio, temas, fontes, iniciar, barra de tarefas, entre outros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


19


176



<!-- Página 20 -->

### Ícones


**INCIDÊNCIA EM PROVA: baixa**


**Trata-se da representação gráfica utilizada para auxiliar a navegação em um sistema**


**computacional. Geralmente é utilizado para acessar um programa, um comando, um arquivo ou**


um atalho. Os ícones chamaram muita atenção quando do surgimento da Interface Gráfica nos


primeiros sistemas operacionais. Hoje em dia, tanto os computadores como os dispositivos móveis


utilizam ícones que facilitam o acesso a recursos.


E o atalho? Galera, o atalho basicamente é um link que pode ser criado para acessar diretamente


**algum item de forma mais fácil. Dentre esses itens, podemos ter locais de rede, arquivos, pastas,**


**computadores ou endereços da internet. Os ícones de atalho são representados com uma**


característica, uma seta no canto inferior esquerdo – temos vários exemplos na área de trabalho


exibida páginas atrás.


**(MDIC – 2014) No ambiente Windows, a criação de atalhos no desktop permite o acesso**


direto a um programa ou arquivo por meio de um ícone, sem que seja necessário utilizar


as entradas presentes no botão Iniciar.


**_______________________**


**Comentários: perfeito... os atalhos permitem acessar diretamente um programa ou arquivo (Correto).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


20


176



<!-- Página 21 -->

### Barra de Tarefas


**INCIDÊNCIA EM PROVA: média**


**Talvez um dos maiores truques do Windows seja a Barra de Tarefas, que foi redesenhada.**


Portanto, sempre que você utilizar mais de uma janela na área de trabalho, ocorre um grande


problema: programas e janelas tendem a cobrirem-se uns aos outros, dificultando localizá-los. Para


piorar um pouco mais as coisas, alguns programas como o Microsoft Edge e o Microsoft Word pode


ter, cada um, várias janelas abertas. Como é que você mantém controle disso tudo?


A solução adotada foi a Barra de Tarefas – uma área especial que controla o funcionamento de


todos os programas e janelas. Ela aparece por padrão na parte inferior da Área de Trabalho,


entretanto – caso não esteja fixada – pode ser deslocada para qualquer um dos quatro cantos da


**tela. Ela pode ser dividida basicamente em quatro partes: Botão Iniciar; Ícones Fixados; Área de**


**Notificação e Botão de Mostrar Área de Trabalho.**


**(CM/Araraquara – 2016) No Microsoft Windows 10 a barra longa horizontal que fica, por**


padrão, na parte inferior da tela e normalmente visível, é denominada tecnicamente pela


Microsoft como sendo:


a) barra de tarefas.


b) gadgets.


c) área de trabalho.


d) painel de controle.


**_______________________**


**Comentários: a barra longa horizontal na parte inferior da tela é denominada Barra de Tarefas (Letra A).**


**(IF/AC – 2013) No Windows 10, qual o local padrão da barra de tarefas na tela?**


a) Lateral Direita


b) Lateral Esquerda


c) Superior


d) Inferior


**_______________________**


**Comentários: o local da barra de tarefas na tela é na parte inferior (Letra D).**


### Botão iniciar


### Central de ações


### Área de notificação


### Caixa de pesquisa


### Visão de tarefas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


21


176



<!-- Página 22 -->

### Botão Iniciar


**INCIDÊNCIA EM PROVA: ALTA**


No Windows, praticamente tudo começa com o botão Iniciar e seu Menu. Esteja você pronto para


fazer o imposto de renda ou ler notícias, você começa clicando no botão Iniciar no canto inferior


**esquerdo da tela: o menu surge com uma lista dos seus programas e aplicativos. O Menu Iniciar do**


**Windows 10 difere bastante de seus predecessores – isso porque foi projetado para**


**computadores com área de trabalho e tablets touchscreen.**


**Você pode abri-lo também pressionando a Tecla Winkey**


**(aquela que tem o logotipo do Windows) ou CTRL + ESC. É**


possível


abrir


Menu,


Conta,


Explorador


de


Arquivos,


Configurações e ligar/desligar1 o computador. É possível também


visualizar uma lista de aplicativos em ordem alfabética e também


aqueles que são utilizamos com maior frequência.


**Vejamos o que significa cada um dos números: (1) Menu; (2)**


**Conta; (3) Explorador de Arquivos; (4) Configurações; (5)**


**Ligar/Desligar. Pode-se bloquear ou sair do seu computador,**


alternar para outra conta ou alterar a imagem da conta


selecionando sua imagem (ou o ícone Contas, se você ainda não


adicionou uma imagem pessoal) no lado esquerdo do menu Iniciar.


**Para fazer outras alterações no Menu Iniciar, selecione o botão Iniciar e selecione Configurações >**


**Personalização > Iniciar para alterar quais aplicativos e pastas são exibidos no menu Iniciar.**


**1 Há um comando chamado shutdown para desligar, reiniciar ou hibernar um computador. Para utilizá-lo, basta digitar shutdown no Prompt de**


Comando do Windows.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


22


176



<!-- Página 23 -->

**OPÇÕES**


**DESCRIÇÃO**


**SUSPENDER**


Este estado consome pouca energia – o computador é iniciado mais rapidamente e o


usuário volta de imediato ao ponto em que parou. Não é preciso se preocupar se vai


perder seu trabalho por esgotamento de bateria, pois o Windows salva


automaticamente todo o trabalho e desliga o computador se a bateria estiver com


pouca carga.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


23


176



<!-- Página 24 -->

**DESLIGAR**


Desliga seu computador ou dispositivo.


**REINICIAR**


Reinicia seu computador ou dispositivo.


**(IBGE – 2017) Observe os itens do Menu Iniciar do Windows 10 enumerados na figura a**


seguir.


Ao clicar no item número 4 (), será possível acessar a função:


a) Menu;


b) Conta;


c) Ligar/Desligar;


d) Configurações;


e) Explorador de Arquivos.


**_______________________**


**Comentários: o número 4 com ícone de uma engrenagem representa a função de Configurações (Letra D).**


**(BANPARÁ – 2018) As teclas de atalho para ativar o Botão Iniciar do Windows é:**


a) CTRL + C


b) CTRL + W


c) ALT + TAB


d) ALT + CTRL


e) CTRL + ESC


**_______________________**


**Comentários: o atalho para ativar o botão iniciar é o CTRL + ESC (Letra E).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


24


176


==3d76e4==



<!-- Página 25 -->

### Caixa de Pesquisa


**INCIDÊNCIA EM PROVA: baixa**


A Caixa de Pesquisa serve para que o usuário localize arquivos digitando apenas parte do nome ou


conteúdo destes – algumas palavras de um e-mail ou documento, o nome de um programa ou uma


**música ou quase qualquer coisa. Pressione Enter e o sistema operacional rapidamente a**


**encontrará para você. Galera, ela não estará exposta na Barra de Tarefas, mas basta pressionar**


**o atalho Winkey + S para ativá-la.**


**(Câmara de Natividade/RJ – 2017) O mais novo sistema operacional da Microsoft, o**


Windows 10, trouxe diversas novidades para seus usuários. São vários recursos


adicionados, que facilitam consideravelmente a vida de quem trabalha com ele, apesar


de ter mantido muitos dos recursos das versões anteriores. Um recurso bastante


interessante presente no Windows 10 (Configuração Local, Idioma Português-Brasil)


pode ser acessado utilizando-se da seguinte combinação de teclas: <WIN>+ <S>. A tecla


WIN fica na mesma direção da barra de espaços e pode ser chamada de “tecla Windows”,


uma vez que ela possui o símbolo do Windows. Assim, qual recurso é acessado com o uso


combinado das telas <WIN>+ <S>?


a) Exibir o menu Link rápido


b) Abrir a Central de Facilidade de Acesso.


c) Ativar a caixa de pesquisa da barra de tarefas.


d) Exibir a visão de tarefas de todas as janelas abertas.


**_______________________**


**Comentários: o atalho WIN + S ativa a Caixa de Pesquisa da Barra de Tarefas (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


25


176



<!-- Página 26 -->

### Visão de Tarefas


**INCIDÊNCIA EM PROVA: baixa**


**No Windows 10, você pode acessar a Visão de Tarefas – uma espécie de visualização**


**panorâmica do sistema na qual é possível pré-visualizar todas as janelas abertas e todas as**


**áreas de trabalho virtuais – múltiplas áreas de trabalho que organizam melhor as atividades do**


usuário. Sim, você pode criar diversas áreas de trabalho diferentes em seu computador e organizá-


las da maneira que achar melhor.


**Para acessar esta modalidade, utilize o atalho Winkey + Tab. Ela permite ao usuário localizar**


**rapidamente uma janela aberta, ocultar rapidamente todas as janelas e mostrar a área de**


**trabalho e gerenciar janelas em vários monitores ou desktops virtuais. Clicar no botão Visualizar**


Tarefas na Barra de Tarefas ou deslizar do lado esquerdo da tela exibe todas as janelas abertas e


permite que os usuários alternem entre elas ou alternem entre vários espaços de trabalho.


**(MPE/AL – 2018) O sistema operacional Windows 10 oferece uma barra de tarefas**


localizada, por padrão, na parte inferior da tela.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


26


176



<!-- Página 27 -->

O botão da barra de tarefas indicado pela seta é utilizado para:


a) organizar as janelas abertas em uma única pilha em leque.


b) minimizar/restaurar todas as janelas.


c) abrir todos os sites da barra de favoritos com um clique.


d) alternar do modo PC para tablete.


e) criar e gerenciar áreas de trabalho virtuais.


**_______________________**


**Comentários: o botão indicado pela seta é utilizado para criar e gerenciar áreas de trabalho virtuais (Letra E).**


**(CIDASC – 2017) Sobre a Visão de Tarefas do Windows 10, assinale a alternativa correta.**


a) Possibilita visualizar os aplicativos em execução pelo Windows e também criar áreas


de trabalho adicionais.


b) Tem como funcionalidade organizar as tarefas do usuário e conta com lembretes e


avisos sobre tarefas expiradas, por exemplo.


c) Lista os processos em execução pelo Windows com respectivas utilizações dos


recursos de hardware.


d) Detalha as tarefas internas do Windows para manter o sistema operacional


funcionando, incluindo rotinas de manutenção de disco rígido e segurança.


e) É um tipo de ajuda voltado à visualização dos novos recursos do Windows e visa


auxiliar o usuário a descobrir as novidades do Windows.


**_______________________**


**Comentários: a visão de tarefas possibilita visualizar os aplicativos em execução pelo Windows e também criar áreas de trabalho**


adicionais (Letra A).


**(CRF/MT – 2017) Com relação ao sistema operacional Windows 10, assinale a alternativa**


que exibe uma opção equivalente ao uso do botão Visão de Tarefas.


a) Alt + Tab


b) Shift + Ctrl


c) Win + Alt


d) Win + Tab


e) AltGr + Ctrl


**_______________________**


**Comentários: o atalho utilizado para exibir uma opção equivalente à Visão de Tarefas é o WIN + TAB (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


27


176



<!-- Página 28 -->

### Área de Notificação


**INCIDÊNCIA EM PROVA: média**


**A Área de Notificação está localizada na extremidade direita da barra de tarefas. Ela contém**


alguns ícones que você acabará utilizando com frequência: bateria, Wi-Fi, volume, Relógio e


Calendário e Central de Ações. Essa última fornece o status e as notificações sobre itens como


**e-mails recebidos, atualizações e conectividade de rede. Você pode alterar os ícones e as**


**notificações que aparecem aqui ou até mesmo ocultar alguns.**


Esse é o ícone da Central de Ações (Atalho: Winkey + A)!


**A Área de Notificação possui diversos ícones. É possível escolher qual deles será exibido**


ocultados, como Mídia Removível, Windows Defender, Nível de Energia, etc. Vejam abaixo:


### pessoas


### Mostrar os Itens ocultos


### onedrive


### Google drive


### Conexão de rede


### Volume de som


### Idioma do teclado


### Minimizar todas as janelas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


28


176



<!-- Página 29 -->

**(PC/RO – 2009) Qual a opção da barra de tarefas que exibe a hora e que, além de conter**


atalhos que forneçam acesso rápido a programas, como controle de volume e opções de


energia, exibe atalhos temporários que fornecem informações sobre o status de


determinadas atividades, como o envio de um documento para a impressora?


a) Painel de Controle.


b) Área de Notificação.


c) Iniciar.


d) Barra Inicialização rápida.


e) Gerenciador de Tarefas.


**_______________________**


**Comentários: a opção que exibe hora, controle de volume, opções de energia, entre outros é a Área de Notificação (Letra B).**


**(IBGE – 2017) No Windows 10, para abrir a Central de Ações, deve-se clicar no ícone:**


a)


b)


c)


d)


e)


**_______________________**


**Comentários: o ícone para abrir a Central de Ações é exibida na última opção (Letra E).**


**(MPE/AL – 2018) O sistema operacional Windows 10, que concentra todas as**


notificações de aplicativos, mensagens instantâneas, recebimento de novos e-mails e


alertas de redes sociais em um único utilitário, é denominado:


a) Windows defender.


b) Central de ações.


c) Histórico de arquivos.


d) Gerenciador de tarefas.


e) Painel de controle.


**_______________________**


**Comentários: o recurso que concentra notificações, mensagens, e-mails, alertas, etc é a Central de Ações (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


29


176



<!-- Página 30 -->

## JANELAS


**INCIDÊNCIA EM PROVA: ALTA**


Galera, o que significa mesmo Windows em português? Janelas! Por que? Porque o Windows exibe


**suas informações em janelas. Querem conhecer uma janela? Temos um exemplo de uma janela**


**típica na imagem acima. Observem que uma janela pode ser composta de diversos outros**


componentes que veremos a seguir. Vamos conhecer nos próximos tópicos a anatomia de uma


janela desse sistema operacional. Venham comigo...


Faixa de opções


Painel de navegação


Barra de status


Painel de visualização


Caixa de pesquisa


Barra de endereço


Barra de título


# ANATOMIA


# DE UMA


# JANELA


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


30


176



<!-- Página 31 -->

## Barra de Título


**INCIDÊNCIA EM PROVA: média**


**Encontrada na parte superior de praticamente qualquer janela, a Barra de Títulos geralmente**


**lista o nome do programa e o arquivo que está atualmente sendo executado. Apesar de discreta,**


ela funciona como um apoio conveniente para mover janelas em sua área de trabalho. Aponte para


a Barra de Títulos, mantenha pressionado o botão do mouse e mexa o mouse: a janela acompanhará


o movimento à medida que você move seu mouse.


**Outra possibilidade: clique duas vezes em uma área vazia da Barra de Títulos**


**e a janela será maximizada (caso já não esteja) ou retornará ao seu tamanho**


**original (caso esteja maximizada). Ao clicar com o botão direito do mouse em**


uma área vazia da Barra de Títulos, será aberto um Menu de Controle (também


chamado de Menu de Contexto) – como o mostrado ao lado (ALT + ESPAÇO).


**Do lado direito da Barra de Título, nós temos os botões de redimensionamento: Minimizar,**


**Restaurar/Maximizar e Fechar – como mostra a tabela abaixo. É possível também redimensionar**


as janelas livremente. Para tal, é suficiente posicionar o ponteiro do mouse em sua respectiva borda


até que o ponteiro assuma o formato de uma seta bidirecional e realizar o arrasto, modificando o


tamanho da janela. Entendido?


**BOTÕES DE**


**DIMENSIONAMENTO**


**DESCRIÇÃO**


**MINIMIZAR**


Esse botão é responsável por diminuir o tamanho da janela de modo que ela passe a


ser representada apenas como um botão na barra de tarefas.


**RESTAURAR TAMANHO**


Esse botão é responsável por exibir a janela com tamanho original, esse botão só


aparece quando a janela está maximizada.


**MAXIMIZAR**


Esse botão é responsável por aumentar o tamanho da janela de modo que ela preencha


toda a área de trabalho. Esse botão só aparece quando a janela está restaurada.


**FECHAR**


Esse botão é responsável por fechar a janela (ALT + F4).


**(CIDASC – 2017) Assinale a alternativa que permite maximizar uma janela do MS Excel**


2016 em um sistema operacional Windows 10.


a) Clicar em Exibir Maximizar


b) Clicar em Arquivo Maximizar janela


c) Clicar em Exibir Redimensionar janela


d) Clicar em Arquivo Redimensionar janela


e) Duplo clique sobre a barra de título do MS Excel (barra superior)


**_______________________**


**Comentários: para maximizar uma janela, basta dar um duplo clique sobre a Barra de Título do MS-Excel (Letra E).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


31


176



<!-- Página 32 -->

## Faixa de Opções (Ribbon)


**INCIDÊNCIA EM PROVA: média**


A Faixa de Opções é aquele conjunto de opções de funcionalidades exibidas na parte superior e


agrupadas por temas para que os usuários localizem as ferramentas com mais facilidade. Existem


**três componentes fundamentais na Faixa de Opções, quais sejam: Guias, Grupos e Botões de**


**Ação/Comandos. Basicamente, Guias são compostas por Grupos, que são compostos por Botões**


de Ação ou Comandos – como mostra a imagem abaixo.


**Cada guia representa uma área e contém comandos reunidos por grupos de funcionalidades em**


**comum. Como assim, professor? Vejam só: na Guia Exibir, nós temos os comandos que tratam de**


tudo que será apresentado ou não em uma pasta. Essa guia é dividida em grupos, como Painéis,


Layout, Exibição Atual e Mostrar/Ocultar. E, dentro do Grupo, nós temos vários comandos de


funcionalidades em comum.


Por fim, é importante dizer que a Faixa de Opções é ajustável de acordo com o tamanho disponível


**de tela; ela é inteligente, no sentido de que é capaz de exibir os comandos mais utilizados.**


# Guias


# Grupos


# Botões de


# Ação/Comandos


### GUIAS


### GRUPOS


### comandos


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


32


176



<!-- Página 33 -->

## Barra de Endereço


**INCIDÊNCIA EM PROVA: baixa**


**Assim como a Barra de Endereço de um Navegador Web relaciona o endereço de um site na**


**web, a Barra de Endereço do Windows exibe o endereço da sua atual pasta – sua localização**


**dentro do seu computador. Ela ainda permite digitar o endereço de um recurso, de um Servidor**


FTP ou até mesmo uma página web. Vocês sabiam disso? Digitem aí o endereço de uma página


qualquer na Barra de Endereço de uma pasta e ela invocará a execução do navegador padrão.


Sabe o que é mais legal ainda? Se vocês fizerem o contrário, também dá certo – é bidirecional! Como


assim, professor? Eu havia dito que se vocês digitassem o endereço de uma página web na Barra de


Endereços de uma pasta do Explorador de Arquivos, o navegador padrão seria invocado e abriria a


**página requisitada. Já se vocês escreverem o endereço de uma pasta na Barra de Endereços do**


**navegador padrão, será aberta uma pasta do Explorador de Arquivos ou no próprio navegador.**


**(PRODEST/ES – 2014) No Explorador de Arquivos, presente no sistema operacional**


Windows 10, o local no qual se digita o endereço da pasta ou do arquivo que se deseja


localizar é denominado:


a) Barra de buscas


b) Barra de endereço.


c) Barra de ferramentas.


d) Barra de tarefas.


e) Menu de buscas.


**_______________________**


**Comentários: o local no qual se digita o endereço de uma pasta ou arquivo é a Barra de Endereços (Letra B).**


Galera, do lado esquerdo da barra de endereços, nós podemos visualizar os botões de navegação –


exibidos na imagem a seguir.


**Trata-se basicamente dos botões de Voltar e Avançar! Essas duas setas controlam sua procura**


**por pastas em seu computador. O Botão Voltar  retorna à pasta que você acabou de visitar e o**


**Botão Avançar  traz você de volta. Você pode clicar na minúscula seta à direita da seta Avançar**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


33


176



<!-- Página 34 -->

**para ver uma lista de pastas que você visitou anteriormente (como um histórico). Por fim, o Botão**


**Acima ↑ direciona à pasta de nível anterior ao da pasta atual.**


**(TJ/SP – 2018) A seguir, é apresentada uma parte do Explorador de Arquivos do**


Windows 10.


A seta para cima presente antes da Barra de Endereço se destina a


a) levar à tela seguinte.


b) levar ao nível acima do atual, ou seja, Este Computador.


c) desfazer a última ação realizada.


d) levar à tela anterior.


e) levar ao nível abaixo do atual Downloads, se existir.


**_______________________**


**Comentários: essa setinha para cima permite abrir a pasta que estiver um nível acima do nível atual. Notem que a pasta aberta**


atualmente é o caminho Este Computador > Downloads. Logo, ao se clicar nessa seta, será aberto o caminho Este Computador


(Letra B).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


34


176


==3d76e4==



<!-- Página 35 -->

## Caixa de Pesquisa


**INCIDÊNCIA EM PROVA: baixa**


**A Caixa de Pesquisa, localizada ao lado direito da Barra de Endereços, tem a função de realizar**


**uma busca rápida por programas ou arquivos no computador. Para pesquisar por um arquivo,**


basta abrir uma pasta como ponto de partida de sua pesquisa, clicar na caixa de pesquisa e começar


a digitar o termo desejado. Ela filtrará a exibição imediatamente à medida que o texto é digitado


pelo usuário. Bacana? Exercícios...


**(PC/SC – 2014) A caixa de pesquisa fica localizada na parte superior da janela de pastas.**


A pesquisa é iniciada assim que o usuário começa a digitar dentro da caixa.


**_______________________**


**Comentários: perfeito... a caixa de pesquisa fica localizada na parte superior e é exibida quando o usuário começar a digitar algo**


dentro da cixa (Correto).


**(TJ/SP – 2014) No sistema operacional Windows 10, uma das maneiras de encontrar**


algum programa ou aplicativo disponível no computador é:


a) digitar o nome do programa ou aplicativo na Barra de Pesquisa do Edge.


b) pressionar a tecla do logotipo do Windows + P, que provocará a exibição de todos os


programas disponíveis.


c) selecionar o ícone Busca de Programas no Painel de Controle e digitar o nome do


programa ou aplicativo.


d) selecionar o ícone Programas e Aplicativos na Barra de Tarefas, que exibe todos os


programas ou aplicativos instalados.


e) digitar o nome do programa ou aplicativo na Caixa de Pesquisa na Barra de Tarefas.


**_______________________**


**Comentários: para encontrar algum programa ou aplicativo, deve-se digitar o nome do programa ou aplicativo na Caixa de**


Pesquisa da Barra de Tarefas (Letra E).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


35


176



<!-- Página 36 -->

## Painel de Navegação


**INCIDÊNCIA EM PROVA: baixa**


Localizado na lateral esquerda de cada pasta, o Painel de Navegação contém basicamente três


**partes: Acesso Rápido, OneDrive e Este Computador. Em computadores conectados a uma rede,**


**também aparecerá o ícone de Rede. O usuário poderá clicar em qualquer uma dessas seções e a**


parte à direita da tela exibirá o conteúdo contido naquele item. Vamos ver isso em detalhes esses


componentes do Painel de Navegação:


**PASTAS**


**DESCRIÇÃO**


**ACESSO RÁPIDO**


Chamado anteriormente de Favoritos, serve como atalho para abrir os itens que são


acessados com mais frequência no Windows: Área de Trabalho, Downloads, Documentos e


**Fotos. Além disso, é possível fixar as pastas favoritas e acessar aquelas usadas recentemente.**


**ONEDRIVE**


Este espaço gratuito de armazenamento online foi dado a você pela Microsoft quando você


criou uma conta da Microsoft. Como ele é protegido por senha e é online, é tentador enchê-


lo com seus arquivos favoritos para acessar de qualquer computador. No entanto, não o


encha muito: quando seus arquivos ultrapassam 15 Gb, a Microsoft pede seu cartão de


**crédito para aumentar o limite de armazenamento.**


**ESTE COMPUTADOR**


Esta seção dá acesso a todas as pastas e discos do computador. Aqui você encontrará fácil


acesso para: Área de Trabalho, Documentos, Downloads, Música, Fotos, Vídeos, Disco Local


(C:) e Drives de Disco.


**REDE**


Caso o seu computador esteja conectado a uma rede doméstica, um clique no item Rede


remeterá a uma tela que dá acesso a outros computadores. A partir daí, você poderá


**compartilhar arquivos e dispositivos.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


36


176



<!-- Página 37 -->

## Painel de Visualização


**INCIDÊNCIA EM PROVA: média**


**O Painel de Visualização – localizado do lado direito de uma janela – permite visualizar o**


**conteúdo de um arquivo sem a necessidade de abri-lo. É como uma prévia do arquivo! Vejam na**


imagem abaixo que eu cliquei em um arquivo e ele imediatamente apareceu ao lado sem que eu


precisasse abri-lo. Notem que eu estou visualizando um arquivo em PDF, mas poderia ser arquivo


do Word, uma imagem, entre outros. Bacana, não é?


**(TJ/SP – 2014) No sistema operacional Windows 10, o Painel de Visualização permite**


visualizar o conteúdo de um arquivo sem a necessidade de abri-lo, desde que ele tenha


sido gerado pelo MS-Office.


**_______________________**


**Comentários: pode ser visualizado diversos tipos de arquivo e não apenas aqueles gerados pelo MS-Office (Errado).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


37


176



<!-- Página 38 -->

## Painel de Detalhes


**INCIDÊNCIA EM PROVA: baixa**


**O Painel de Detalhes – localizado na mesma posição do Painel de Visualização – permite**


**visualizar detalhes ou metadados (dados sobre dados) sobre um arquivo sem a necessidade de**


**efetivamente abri-lo. Vejam na imagem abaixo que eu apenas cliquei sobre um arquivo e ele**


imediatamente apresentou ao lado uma série de informações, tais como formato do arquivo, data


de criação, tamanho, dimensões, entre outros.


Como o Painel de Visualização e o Painel de Detalhes se localizam no mesmo lugar, eles não podem


ser exibidos simultaneamente: você escolhe ou um ou outro. Ok?


**(Itaipu Binacional – 2017) Os arquivos armazenados no computador possuem**


características específicas. No “Explorador de Arquivos” do Windows 10, na guia “Exibir”,


que opção deve ser acionada para serem visualizadas informações complementares


relativas a um arquivo do Word, PowerPoint ou Excel selecionado pelo usuário?


a) Painel de Navegação.


b) Painel de Visualização.


c) Painel de Detalhes.


d) Classificar por.


e) Itens ocultos.


**_______________________**


**Comentários: a opção que deve ser acionada para visualizar informações complementares é o Painel de Detalhes (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


38


176



<!-- Página 39 -->

## Alternância entre Janelas


**INCIDÊNCIA EM PROVA: média**


**O Windows desde as primeiras versões permite alternar entre janelas de programas abertos**


**através da combinação de teclas ALT + TAB. Nesse caso, aparece uma caixa de diálogo com os**


ícones das janelas ou programas que estão abertos – como na imagem acima. Já a combinação de


teclas ALT + ESC, em qualquer versão, alterna diretamente as janelas, porém sem exibir nenhuma


caixa de diálogo. Entendido?


**(CRMV/RJ – 2014) Um profissional do Conselho Regional de Medicina Veterinária está**


trabalhando em um notebook com sistema operacional Windows 10, versão em


português. Neste momento, ele está com três programas abertos em esquema de


concorrência, alternando o acesso a um texto no Word, a uma planilha no Excel e a um


site no browser Firefox Mozilla. Essa alternância é realizada por meio da escolha do


programa desejado em uma janela de diálogo, mostrada na tela quando se executa o


seguinte atalho de teclado:


a) Alt + Tab


b) Alt + Home


c) Alt + Ctrl


d) Ctrl + Home


e) Ctrl + Tab.


**_______________________**


**Comentários: o atalho utilizado para alternar entre janelas é o ALT + TAB (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


39


176



<!-- Página 40 -->

## Snap


**INCIDÊNCIA EM PROVA: baixa**


**Galera, vocês sabem qual é uma das traduções de Snap? Estalo de dedos! O Snap representa um**


**método de redimensionar as janelas abertas, simplesmente arrastando-as para as bordas da**


**tela (é como se você estalasse os dedos e as janelas se reorganizassem). Dependendo de onde você**


arrastar uma janela, será possível expandi-la verticalmente, colocá-la na tela inteira ou exibi-la lado


a lado com outra janela. É possível utilizar alguns atalhos:


** WINKEY + → [seta para direita]**


** WINKEY + ← [seta para esquerda]**


** WINKEY + ↑ [seta para cima]**


** WINKEY + ↓ [seta para baixo]**


**(COSANPA – 2017) O recurso presente no Microsoft Windows 10 (instalação padrão) que**


possibilita o redimensionamento das janelas, permitindo, por meio do mouse ou do


teclado, organizá-las rapidamente dentro da área de trabalho é o:


a) SNAP.


b) GADGET.


c) MPA.


d) AERO.


**_______________________**


**Comentários: o recurso que possibilita o redimensionamento das janelas permitindo sua reorganização é o Snap (Letra A).**


**(MPE/SE – 2010 – Adaptado) No Windows 10 pode-se trabalhar com duas janelas ao**


mesmo tempo, arrastando e redimensionando-as para as bordas da tela por meio do


recurso:


a) Aero Shake.


b) Aero Peek.


c) Gadget.


d) Touch.


e) Snap.


**_______________________**


**Comentários: o recurso que permite trabalhar com duas janelas ao mesmo tempo, arrastando e redimensionando as bordas é**


o Snap (Letra E).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


40


176



<!-- Página 41 -->

## PAINEL DE CONTROLE


## Conceitos Básicos


**INCIDÊNCIA EM PROVA: Altíssima**


**O Painel de Controle do Windows 10 pode ser exibido em três modos, modo ícones pequenos,**


**modo ícones grandes e modo categoria, sendo este o padrão. O modo de exibição por categorias**


apresenta oito categorias em que as principais tarefas estão disponíveis sob o nome da respectiva


categoria – veremos todas elas abaixo. Galera, a maioria das questões pergunta apenas qual é a


categoria de determinada subcategoria ou a subcategoria de determinada categoria.


### Da mesma forma que o painel de controle de um avião permite configurar os parâmetros do avião, o painel de


## controle do Windows permite configurar os parâmetros do sistema operacional.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


41


176



<!-- Página 42 -->

## Sistema e Segurança


**INCIDÊNCIA EM PROVA: ALTA**


Como um Opala 71, o Windows precisa de manutenção ocasional. Nesta categoria, é possível


descobrir como acelerar o Windows, liberar espaço no disco rígido, fazer backup dos seus dados,


criar um ponto de restauração, desfragmentar o disco, tratar do Firewall do Windows, do Windows


**Defender e do Controle Parental. Enfim, trata de um bocado de configurações do sistema,**


**opções de segurança e ferramentas administrativas.**


**(METRÔ DF – 2014 – Adaptado) O painel de controle é responsável por alterar as**


configurações do Windows 10. Considerando essa informação, assinale a alternativa que


indica em que categoria está disponível a opção de fazer uma cópia de segurança


(backup).


a) Hardware e sons.


b) Discos e armazenamento.


c) Contas de usuário.


d) Sistema e segurança.


e) Programas.


**_______________________**


**Comentários: a categoria utilizada para fazer uma cópia de segurança é a categoria de Sistema e Segurança (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


42


176



<!-- Página 43 -->

## Rede e Internet


**INCIDÊNCIA EM PROVA: baixa**


**A categoria Rede e Internet permite visualizar o status de sua rede; configurar uma conexão de**


banda larga, discada ou VPN; permite configurar um roteador ou ponto de acesso; permite


solucionar problemas de rede; permite diagnosticar e reparar problemas de rede ou obter


informações sobre como solucionar problemas; permite alterar configurações de um adaptador de


rede e alterar configurações de compartilhamento avançado.


**É possível também configurar propriedades de internet, navegação e cookies, além de**


**configurações de envio de arquivo utilizando infravermelho. Bacana? Seguindo...**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


43


176



<!-- Página 44 -->

## Hardware e Sons


**INCIDÊNCIA EM PROVA: média**


**Nessa categoria, é possível tratar da configuração de diversos dispositivos periféricos; adicionar**


dispositivos; configurar impressoras e mouses; alterar configurações padrão para mídia ou


dispositivos; reproduzir CDs ou outras mídias automaticamente; ajustar configurações de som;


ajustar volume e alterar sons do sistema; gerenciar os dispositivos de áudio; alterar configurações


de economia de energia; funcionamento de botões de energia; entre outros.


**(SABESP – 2018) Um usuário que possui perfil de administrador em um computador**


com o Windows 10, em português, percebeu que, apesar de seu computador estar


conectado fisicamente à impressora, ela não aparecia como opção para impressão de


documentos no Microsoft Word e em outros softwares, pois não estava instalada no


Windows. Uma maneira rápida de instalar a impressora é a partir da opção:


a) Hardware e Sons, acessada no Painel de Controle.


b) Sistema e Segurança, acessada no Painel de Controle.


c) Impressoras e Dispositivos, acessada nas Ferramentas Administrativas.


d) Instalar Impressora, acessada a partir do botão Iniciar.


e) Rede e Impressora, acessada a partir do Painel de Controle.


**_______________________**


**Comentários: a categoria útil para instalar uma impressora é a categoria Hardware e Sons (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


44


176



<!-- Página 45 -->

## Programas


**INCIDÊNCIA EM PROVA: ALTA**


**A categoria Programas permite desinstalar um programa; ativar ou desativar recursos do**


Windows; exibir atualizações instaladas; executar programas criados para versões anteriores do


Windows; alterar as configurações padrão para a mídia ou dispositivos; exibir configurações do


Painel de Controle do Java; entre outros. Quem nunca instalou algo, se arrependeu e foi correr para


desinstalar? É por aqui...


**(Prefeitura de Goiânia/GO – 2016) Qual é o item que deve ser acessado no Painel de**


Controle do Sistema Operacional Windows 10 para desinstalar ou alterar um programa?


a) Ferramentas Administrativas.


b) Gerenciador de Dispositivos.


c) Programas e Recursos.


d) Segurança e Manutenção.


**_______________________**


**Comentários: a categoria utilizada para desinstalar ou alterar um programa é a categoria Programas e Recursos (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


45


176



<!-- Página 46 -->

## Contas de Usuário


**INCIDÊNCIA EM PROVA: baixa**


**A categoria de Contas de Usuário permite alterar o nome e tipo de conta; remover contas de**


usuário; exibir e excluir informações de logon salvas para sites, aplicativos conectados e redes;


configurar propriedades de perfil de usuário avançado; alterar variáveis de ambiente; alterar


configurações de e-mail; entre outros. Caso você compartilhe seu computador com outras pessoas


e não quer misturar as coisas, é aqui que você criará novas contas.


**(CRMV/SC – 2017) Para configurar uma conta de correio eletrônico no Microsoft**


Outlook, utilizando-se do Painel de Controle do Windows 10, dentro do mesmo o usuário


deverá entrar na seção:


a) Rede e Internet.


b) Contas de Usuário.


c) Aparência e Personalização.


d) Sistema e Segurança.


**_______________________**


**Comentários: a configuração de contas de correio eletrônico se dá por meio da categoria Contas de Usuário (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


46


176


==3d76e4==



<!-- Página 47 -->

## Aparência e Personalização


**INCIDÊNCIA EM PROVA: baixa**


**Permite alterar propriedades de navegação e barra de tarefas; permite configurar a central de**


facilidade de acesso; acomodar deficiência visual; utilizar leitor de tela; ativar teclas de fácil acesso;


ativar ou desativar o alto contraste; alterar opções do explorador de arquivos; especificar o clique


simples ou duplo para abrir; mostrar pastas e arquivos ocultos; visualizar, excluir ou mostrar e


ocultar fontes; alterar configurações de fontes; entre outros.


**(UFRB – 2013 – Adaptado) A figura apresenta a Página Inicial do Painel de Controle do**


Windows 10. Em qual categoria se encontra a configuração de opções de pasta, como,


por exemplo, configurar os modos de exibição de pastas?


a) Sistema e Segurança.


b) Contas de Usuário e Segurança Familiar.


c) Rede e Internet.


d) Aparência e Personalização.


**e) Hardware e Sons.**


**_______________________**


**Comentários: a categoria que permite configurar opções de pastas é a categoria Aparência e Personalização (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


47


176



<!-- Página 48 -->

## Relógio e Região


**INCIDÊNCIA EM PROVA: média**


**Essa categoria permite alterar as configurações de data, hora, idioma, fuso horário e região no**


**Windows. Você pode adicionar relógios adicionais com fusos diferentes, alterar o formato utilizado**


de data e hora, entre outros. Nas versões anteriores, essa opção era chamada de Relógio, Idioma e


Região.


**(UFGD – 2014 – Adaptada) Utilizando o sistema operacional Windows 10 instalação**


padrão português Brasil, acessando o Painel de controle, este exibido por categoria, qual


**categoria o usuário deve acessar para alterar o teclado ou outros métodos de entrada?**


a) Aparência e Personalização.


b) Rede e Internet.


c) Facilidade de Acesso.


d) Relógio e Região.


e) Programas.


**_______________________**


**Comentários: encontra-se em Painel de Controle > Relógio e Região > Região > Preferências de Idioma. Na opção de Facilidade**


de Acesso também é possível alterar característica do teclado em relação à acessibilidade, mas não os métodos de entrada


(Letra D).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


48


176



<!-- Página 49 -->

## Facilidade de Acesso


**INCIDÊNCIA EM PROVA: média**


**Na categoria Facilidade de Acesso, permite-se que o Windows sugira configurações; otimizar**


exibição visual; substituir os sons por indicações visuais; alterar o funcionamento do mouse; alterar


o funcionamento do teclado; iniciar o reconhecimento de fala; configurar microfone; entre outros.


Aqui você pode configurar a lupa, o teclado virtual, o narrador, o alto contraste, entre outros. Essa


categoria é bastante utilizada por pessoas com necessidades especiais (cegos, surdos, etc).


**(Prefeitura de Torres/RS – 2016) São itens de facilidade de acesso do Windows 10:**


I. Tradutor. II. Narrador.


III. Lupa. IV. Alto Contraste.


Quais estão corretos?


a) Apenas I e II.


b) Apenas II e III.


c) Apenas I, II e III.


d) Apenas II, III e IV.


e) I, II, III e IV.


**_______________________**


**Comentários: os itens de facilidade de acesso (acessibilidade) são Narrador, Lupa e Alto Contraste (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


49


176



<!-- Página 50 -->

# IMPORTANTE


**Uma novidade do Windows 10 foi a janela de Configurações! Ela foi projetada para ser bem mais**


**amigável e parecida com o Painel de Controle que acabamos de ver. Ao abri-la, o usuário se**


depara com ícones autoexplicativos e seções que abordam todos os ajustes que você porventura


queira fazer em seu computador, tais como customizações do sistema, dispositivos conectados,


redes sem fio, perfis, idiomas, recursos de acessibilidade, opções de privacidade, backup, etc.


**ATALHO: Winkey + I**


**A janela de Configurações é bem semelhante ao Painel de Controle e engloba todos os recursos**


**dele, mas com uma interface bem mais limpa e adaptada ao estilo visual minimalista do**


**Windows 10. Além disso, ela conta com algumas funcionalidades inexistentes no antigo painel,**


como configuração da Cortana, sensor de armazenamento e um utilitário inédito que mostra o peso


de cada app baixado na Loja, permitindo que você exclua os mais pesados ou desnecessários.


Sendo assim, a nova janela de Configurações tem tudo para substituir por completo o Painel de


Controle clássico, e é bem provável que ela faça isso na edição final do Windows 10. Dizem que a


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


50


176



<!-- Página 51 -->

Microsoft só manteve o antigo Painel de Controle por receio de bugs que pudessem afetar a


**experiência dos usuários com a nova ferramenta. Sendo assim, é bom já ir se despedindo do**


**Painel de Controle e se acostumando a janela de Configurações :)**


Por fim, é interessante mencionar que é possível sincronizar configurações entre dispositivos que


utilizem a mesma conta da Microsoft (Configurações > Personalização > Sincronizar Configurações


ou Configurações > Contas > Sincronizar Configurações). É possível sincronizar preferências de


idioma, temas de cor, planos de fundo, definições do dispositivo (como opções de impressoras e


**mouses), definições do explorador de arquivos, preferências de notificação e, até mesmo, senhas.**


**(AL/RO – 2018) Aurélio trabalha no setor de sistemas operacionais de uma empresa de**


tecnologia e opera diariamente o sistema operacional Windows 10 que possui um


recurso de janela de Configurações. Aurélio, para interagir com essa janela por meio de


um atalho de teclado, pressiona simultaneamente as teclas:


a) Windows + I


b) Windows + C


c) Windows + K


d) Windows + R


e) Windows + G


**_______________________**


**Comentários: o atalho utilizado para acessar a janela de configurações é o Windows + I (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


51


176



<!-- Página 52 -->

**(Prefeitura de Damião/PB – 2019) No sistema operacional Windows® 10, a Microsoft®**


“escondeu” o Painel de Controle na tentativa de tornar o sistema mais intuitivo e mais


próximo dos sistemas de smartphone, tentando com isso criar um único sistema para


atender a qualquer dispositivo, mas o Painel de Controle ainda existe na interface.


Assinale abaixo o nome da ferramenta que a Microsoft incluiu para substituir o uso do já


citado Painel de Controle:


a) Configurações.


b) Facilidade de Acesso.


c) Personalização.


d) Hardware.


e) Gerenciador de Tarefas.


**_______________________**


**Comentários: a ferramenta que surgiu para substituir o Painel de Controle é a ferramenta de Configurações (Letra A).**


**(Prefeitura de Taubaté/SP – 2019) No Windows 10 que teclas de atalho utilizo para abrir**


as Configurações do Windows?


a) WINDOWS + C


b) WINDOWS + I


c) WINDOWS + S


d) Nenhuma das alternativas.


**_______________________**


**Comentários: o atalho utilizado para abrir as Configurações é o Windows + I (Letra B).**


**(PRF – 2021) No Windows, ainda que seja possível compartilhar configurações – como**


plano de fundo e histórico de navegação do Internet Explorer – entre computadores que


utilizem a mesma conta em outras máquinas com Windows 10, não é permitido, em


razão de segurança, o compartilhamento de senhas.


**_______________________**


**Comentários: na verdade, é permitido – sim – realizar o compartilhamento de configurações como senhas (Errado).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


52


176



<!-- Página 53 -->

## GERENCIAMENTO DE ARQUIVOS E PASTAS


## Arquivos


INCIDÊNCIA EM PROVA: ALTA


**Um arquivo é uma coletânea de dados gravados em uma mídia para restauração posterior.**


Existem diferentes tipos de arquivos: imagens, músicas, vídeos, textos, planilhas, bancos de dados,


programas, enfim... qualquer informação manipulada pela máquina – quando salva – torna-se um


arquivo. Os arquivos são representados por nomes (é recomendável que seja um nome sugestivo)


e uma extensão, separados por um ponto (Ex: diego.jpg).


Embora a extensão não seja obrigatória, é


recomendável visto que ela estabelece o


vínculo do arquivo com o aplicativo de


origem, possibilitando sua abertura de


forma prática através de um clique duplo.


**Caso o arquivo armazenado não possua**


**extensão, será representado por um**


**ícone de uma folha em branco para**


**indicar que não foi reconhecido. Dessa**


maneira, ao tentar se executar o arquivo,


como o mesmo é de formato não


identificado, o usuário será obrigado a


escolher o aplicativo que será executado


para abrir o arquivo conforme janela ao


lado (Abrir com).


Caso o usuário esqueça qual o aplicativo que originou o arquivo, o tipo de dado do arquivo, o mesmo


poderá tornar-se inutilizável, inclusive esta é a advertência que o Windows dá ao excluir uma


extensão de um nome de arquivo já existente:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


53


176



<!-- Página 54 -->

## Pastas e Diretórios


INCIDÊNCIA EM PROVA: ALTA


O diretório é uma terminologia mais antiga, oriunda do DOS (Disk


Operating System – utilizado principalmente nas décadas de 80, antes


do MS-Windows) que posteriormente passou a ser tratado como pasta


e hoje são equivalentes no MS-Windows. Uma pasta é um local para


guardar arquivos, dando origem a uma hierarquia organizada como


**uma árvore, chamada árvore de diretórios. Cada arquivo dentro da**


**hierarquia de diretórios pode ser especificado fornecendo-se o**


**caminho a partir do topo da hierarquia, conhecido como diretório**


**raiz. O caminho (Path Name) forma uma lista de diretórios que deve**


ser percorrida a partir do diretório raiz para chegar até o arquivo,


separados por barra invertida ou contra-barra (\).


No fragmento extraído da Barra de Endereços da janela do Explorador de Arquivos podemos


**visualizar um caminho, em que E: representa a pasta raiz, Google Drive é uma pasta, Perfil**


**Profissional é uma subpasta e assim sucessivamente até chegarmos ao recurso que estará sendo**


acessado, sendo pasta ou arquivo. A pasta raiz, ou diretório raiz, não possuiu um nome e, sim, uma


letra representando a unidade de disco conforme padrão a seguir:


UNIDADE DE DISCO


MÍDIA PADRÃO


EXEMPLO


A:


Disquete


B:


Disquete


C:


Disco Rígido (Em geral, Windows)


D:


Não há padrão definido a partir de D:


O nome que pode preceder a letra não é utilizado nas representações do sistema de arquivos,


**servindo apenas como um rótulo (label) para o disco. Galera, a partir do MS-Windows 95, o**


**sistema operacional passou a suportar nomes grandes para representar arquivos e pastas. A**


limitação até o MS Windows XP era de 255 caracteres, tendo sido cobrado em diversas provas, para


cada nome de arquivo ou pasta.


**No Windows 7, a limitação passou a ser do nome do caminho e não mais do nome do arquivo.**


O caminho passou a estar limitado a 260 bytes ou caracteres (e atualmente o Windows 10 permite


retirar esse limite de caracteres). Observem no exemplo apresentado a seguir que o caminho acima


possui 84 caracteres. Dessa forma, o nome de algum arquivo dentro dessa pasta só poderia ter,


teoricamente, no máximo 176 caracteres. Cuidado ao fazer questões desatualizadas!


E:\Google Drive\Perfil Profissional\Estratégia Concursos - 2. Engenharia de Software


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


54


176



<!-- Página 55 -->

## Caracteres Inválidos


INCIDÊNCIA EM PROVA: Altíssima


O bonequinho assexuado abaixo ajuda a memorizar os nove caracteres inválidos que não podem


ser utilizados em nomes de arquivos e pastas no sistema de arquivos do Windows:


CaractereS INVÁLIDOS


SÍMBOL


O


REPRESENTAÇÃO


BONECO


ASPAS


“


Cabelo do boneco


DOIS-PONTOS


:


Olhos do boneco (deitado)


ASTERISCO


*


Boca do boneco


MENOR QUE


<


Braço esquerdo do boneco


PIPE


|


Corpo do boneco ou barra vertical


MAIOR QUE


>


Braço direito do boneco


BARRA


/


Perna esquerda do boneco


BARRA INVERTIDA


\


Perna direita do boneco


INTERROGAÇÃO


?


Sexo indefinido do boneco


**(CRQ/RS – 2017) Um usuário, ao tentar atribuir um nome a uma pasta no Desktop do**


programa Microsoft Windows 10 Professional, teve a seguinte imagem exibida em tela:


Os caracteres dessa imagem são chamados de:


a) Formatação.


b) Indução.


c) Inválidos.


d) Edição.


e) Exibição.


**_______________________**


**Comentários: os caracteres apresentados na imagem são proibidos, portanto são chamados de Caracteres Inválidos (Letra C).**


**(Câmara dos Deputados – 2012) No ambiente Windows, os caracteres *, / e \ não são**


permitidos na atribuição de nomes de arquivos, pois são considerados caracteres


especiais empregados, por exemplo, em comandos para a execução de tarefas


específicas.


**_______________________**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


55


176


==3d76e4==



<!-- Página 56 -->

**Comentários: eles realmente não são permitidos porque são caracteres especiais (Correto).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


56


176



<!-- Página 57 -->

## Manipulação de Arquivos por Comandos


INCIDÊNCIA EM PROVA: baixa


**O Gerenciamento de Arquivos no Windows pode se dar por intermédio do Prompt de**


**Comandos, em que se faz necessário o conhecimento acerca de comandos do saudoso MS-DOS**


(primeiro sistema operacional da Microsoft) a serem digitados em uma interface preta, baseada em


**texto e não muito amigável. Para acessá-lo, basta pressionar WINKEY + R e digitar cmd na caixa de**


diálogo que aparecerá. Vejam como ele é bonito e moderno...


PRINCIPAIS


COMANDOS


DESCRIÇÃO


CD


Troca (entra e sai) de diretório.


DIR


Lista arquivos e pastas de um diretório (obs: por padrão, não exibe pastas ocultos).


COPY


Copia arquivos de um local para outro.


MOVE


Move arquivos de um local para outro.


DEL (ERASE)


Exclui um ou mais arquivos.


MD


Cria diretórios.


RD


Exclui diretórios vazios.


REN (RENAME)


Renomeia arquivos.


TREE


Exibe a arvore de diretórios.


DELTREE


Exclui diretórios cheios ou vazios.


**(ARTESP – 2017) No Microsoft Windows 10, em português, há um aplicativo chamado**


de prompt de comando, por meio do qual se pode utilizar um conjunto de instruções para


manipular arquivos e pastas nos discos ou para exibir informações e configurar


determinados recursos. Em condições ideais, para abrir o prompt de comando pressiona-


se a combinação de teclas Windows + R e, no campo Abrir desta nova janela, digita-se


uma instrução e pressiona-se a tecla Enter ou clica-se no botão OK. A instrução que deve


ser digitada é:


a) mscmd. b) command. c) cmdprompt. d) cmd. e) mscommand.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


57


176



<!-- Página 58 -->

**_______________________**


**Comentários: o comando utilizado para abrir o prompt de comando é o cmd (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


58


176



<!-- Página 59 -->

## Explorador de Arquivos


INCIDÊNCIA EM PROVA: ALTA


O Explorador de Arquivos é uma ferramenta que permite gerenciar arquivos, pastas e conexões de


rede, assim como realizar pesquisas. Ele é utilizado para a cópia, exclusão, organização,


movimentação e todas as atividades de gerenciamento de arquivos. Era chamado de Windows


**Explorer até o Windows 8! O atalho para abri-lo é o Winkey + E! Galera, esse atalho despenca em**


prova – não deixem de memorizar...


Há oito modos de exibição no Windows: Ícones Pequenos, Ícones Médios, Ícones Grandes e Ícones


Extra Grandes além de Lista, Detalhes, Blocos e Conteúdo. Vejamos em detalhes...


**Ícones Extra Grandes: exibe os arquivos e pastas horizontalmente, em linhas, com o nome do**


arquivo embaixo, de forma similar a um ícone do desktop (área de trabalho).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


59


176



<!-- Página 60 -->

**Ícones**


**Grandes:**


exibe


os


arquivos


e


pastas


horizontalmente, em linhas, com o nome do arquivo


embaixo, de forma similar a um ícone do desktop (área de


trabalho) – um pouco menor que o extra grande.


**Ícones Médios: exibe os arquivos e pastas horizontalmente, em linhas, com**


o nome do arquivo embaixo, de forma similar a um ícone do desktop (área


de trabalho) – um pouco menor que o grande.


**Ícones Pequenos: exibe os arquivos e pastas horizontalmente, em linhas, com**


o nome do arquivo ao lado.


**Lista: exibe os arquivos e pastas verticalmente, em linhas, com o nome do**


arquivo ao lado – observem que é muito similar aos Ícones Pequenos, porém


verticais.


**Detalhes: mais importante em provas,**


esse modo exibe informações adicionais


como: nome, data de modificação, tipo,


tamanho, entre outros – além de permitir


organizar a exibição dos arquivos por tais


campos a partir de um clique no campo


correspondente como rótulo da coluna.


**Blocos: exibe os arquivos e pastas**


horizontalmente, em linhas, com o


nome, extensão e tamanho do arquivo


ao lado.


**Conteúdo: exibe os arquivos e pastas em linhas, com o nome do arquivo ao lado, e outras**


informações em colunas adjacentes.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


60


176



<!-- Página 61 -->

O Windows Explorer tem algumas limitações quanto à capacidade de pesquisa, especialmente se


comparado com outras ferramentas de busca de arquivos ou sistemas mais avançados. Vejamos:


Características


Descrição


Busca por


palavras-chave


O Windows Explorer é limitado a buscas por palavras-chave exatas e não possui funcionalidades


avançadas para análise semântica ou contextual do conteúdo dos arquivos. Isso significa que a


**busca é restrita aos termos exatos presentes nos arquivos.**


Indexação para


pesquisas


rápidas de


arquivos


O Windows Explorer utiliza a indexação através do Windows Search para acelerar as pesquisas


de arquivos. Este processo envolve a criação de uma base de dados dos arquivos, incluindo o


conteúdo textual de muitos tipos de arquivo, como documentos do Word e PDFs. No entanto, a


eficácia dessa indexação depende da inclusão dos arquivos nas configurações de indexação e da


natureza do conteúdo armazenado.


Pesquisas


automáticas na


internet


O Windows Explorer é focado na gestão de arquivos locais e em rede; ele não tem capacidade


para buscar arquivos diretamente na internet. Para esse tipo de funcionalidade, são necessários


**navegadores web ou ferramentas especializadas de busca online.**


pesquisa por


expressões


regulares


O Windows Explorer não suporta nativamente o uso de expressões regulares para pesquisa de


arquivos. Expressões regulares são um método poderoso para realizar buscas complexas e


específicas que podem incluir padrões de caracteres, o que seria muito útil para usuários


avançados. Ferramentas de terceiros ou sistemas de terminal, como o PowerShell, são


necessários para essas funcionalidades.


**(Prefeitura de Goiânia/GO – 2016) Que forma de exibição de ícones NÃO está presente**


no explorador de arquivos do Sistema Operacional Windows 10?


a) Lista.


b) Personalizados.


c) Detalhes.


d) Blocos.


**_______________________**


**Comentários: Personalizados não é uma forma de exibição de ícones – todas as outras são (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


61


176



<!-- Página 62 -->

**(IFN/MG – 2016) Assinale a alternativa que apresenta o utilitário do Windows 10 para a**


tarefa de gerenciar arquivos e pastas:


a) Explorador de Arquivos


b) Gerenciador de Arquivos


c) Gerenciador de Tarefas


d) Painel de Controle


**_______________________**


**Comentários: o utilitário utilizado para gerenciar arquivos e pastas é o Explorador de Arquivos (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


62


176



<!-- Página 63 -->

## Seleção de Arquivos


INCIDÊNCIA EM PROVA: média


Para podermos manipular os arquivos ou pastas (abrir, renomear, copiar, mover ou excluir)


devemos antes selecioná-los com um clique do mouse ou o uso das setas do teclado de forma que


**o mesmo fique realçado (selecionado) e assim possa ser trabalhado. O Windows permite trabalhar**


**com a seleção de múltiplos arquivos através do uso das teclas SHIFT e CTRL. A tecla SHIFT**


permite selecionar um intervalo de arquivos adjacentes/sequenciais.


**A tecla CTRL permite selecionar arquivos de forma aleatória, não adjacente:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


63


176



<!-- Página 64 -->

## Lixeira


INCIDÊNCIA EM PROVA: ALTA


A lixeira é uma pasta que armazena temporariamente os últimos arquivos excluídos do disco rígido,


**dentro da plataforma Windows. Enquanto os arquivos se encontram armazenados nela, você**


**ainda pode recuperá-los ou apagá-los definitivamente. O Windows aloca uma lixeira para cada**


partição do disco rígido, que inclusive pode ter o seu tamanho configurado de forma independente.


HD interno/externo e discos SSD possuem o recurso da Lixeira.


Por ter um tamanho determinado e finito, a lixeira armazena os últimos arquivos excluídos pelo


usuário. Caso ela se encontre cheia, apagará definitivamente e de forma automática os arquivos


excluídos mais antigos que sejam necessários e suficientes para a entrada dos mais novos – como


**em uma fila. Podemos acessar a lixeira através de um duplo clique no ícone existente na Área**


**de Trabalho ou através do Explorador de Arquivos.**


Para recuperarmos um arquivo, podemos selecioná-lo na lixeira e clicar em restaurar os itens


selecionados (imagem à direita) ou clicar com o botão direito em restaurar (imagem à esquerda).


Ao realizar esses procedimentos, o item restaurado retorna para o seu local de origem, isto é, para


**a pasta onde estava armazenado anteriormente. Ao enviar um item para a lixeira, não se libera**


**espaço em disco enquanto você não a esvaziar ou apagar o arquivo em definitivo.**


Para esvaziar a lixeira deve-se clicar no comando esvaziar lixeira disponível na guia Gerenciar ou a


partir do menu de contexto obtido a partir do clique com botão direito no ícone da Lixeira. Um


**detalhe importante: Pendrives não possuem lixeira, logo a deleção de um arquivo será**


**permanente; HD e SSD (Internos ou Externos) possuem lixeira, logo arquivos deletados podem**


**ser restaurados. Por fim, unidades mapeadas também não possuem lixeira. Como assim, Diego?**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


64


176



<!-- Página 65 -->

**Se um usuário se conectar a outro computador via rede e, caso tenha permissão de exclusão,**


**deletar alguma pasta ou arquivo, ele não será enviado para a lixeira – será excluído**


**permanentemente. É possível conectar dois computadores em rede e compartilhar alguma pasta**


ou uma unidade inteira (Ex: C:\), mas – caso algum arquivo ou pasta seja excluída – ela não será


enviada para lixeira nem do computador de origem nem do computador de destino.


Por fim, é importante notar que é possível tanto configurar o tamanho do espaço de


armazenamento da lixeira quanto impedir que arquivos deletados sejam armazenados nela.


**(UNIFAL/MG – 2016) Ao utilizar o Windows 10 para manipulação de arquivos, é comum**


a exclusão acidental ou precipitada de arquivos. Para resolver esse problema, existe um


local no sistema operacional denominado Lixeira. Em relação à Lixeira, José Antônio,


servidor público, deve saber que:


a) Após a exclusão do sistema de arquivos, por meio da opção “Excluir” do Explorador de


Arquivos, um arquivo estará na Lixeira, podendo ser restaurado posteriormente para o


seu local de origem, se necessário.


b) A exclusão direta de um arquivo, sem que antes esse arquivo seja enviado para a


Lixeira, não está disponível no sistema operacional.


c) A Lixeira deverá ser esvaziada excluindo-se um arquivo por vez.


d) A Lixeira não ocupa espaço do disco rígido.


**_______________________**


**Comentários: (a) Correto, os arquivos excluídos vão, por padrão, para a lixeira, mas podem ser restaurados; (b) Errado, está**


disponível no Windows 10 (SHIFT + DEL); (c) Errado, o usuário pode apagar todos os arquivos de uma vez ao escolher a opção


Esvaziar Lixeira; (d) Errado, ela ocupa espaço em disco que, inclusive, pode ser alterado (Letra A).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


65


176



<!-- Página 66 -->

## Copiar, Mover, Criar, Renomear e Excluir


### Copiar/Colar


INCIDÊNCIA EM PROVA: ALTA


Para copiar um arquivo, devemos selecioná-lo e realizar uma das operações abaixo:


**1. Clicar na guia Início e, em seguida, no comando Copiar do Grupo Área de Transferência. Em**


**seguida, também na guia Início, clicar no comando Colar.**


**2. Clicar com botão direito no arquivo e clicar em Copiar. Em seguida, clicar com botão direito**


**dentro da pasta de destino e Colar;**


**3. Clicar no arquivo e arrastar até o destino com o auxílio da tecla CTRL (este pressionamento**


simultâneo implica que o arquivo seja copiado independente da unidade de disco).


**4. Teclar CTRL + C para copiar o arquivo ou pasta selecionada e, em seguida, na pasta de destino**


**clicar em CTRL + V para colar.**


### Mover/Recortar


INCIDÊNCIA EM PROVA: ALTA


Para movermos um arquivo devemos selecioná-lo e realizar uma das operações abaixo:


**1. Clicar na guia Início e, em seguida, no comando Recortar do Grupo Área de Transferência. Em**


**seguida, também na guia Início, clicar no comando Colar.**


**2. Clicar com botão direito no arquivo e clicar em Recortar. Em seguida, clicar com botão direito**


**dentro da pasta de destino e Colar;**


**3. Clicar no arquivo e arrastar até o destino com o auxílio da tecla SHIFT – este pressionamento**


simultâneo implica que o arquivo seja movido independente da unidade de disco.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


66


176



<!-- Página 67 -->

**4. Teclar CTRL + X para copiar o arquivo ou pasta selecionada e, em seguida, na pasta de destino**


**clicar em CTRL + V para colar.**


**Ao recortar um arquivo, este só é excluído do local de origem após a colagem, se o usuário não**


**a fizer, o arquivo permanece integro. Caso o usuário se arrependa de recortar o arquivo, basta**


teclar ESC (escape) ou não fazer nada. As questões mais clássicas de concurso se referem ao


procedimento de arrasto, logo é muito importante saber que:


▪ Ao arrastarmos um arquivo dentro da mesma unidade de disco atual (Ex: de uma pasta contida


em C: para outra pasta contida em C: ), o arquivo – por padrão – é movido;


▪ Ao arrastarmos um arquivo para uma unidade de disco diferente da atual (Ex: de uma pasta


contida em C: para outra pasta contida em D: ), o arquivo – por padrão – é copiado;


Há lógica para tais procedimentos: imagine se arrastássemos um arquivo de um pen-drive para o


**computador e ele fosse automaticamente excluído do pen-drive! Isso poderia causar prejuízos ao**


**dono da mídia removível. Logo, por padrão, para minimizar erros, o arquivo é copiado.**


Entretanto, se arrastássemos arquivos dentro do mesmo disco e eles permanecessem no disco,


haveria enorme duplicação e redundância, ocupando recursos de forma desnecessária. Portanto,


por padrão, para evitar ocupar o disco desnecessariamente, o arquivo é movido.


ARRASTO


NA MESMA UNIDADE


**MOVE**


EM UNIDADES DIFERENTES


**COPIA**


## ARRASTO + TECLA


ARRASTO + CTRL


**COPIA**


ARRASTO + ALT


**ATALHO**


ARRASTO + SHIFT


**MOVE**


**A Área de Transferência (Clipboard) é uma funcionalidade do sistema operacional que permite**


**aos usuários copiar e armazenar temporariamente dados de uma aplicação e colá-los em outra.**


Essa ferramenta é fundamental para facilitar o processo de transferência de informações entre


documentos ou programas diferentes, sendo essencial para a produtividade diária em muitas


tarefas computacionais.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


67


176



<!-- Página 68 -->

**A funcionalidade mais básica da área de transferência é permitir que os usuários copiem**


**conteúdo, como texto, imagens, arquivos ou outros objetos, e depois colem esse conteúdo em**


**outro local. Isso é feito utilizando os comandos Ctrl+C para copiar e Ctrl+V para colar. Similar ao**


copiar e colar, o comando de recortar (Ctrl+X) remove o item original ao mesmo tempo que o copia


para a área de transferência, permitindo que seja colado em outro lugar.


**A partir das versões mais recentes do Windows, como o Windows 10 e 11, há um recurso**


**chamado Histórico da Área de Transferência. Ele permite aos usuários visualizar um histórico de**


itens que foram copiados para a área de transferência. Você pode ativar e visualizar esse histórico


pressionando o atalho Winkey + V. Os usuários também podem optar por sincronizar sua área de


transferência entre dispositivos usando a mesma conta Microsoft.


**Isso permite que algo copiado em um dispositivo possa ser colado em outro dispositivo,**


**facilitando a continuidade do trabalho entre diferentes máquinas. Por padrão, os dados**


armazenados na área de transferência são apagados quando o computador é reiniciado, mas a área


de transferência não é criptografada, o que significa que aplicativos maliciosos podem


potencialmente acessar esses dados.


Enquanto a área de transferência pode lidar com uma grande variedade de tipos de dados, o


tamanho e a complexidade dos dados que podem ser armazenados podem ser limitados


**dependendo do sistema operacional e das configurações de memória. Caso o Histórico da Área de**


**Transferência esteja ativado, é possível armazenar até os últimos 25 itens copiados; caso**


**contrário, ele armazena apenas o último.**


Não confundam com MS-Office, que permite armazenar até 24 itens. Além disso, o clipboard


permite desativar o histórico de transferência, limpar itens armazenados e fixar itens no histórico.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


68


176



<!-- Página 69 -->

**(MPE/AL – 2018) No Windows 10, se um arquivo localizado na pasta C:\Documentos for**


arrastado com o mouse para o diretório destino C:\TEMP e, simultaneamente, a tecla


SHIFT for pressionada, o arquivo será:


a) movido para o destino.


b) mantido onde está, porém, uma cópia será criada na pasta destino.


c) mantido onde está, porém, um atalho para este arquivo será criado na pasta destino.


d) movido para o destino, porém, um atalho será criado na área de trabalho para este


arquivo.


e) enviado para a lixeira.


**_______________________**


**Comentários: ao pressionar a tecla SHIFT, o arquivo será movido independentemente (Letra A).**


### Cópias de arquivos para outros dispositivos


INCIDÊNCIA EM PROVA: baixa


Além dos métodos apresentados anteriormente, temos um método especial para copiar arquivos


para outras unidades, através de um clique inverso (botão direito) sobre o arquivo e clicando no


**comando Enviar Para. Desta maneira, é possível também criar pastas compactadas, visando**


reduzir o tamanho de arquivos ou pastas selecionadas para transporte. O formato de arquivo


compactado nativo (originário) do Windows é o ZIP (extensão .zip).


**(FUNCABES – 2018) Luís possui algumas fotos em seu computador que deseja enviar via**


e-mail para um colega. Para gerar um único arquivo que contenha todas as fotos, e


reduzir o tamanho total dos arquivos que estão sendo enviados, o procedimento que


deve realizar no Windows 10 é:


a) Selecionar os arquivos no Explorador de Arquivos, clicar com o botão direito do mouse


nos arquivos selecionados e escolher a opção “Enviar Para” -> "Pasta compactada”.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


69


176



<!-- Página 70 -->

b) Selecionar os arquivos no Microsoft Edge, clicar com o botão direito do mouse nos


arquivos selecionados e escolher a opção “Reduzir”.


c) Selecionar os arquivos no Painel de Controle, clicar com o botão direito nos arquivos


selecionados e arrastá-los para o Microsoft Outlook.


d) Selecionar os arquivos no Explorador de Arquivos, clicar com o botão direito do mouse


nos arquivos escolhidos e selecionar a opção “Enviar por e-mail com compactação".


**_______________________**


**Comentários: ele deve selecionar os arquivos no Explorador de Arquivos, clicar com o botão direito do mouse nos arquivos**


selecionados e escolher a opção “Enviar Para” -> "Pasta compactada” (Letra A).


### Criar


INCIDÊNCIA EM PROVA: média


Para criar um arquivo, pasta ou link/atalho, basta realizar uma das operações a seguir no Explorador


**de Arquivos ou na Área de Trabalho: (1) Clicar na guia Início, depois clicar no comando Novo Item**


**do grupo Novo e selecionar o item desejado; (2) Clicar com botão direito em um local vazio e, em**


**seguida, clicar em Novo e escolher o item desejado. A lista vai variar de acordo com as aplicações**


**existentes no computador. Ao criar pastas, por padrão, elas são denominadas Nova Pasta – o**


**atalho para criar novas pastas é: CTRL + SHIFT + N.**


### Renomear


INCIDÊNCIA EM PROVA: ALTA


Para renomear um arquivo ou pasta, basta selecioná-lo e realizar uma das operações


**a seguir: (1) Clicar na Guia Início, depois clicar no comando Renomear do grupo**


**Organizar; (2) Clicar com o botão direito no arquivo e, em seguida, clicar em**


Renomear; (3) Clicar no arquivo duas vezes não consecutivas: a primeira para


selecionar o arquivo e a segunda para renomeá-lo; (4) Pressionar a tecla F2. Fechado?


### Excluir


INCIDÊNCIA EM PROVA: ALTA


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


70


176



<!-- Página 71 -->

Para excluirmos um arquivo ou pasta devemos primeiramente selecioná-lo e, em seguida, realizar


**alguma das operações listadas a seguir: (1) Clicar na guia Início, depois clicar no comando Excluir**


**do grupo Organizar; (2) Clicar com o botão direito do mouse no arquivo e, em seguida, clicar em**


**Excluir; (3) Pressionar a tecla Delete com o arquivo ou pasta já selecionado; (4) Arrastar o arquivo**


para a lixeira.


Para excluirmos um arquivo ou pasta do disco rígido definitivamente, isto é, sem os enviarmos para


**a lixeira, devemos pressionar a tecla SHIFT durante o procedimento de exclusão. Existe duas**


**maneiras: usar a combinação de teclas SHIFT + DELETE (oferece uma tela de confirmação) ou**


selecionar o arquivo, pressionar a tecla SHIFT e arrastar o arquivo para a Lixeira (não oferece uma


tela de confirmação).


**Se o usuário clicar e arrastar um arquivo para a Lixeira com o auxílio da tecla SHIFT, o arquivo**


**será excluído definitivamente, sem sequer a exibição de uma tela de confirmação! Portanto,**


muito cuidado! Agora uma questão de suma importância para as provas: itens excluídos de um


pendrive ou de uma unidade de rede não são enviados para a lixeira, eles são excluídos


permanentemente.


**(SERCOMTEL – 2016) Um usuário do MS-Windows 10, na configuração padrão,**


selecionou uma pasta e pressionou em conjunto as teclas “SHIFT + DELETE” do teclado


de seu computador. Após confirmar a mensagem mostrada na tela, o efeito dessa ação


foi Obs: o sinal de “+” denota o pressionamento em conjunto das teclas SHIFT e DELETE.


a) enviar a pasta para a lixeira.


b) copiar a pasta para o desktop.


c) apagar a pasta permanentemente.


d) mover a pasta para a área de transferência.


e) compactar a pasta em um arquivo “.zip” no desktop.


**_______________________**


**Comentários: o arquivo é apagado da pasta permanentemente sem sequer ir à Lixeira (Letra C).**


### Localizar Arquivos e Pastas


INCIDÊNCIA EM PROVA: baixa


**Para localizarmos arquivos ou pastas, devemos clicar no botão Iniciar e digitar o nome do item**


**a ser pesquisado na caixa de pesquisa. É possível também abrir a caixa de pesquisa por meio da**


tecla F3 (CTRL + E ou CTRL + F) no Explorador de Arquivos. Podem ser utilizados curingas durante


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


71


176



<!-- Página 72 -->

a localização de arquivos ou pastas. Curingas, professor? Sim, símbolos que podem significar


quaisquer caracteres em uma palavra. Os principais exemplos são o asterisco e a interrogação:


NOME


SÍMBOLO


DESCRIÇÃO


Asterisco


*


Representa um grupo de caracteres (como se utilizássemos a palavra todos);


Interrogação


?


Representa um único caractere qualquer.


**▪ Exemplo 01: gostaria de procurar todos os arquivos com extensão .doc.**


**Pesquisa: *.doc**


**▪ Exemplo 02: gostaria de procurar arquivos que começam com A e possuem até cinco letras.**


**Pesquisa: A????.***


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


72


176



<!-- Página 73 -->

# FERRAMENTAS ADMINISTRATIVAS


**Ferramentas Administrativas é uma pasta no Painel de Controle que contém ferramentas para**


**os administradores do sistema e usuários avançados. Veremos abaixo as principais ferramentas:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


73


176



<!-- Página 74 -->

### Desfragmentador de Disco


**INCIDÊNCIA EM PROVA: ALTA**


A fragmentação faz com que o disco rígido execute um trabalho extra que pode tornar o


computador lento. Os dispositivos removíveis de armazenamento – como pendrives – utilizam


**memória flash e não precisam de desfragmentação. Essa ferramenta reorganiza os dados**


**fragmentados para que os discos e as unidades possam funcionar de maneira mais eficiente na**


**organização e armazenamento dos dados no computador.**


**(CAIP – 2017) O Windows, em todas suas versões, disponibiliza algumas ferramentas**


úteis para manutenção do disco rígido do computador. A que permite a relocação de


arquivos, fazendo-os ocuparem setores contíguos, aumentando a velocidade da leitura


de dados denomina-se:


a) Backup.


b) Limpeza de disco.


c) Desfragmentador de disco.


d) Scandisc.


**_______________________**


**Comentários: a questão trata justamente do Desfragmentador de Disco (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


74


176



<!-- Página 75 -->

### Limpeza de Disco


**INCIDÊNCIA EM PROVA: média**


Galera, é muito comum que computadores tendam a ficar mais lentos com os anos de utilização e


deixem os seus usuários bastante frustrados. Isso pode ocorrer por diversos motivos – entre eles,


está o acúmulo de arquivos desnecessários em seu sistema (arquivo temporários, lixeira,


**miniaturas, etc). Antes de partir para uma atitude mais drástica, como a formatação do disco, é**


**possível limpar alguns arquivos.**


**(TJ/RS – 2017 – Item III) A ferramenta "Limpeza de disco" remove todos os arquivos**


temporários e desnecessários e reorganiza a disposição física, no disco, dos arquivos


**restantes, para que estes se disponham da forma mais contígua possível.**


**_______________________**


**Comentários: a Limpeza de Disco não reorganiza a disposição física dos arquivos – essa é a função da ferramenta**


**Desfragmentador de Disco. Já a primeira parte da questão está perfeita! (Errado).**


**(FAFIPA – 2016) Programa que acompanha o Windows e é utilizado para eliminar**


arquivos desnecessários, como, por exemplo, arquivos temporários, arquivos da lixeira,


temporários da internet, entre outros, esta é a função do(a):


a) Desfragmentador de Disco.


b) Scandisk.


c) Limpeza de disco.


**d) Restauração do Sistema.**


**_______________________**


**Comentários: o programa utilizado para eliminar arquivos desnecessários é o Limpeza de Disco (Letra C).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


75


176



<!-- Página 76 -->

### Agendador de Tarefas


**INCIDÊNCIA EM PROVA: baixa**


**O Agendador de Tarefas é uma ferramenta administrativa que fornece a capacidade de agendar**


**a inicialização de programas ou scripts em horários predefinidos ou após intervalos de tempo**


**especificados. Houve um momento em que eu me perdia no horário escrevendo as aulas e acabava**


dormindo tarde demais, ficando igual a um zumbi no dia seguinte. O que eu fiz? Criei uma tarefa que


desliga o computador automaticamente às duas horas da manhã ;)


**(DPE/SC – 2018) Suponha que se deseja a execução de determinados softwares de forma**


automática todos os dias úteis, em determinados horários, nos computadores da


Defensoria. Isso é possível através de um software que acompanha o Windows 10 Pro,


denominado:


a) Active Directory.


b) Agendador de tarefas.


c) Bloco de Notas.


d) Desfragmentador de disco.


e) Explorador de Arquivos.


**_______________________**


**Comentários: o recurso utilizado para executar determinados softwares em horários específicos é o Agendador de**


**Tarefas (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


76


176


==3d76e4==



<!-- Página 77 -->

### Windows Defender


**INCIDÊNCIA EM PROVA: baixa**


No Windows 7, o Windows Defender era apenas um antispyware; no Windows 8 e 8.1, ele se tornou


um antimalware (mais completo); no Windows 10, essa ferramenta foi unificada ao Windows


Defender1, que exerce a função de antimalware e firewall de pacotes. Pensando apenas na função


**de antimalware, ele busca remover malwares, spywares, adwares, entre outros instalados no**


**computador. Como firewall, ele exerce a função de um firewall pessoal.**


Ele também monitora o computador para evitar que estes softwares perigosos modifiquem


**configurações tanto do navegador quanto do sistema operacional. Quando você inicia o Windows**


**10 pela primeira vez, o Windows Defender Firewall está ativado e trabalhando para proteger**


**seu computador, procurando por software mal-intencionado. Ele será desativado**


automaticamente se você instalar outro aplicativo de antivírus.


1 Na última atualização (Maio/2020), foi renomeado novamente para Microsoft Defender.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


77


176



<!-- Página 78 -->

**(Prefeitura de Torres/RS – 2016) Qual a finalidade do programa Windows Defender,**


utilizado no Windows 10?


a) Controle de acesso para os filhos.


b) Navegação anônima na internet.


c) Ajuda a manter o computador seguro e proteger de ataques.


d) Restaurar o Windows.


e) Realizar backups dos arquivos do Windows.


**_______________________**


**Comentários: ele ajuda a manter o computador seguro e proteger de ataques (Letra C).**


**(CODEMIG – 2018) O Windows 10 é um sistema operacional que oferece diversos**


recursos conhecidos como “Ferramentas Administrativas” com o objetivo de facilitar a


utilização do usuário. Assinale a alternativa que apresenta corretamente a ferramenta


relacionada a segurança.


a) Monitor de recursos


b) Limpeza de disco


c) Ferramenta de captura


d) Firewall do Windows


**_______________________**


**Comentários: a ferramenta relacionada a segurança é o Firewall do Windows (Letra D).**


**(MPE/RS – 2017) Assinale a alternativa que preenche corretamente as lacunas do**


enunciado abaixo, na ordem em que aparecem.


No sistema operacional Windows 10 a ferramenta que possui a funcionalidade de


antivírus é o _______, ao passo que a proteção relativa ao tráfego de rede, bloqueio e


controle de quais programas podem acessar as conexões de rede é realizado pelo


________.


a) Firewall do Windows – Windows Defender


b) Windows Defender – Filtro Smart Screen


c) Filtro Smart Screen – Firewall do Windows


d) Firewall do Windows – Filtro Smart Screen


e) Windows Defender – Firewall do Windows


**_______________________**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


78


176



<!-- Página 79 -->

**Comentários: o Windows 10 possui o Windows Defender, ao passo que a proteção relativa ao tráfego de rede,**


bloqueio e controle de quais programas podem acessar as conexões de rede é realizado por meio do Firewall do


**Windows (Letra E).**


O Windows Defender protege o computador contra acessos não autorizados e maliciosos,


controlando o tráfego de rede que entra e sai do dispositivo. Vejamos suas características:


**Características**


**Descrição**


**Monitoramento**


**de tráfego**


O Firewall do Windows filtra e monitora todas as conexões de rede baseando-se em regras de


segurança predefinidas ou personalizadas. Isso inclui tanto o tráfego de entrada quanto de saída,


**garantindo que somente tráfego seguro e permitido possa passar.**


**Regras de**


**segurança**


Usuários e administradores podem configurar regras específicas que definem como o firewall


deve tratar diferentes tipos de conexões e aplicativos. Essas regras podem permitir ou bloquear


**acessos específicos, dependendo das necessidades de segurança.**


**Interface de**


**usuário**


O Firewall do Windows oferece uma interface de usuário amigável, acessível através do Painel


de Controle ou das Configurações de Segurança do Windows. Isso permite que usuários com


**menos conhecimentos técnicos possam gerenciar facilmente as configurações de segurança.**


**Proteção em**


**múltiplas**


**camadas**


Além de simplesmente bloquear ou permitir tráfego específico, o Firewall do Windows também


pode ajudar a proteger contra certos tipos de ataques de rede, como ataques de negação de


**serviço (DoS) e outros tipos de intrusões.**


**Integração com**


**windows**


**security**


O Firewall é integrado com o Windows Security (anteriormente Windows Defender Security


Center), o que proporciona uma visão geral e controle centralizados de várias funcionalidades de


segurança, incluindo proteção antivírus, proteção contra ameaças de rede, e performance do


dispositivo.


**Notificações e**


**alertas**


O Firewall do Windows notifica o usuário sobre atividades suspeitas ou bloqueia


automaticamente programas desconhecidos que tentam acessar a rede. Isso permite uma


**resposta rápida a potenciais ameaças.**


**Atualizações e**


**manutenção**


**automáticas**


Como parte do Windows 10, o firewall é mantido atualizado automaticamente através de


atualizações do Windows Update, garantindo que as defesas de segurança estejam sempre


**atualizadas com as últimas ameaças conhecidas.**


**O Windows Defender usa perfis de rede para aplicar diferentes configurações de segurança**


**dependendo do tipo de rede à qual o computador está conectado. Esses perfis ajudam a garantir**


que o computador esteja adequadamente protegido, adaptando-se ao nível de confiança da rede.


Os três perfis de rede principais do Windows Defender são: Perfil de Domínio, Perfil Particular


(Privado) e Perfil Público.


**PERFIS**


**Descrição**


**PERFIL DE**


**DOMÍNIO**


Este perfil é aplicado quando o computador está conectado a uma rede de domínio gerenciada por


um controlador de domínio. Neste caso, presume-se que a rede é relativamente segura. As regras de


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


79


176



<!-- Página 80 -->

firewall neste perfil são geralmente mais permissivas, refletindo o ambiente de rede controlado e


monitorado.


**PERFIL**


**PARTICULAR**


Este perfil é usado quando o computador está conectado a uma rede privada ou domiciliar que foi


designada como confiável pelo usuário. As regras aqui são um pouco mais restritivas do que no perfil


**de domínio, mas ainda permitem uma certa flexibilidade para a comunicação dentro da rede.**


**PERFIL**


**PÚBLICO**


Aplicado quando o computador está conectado a uma rede pública, como em cafés, aeroportos ou


outros locais públicos. Este perfil possui as configurações mais restritivas para maximizar a


segurança, pois a rede é considerada insegura. O Firewall restringe a visibilidade do computador na


rede e limita as conexões de entrada e saída para minimizar potenciais vulnerabilidades.


**Cada perfil é configurado para fornecer o nível apropriado de segurança baseado no ambiente**


**de rede detectado, permitindo aos usuários se movimentarem entre diferentes locais e redes**


**sem precisar manualmente ajustar as configurações de segurança a cada mudança. O Windows**


geralmente detecta e aplica automaticamente o perfil mais adequado baseado nas condições da


rede, embora os usuários possam manualmente forçar um perfil específico.


**(CESGRANRIO / BB – 2023) O Firewall do Windows 10 possui listas de controle de acesso**


padronizadas que são compostas de regras que determinam o tráfego permitido na


entrada e na saída da interface de rede do computador para diferentes perfis de rede.


O perfil da rede do Firewall do Windows 10 no qual o computador permanece oculto de


outros dispositivos na rede e não pode ser usado em compartilhamento de arquivos e de


impressoras é o:


a) público


b) particular


c) interno


d) intranet


e) doméstico


**_______________________**


**Comentários:**


(a) Correto. O perfil público é utilizado quando a rede não é considerada segura. Neste perfil, o computador fica


oculto para os outros dispositivos e os compartilhamentos, como arquivos e impressoras, são bloqueados para


aumentar a segurança;


(b) Errado. O perfil particular (ou privado) é usado quando o usuário está em uma rede que considera segura, como


em casa ou no trabalho. Este perfil permite descoberta de rede e compartilhamento de arquivos e impressoras;


(c) Errado. Não existe um perfil chamado "interno" no contexto do Firewall do Windows 10;


(d) Errado. O termo "intranet" não é um perfil usado nas configurações do Firewall do Windows 10, sendo mais


comum para descrever uma rede corporativa interna;


(e) Errado. Não existe um perfil chamado "doméstico" no Firewall do Windows 10. O termo mais apropriado para


**redes domésticas seria "privado" ou "particular" (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


80


176



<!-- Página 81 -->

# PROGRAMAS UTILITÁRIOS


**Programas utilitários são todos aqueles que permitem aos usuários executarem tarefas**


**complementares às oferecidas pelos Sistemas Operacionais. Veremos os principais:**


### Bloco de Notas


**INCIDÊNCIA EM PROVA: média**


**O Bloco de Notas é um editor de texto simples que é incluído em todas as versões Microsoft**


**Windows desde a versão 1.0 em 1985. O uso mais comum do Bloco de Notas é exibir ou editar**


arquivos de texto (.txt), mas alguns poucos usuários o utilizam também como uma ferramenta


primitiva para criar e editar páginas web e scripts de linguagens de programação. Você pode abri-


lo buscando na Caixa de Pesquisa ou pressionando Winkey + R e digitando “notepad”.


Embora não suporte a formatação de palavras ou frases específicas, o Bloco de Notas permite


alterar a fonte em termos de tipo de face (Ex: Courier New, Lucida Console, etc), tamanho e estilo


**regular ou negrito. É importante notar que esta configuração afeta apenas a aparência do texto**


**dentro do editor e não modifica o texto do arquivo salvo. Para acessar essa configuração, basta**


clicar em Editar > Fonte.


**(VUNESP / PM-SP – 2023) Um usuário editando um documento simples de texto por**


meio do Bloco de Notas do MS-Windows 10, ambos em configuração padrão, desejava


formatar o texto e abriu uma janela com opções de formatação.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


81


176



<!-- Página 82 -->

Assinale a alternativa que apresenta apenas formatações possíveis de serem feitas por


meio do Bloco de Notas conforme o enunciado.


a) Itálico, sublinhado e tachado.


b) Itálico, negrito e tamanho de Fonte.


c) Texto sublinhado, alinhamento centralizado e tipo de fonte Arial.


d) Tipo de Fonte Times New Roman, tamanho de Fonte e alinhamento justificado.


e) Alinhamento à direita, sublinhado e tachado.


**_______________________**


**Comentários: as únicas formatações possíveis são itálico, negrito e tamanho da fonte (Letra B).**


**(SESAU/RO – 2017) Em uma instalação padrão do Windows 10 em português, um**


arquivo com extensão ‘txt’ é associado automaticamente ao utilitário:


a) Internet Explorer.


b) Adobe Reader.


c) Paint.


d) Bloco de Notas.


e) OneNote.


**_______________________**


**Comentários: arquivos com extensão .txt é associado automaticamente ao utilitário Bloco de Notas (Letra D).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


82


176


==3d76e4==



<!-- Página 83 -->

### Paint


**INCIDÊNCIA EM PROVA: média**


**Microsoft Paint foi um software utilizado para a criação de desenhos simples e também para a**


**edição de imagens. O programa é incluso, como um acessório, no sistema operacional Windows,**


da Microsoft, e em suas primeiras versões era conhecido como Paintbrush. Quem nunca brincou de


desenhar no Paint quando era criança? Vejam meu belíssimo desenho acima: é o Prof. Renato da


Costa! Idêntico, não é? :)


**(IFN/MG – 2016) São programas acessórios do MS Windows 10, exceto:**


a) Bloco de notas


b) MS Word


c) Paint


d) WordPad


**_______________________**


**Comentários: Bloco de Notas, Paint e Wordpad são todos programas acessórios – Word, não (Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


83


176



<!-- Página 84 -->

### Wordpad


**INCIDÊNCIA EM PROVA: ALTA**


O WordPad é um processador de texto incluído na instalação dos sistemas operativos Microsoft


Windows desde o Windows 95 até às versões mais atuais (Windows 7, 8, 10), substituindo o


**"Microsoft Write" fornecido com as versões mais antigas (até ao Windows 3.11). Trata-se de uma**


**aplicação de processamento de texto que apresenta apenas as ferramentas básicas de**


**formatação de texto, podendo abrir arquivos com extensão .txt, .rtf, .doc e .odt.**


**(EMATER/MG – 2018) Para trabalhar com documentos no Windows, os usuários têm o**


WordPad à disposição. A esse respeito, é correto afirmar que o WordPad desse sistema


é útil e funcional porque:


a) cria planilhas eletrônicas.


b) é um editor idêntico ao Word 2000.


c) é um processador de texto completo.


d) facilita a criação de documentos simples.


**_______________________**


**Comentários: ele não cria planilhas eletrônicas, não é idêntico ao Word 2000, não é um processador de texto completo – pelo**


contrário, ele facilita a criação de documentos simples (Letra D).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


84


176



<!-- Página 85 -->

## CONCEITOS AVANÇADOS


## Formatação de Disco Rígido


INCIDÊNCIA EM PROVA: média


O processo de formatação prepara o disco para ser utilizado. Para tal, divide-se em trilhas e setores


que irão receber as informações para armazenamento. A formatação pode ser utilizada com duas


finalidades: quando o disco é novo, a formatação o prepara para ser usado; quando o disco é usado,


**a formatação apaga todos os dados de modo que ele fique virgem novamente, excluindo**


**inclusive vírus ou outros tipos de malware existentes.**


**(UFOB – 2014) Através da opção "Formatar Disco", é possível excluir todos os dados de**


um dispositivo de armazenamento, sendo que essa opção permite que apenas os


arquivos do Windows possam ser recuperados na Lixeira, enquanto os outros tipos de


arquivos são excluídos permanentemente.


**_______________________**


**Comentários: todos os dados serão apagados permanentemente – nenhum será armazenado na lixeira (Errado).**


**(CREF/SC – 2013) Para resolver o problema de um pen drive contaminado com algum**


tipo de código malicioso, muitas vezes faz-se necessário formatá-lo. No Windows, a


formatação:


a) Apaga todo o conteúdo do pen drive.


b) Pode ser realizada clicando-se no menu Iniciar e na opção Formatar Disco.


c) Apaga apenas os arquivos contidos no diretório raiz do pen drive.


d) Deve ser realizada por meio do Painel de Controle.


e) Não remove arquivos ocultos ou somente para leitura.


**_______________________**


**Comentários: (a) Correto, a formatação apagará todos os dados contidos no pendrive, inclusive quaisquer eventuais códigos**


maliciosos; (b) Errado, recomenda-se clicar com o botão direito do mouse na unidade do pendrive e selecionar Formatar... (c)


Errado, apaga todos os arquivos contidos no pendrive; (d) Errado, é possível pelo Painel de Controle, mas não é obrigatório; (e)


Errado, remove inclusive arquivos ocultos e somente leitura (Letra A).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


85


176



<!-- Página 86 -->

## Particionamento


INCIDÊNCIA EM PROVA: média


**O particionamento divide o disco em partes/volumes1 distintos em que o tamanho e o sistema**


**de arquivos podem ser definidos pelo usuário. As partições são vistas pelo sistema operacional**


como discos diferentes e mesmo que não haja interesse de ter dois sistemas operacionais, é


interessante que se crie duas partições, uma para o sistema operacional e outra para dados. Desta


forma, o sistema pode ser reinstalado várias vezes sem implicar a perda dos arquivos pessoais.


Como assim, professor? Galera, eu tenho uma noiva e ela possui um notebook! Ela não entende


bulhufas sobre computador. Há nove anos, quando nós começamos a namorar (sim, eu sou um


pouco enrolado), ela pedia para que eu formatasse o computador dela porque estava com vírus ou


porque estava lento! Começo de namoro, vocês sabem como é... eu fazia feliz e ela achava uma


**maravilha. E esse é só um dos benefícios de namorar um nerd da informática :D**


Como o tempo foi passando e, repito, ela é muito ruim com computador, ela me pedia para


**formatar. E mais uma vez, e mais uma e mais uma... até um momento em que eu falei: CHEGA!!!**


**VAMOS PARTICIONAR ESSE DISCO!!! O que eu fiz? Dividi o disco rígido do computador dela em**


duas partições: Partição 1 (C:) e Partição 2 (D:)2. Eu instalei o Windows na Partição 1 e falei para ela:


Mozão, sempre coloque os arquivos que você acha importante na Partição 2!


**Galera, salvei um namoro! A partir disso, ela podia enfiar vírus naquele computador que, na hora**


**de formatar, eu formatava somente a Partição 1. Eu não precisava pegar arquivos que ela achava**


importante e salvar em um HD Externo para inserir novamente no disco rígido depois da


formatação. Em outras palavras, os dados importantes ficavam na Partição 2 e eu formatava


rapidinho a partição 1! Eu sou um partidaço, essa menina tem muita sorte...


1 Não se trata de uma partição física do disco rígido – é uma partição lógica.


2 A mesma regra de caracteres inválidos para nomes de arquivos e pastas vale para os nomes de partições.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


86


176



<!-- Página 87 -->

**(CREF/11 – 2019) A partição “Disco Local (C:)” é um tipo de partição lógica, a qual**


representa o tamanho exato do disco rígido (HD) do computador, já que, no sistema


Windows, só é permitida uma partição por HD.


**_______________________**


**Comentários: trata-se realmente de uma partição lógica, no entanto ela pode ter diversos tamanhos menores que o tamanho**


do disco rígido, uma vez que o sistema operacional permite a existência de diversas partições por HD (Errado).


**(Prefeitura de Apodi/RN – 2019) O Windows é o sistema operacional mais utilizado por**


grande parte dos usuários na internet. A instalação do Windows, normalmente, é feita


em uma partição do dispositivo de armazenamento, que recebe a identificação da letra:


a) B.


b) C.


c) D.


d) E.


**_______________________**


**Comentários: a instalação do Windows é, geralmente, realizada na partição identificada pela letra C. Pausem um pouquinho a**


aula agora e verifiquem em seus computadores. É muito provável que haja uma partição denominada Windows (C:) ou Win 10


(C:) – algo semelhante (Letra B).


**(CISMEPAR/PR – 2016) Uma partição, algumas vezes chamada de volume, é uma área**


em um disco rígido que pode ser formatada com um sistema de arquivos e identificada


por uma letra do alfabeto. Por exemplo, a unidade C, na maioria dos computadores com


Windows, é uma partição. Existem algumas regras que devem ser seguidas para nomear


e renomear um arquivo ou uma pasta dentro destas áreas. Uma delas refere-se a


determinados caracteres que não podem ser utilizados em nome de arquivos. Assinale a


alternativa que possui apenas itens que podem fazer parte de nomes de arquivos ou


pastas no sistema operacional Windows:


a) Ç - & - % - *


b) Ç - & - % - !


c) { - & - @ - *


d) { - ^ - @ - ?


**_______________________**


**Comentários: (a) Errado, não é permitido asterisco; (b) Correto, todos esses caracteres são válidos; (c) Errado, não é permitido**


asterisco; (d) Errado, não é permitido interrogação. Lembrando que os caracteres inválidos são especificamente: :* <> \ | / "?


**(Letra B).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


87


176



<!-- Página 88 -->

## Sistema de Arquivos


INCIDÊNCIA EM PROVA: média


**Depois de realizado o particionamento, temos que definir um sistema de arquivo, uma**


**estrutura para armazenamento dos dados no disco. Para entender o sistema de arquivos, temos**


que entender o File Allocation Table (FAT) ou Tabela de Alocação de Arquivos. O que é isso, Diego?


Trata-se da estrutura de dados criada quando se formata uma partição, cujo objetivo é armazenar


informações sobre os arquivos para que possam ser recuperados posteriormente.


**Professor, eu não entendi ainda! Galera, é basicamente como as informações são armazenadas**


**em disco – por conta dele, o sistema operacional é capaz de saber exatamente onde um**


**determinado arquivo está armazenado. No Windows, temos três opções de sistemas de arquivos**


atualmente: FAT16, FAT32 e NTFS. Vejam na imagem anterior que a Partição C do meu


computador utiliza o sistema de arquivos NTFS.


**(FUB – 2016) A forma de organização dos dados no disco rígido do computador é**


chamada de sistema de arquivos, como, por exemplo, o NTFS e o FAT32.


**_______________________**


**Comentários: o sistema de arquivos é realmente a forma de organização dos dados no disco rígido. Além disso, NTFS e FAT32**


realmente são exemplos possíveis de sistemas de arquivos (Correto).


### FAT16 (File Allocation Table 16)


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


88


176



<!-- Página 89 -->

É o sistema de arquivos utilizado pelo MS-DOS e outros sistemas operacionais baseados em


Windows para organizar e gerenciar arquivos em um disco. Ele é atualmente indicado para ser


**utilizado apenas em discos pequenos (celulares, cartões de memória e pequenos pen-drives). Por**


**ser um sistema de arquivos de 16 bits, permite a criação de 65536 endereços que podem variar**


**de 16KB a 64 KB, resultando em um limite de 4 GB (65536 x 64KB = 4GB) para as partições.**


Os discos maiores devem ser particionados em múltiplos volumes de 4 GB para poderem ser


aproveitados por este sistema de arquivos. Armazena arquivos de, no máximo, 2GB. Certinho?


**(TRE/AL – 2015) O sistema de arquivos mais simples e compatível com praticamente**


todos os sistemas operacionais Windows e também com dispositivos como câmeras,


palmtops, celulares e mp3 players denomina-se:


a) EXT3.


b) NTFS.


c) HPFS.


d) FAT32.


e) FAT16.


**_______________________**


**Comentários: o sistema de arquivos mais simples do Windows é o FAT16 (Letra E).**


### FAT32 ( File Allocation Table 32)


**Sucessor do FAT 16, foi incorporado nas versões do Windows 98 em diante. O FAT32 dá suporte**


a tamanhos de cluster a partir de 4 KB, o que proporciona a alocação de espaço mais eficiente nas


unidades e ainda utilização de discos maiores, de até 32 GB, sem a necessidade de


particionamentos. Ainda é utilizado na formatação de mídias flash como cartões de memória e pen-


drives. Armazena arquivos de, no máximo, 4GB e vem sendo substituído pelo NTFS.


**(SEJUS/PI – 2017 – Item I) O sistema de arquivos NTFS passou a substituir o FAT32, por**


ser mais seguro e permitir manipulação de arquivos maiores.


**_______________________**


**Comentários: ele realmente vem sendo substituído pelo NTFS (Correto).**


**(UFBA – 2017) As partições do sistema de arquivos FAT32 são limitadas em tamanho**


para um máximo de 4GB.


**_______________________**


**Comentários: a partição no FAT32 é de até 32 Gb; o tamanho dos arquivos suportados é que é de 4 Gb (Errado).**


### NTFS (New Technology File System)


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


89


176



<!-- Página 90 -->

**Sistema de arquivos avançado que fornece desempenho, segurança, confiabilidade e recursos**


**não encontrados em nenhuma versão de FAT. É o padrão atual, utilizado nos Windows XP, Vista,**


7, 8, 10 e 11. O NTFS garante a consistência do volume usando um registro de transações padrão e


técnicas de recuperação. Se um sistema falhar, o NTFS usará as informações de seu arquivo de log


e de pontos de verificação para restaurar a consistência do sistema de arquivos.


**O NTFS também suporta recursos avançados, como permissões de arquivo e de pasta, cotas de**


**disco e atributos avançados de criptografia EFS e compactação. Seus clusters suportam até 2048**


KB, além de suportar volumes de até 8 PB (Petabytes) em partições padrão (partições de


inicialização ou de boot). Como esse é um sistema de arquivo moderno, ele está em constante


mudança. Logo, muito cuidado na hora de fazer questões de prova...


EFS (Encrypting File System) é um sistema de arquivos que, trabalhando em NTFS, permite a


criptografia de arquivos no nível de sistema. A tecnologia transparentemente permite a arquivos


contidos serem criptografados nas partições NTFS onde é habilitado para proteger dados


confidenciais a pessoas com acesso físico ao computador – EFS é incompatível com a compressão


de pastas. Mais algumas características...


(1) A criptografia é simples; basta marcar uma caixa de seleção nas propriedades do arquivo ou da


pasta para ativá-la (sim, a criptografia é por pastas/arquivos individualmente); (2) Você possui


controle sobre quem pode ler os arquivos; (3) Os arquivos são criptografados quando você os fecha,


mas estão automaticamente prontos para uso quando você os abre; (4) Ele criptografa somente


arquivos da conta de usuário à qual está associado.


**(TRF4 – 2014) Em relação à segurança oferecida pelos sistemas de arquivos do ambiente**


Windows, a configuração de permissões de segurança para pastas e arquivos e a


criptografia, são opções permitidas:


a) somente em NTFS.


b) em FAT32 e NTFS.


c) somente em HPFS.


d) em NTFS e HPFS.


e) somente em FAT32.


**_______________________**


**Comentários: somente o NTFS possui esses recursos de segurança (Letra A).**


**Vejamos a seguir uma tabela de compatibilidade entre sistemas operacionais e sistemas de**


**arquivos. Essa tabela fornece uma visão geral rápida sobre a interação entre diferentes sistemas de**


arquivos e sistemas operacionais, útil para planejar o uso de dispositivos de armazenamento


externos ou transferências de arquivos entre diferentes plataformas – é importante saber essas


informações para definir qual sistema de arquivo é adequado para pendrives, por exemplo.


Compatibilidade


Windows


Linux


Mac


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


90


176


==3d76e4==



<!-- Página 91 -->

Fat16


Totalmente Suportado


Totalmente Suportado


Totalmente Suportado


Fat32


Totalmente Suportado


Totalmente Suportado


Totalmente Suportado


ntfs


Totalmente Suportado


Somente Leitura3


Somente Leitura4


3 É possível realizar escritas por meio de uma implementação específica chamada NTFS-3G.


4 É possível realizar escritas por meio de ferramentas de terceiros.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


91


176



<!-- Página 92 -->

## Backup e Restauração


INCIDÊNCIA EM PROVA: média


**Um backup é uma cópia de segurança, uma cópia armazenada em uma mídia removível e**


**guardada em um local onde o mesmo incidente não danifique o original e a cópia. Recomenda-**


se realizar backups dos arquivos pessoais, documentos, fotos, planilhas, arquivos que possam gerar


impacto (prejuízo financeiro). O Windows possui um software que gerencia o backup, facilitando a


atualização do mesmo.


Professor, como eu faço esse backup? Você pode configurar as opções de backup para alguma


**unidade (de preferência uma unidade diferente da unidade copiada). Uma ideia interessante – que**


**eu recomendo para todo mundo – é fazer um backup da sua pasta de usuário. Como assim,**


professor? Cara, se você pesquisar, encontrará uma pasta com o nome C:\Usuários\<seu_nome>.


Ela contém, em tese, a maioria dos seus arquivos e documentos. Vejam o meu caso abaixo:


Para configurar seu backup, basta acessar o Botão Iniciar > Configurações > Atualização &


Segurança > Backup > Adicionar uma unidade e escolher a unidade uma externa ou local de rede.


**(TRT/ES – 2013) Consta, na maioria das versões do sistema operacional Windows, uma**


ferramenta para realização de becape do sistema.


**_______________________**


**Comentários: ele realmente possui uma ferramenta nativa para realização de becape do sistema (Correto).**


E o que é a restauração? Galera, essa é uma parada bem interessante! Sabe quando você instala


algum programa no seu computador, mas ele acaba desconfigurando várias coisas? Pois é, você pode


se arrepender profundamente! E se eu te dissesse que há uma maneira de reverter o que você fez? O


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


92


176



<!-- Página 93 -->

**Windows possui um recurso chamado Ponto de Restauração, que permite ao usuário reverter o**


estado de um computador (como arquivos de sistema, programas instalados, configurações, etc).


Como assim, Diego? É isso mesmo que você leu: ele permite que você reverta o estado de um


computador para um ponto anterior no tempo, que pode ser utilizado para recuperar o sistema de


um mal funcionamento, instalação ou outros problemas. E como funciona? Basicamente é


**necessário criar um ponto de restauração! Ao reativá-lo, é como se voltasse no tempo e deixasse**


**seu computador da mesma forma como ela estava em uma determinada data.**


O usuário pode criar um ponto de restauração manualmente ou o sistema pode criar pontos de


restauração automaticamente. Quando realizada com sucesso, a restauração do sistema não


afetará seus arquivos pessoais, mas removerá os aplicativos, os drivers e as atualizações instaladas


**após a criação do ponto de restauração. É importante mencionar que ela pode eventualmente**


**ser desfeita caso seja o desejo do usuário!**


**(IF/PI – 2012) O recurso que permite o Windows desfazer alterações realizadas pela**


instalação de algum programa no sistema e volte às configurações em vigor, antes desta


instalação é:


a) limpeza de disco


b) backup


c) login


d) desfragmentador de disco


e) restauração do sistema


**_______________________**


**Comentários: o recurso que permite desfazer alterações realizadas é chamado de restauração do sistema (Letra E).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


93


176



<!-- Página 94 -->

## Área de Trabalho Remota


INCIDÊNCIA EM PROVA: baixa


Galera, tem uma parada muito legal chamada Acesso Remoto. Toda vez que eu mostro isso para


**minha noiva, ela fica impressionada. Pessoal, por meio do acesso remoto, é possível acessar e**


**controlar um computador remotamente. Uau, professor... não diga! Vou contar uma situação**


bastante comum no meu trabalho! Eu vou fazer alguma apresentação sobre algum projeto em uma


sala de reunião em outro andar do meu prédio.


Chego lá todo feliz e... percebo que eu esqueci a apresentação


no meu computador. Putz, eu vou ter que descer láááá no


térreo – que é onde eu trabalho – para buscar o arquivo, colocá-


lo em um pendrive e subir com ele para a apresentação? Não,


**eu posso utilizar o acesso remoto! Por meio de um**


**computador do outro andar, eu posso acessar o meu**


**computador e buscar a minha apresentação. Tudo isso sem**


descer e subir andar algum! Obrigado, Deus da Tecnologia!


**Professor, eu posso fazer o que eu quiser? Calma, também não é assim! Caso haja um firewall na**


**rede, ele pode controlar todos os dados que trafegam na rede e pode permitir ou impedir o fluxo**


**de acessos da Conexão de Área Remota. Eu já vi essa pegadinha em prova algumas vezes,**


portanto tomem muito cuidado! Legal? Ela não é imune às configurações de ativos de segurança e


firewall. Vejamos um exercício...


**(CRO/PR – 2016) Um funcionário deseja acessar de casa o computador do trabalho e ter**


acesso a todos os programas, arquivos e recursos de rede, como se estivesse em frente


ao computador do trabalho. Para isso, considerando que ambos os computadores


utilizam o sistema Operacional Windows, terá que utilizar uma tecnologia do Windows


chamada:


a) Cloud Computing.


b) Conexão de Área de Trabalho Remota.


c) Área de Transferência Remota.


d) Virtual Private Network.


e) Tunelamento de Acesso Remoto.


**_______________________**


**Comentários: a tecnologia do Windows utilizada para acessar um computador à distância é a Conexão de Área de Trabalho**


Remota (Letra B).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


94


176



<!-- Página 95 -->

## Modo de Segurança


INCIDÊNCIA EM PROVA: média


**O Modo de Segurança é uma série de opções de inicialização que inicia o Windows com um**


**conjunto limitado de arquivos e drivers. Normalmente é usado para a solução de problemas com**


programas ou drivers com problemas para iniciar corretamente ou que possam estar impedindo


que o Windows seja executado corretamente. No modo de segurança, o Windows é iniciado em um


estado básico, usando um conjunto limitado de arquivos e drivers. E qual a utilidade disso?


Isso pode ajudar a solucionar problemas no computador! Como assim, professor? Vamos ver um


exemplo: se o problema não ocorrer no modo de segurança, você saberá que as configurações


padrão e os drivers básicos do dispositivo não estão causando o problema encontrado. Há


**basicamente duas versões do modo de segurança: Modo de Segurança e Modo de Segurança com**


**Rede. E qual a diferença entre eles?**


Na verdade, eles são muito semelhantes! No entanto, o segundo inclui os drivers e serviços de rede


de que você precisará para acessar a Internet e outros computadores em sua rede, ou seja, ele


permite que você acesse à internet. Diego, como eu faço para ativar esses modos de segurança?


**Cara, é bem tranquilo! Basta pressionar a tecla F8 durante a inicialização do seu computador (no**


momento que você o liga ou o reinicia).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


95


176



<!-- Página 96 -->

**(CREF/SC – 2013) É o método de iniciar o Windows utilizando apenas arquivos e drivers**


básicos. Para iniciar o computador usando-o, basta pressionar a tecla F8 durante a


inicialização. Esse método pode permitir iniciar o computador quando algum problema


impede a sua inicialização correta. O método citado é conhecido como:


a) Procedimento de restauração.


b) Bootset.


c) Boot setup.


d) Modo de segurança.


e) Processo de reparação.


**_______________________**


**Comentários: o método para iniciar o sistema operacional apenas com seus recursos básicos é o Modo de Segurança (Letra D).**


**(Prefeitura de Mogi Mirim/SP – 2016) Durante a inicialização do MS Windows, se o**


usuário deseja iniciá-lo em Modo de Segurança, qual (is) tecla (as) deverá (ão) ser


pressionada(s)?


a) F8


b) Alt+F8


c) Ctrl+Alt+Del


d) F5


**______________________**


**Comentários: o atalho utilizado para iniciar o sistema operacional em modo de segurança é o F8 (Letra A).**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


96


176



<!-- Página 97 -->

## Bitlocker


INCIDÊNCIA EM PROVA: baixíssima


**Vamos falar rapidamente sobre bitlocker! O que seria isso, Diego? Trata-se de um recurso de**


**proteção de dados que se integra ao sistema operacional a fim de enfrentar as ameaças de**


**roubo de dados ou exposição de computadores perdidos, roubados ou incorretamente**


**descomissionados. Em poucas palavras, pode-se afirmar que se trata de um recurso utilizado para**


criptografia de unidades de disco e proteção de dados.


Ele pode ser utilizado para atenuar o acesso não autorizado a dados em computadores perdidos ou


roubados, criptografando todos os arquivos do usuário e do sistema na unidade do sistema


operacional e verificando a integridade dos componentes de inicialização e os dados de


**configuração da inicialização. Na prática, o bitlocker é um recurso que permite criptografar**


**unidades de disco. O que são unidades de disco?**


Basicamente são dispositivos utilizados como sistema de armazenamento secundário em um


computador (Ex: HD, SSD, etc). O bitlocker basicamente criptografa as unidades de disco do


computador, fornecendo proteção contra roubo ou exposição de dados nos computadores e nas


**unidades removíveis perdidas ou roubadas. Você pode inserir uma senha de modo que apenas**


**aqueles que a possuem podem acessar os dados da unidade.**


Ao ativar o bitlocker, ele codifica as informações e impede que hackers façam uso delas sem inserir


a chave definida pelo usuário. A partir do Windows 7, a Microsoft incluiu a funcionalidade BitLocker


To Go, que é capaz de proteger unidades de dados externas, como pendrives e discos rígidos


**portáteis. Esse recurso está disponível no Windows Vista, Windows 7, Windows 8 e Windows**


**10, mas não está disponível em todas as versões.**


No Windows Vista, é necessário possuir a versão Ultimate, Business ou Enterprise. No Windows 7,


ele está presente nas versões Ultimate e Enterprise. Para o Windows 8 e 10 é necessário possuir a


versão Professional ou Enterprise. Para ativar o bitlocker, basta acessar: Painel de Controle >


Sistema e Segurança > Criptografia de Unidade de Disco Bitlocker. Outra maneira é clicando com o


botão direito na unidade e clicando em Ativar Bitlocker.


**Em alguns casos, era necessário utilizar um TPM (Trusted Platform Module). O que seria isso? É um**


**chip especial que roda uma autenticação no seu hardware, software e firmware. Se o TPM**


**detecta uma mudança não autorizada, o computador irá reiniciar em um modo restrito para**


**bloquear potenciais ataques, sendo que o próprio BitLocker informa se a sua máquina possui**


**esse chip. É basicamente isso que precisamos saber sobre esse tema...**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


97


176



<!-- Página 98 -->

## Windows Hello


INCIDÊNCIA EM PROVA: baixíssima


**O Windows Hello é um sistema de autenticação biométrica desenvolvido pela Microsoft, que**


**permite aos usuários acessar dispositivos compatíveis com Windows (como PCs e laptops) e**


**serviços online através de métodos biométricos ao invés de senhas tradicionais. Esses métodos**


incluem reconhecimento facial, leitura de impressão digital e escaneamento da íris, oferecendo


uma forma mais pessoal, segura e rápida de acessar seus dispositivos.


CARACTERÍSTICAS


DESCRIÇÃO


SEGURANÇA


REFORÇADA


Utilizando biometria, o Windows Hello oferece uma camada de segurança mais robusta que as


senhas tradicionais. Biometrias são únicas para cada indivíduo e são mais difíceis de serem


roubadas ou replicadas do que senhas.


CONVENIÊNCIA


Com o Windows Hello, os usuários podem desbloquear seus dispositivos simplesmente olhando


para a câmera ou tocando no sensor de impressão digital, eliminando a necessidade de lembrar


e digitar senhas complexas.


PRIVACIDADE


As informações biométricas usadas pelo Windows Hello são armazenadas localmente no


dispositivo e não são compartilhadas com a Microsoft nem armazenadas na nuvem, o que


protege a privacidade do usuário.


COMPATIBILIDADE


O Windows Hello é compatível com qualquer dispositivo que possua o hardware necessário,


como uma câmera infravermelha para reconhecimento facial ou um sensor de impressão digital.


Ele também suporta dispositivos e acessórios que integram essas tecnologias.


FACILIDADE DE


CONFIGURAÇÃO


Configurar o Windows Hello é um processo direto, geralmente acessado através das


configurações de Contas no Painel de Controle do Windows, sob as opções de "Opções de


entrada".


INTEGRAÇÃO COM


APLICATIVOS E


SERVIÇOS


Além do acesso ao sistema, o Windows Hello pode ser usado para autenticar o acesso a


**aplicativos e serviços compatíveis, oferecendo uma experiência de uso contínua e segura.**


**(IADES / CRF-DF – 2017) O recurso Windows Hello do Windows 10 é:**


a) um assistente digital que permite realizar tarefas e definir lembretes.


b) uma proteção abrangente, incluindo antivírus, firewall, Windows Defender e


tecnologias anti-phishing.


c) uma forma de acessar rapidamente o espaço de trabalho e usar o esboço da tela


d) um navegador que possibilita uma experiência de web pessoal e responsiva.


e) uma credencial de acesso sem senha que oferece um modo mais rápido e seguro de


desbloquear seus dispositivos Windows.


**_______________________**


**Comentários: Windows Hello é uma funcionalidade de autenticação sem senha do Windows que permite aos usuários**


desbloquear seus dispositivos de forma rápida e segura usando métodos biométricos como reconhecimento facial, impressão


digital e escaneamento de íris. Essa tecnologia oferece maior segurança e conveniência, eliminando a necessidade de lembrar e


digitar senhas (Letra E).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


98


176



<!-- Página 99 -->

## Contas de Usuário


INCIDÊNCIA EM PROVA: baixíssima


No Windows, as contas de usuário são essenciais para gerenciar as configurações e os dados de


**diferentes usuários em um único dispositivo. Existem principalmente três tipos de contas:**


TIPOS DE


CONTAS


DESCRIÇÃO


CONTA DE


ADMINISTRADOR


Tem acesso total ao sistema, permitindo gerenciar configurações de software e hardware,


instalar aplicativos e acessar todos os arquivos, alterar/remover senhas.


CONTA PADRÃO Para uso diário, essa conta permite executar aplicativos e realizar tarefas comuns, mas limita as


alterações que afetam outros usuários ou a segurança do sistema.


CONTA DE


CONVIDADO


Usada para usuários temporários, oferecendo acesso limitado para proteger os dados do


proprietário da conta.


Cada tipo de conta tem privilégios específicos para atender a diferentes necessidades de segurança


e uso. Lembrando que o Windows é um sistema operacional multiusuário, logo ele permite a criação


e o gerenciamento de várias contas, cada usuário (conta) com sua própria área de trabalho e seus


**arquivos e pastas. Um único computador pode ser compartilhado por vários usuários. O Windows**


**oferece duas opções para gerenciar usuários: contas oficiais da Microsoft e contas locais.**


Cada tipo possui características e aplicações distintas, e a escolha ideal depende das suas


necessidades e do ambiente de uso.


TIPOS DE


usuários


DESCRIÇÃO


Oficiais da


Microsoft


Vinculadas a um endereço de e-mail e senha da Microsoft, permitindo acesso a serviços como


OneDrive, Skype e Windows Store. Armazenam configurações, arquivos e aplicativos na nuvem,


acessíveis em qualquer dispositivo com a mesma conta. Eliminam a necessidade de criar e


gerenciar contas separadas para cada dispositivo. Suportam recursos de segurança adicionais,


como autenticação de dois fatores e Windows Hello.


Locais


(Offline)


Armazenadas no próprio computador, sem necessidade de conexão com a internet. Não


transmitem dados pessoais para a Microsoft. Permitem maior controle sobre o acesso a arquivos


**e programas. São ideias para ambientes offline ou com restrições de internet.**


**Contas com permissões de administrador são mais propensas a ataques. É crucial utilizar práticas**


de segurança robustas, como senhas fortes e antivírus atualizado. Em ambientes com diversos


usuários, é recomendável utilizar contas oficiais da Microsoft para facilitar o gerenciamento


centralizado e a sincronização de dados. Contas locais não permitem sincronização de dados entre


dispositivos. Se a portabilidade for crucial, contas oficiais da Microsoft são a melhor opção.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


99


176



<!-- Página 100 -->

**No Windows, cada usuário pode criar uma conta independente, protegida por senha, com**


**configurações personalizadas e arquivos particulares. Para criar uma nova conta de usuário no**


Windows, o usuário poderá ir no Painel de Controle > Contas de Usuário > Gerenciar Contas >


Adicionar um novo usuário > adicionar outra pessoa a este PC > inserir o e-mail > Concluir. Outra


opção é ir em Configurações > Contas > Contas > Família > Adicionar Alguém.


Lembrando que, caso exista mais de uma conta de usuário, é possível que programas e aplicativos


instalados para determinado usuário não fiquem disponíveis para os demais. Ademais, caso haja


necessidade de sincronizar tema e senha associados à conta do usuário, é possível escolher a opção


Sincronizar Configurações, a qual – uma vez ativada – permite a sincronização dessas definições em


todos os dispositivos Windows em que o usuário iniciar a sessão com a sua conta Microsoft.


**(FGV / MPE-GO – 2022) Dado que, numa instalação Windows 10, o arquivo Texto.docx**


está localizado na pasta


C:\Users\WWW\Desktop\XXXX\YYY\ZZZ\TTT\


a conta de usuário à qual esse arquivo está vinculado é:


a) TTT.


b) WWW.


c) XXX.


d) YYY.


e) ZZZ.


**_______________________**


**Comentários: No Windows, a estrutura do caminho (path) de um arquivo indica a localização do arquivo dentro do sistema de**


arquivos hierárquico. Vamos analisar o caminho fornecido:


- C: é a unidade de disco onde o Windows está instalado.


- Users é a pasta que contém os perfis de todos os usuários do sistema.


- WWW é a pasta específica do usuário "WWW" que está logado no sistema. É o diretório home do usuário.


- Desktop é a pasta dentro do perfil do usuário "WWW" que representa a área de trabalho do usuário.


Logo, no caminho C:\Users\WWW\Desktop\XXXX\YYY\ZZZ\TTT\, a conta de usuário à qual o arquivo Texto.docx está vinculado


é "WWW", pois é o nome do diretório de usuário (Letra B).


## Gerenciador de Tarefas


INCIDÊNCIA EM PROVA: média


O Gerenciador de Tarefas é uma ferramenta essencial para monitorar e gerenciar o desempenho


do sistema, processos em execução e aplicativos ativos. Ele permite que os usuários visualizem o


uso da CPU, memória RAM, disco e rede em tempo real, ajudando a identificar gargalos e


problemas de desempenho. Além disso, ele possibilita encerrar programas que estejam travados,


evitando a necessidade de reiniciar o computador para recuperar a estabilidade do sistema.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


100


176



<!-- Página 101 -->

Uma das funcionalidades mais úteis do Gerenciador de Tarefas é a aba "Processos", que exibe todos


os programas e serviços em execução no sistema. Nela, os usuários podem verificar quais


aplicativos estão consumindo mais recursos e, se necessário, finalizá-los manualmente. Outra aba


importante é a "Inicializar", que permite gerenciar quais programas são iniciados automaticamente


com o Windows, contribuindo para otimizar o tempo de inicialização do sistema.


O Gerenciador de Tarefas (CTRL+SHIFT+ESC) também conta com a aba "Desempenho", que


fornece gráficos detalhados sobre o uso do processador, memória, discos e rede. Isso é útil para


diagnosticar problemas de lentidão ou consumo excessivo de recursos por determinados


aplicativos. Já a aba "Histórico de aplicativos" apresenta informações sobre o uso de CPU e rede por


aplicativos da Microsoft Store, permitindo um controle mais detalhado do consumo de recursos.


Além disso, usuários avançados podem utilizar a aba "Serviços" para gerenciar processos em


segundo plano e a aba "Detalhes", que fornece informações técnicas mais aprofundadas sobre cada


processo em execução. Com essas ferramentas, o Gerenciador de Tarefas se torna um aliado


poderoso para manter o sistema funcionando de forma eficiente, solucionar problemas de


desempenho e garantir um melhor controle sobre os aplicativos ativos no Windows.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


101


176



<!-- Página 102 -->

## LISTA DE ATALHOS


**INCIDÊNCIA EM PROVA: Altíssima**


**ATENÇÃO: os Atalhos abaixo se referem à versão em português da ferramenta**


**ATALHOs importantes**


**DESCRIÇÃO**


**CTRL + A Seleciona todos os itens da Área de Trabalho (Desktop).**


**CTRL + C Copia os itens selecionados.**


**CTRL + X Recorta os itens selecionados.**


**CTRL + V Cola os itens selecionados.**


**CTRL + Z Desfaz a última ação.**


**CTRL + Y Refaz a última ação desfeita por meio do CTRL + Z.**


**CTRL + ESC Aciona o Menu Iniciar.**


**CTRL + SHIFT + ESC Abre o Gerenciador de Tarefas do Windows.**


**ALT + TAB Alterna entre as janelas abertas, exibindo uma bandeja com miniaturas das janelas.**


**CTRL + ALT + DEL Exibe a tela de segurança do Windows com diversas opções.**


**ALT + F4 Fecha a janela atual.**


**DELETE Envia o item selecionado para a Lixeira do Windows.**


**SHIFT + DELETE Exclui o item selecionado definitivamente.**


**WIN + D Minimiza todas as janelas, incluindo aquelas que não suportam esse comando.**


**WIN + E Abre o Explorador de Arquivos.**


**WIN + L Bloqueia o computador.**


**WIN + M Minimiza todas as janelas, exceto aquelas que não suportam esse comando.**


**WIN + I Abrir a janela de Configurações do Windows.**


**WIN + SHIFT + M Exibe todas as janelas minimizadas pelas teclas WIN+M.**


**WIN + R Inicia o caixa de diálogo Executar, que permite executar um arquivo ou programa.**


**WIN + PAUSE/BREAK Abre a janela de Propriedades do Sistema.**


**WIN + → Redimensiona a janela ativa, fazendo-a ocupar a metade direita da tela.**


**WIN + ← Redimensiona a janela ativa, fazendo-a ocupar a metade esquerda da tela.**


**WIN + ↑ Redimensiona a janela ativa, maximizando-a.**


**WIN + ↓ Redimensiona a janela ativa restaurando-a para o tamanho anterior.**


**F1 Abre a ajuda do Windows.**


**F2 Renomeia o item selecionado (pasta ou arquivo).**


**F3 Abre o campo de pesquisa na própria janela ativa.**


**F4 Abre o campo histórico de endereços, da barra de endereços.**


**F5 Atualiza os itens exibidos.**


**F6 Muda o foco do cursor entre os frames da janela.**


**F10 Ativa o Menu Arquivo.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


102


176



<!-- Página 103 -->

**F11 Alterna para exibição em tela cheia.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


103


176


==3d76e4==



<!-- Página 104 -->

## RESUMO


**REQUISITOS MÍNIMOS**


**ARQUITETURA**


x86 (32 Bits)


x64 (64 Bits)


**PROCESSADOR**


1 Ghz


1 Ghz


**MEMÓRIA (RAM)**


1 Gb


2 Gb


**ESPAÇO LIVRE (HD)**


16 Gb


20 Gb


**VERSÕES**


**DESCRIÇÃO**


**WINDOWS 10**


**HOME**


O Windows 10 Home foi projetado para uso em PCs, tablets e PCs 2-em-1. Inclui todos os recursos


direcionados ao consumidor.


**WINDOWS 10**


**PRO**


O Windows 10 Pro inclui todos os recursos do Windows 10 Home, com recursos adicionais


voltados para ambientes de negócios, como o Active Directory, a Área de Trabalho Remota, o


BitLocker, o Hyper-V e o Windows Defender Device Guard.


**WINDOWS 10**


**EDUCATION**


O Windows 10 Education é distribuído através do Licenciamento por Volume Acadêmico. Essa


**versão possui alguns recursos a menos do que o Windows 10 Enterprise.**


**WINDOWS 10**


**ENTERPRISE**


O Windows 10 Enterprise fornece todos os recursos do Windows 10 Pro, com recursos adicionais


para ajudar com organizações baseadas em TI. O Windows 10 Enterprise é configurável em três


filiais, canal semestral, canal semestral (segmentado) e Windows Insider.


### Guias


### Grupos


### Botões de


### Ação/Comandos


### Botão iniciar


### Central de ações


### Área de notificação


### Caixa de pesquisa


### Visão de tarefas


### GUIAS


### GRUPOS


### comandos


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


104


176



<!-- Página 105 -->

**ITEM DE MENU**


**DESCRIÇÃO**


**SISTEMA E**


**SEGURANÇA**


Como um Opala 71, o Windows precisa de manutenção ocasional. Nesta categoria, é possível


descobrir como acelerar o Windows, liberar espaço no disco rígido, fazer backup dos seus dados,


criar um ponto de restauração, desfragmentar o disco, tratar do Firewall do Windows, do


Windows Update, do Windows Defender e do Controle Parental. Enfim, trata de um bocado de


configurações do sistema, opções de segurança e ferramentas administrativas.


**REDES E INTERNET**


A categoria Rede e Internet permite visualizar o status de sua rede; configurar uma conexão de


banda larga, discada ou VPN; permite configurar um roteador ou ponto de acesso; permite


solucionar problemas de rede; permite diagnosticar e reparar problemas de rede ou obter


informações sobre como solucionar problemas; permite alterar configurações de um adaptador


de rede e alterar configurações de compartilhamento avançado.


Faixa de opções


Painel de navegação


Barra de status


Painel de visualização


Caixa de pesquisa


Barra de endereço


Barra de título


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


105


176


==3d76e4==



<!-- Página 106 -->

**HARDWARE E**


**SONS**


Nessa categoria, é possível tratar da configuração de diversos dispositivos periféricos; adicionar


dispositivos; configurar impressoras e mouses; alterar configurações padrão para mídia ou


dispositivos; reproduzir CDs ou outras mídias automaticamente; ajustar configurações de som;


ajustar volume e alterar sons do sistema; gerenciar os dispositivos de áudio; alterar


configurações de economia de energia; funcionamento de botões de energia; entre outros.


**PROGRAMAS**


A categoria Programas permite desinstalar um programa; ativar ou desativar recursos do


Windows; exibir atualizações instaladas; executar programas criados para versões anteriores do


Windows; alterar as configurações padrão para a mídia ou dispositivos; exibir configurações do


Painel de Controle do Java; entre outros.


**CONTAS DE**


**USUÁRIO**


A categoria de Contas de Usuário permite alterar o nome e tipo de conta; remover contas de


usuário; exibir e excluir informações de logon salvas para sites, aplicativos conectados e redes;


configurar propriedades de perfil de usuário avançado; alterar variáveis de ambiente; alterar


configurações de e-mail; entre outros.


**APARÊNCIA E**


**PERSONALIZAÇÃO**


Permite alterar propriedades de navegação e barra de tarefas; permite configurar a central de


facilidade de acesso; acomodar deficiência visual; utilizar leitor de tela; ativar teclas de fácil


acesso; ativar ou desativar o alto contraste; alterar opções do explorador de arquivos; especificar


o clique simples ou duplo para abrir; mostrar pastas e arquivos ocultos; visualizar, excluir ou


mostrar e ocultar fontes; alterar configurações de fontes; entre outros.


**RELÓGIO E REGIÃO**


Essa categoria permite alterar as configurações de data, hora, idioma, fuso horário e região no


Windows. Você pode adicionar relógios adicionais com fusos diferentes, alterar o formato


utilizado de data e hora, entre outros. Nas versões anteriores, essa opção era chamada de


Relógio, Idioma e Região.


**FACILIDADE DE**


**ACESSO**


Na categoria Facilidade de Acesso, permite-se que o Windows sugira configurações; otimizar


exibição visual; substituir os sons por indicações visuais; alterar o funcionamento do mouse;


alterar o funcionamento do teclado; iniciar o reconhecimento de fala; configurar microfone;


entre outros. Aqui você pode configurar a lupa, o teclado virtual, o narrador, o alto contraste,


entre outros.


**UNIDADE DE DISCO**


**MÍDIA PADRÃO**


**EXEMPLO**


**A:**


Disquete


**B:**


Disquete


**C:**


Disco Rígido (Em geral, Windows)


**D:**


Não há padrão definido a partir de D:


**PRINCIPAIS COMANDOS**


**DESCRIÇÃO**


**DIR**


Lista o conteúdo de um diretório.


**COPY**


Copia arquivos.


**MOVE**


Move arquivos.


**DEL (ERASE)**


Exclui arquivos.


**MD**


Cria diretórios.


**RD**


Exclui diretórios vazios.


**CD**


Troca (entra e sai) de diretório.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


106


176



<!-- Página 107 -->

**REN (RENAME)**


Renomeia arquivos.


**TREE**


Exibe a arvore de diretórios.


**DELTREE**


Exclui diretórios cheios ou vazios.


**CaractereS INVÁLIDOS**


**SÍMBOLO**


**REPRESENTAÇÃO**


**BONECO**


**ASPAS**


“


Cabelo do boneco


**DOIS-PONTOS**


:


Olhos do boneco (deitado)


**ASTERISCO**


*


Boca do boneco


**MENOR QUE**


<


Braço esquerdo do boneco


**PIPE**


|


Corpo do boneco ou barra vertical


**MAIOR QUE**


>


Braço direito do boneco


**BARRA**


/


Perna esquerda do boneco


**BARRA INVERTIDA**


\


Perna direita do boneco


**INTERROGAÇÃO**


?


Sexo indefinido do boneco


**BOTÕES DE DIMENSIONAMENTO**


**DESCRIÇÃO**


**MINIMIZAR**


Diminui o tamanho da janela de modo que ela passe a ser representada apenas como


um botão na barra de tarefas.


**RESTAURAR TAMANHO**


Exibe a janela com tamanho original, esse botão só aparece quando a janela está


maximizada.


**MAXIMIZAR**


Aumenta o tamanho da janela de modo que ela preencha toda a área de trabalho.


Esse botão só aparece quando a janela está restaurada.


**FECHAR**


Fecha a janela (ALT + F4).


## PARA MAIS DICAS:


## www.instagram.com/professordiegocarvalho


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


107


176



<!-- Página 108 -->

## MAPA MENTAL


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


108


176



<!-- Página 109 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


109


176



<!-- Página 110 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


110


176



<!-- Página 111 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


111


176


==3d76e4==



<!-- Página 112 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


112


176



<!-- Página 113 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


113


176



<!-- Página 114 -->

**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


114


176



<!-- Página 115 -->

## QUESTÕES COMENTADAS – CESPE


**1. (CESPE / TCE-AC – 2024) No Explorador de Arquivos do Windows, caso se renomeie um arquivo,**


clicando-se diretamente sobre o nome dele ou pela opção Renomear, será criada uma cópia do


**arquivo renomeado e mantida a sua versão anterior.**


**Comentários:**


Ao renomear um arquivo no Explorador de Arquivos do Windows, o sistema apenas altera o nome


do arquivo sem criar uma cópia. A versão anterior do arquivo não é mantida automaticamente, a


menos que haja um backup ou um sistema de controle de versões ativado.


**Gabarito: Errado**


**2. (CESPE / TCE-AC – 2024) No Explorador de Arquivos do Windows, a opção Compartilhar**


permite que um arquivo seja enviado para outro usuário, por meio de aplicativo de


compartilhamento instalado localmente no computador.


**Comentários:**


A opção Compartilhar no Explorador de Arquivos do Windows permite enviar arquivos para outros


usuários por meio de aplicativos instalados, como e-mail, Bluetooth ou serviços de nuvem,


dependendo das opções disponíveis no sistema. Assim, a afirmação está correta.


**Gabarito: Correto**


**3. (CESPE / TCE-AC – 2024) Na opção de configuração do Windows 10, é possível ajustar a**


pesquisa de arquivos nos modos clássico e avançado: no primeiro, a pesquisa é feita de forma


personalizada nas bibliotecas e área de trabalho; no segundo, é possível pesquisar o computador


inteiro.


**Comentários:**


No Windows 10, a pesquisa pode ser ajustada nos modos Clássico e Avançado. No modo Clássico,


a busca é feita apenas em bibliotecas e na área de trabalho. No modo Avançado, a indexação ocorre


em todo o computador, permitindo pesquisas mais amplas.


**Gabarito: Correto**


**4. (CESPE / TCE-AC – 2024) No menu de segurança do Windows 10, é possível visualizar a que rede**


o computador está conectado por meio da opção Firewall e proteção de rede.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


115


176



<!-- Página 116 -->

**Comentários:**


No Windows 10, a opção Firewall e proteção de rede, dentro do Segurança do Windows, exibe os


perfis de firewall ativos (rede pública, privada ou de domínio), mas não informa diretamente a qual


rede o computador está conectado. Essa informação está disponível em Configurações de Rede e


Internet.


**Gabarito: Errado**


**5. (CESPE / TCE-AC – 2024) No Windows Explorer, por meio da opção Propriedades das unidades**


C: ou D:, são disponibilizadas ferramentas que permitem realizar limpeza de disco, como a


verificação de erros e a desfragmentação da unidade.


**Comentários:**


Nas Propriedades das unidades (como C: ou D:) no Windows Explorer é possível acessar


ferramentas que permitem realizar limpeza de disco, além de executar verificação de erros e


desfragmentação do disco, visando melhorar o desempenho e corrigir problemas.


**Gabarito: Correto**


**6. (CESPE / Prefeitura de Mossoró-RN – 2024) O Windows Explorer possui um menu de contexto**


que auxilia a realizar tarefas como Copiar e Colar, Abrir e Abrir com, entre outras.


**Comentários:**


O Windows Explorer possui um menu de contexto, acessado com o botão direito do mouse, que


oferece diversas opções, como Copiar, Colar, Abrir, Abrir com, além de propriedades, compactação


e outras funcionalidades, dependendo do tipo de arquivo ou pasta selecionado.


**Gabarito: Correto**


**7. (CESPE / Prefeitura de Mossoró-RN – 2024) Para localizar um arquivo armazenado localmente**


no computador, o usuário deve selecionar, na lista de opções Este Computador do Windows


Explorer, a unidade Disco Local (C:) e digitar o nome do arquivo no campo de pesquisa acessado


com auxílio do atalho Ctrl + F.


**Comentários:**


No Windows Explorer, é possível pesquisar arquivos na unidade Disco Local (C:) digitando o nome


do arquivo no campo de pesquisa. No entanto, o atalho Ctrl + F não é usado para isso; a pesquisa


pode ser feita diretamente na barra de pesquisa do Explorer.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


116


176



<!-- Página 117 -->

**Gabarito: Errado**


**8. (CESPE / SEPLAG-CE – 2024) No Windows Explorer, a opção Propriedades, quando selecionada**


sobre uma pasta, exibe informações como tamanho e permissões da pasta em uma unidade de


disco.


**Comentários:**


No Windows Explorer, ao selecionar a opção Propriedades de uma pasta, são exibidas informações


como tamanho, localização, número de arquivos, permissões de acesso e outros detalhes


relevantes sobre a pasta na unidade de disco.


**Gabarito: Correto**


**9. (CESPE / Câmara de Maceió - AL – 2024) A funcionalidade Sensor de Armazenamento do**


Windows 10 pode liberar espaço de unidade de armazenamento do usuário automaticamente,


eliminando, entre outros, arquivos temporários e itens da Lixeira.


**Comentários:**


O Sensor de Armazenamento do Windows 10 é uma funcionalidade que libera automaticamente


espaço no disco ao remover arquivos temporários, arquivos da Lixeira e outros itens desnecessários,


conforme configurações definidas pelo usuário.


**Gabarito: Correto**


**10. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Como opção de entrada aos**


dispositivos do usuário, o Windows Hello permite conexão por meio de reconhecimento facial


ou impressão digital.


**Comentários:**


O Windows Hello é um recurso de autenticação biométrica do Windows que permite o login seguro


por meio de reconhecimento facial, impressão digital e PIN, desde que o dispositivo tenha hardware


compatível, como câmera infravermelha ou leitor de digitais.


**Gabarito: Correto**


**11. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, para mitigar o**


acesso não autorizado a dados, tornando os dados inacessíveis por meio de criptografia, é


correto utilizar o recurso denominado BitLocker.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


117


176



<!-- Página 118 -->

**Comentários:**


O BitLocker é um recurso de criptografia do Windows 10 que protege dados armazenados no disco


rígido, tornando-os inacessíveis sem autenticação adequada. Ele mitiga acessos não autorizados,


especialmente em caso de perda ou roubo do dispositivo.


**Gabarito: Correto**


**12. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) O Windows Explorer possui a**


ferramenta Backup On, que faz becape automático e garante a segurança dos arquivos.


**Comentários:**


O Windows Explorer não possui uma ferramenta chamada Backup On. No entanto, o Windows 10


conta com recursos de backup, como Histórico de Arquivos e Backup e Restauração, que permitem


cópias automáticas dos arquivos para segurança dos dados.


**Gabarito: Errado**


**13. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Uma das vantagens do Microsoft**


Office 365 é sua capacidade de proteger arquivos e informações importantes com uma camada


extra de defesa.


**Comentários:**


O Microsoft 365 oferece recursos avançados de segurança, como criptografia de dados,


autenticação multifator (MFA) e proteção contra ameaças cibernéticas, garantindo uma camada


extra de defesa para arquivos e informações importantes.


**Gabarito: Correto**


**14. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) O Windows 10 é um aplicativo da**


Microsoft que permite controlar todos os aspectos da computação em nuvem.


**Comentários:**


O Windows 10 não é um aplicativo, mas sim um sistema operacional da Microsoft. Embora ofereça


integração com a nuvem por meio do OneDrive e outros serviços, ele não é projetado para controlar


todos os aspectos da computação em nuvem.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


118


176



<!-- Página 119 -->

**15. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, o Sensor de**


Armazenamento (storage sense) pode liberar espaço de unidade automaticamente, excluindo,


por padrão, Arquivos temporários, itens na Lixeira, na pasta de Downloads e no OneDrive do


usuário.


**Comentários:**


O Sensor de Armazenamento no Windows 10 pode liberar espaço automaticamente, removendo


arquivos temporários, itens da Lixeira e arquivos da pasta Downloads, conforme configurado.


Porém, no OneDrive, ele só remove arquivos locais que já foram sincronizados, sem excluí-los


definitivamente.


**Gabarito: Errado**


**16. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, ainda que não**


se possa fazer becape de configurações como aplicativos instalados, informações de rede e


senha Wi-Fi, é possível fazer becape de pastas e arquivos do usuário, como documentos e


imagens no OneDrive.


**Comentários:**


No Windows 10, o Histórico de Arquivos e o OneDrive permitem o backup de pastas e arquivos do


usuário. No entanto, o sistema também possibilita o backup de configurações, aplicativos


instalados e credenciais de rede, quando sincronizado com uma conta Microsoft.


**Gabarito: Errado**


**17. (CESPE / MPE-GO – 2024) No sistema operacional Windows, com o uso do Explorador de**


Arquivos, é possível efetuar backup de arquivos do computador para um dispositivo de


armazenamento externo, como um pendrive.


**Comentários:**


No Windows, o Explorador de Arquivos permite copiar e colar arquivos manualmente em


dispositivos externos, como pendrives e HDs externos, funcionando como um backup simples. Para


backups automatizados, o sistema oferece ferramentas como o Histórico de Arquivos.


**Gabarito: Correto**


**18. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Tendo como referência a figura**


precedente, que ilustra uma árvore de diretórios e subdiretórios em um computador com o


Windows 10 instalado, julgue o próximo item.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


119


176



<!-- Página 120 -->

Se o diretório 40-Organização-e-funcionamento for movido, então, por padrão, os seus


subdiretórios serão movidos juntamente com ele, mas não será movido, nessa operação, o


diretório 10-Planejamento-governança-gestao.


**Comentários:**


No Windows 10, ao mover um diretório, todos os seus subdiretórios e arquivos são movidos junto


com ele por padrão. No entanto, outros diretórios que não fazem parte da estrutura movida, como


**10-Planejamento-governança-gestao, permanecerão em seu local original.**


**Gabarito: Correto**


**19. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Para uma estação de trabalho**


Windows 10 em que o Microsoft Defender esteja instalado, ativado e funcionando, não há


solução antimalware sendo executada, uma vez que o Defender funciona como antivírus e não


como antimalware.


**Comentários:**


O Microsoft Defender no Windows 10 é uma solução de segurança completa, funcionando tanto


como antivírus quanto antimalware. Ele protege contra vírus, spyware, ransomware e outras


ameaças, garantindo a execução de uma solução antimalware no sistema.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


120


176



<!-- Página 121 -->

**20. (CESPE / MPE-TO – 2024) O nome de uma nova pasta criada em um disco rígido deve obedecer**


a algumas regras, a exemplo da que limita o tamanho do nome a 64 caracteres.


**Comentários:**


No Windows, o nome de uma pasta pode ter até 255 caracteres, incluindo espaços. Além disso,


certos caracteres especiais, como /:*?"<>|, não são permitidos. A limitação mencionada na questão


(64 caracteres) está incorreta.


**Gabarito: Errado**


**21. (CESPE / MPE-TO – 2024) O redimensionamento dos ícones da área de trabalho do Windows**


10 pode ser feito clicando-se com o botão direito do mouse na área de trabalho, escolhendo-se,


na janela disponibilizada, a opção Exibir e, em seguida, selecionando-se o tamanho desejado


para o ícone.


**Comentários:**


No Windows 10, é possível redimensionar os ícones da área de trabalho clicando com o botão direito


do mouse na área de trabalho, acessando a opção Exibir e escolhendo entre ícones pequenos,


médios ou grandes.


**Gabarito: Correto**


**22. (CESPE / MPE-TO – 2024) O aplicativo Fotos do Windows 10 permite editar uma fotografia e**


fazer ações como recortar, girar, ajustar a aparência e adicionar filtro, além de gravar ou


desenhar na própria foto para incluir contexto.


**Comentários:**


O aplicativo Fotos do Windows 10 oferece ferramentas básicas de edição, permitindo recortar,


girar, ajustar cores e aplicar filtros. Além disso, é possível desenhar ou escrever na imagem usando


a opção de caneta para adicionar contexto.


**Gabarito: Correto**


**23. (CESPE / MPE-TO – 2024) Para a correta organização e gerenciamento de arquivos em um**


computador, é recomendável que se altere o nome de todas as pastas existentes para nomes


que facilitem seu reconhecimento pelo usuário.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


121


176



<!-- Página 122 -->

Alterar os nomes das pastas para facilitar o reconhecimento pode melhorar a organização, mas não


é obrigatório renomear todas as pastas. Algumas pastas do sistema, como Arquivos de Programas


e Windows, devem manter seus nomes para evitar problemas operacionais.


**Gabarito: Errado**


**24. (CESPE / MPE-TO – 2024) O aplicativo Fotos do Windows 10 permite editar uma fotografia e**


fazer ações como recortar, girar, ajustar a aparência e adicionar filtro, além de gravar ou


desenhar na própria foto para incluir contexto.


**Comentários:**


O aplicativo Fotos do Windows 10 oferece ferramentas básicas de edição, permitindo recortar,


girar, ajustar brilho e contraste, aplicar filtros e até desenhar ou anotar sobre a imagem,


adicionando contexto.


**Gabarito: Correto**


**25. (CESPE / MPE-TO – 2024) O redimensionamento dos ícones da área de trabalho do Windows**


10 pode ser feito clicando-se com o botão direito do mouse na área de trabalho, escolhendo-se,


na janela disponibilizada, a opção Exibir e, em seguida, selecionando-se o tamanho desejado


para o ícone.


**Comentários:**


No Windows 10, o redimensionamento dos ícones da área de trabalho pode ser feito clicando com


o botão direito do mouse na área de trabalho, selecionando a opção Exibir e escolhendo entre


ícones pequenos, médios ou grandes.


**Gabarito: Correto**


**26. (CESPE / ITAIPU BINACIONAL – 2024) Na organização e no gerenciamento de arquivos no**


ambiente Windows, é possível usar o Windows Explorer para listar e excluir arquivos e pastas.


Nesse contexto, ao se selecionar um arquivo ou uma pasta (clicando-se com o botão direito do


mouse sobre o respectivo nome) e, na lista disponibilizada, se escolher a opção Excluir, o arquivo


ou a pasta selecionado será


a) removido de forma permanente.


b) movido para a Lixeira.


c) removido para um local temporário.


d) renomeado automaticamente.


e) movido para a pasta Windows.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


122


176



<!-- Página 123 -->

**Comentários:**


(a) Errado. A exclusão pelo botão direito > Excluir não remove permanentemente o arquivo, pois


ele é enviado para a Lixeira, podendo ser restaurado posteriormente;


(b) Correto. Ao excluir um arquivo ou pasta pelo Windows Explorer, ele é movido para a Lixeira,


onde pode ser restaurado ou excluído definitivamente;


(c) Errado. O Windows não utiliza um local temporário específico para arquivos excluídos, exceto


pela Lixeira, que permite recuperação;


(d) Errado. Selecionar Excluir não renomeia automaticamente o arquivo ou pasta, apenas o remove


da pasta original;


(e) Errado. O Windows não move arquivos excluídos para a pasta Windows, e sim para a Lixeira.


**Gabarito: Letra B**


**27. (CESPE / ITAIPU BINACIONAL – 2024) Assinale a opção correta, a respeito do sistema**


**operacional Windows 10.**


a) A instalação padrão do Windows 10 já conta com uma proteção contra vírus de computador


e ameaças.


b) Para se visualizar simultaneamente dois documentos ou aplicativos, é necessário ter duas


telas conectadas ao computador.


c) Não é possível criar pastas na Área de Trabalho do Windows 10.


d) O explorador de arquivos do Windows 10 não permite visualizar fotos ou imagens em


miniaturas.


e) O Google Chrome é um navegador web nativo do Windows 10.


**Comentários:**


(a) Correto. O Windows 10 já vem com o Microsoft Defender Antivirus, que oferece proteção contra


vírus e ameaças sem necessidade de instalação de outro antivírus;


(b) Errado. O Windows 10 permite visualizar dois documentos ou aplicativos simultaneamente em


uma única tela usando o recurso Snap Assist (Ajustar Janelas);


(c) Errado. É possível criar pastas na Área de Trabalho do Windows 10 para organizar arquivos e


atalhos;


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


123


176



<!-- Página 124 -->

(d) Errado. O Explorador de Arquivos do Windows 10 permite visualizar fotos e imagens em


miniatura, facilitando a identificação dos arquivos;


(e) Errado. O Google Chrome não é nativo do Windows 10; o navegador padrão do sistema é o


Microsoft Edge.


**Gabarito: Letra A**


**28. (CESPE / ITAIPU BINACIONAL – 2024) No sistema operacional Windows 10,**


a) não é possível configurar grupos de aplicativos que aparecem no menu Iniciar.


b) a Barra de Tarefas não pode ser personalizada.


c) a funcionalidade Modo Tablet otimiza a interface para dispositivos touchscreen, facilitando a


usabilidade em laptops híbridos.


d) a Barra de Pesquisa, localizada na Barra de Tarefas, permite realizar buscas apenas em


aplicativos e documentos existentes no computador.


e) o papel de parede da Área de Trabalho só pode ser alterado caso se modifique também o


**tema nas configurações de personalização do Windows.**


**Comentários:**


(a) Errado. No Windows 10, é possível configurar grupos de aplicativos no menu Iniciar,


organizando-os e redimensionando os blocos dinâmicos conforme a necessidade do usuário;


(b) Errado. A Barra de Tarefas pode ser personalizada, permitindo fixar aplicativos, alterar sua


posição, ocultá-la automaticamente e modificar seu comportamento;


(c) Correto. O Modo Tablet otimiza a interface do Windows 10 para telas sensíveis ao toque,


tornando os ícones maiores e facilitando a navegação em dispositivos híbridos;


(d) Errado. A Barra de Pesquisa do Windows 10 permite buscar aplicativos, documentos e também


conteúdos na web, caso a pesquisa esteja integrada ao Bing;


(e) Errado. O papel de parede pode ser alterado individualmente, sem a necessidade de mudar todo


o tema do Windows.


**Gabarito: Letra C**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


124


176



<!-- Página 125 -->

**29. (CESPE / CAU-BR – 2024) Caso exista, em um computador com Windows 10, mais de uma conta**


de usuário, é possível que programas e aplicativos instalados para determinado usuário não


**fiquem disponíveis para os demais.**


**Comentários:**


No Windows 10, programas podem ser instalados para todos os usuários ou apenas para uma conta


específica, dependendo da configuração durante a instalação. Aplicativos da Microsoft Store, por


exemplo, são instalados por usuário e podem não ficar disponíveis para os demais.


**Gabarito: Correto**


**30. (CESPE / CAU-BR – 2024) A Barra de Pesquisa, localizada na Barra de Tarefas do Windows 10,**


**permite realizar buscas na Internet.**


**Comentários:**


A Barra de Pesquisa do Windows 10, localizada na Barra de Tarefas, permite pesquisar arquivos,


aplicativos e configurações no computador. Se a pesquisa estiver integrada ao Bing, também é


possível buscar informações diretamente na Internet.


**Gabarito: Correto**


**31. (CESPE / CAU-BR – 2024) Em um computador com sistema operacional (SO) Windows 10, se**


um novo periférico do tipo plug and play for conectado, o SO identificará o dispositivo e buscará


**os drivers adequados para o perfeito funcionamento.**


**Comentários:**


No Windows 10, dispositivos plug and play são reconhecidos automaticamente. O sistema


operacional busca e instala os drivers adequados via Windows Update ou a partir do próprio


dispositivo, garantindo seu funcionamento sem necessidade de configuração manual.


**Gabarito: Correto**


**32. (CESPE / CTI – 2024) Um sistema operacional tem como função principal gerenciar e dar suporte**


a operações de software, de hardware e de redes de computação.


**Comentários:**


O sistema operacional (SO) é responsável por gerenciar recursos de hardware, fornecer suporte à


execução de softwares e permitir a comunicação em redes. Ele atua como intermediário entre o


usuário e o computador, garantindo a operação eficiente do sistema.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


125


176



<!-- Página 126 -->

**Gabarito: Correto**


**33. (CESPE / PC-AL – 2023) No Windows 10, o Windows Defender SmartScreen protege o**


computador contra conteúdo não seguro da Web, assim como contra softwares mal-


intencionados, e envia dados à Microsoft sobre os sites que o usuário acessa bem como sobre os


arquivos baixados.


**Comentários:**


O Windows Defender SmartScreen protege contra sites maliciosos e softwares potencialmente


perigosos, verificando reputação online. Ele pode enviar dados anonimizados à Microsoft sobre


sites suspeitos e arquivos baixados, ajudando na detecção de ameaças.


**Gabarito: Correto**


**34. (CESPE / Prefeitura de Boa Vista-RR – 2023) Suponha que um arquivo da Área de Trabalho do**


**computador seja colocado na nuvem. Nesse caso, o arquivo ficará disponível**


a) em uma solução de armazenamento online.


b) na pasta Documentos do computador.


c) em um pendrive do usuário.


**d) no armazenamento interno do celular do usuário.**


**Comentários:**


(a) Correto. Quando um arquivo é enviado para a nuvem, ele fica armazenado em uma solução de


armazenamento online, como OneDrive, Google Drive ou Dropbox, permitindo acesso remoto;


(b) Errado. O envio para a nuvem não move automaticamente o arquivo para a pasta Documentos


no computador;


(c) Errado. Um arquivo colocado na nuvem não é armazenado em um pendrive, a menos que seja


transferido manualmente para lá;


(d) Errado. O armazenamento na nuvem não salva diretamente o arquivo no celular, a menos que


seja feito download para o dispositivo.


**Gabarito: Letra A**


**35. (CESPE / PC-AL – 2023) No Windows 10, o Windows Defender SmartScreen protege o**


computador contra conteúdo não seguro da Web, assim como contra softwares mal–


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


126


176



<!-- Página 127 -->

intencionados, e envia dados à Microsoft sobre os sites que o usuário acessa bem como sobre os


arquivos baixados.


**Comentários:**


O Windows Defender SmartScreen é uma funcionalidade do Windows 10 que oferece proteção


adicional durante a navegação na Internet. Ele atua identificando e bloqueando sites mal–


intencionados, phishing e downloads potencialmente perigosos. Entretanto, a afirmação de que ele


"envia dados à Microsoft sobre os sites que o usuário acessa bem como sobre os arquivos baixados"


precisa de mais contexto. Enquanto o SmartScreen pode enviar informações sobre downloads


suspeitos para análise pela Microsoft, ele não é projetado para rastrear ou enviar dados detalhados


sobre todos os sites acessados ou arquivos baixados pelo usuário, mas sim foca em identificar


potenciais ameaças. No entanto, adivinhem? A banca considerou o item como certo.


**Gabarito: Errado**


**36. (CESPE / Prefeitura de Recife – 2023) Para facilitar o acesso a arquivos ou pastas de uso**


corrente, estes podem ser fixados na área de trabalho, ou desktop, do Windows.


**Comentários:**


No ambiente Windows, é comum a prática de fixar arquivos ou pastas na área de trabalho para


facilitar o acesso rápido. Essa funcionalidade permite que os usuários coloquem atalhos para


arquivos, pastas ou programas diretamente na área de trabalho, também conhecida como desktop.


Esses atalhos proporcionam acesso imediato a esses itens, sem a necessidade de navegar pelos


diretórios do sistema de arquivos.


**Gabarito: Correto**


**37. (CESPE / Prefeitura de Recife – 2023) O Explorador de Arquivos é a ferramenta do Windows**


utilizada para a navegação em arquivos da Internet.


**Comentários:**


O Explorador de Arquivos no Windows, também conhecido como Windows Explorer, é a


ferramenta padrão utilizada para navegar e gerenciar os arquivos e pastas locais no sistema


operacional. Sua principal função é permitir ao usuário visualizar, abrir, copiar, mover, excluir e


gerenciar os arquivos e pastas armazenados no computador ou em dispositivos conectados a ele.


O Explorador de Arquivos não é utilizado para navegar na Internet ou acessar arquivos online. Para


a navegação na Internet, são utilizados navegadores web, como Microsoft Edge, Google Chrome,


Firefox, entre outros.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


127


176



<!-- Página 128 -->

**38. (CESPE / AGER-MT – 2023) No Windows 10, a ferramenta que exibe uma lista contendo os**


componentes de hardware conectados ao computador, os quais estão agrupados em


categorias, recebe o nome de:


a) Windows Update.


b) Windows Defender.


c) Gerenciador de tarefas.


d) Gerenciador de dispositivos.


e) Configurações de privacidade.


**Comentários:**


O Gerenciador de Dispositivos, opção d, é a ferramenta no Windows 10 que exibe e permite


gerenciar os componentes de hardware do computador. Ele mostra uma lista detalhada de todos


os dispositivos de hardware instalados, organizados em categorias como adaptadores de rede,


monitores, processadores, unidades de disco, etc. O Gerenciador de Dispositivos também é


utilizado para atualizar drivers, solucionar problemas de hardware e modificar configurações de


hardware.


As outras opções listadas têm funções diferentes: Windows Update (opção a) é usado para atualizar


o sistema operacional; Windows Defender (opção b) é um programa de proteção contra malware;


Gerenciador de Tarefas (opção c) monitora processos e desempenho do sistema; e Configurações


de Privacidade (opção e) é onde se ajustam as configurações relacionadas à privacidade no


Windows 10.


**Gabarito: Letra D**


**39. (CESPE / CNMP – 2023) No OneDrive, um arquivo poderá ser aberto no modo online e, se**


necessário, ser editado em modo offline.


**Comentários:**


No ambiente Windows 10, o OneDrive, que é o serviço de armazenamento em nuvem da Microsoft,


permite que os usuários acessem e abram arquivos no modo online. Esses arquivos, quando


sincronizados com o dispositivo do usuário, podem também ser editados em modo offline. Quando


o dispositivo estiver novamente conectado à Internet, as alterações feitas offline são sincronizadas


e atualizadas no servidor do OneDrive. Esse recurso é particularmente útil para garantir a


continuidade do trabalho em situações em que a conexão com a Internet não está disponível ou é


instável.


**Gabarito: Correto**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


128


176



<!-- Página 129 -->

**40. (CESPE / CBM-TO – 2023) Um usuário do Windows 10 recebeu aviso de que seu computador**


estava com pouco espaço livre para armazenamento e, consequentemente, não seria possível


instalar atualizações importantes do Windows. Para resolver o problema, o usuário acessou a


ferramenta Limpeza de Disco, nativa do Windows 10. Nessa situação hipotética, a referida


ferramenta permitirá:


a) eliminar arquivos temporários e arquivos do sistema.


b) eliminar arquivos temporários da Internet e miniaturas, contudo não será possível eliminar


arquivos de programas baixados.


c) compactar todos os arquivos da pasta Meus Documentos e eliminar os arquivos da Lixeira.


d) mover os arquivos da pasta Meus Documentos para o drive externo ou para o diretório


correspondente no armazenamento em nuvem pessoal no OneDrive.


**Comentários:**


(a) Correto. A ferramenta Limpeza de Disco no Windows 10 permite eliminar arquivos temporários


e arquivos do sistema, ajudando a liberar espaço no disco rígido;


(b) Errado. Embora a Limpeza de Disco possa eliminar arquivos temporários da Internet e


miniaturas, ela também permite eliminar arquivos de programas baixados, entre outras opções;


(c) Errado. Ela não compacta arquivos da pasta Meus Documentos. Ela se concentra na eliminação


de arquivos desnecessários e não na compactação de arquivos existentes;


(d) Errado. Ela não é utilizada para mover arquivos para um drive externo ou para o OneDrive. Sua


função é eliminar arquivos desnecessários, não mover arquivos entre locais de armazenamento.


**Gabarito: Letra A**


**41. (CESPE / PM-SC – 2023) Acerca do Windows 10, assinale a opção correta.**


a) Os ícones da Área de Trabalho são dispostos de acordo com a instalação do Windows 10, não


sendo possível alterar tal disposição.


b) A Cortana, assistente inteligente do Windows 10, responde a perguntas relacionadas ao


Windows em qualquer idioma.


c) No Windows 10, é denominada Central de Configurações a opção que permite explorar,


alterar e renomear arquivos.


d) No Windows 10, um item que for copiado ficará armazenado na Área de Trabalho.


e) O Windows 10 é um sistema operacional da Microsoft utilizável em desktops, laptops,


aparelhos de video game e dispositivos móveis como tablets.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


129


176



<!-- Página 130 -->

**Comentários:**


(a) Errado. Os usuários podem alterar a disposição dos ícones na Área de Trabalho do Windows 10


conforme suas preferências.


(b) Errado. A Cortana, a assistente inteligente do Windows 10, oferece suporte a vários idiomas,


mas não a todos os idiomas.


(c) Errado. A Central de Configurações do Windows 10 é usada para acessar e modificar as


configurações do sistema, não para explorar, alterar e renomear arquivos. Essas funções são


tipicamente realizadas no Windows Explorer.


(d) Errado. No Windows 10, itens copiados não são armazenados na Área de Trabalho, mas sim na


Área de Transferência, um espaço temporário usado para armazenar informações copiadas ou


recortadas.


(e) Errado. O Windows 10 é um sistema operacional versátil da Microsoft, projetado para ser usado


em uma variedade de dispositivos, mas não em aparelhos de vídeo game.


Como nenhuma alternativa está correta, a questão foi anulada pela banca examinadora.


**Gabarito: Anulada**


**42. (CESPE / PC-AL – 2023) No Windows 10, caso haja necessidade de sincronizar tema e senha**


associados à conta do usuário, é possível escolher a opção Sincronizar configurações, nas


configurações de conta do aplicativo Configurações, a qual, uma vez ativada, permite a


sincronização dessas definições em todos os dispositivos Windows 10 em que o usuário iniciar a


sessão com a sua conta Microsoft.


**Comentários:**


O Windows 10 oferece a funcionalidade de sincronizar várias configurações de usuário, incluindo


tema, senhas, preferências de idioma, configurações de acessibilidade, entre outras, através da


conta Microsoft. Ao ativar a opção "Sincronizar configurações" nas configurações de conta no


aplicativo Configurações, essas definições são sincronizadas em todos os dispositivos em que o


usuário inicia sessão com a mesma conta Microsoft. Isso permite uma experiência de usuário


consistente e personalizada em diversos dispositivos.


**Gabarito: Correto**


**43. (CESPE / PM-SC – 2023) Considerando que o sistema operacional Windows 10 esteja instalado**


em um computador, assinale a opção correta.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


130


176



<!-- Página 131 -->

a) O nome de um arquivo armazenado no computador pode ser alterado por meio do Explorador


de Arquivos, sem comprometer o seu conteúdo.


b) O Windows 10 é uma versão do sistema operacional da Microsoft disponível apenas para


computador do tipo notebook.


c) WordPad é um aplicativo padrão do Windows 10, desenvolvido exclusivamente para a criação


e a edição simples de imagens, em duas dimensões.


d) A ferramenta de busca padrão do Windows 10 permite a pesquisa de documentos que


estejam armazenados apenas no computador local, mesmo que este esteja conectado à


Internet.


e) Em qualquer versão do Windows 10, por meio do aplicativo Configurações, é possível alterar


a data e o horário do computador; no entanto, não é possível alterar o idioma após a instalação


do sistema operacional.


**Comentários:**


(a) Correto. No Windows 10, é possível alterar o nome de um arquivo através do Explorador de


Arquivos sem afetar o conteúdo do arquivo.


(b) Errado. O Windows 10 não é exclusivo para notebooks; ele é um sistema operacional versátil,


compatível com desktops, notebooks, tablets e outros dispositivos.


(c) Errado. WordPad é um aplicativo padrão do Windows 10 usado principalmente para


processamento de texto, não para a criação e edição de imagens.


(d) Errado. A ferramenta de busca do Windows 10 pode procurar documentos no computador local,


mas também é capaz de realizar pesquisas na Internet, especialmente através da integração com o


Bing.


(e) Errado. No Windows 10, é possível alterar o idioma do sistema operacional após a instalação


através do aplicativo Configurações.


**Gabarito: Letra A**


**44. (CESPE / SEE-PE – 2023) No Windows, é possível realizar a cópia de segurança dos arquivos do**


usuário diretamente na nuvem, usando–se, para tanto, a função de sincronizar arquivos com o


OneDrive da Microsoft.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


131


176



<!-- Página 132 -->

No Windows 10, é de fato possível realizar cópias de segurança dos arquivos diretamente na nuvem,


utilizando o OneDrive, que é o serviço de armazenamento em nuvem da Microsoft. Os usuários


podem sincronizar suas pastas e arquivos locais com o OneDrive, o que permite que esses arquivos


sejam acessados de qualquer dispositivo e também serve como uma forma de backup. A


sincronização com o OneDrive é uma funcionalidade integrada ao sistema operacional Windows e


facilita a proteção dos dados, permitindo o acesso remoto e a recuperação de arquivos, se


necessário.


**Gabarito: Correto**


**45. (CESPE / TJ-ES - 2023) Com base nas propriedades de rede exibidas na imagem a seguir,**


extraídas de um computador com Windows 10 conectado à rede por meio de apenas um


adaptador de rede, é correto afirmar que esse computador poderá conectar-se a uma rede com


velocidade de até 1.000 Mbps.


**Comentários:**


Questão problemática! O computador poderá conectar-se a uma rede com velocidades maiores,


mas ficará limitada à 1000 Mbps. Logo, eu acredito que caberia recurso!


**Gabarito: Correto**


**46. (CESPE / AGER-MT - 2023) Assinale a opção que indica a ferramenta do Windows 10 que**


permite ao usuário gerenciar os arquivos e as pastas no computador:


a) Gerenciador de Dispositivos


b) Gerenciador de Tarefas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


132


176



<!-- Página 133 -->

c) Painel de Controle


d) Explorador de Arquivos


e) Configurações.


**Comentários:**


(a) Errado. O Gerenciador de Dispositivos é usado para gerenciar hardware e drivers, não arquivos


e pastas;


(b) Errado. O Gerenciador de Tarefas monitora processos, desempenho e inicialização do sistema,


sem relação com a organização de arquivos;


(c) Errado. O Painel de Controle gerencia configurações do sistema, como rede, segurança e


dispositivos, mas não organiza arquivos e pastas;


(d) Correto. O Explorador de Arquivos permite gerenciar arquivos e pastas, incluindo copiar, mover,


renomear e excluir itens no computador;


(e) Errado. O menu Configurações ajusta preferências do sistema, como personalização e


segurança, mas não gerencia diretamente arquivos e pastas.


**Gabarito: Letra D**


**47. (CESPE / Prefeitura de São Cristovão-SE - 2023) Assinale a opção que apresenta as teclas de**


atalho utilizadas no gerenciador de arquivos Windows Explorer para as operações de copiar,


renomear e excluir arquivos, respectivamente.


a) Ctrl + C, Ctrl + V, Del


b) Ctrl + V, Ctrl + R, F1


c) F1, F5, Ctrl + R


d) Ctrl + C, F2, Del


**Comentários:**


Para copiar, utilizamos CTRL + C; para renomear, utilizamos F2; e para excluir, utilizamos DEL.


**Gabarito: Letra D**


**48.(CESPE / Prefeitura de São Cristovão-SE - 2023) Assinale a opção que indica um sistema**


operacional utilizado em computadores domésticos.


a) Microsoft Office 365


b) Windows Explorer


c) Windows 10


**d) Google Chrome**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


133


176



<!-- Página 134 -->

**Comentários:**


(a) Errado. Microsoft Office 365 é um pacote de aplicativos de produtividade, incluindo programas


como Word, Excel e PowerPoint. Não é um sistema operacional.


(b) Errado. Windows Explorer, agora conhecido como File Explorer, é um gerenciador de arquivos


presente no sistema operacional Windows, e não um sistema operacional por si só.


(c) Correto. Windows 10 é um sistema operacional desenvolvido pela Microsoft, amplamente


utilizado em computadores domésticos e de escritório. Ele fornece a interface e os recursos


fundamentais para o funcionamento do computador.


(d) Errado. Google Chrome é um navegador web popular, utilizado para acessar a Internet. Não é


um sistema operacional, mas um aplicativo que roda dentro de um.


**Gabarito: Letra C**


**49. (CESPE / CNMP - 2023) No Windows, a opção Criar Imagem do Sistema permite que seja criada**


uma cópia do estado atual do sistema operacional para futura recuperação de configurações ou


de arquivos, em caso de perdas.


**Comentários:**


Perfeito! Essa opção é uma ferramenta útil para criar cópias de segurança completas do sistema


operacional, permitindo a recuperação fácil e rápida do sistema em caso de perdas, falhas ou


problemas.


**Gabarito: Correto**


**50. (CESPE / CNMP - 2023) O Explorador de Arquivos do Windows 10 permite que se compacte e**


descompacte arquivos com extensão .zip.


**Comentários:**


No Windows 10, o Explorador de Arquivos oferece funcionalidades integradas para lidar com


arquivos compactados no formato .zip. Sem a necessidade de softwares adicionais, os usuários


podem compactar (zipar) e descompactar (deszipar) arquivos diretamente no Explorador de


Arquivos. Para compactar, basta selecionar os arquivos desejados, clicar com o botão direito e


escolher a opção "Enviar para" seguida de "Pasta compactada (zipada)".


Da mesma forma, para descompactar um arquivo .zip, é possível clicar com o botão direito sobre


ele e escolher "Extrair tudo" ou simplesmente abrir o arquivo .zip como se fosse uma pasta e arrastar


os arquivos para fora.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


134


176



<!-- Página 135 -->

**Gabarito: Correto**


**51. (CESPE / CNMP - 2023) O Windows 10 permite criar uma pasta com o nome CNMP:Serviços e,**


para isso, basta abrir o Explorador de Arquivos, acionar as teclas CTRL + SHIFT + N, digitar


CNMP:Serviços e teclar ENTER.


**Comentários:**


No Windows 10, é verdade que você pode criar rapidamente uma nova pasta utilizando o atalho de


teclado CTRL + SHIFT + N no Explorador de Arquivos. No entanto, a parte da questão que se refere


ao nome da pasta, "CNMP:Serviços", contém um detalhe importante. No Windows, certos


caracteres não são permitidos em nomes de arquivos ou pastas, e o caractere dois–pontos (:) é um


deles. Logo, embora você possa criar uma nova pasta utilizando o atalho mencionado, você não


poderá nomeá–la como "CNMP:Serviços" devido à presença do caractere dois–pontos.


**Gabarito: Errado**


**52. (CESPE / CNMP - 2023) É possível criar novas áreas de trabalho no Windows 10 por meio do**


acionamento das teclas ALT + TAB e, no ambiente disponibilizado, clicando na opção Nova área


de trabalho.


**Comentários:**


No Windows 10, a criação de novas áreas de trabalho é feita através da funcionalidade de desktops


virtuais, que faz parte da Visão de Tarefas. Já o atalho de teclado ALT + TAB é usado principalmente


para alternar entre janelas e aplicativos abertos, e não para acessar a Visão de Tarefas ou criar novas


áreas de trabalho.


Para abrir a Visão de Tarefas e criar um novo desktop virtual, o atalho de teclado correto é WIN +


TAB. Ao usar este atalho, os usuários podem visualizar todas as janelas abertas e clicar na opção


"Nova área de trabalho" para adicionar um novo desktop virtual.


**Gabarito: Errado**


**53. (CESPE / CNMP - 2023) No Windows 10, o usuário pode usar o recurso Visão de Tarefas para**


organizar as janelas abertas.


**Comentários:**


Junto ao Windows 10, o sistema operacional da Microsoft, existe o recurso "Visão de Tarefas" que


possibilita a organização das janelas abertas. Quando o usuário pressiona a tecla "Win + Tab" (tecla


Windows + Tab) ou clica no botão "Visão de Tarefas" na barra de tarefas, ele entra na interface Visão


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


135


176


==3d76e4==



<!-- Página 136 -->

de Tarefas. A partir daí, o usuário pode ver miniaturas de todas as janelas abertas no desktop, o que


permite uma visão geral de todas as aplicações em execução.


**Gabarito: Correto**


**54. (CESPE / Prefeitura de Boa Vista-RR - 2023) Em um computador com sistema operacional**


Windows, um documento baixado da Internet será salvo, por padrão, na pasta chamada:


a) Documentos.


b) Downloads.


c) Área de Trabalho.


d) Imagens.


**Comentários:**


Em um computador com sistema operacional Windows, um documento baixado da Internet será


salvo, por padrão, na pasta chamada "Downloads".


A pasta "Downloads" é o local padrão onde os arquivos baixados da Internet são salvos no Windows.


Essa pasta é criada automaticamente pelo sistema operacional e é configurada como o local padrão


de download na maioria dos navegadores da web.


**Gabarito: Letra B**


**55. (CESPE / Prefeitura de Boa Vista-RR - 2023) Em um computador com o sistema operacional**


Windows, caso o Microsoft Office 365 não esteja instalado, o usuário poderá escrever um


documento de texto por meio do(a):


a) Gerenciador de Tarefas.


b) WordPad.


c) Windows Media Player.


d) Calculadora.


**Comentários:**


Em um computador com o sistema operacional Windows, caso o Microsoft Office 365 não esteja


instalado, o usuário poderá escrever um documento de texto por meio do WordPad. O WordPad é


um aplicativo de processamento de texto básico que está incluído no sistema operacional Windows.


Ele oferece recursos de edição de texto simples, formatação básica e suporte para salvar arquivos


em formato de documento de texto (.txt).


**Gabarito: Letra B**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


136


176



<!-- Página 137 -->

**56. (CESPE / Prefeitura de Boa Vista-RR - 2023) Assinale a opção que indica a ferramenta do**


Windows utilizada para ajuste de configurações do computador:


a) Explorador de Arquivos


b) Painel de Controle


c) Acessórios do Windows


d) Google Chrome


**Comentários:**


A opção correta que indica a ferramenta do Windows utilizada para ajuste de configurações do


computador é o Painel de Controle. O Painel de Controle é uma ferramenta do sistema operacional


Windows que permite aos usuários acessar e modificar várias configurações do computador. Por


meio do Painel de Controle, é possível ajustar configurações de rede, contas de usuário, opções de


energia, dispositivos e impressoras, aparência e personalização, entre outras.


**Gabarito: Letra B**


**57. (CESPE / TJ-CE - 2023) Assinale a opção que apresenta, respectivamente, a ferramenta do**


Windows utilizada para acesso a pastas no computador e a ferramenta da Microsoft utilizada


para armazenamento de arquivos na nuvem:


a) Google Drive, Dropbox


b) Facebook. Linkedin


c) Documentos, Downloads


d) Explorador de Arquivos, OneDrive


**e) Office 365, Bing**


**Comentários:**


(a) Errado. Google Drive e Dropbox são serviços de armazenamento em nuvem, mas não são


ferramentas da Microsoft;


(b) Errado. Facebook e LinkedIn são redes sociais, não ferramentas para gerenciamento de arquivos


locais ou na nuvem;


(c) Errado. Documentos e Downloads são pastas do Windows, não ferramentas específicas para


acessar arquivos ou armazená-los na nuvem;


(d) Correto. O Explorador de Arquivos é a ferramenta do Windows usada para acessar pastas e


arquivos no computador, e o OneDrive é o serviço de armazenamento em nuvem da Microsoft;


(e) Errado. Office 365 é um pacote de produtividade e Bing é um mecanismo de busca, ambos sem


relação com o gerenciamento de arquivos locais e em nuvem.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


137


176



<!-- Página 138 -->

**Gabarito: Letra D**


**58. (CESPE / TJ-CE - 2023) Se um usuário ligar um computador com o Windows e realizar o login, a**


primeira tela apresentada ao usuário será:


a) o Internet Explorer.


b) o Painel de Controle.


c) a área de transferência.


d) a Área de Trabalho.


e) o Explorador de arquivos.


**Comentários:**


(a) Errado. O Internet Explorer não é a primeira tela apresentada após o login no Windows; (b)


Errado. O Painel de Controle não é a primeira tela apresentada; ele é um componente do sistema


operacional usado para alterar configurações, mas não é aberto automaticamente após o login; (c)


Errado. A área de transferência é uma funcionalidade do sistema operacional que armazena


temporariamente dados copiados ou cortados, mas não é uma tela que é apresentada ao usuário;


(d) Correto. A Área de Trabalho do Windows é a primeira tela que aparece após um usuário realizar


o login. Ela exibe ícones de atalho, a barra de tarefas e o papel de parede; (e) Errado. O Explorador


de Arquivos é uma ferramenta para navegar e gerenciar os arquivos no computador, mas não é a


primeira tela apresentada após o login.


**Gabarito: Letra D**


**59. (CESPE / SEE-PE - 2023) No Painel de Controle do Windows, a opção Backup e Restauração**


permite recuperar arquivos perdidos ou aqueles contidos em uma cópia de segurança realizada


anteriormente.


**Comentários:**


A opção "Backup e Restauração" no Painel de Controle do Windows oferece recursos para fazer


backup de arquivos e configurar rotinas de backup automáticas. Esses backups podem incluir uma


variedade de arquivos e pastas selecionados pelo usuário. Se ocorrer perda de dados ou se for


necessário restaurar arquivos de uma cópia de segurança anterior, a opção "Backup e Restauração"


permite realizar essa recuperação.


Ao selecionar a opção "Restaurar meus arquivos" no Painel de Controle, o usuário pode acessar os


backups criados anteriormente e escolher quais arquivos ou pastas deseja recuperar. É possível


navegar pelos backups por data ou procurar arquivos específicos para restaurar.


**Gabarito: Correto**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


138


176



<!-- Página 139 -->

**60. (CESPE / SEE-PE - 2023) No Windows, é possível realizar a cópia de segurança dos arquivos do**


usuário diretamente na nuvem, usando-se, para tanto, a função de sincronizar arquivos com o


**OneDrive da Microsoft.**


**Comentários:**


O OneDrive é um serviço de armazenamento em nuvem oferecido pela Microsoft. Ele permite que


os usuários façam o upload e sincronização de seus arquivos na nuvem, permitindo o acesso a esses


arquivos a partir de vários dispositivos.


Ao sincronizar arquivos com o OneDrive, os arquivos selecionados pelo usuário são copiados para


os servidores do OneDrive e ficam disponíveis na nuvem. As alterações feitas nesses arquivos em


um dispositivo serão automaticamente sincronizadas com outros dispositivos conectados à mesma


conta do OneDrive.


Essa função de sincronização com o OneDrive pode ser configurada no Windows para ser


automática, mantendo uma cópia atualizada dos arquivos do usuário na nuvem. Caso ocorra algum


problema com o dispositivo local, os arquivos ainda estarão seguros e acessíveis a partir de outros


dispositivos com acesso ao OneDrive.


**Gabarito: Correto**


**61. (CESPE / TJ-ES - 2023) Caso o usuário de um computador com Windows 10 deseje realizar**


backup em nuvem da pasta Documentos que possui várias subpastas, cada uma com vários


arquivos, é possível fazê-lo por meio do OneDrive, situação em que os arquivos ficarão


**protegidos e disponíveis ao usuário em outros dispositivos.**


**Comentários:**


O OneDrive é um serviço de armazenamento em nuvem integrado ao Windows 10, que permite aos


usuários armazenar, sincronizar e acessar seus arquivos de forma segura pela nuvem. Ao configurar


o OneDrive para sincronizar a pasta Documentos, todos os arquivos e subpastas presentes nessa


pasta serão copiados e armazenados na nuvem.


Essa sincronização garante que os arquivos sejam protegidos em caso de falha ou perda do


dispositivo original. Além disso, os arquivos armazenados no OneDrive podem ser acessados de


outros dispositivos, como smartphones, tablets ou outros computadores, desde que o usuário


tenha uma conexão à Internet e faça login em sua conta do OneDrive.


**Gabarito: Correto**


**62. (CESPE / TJ-ES - 2023) O Visualizador de Eventos é uma ferramenta nativa do Windows 10 que**


permite ao administrador da máquina acessar dados dos logs de aplicativo, de segurança e do


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


139


176



<!-- Página 140 -->

sistema, com objetivo de investigar e identificar possíveis problemas de software e(ou) de


hardware.


**Comentários:**


O Visualizador de Eventos (Event Viewer) é, de fato, uma ferramenta nativa do sistema operacional


Windows 10. Ela é usada principalmente por administradores de sistema para visualizar logs de


eventos do sistema operacional e de aplicativos instalados. Esses logs incluem informações sobre


eventos de aplicativos, segurança, instalação, sistema, entre outros. O Visualizador de Eventos é


crucial para diagnosticar problemas e monitorar o comportamento do sistema, incluindo questões


relacionadas a software e hardware.


**Gabarito: Correto**


**63. (CESPE / INSS – 2022) O recurso BitLocker, ferramenta de criptografia presente no Windows**


10, possibilita que o usuário proteja a privacidade de seus dados.


**Comentários:**


Perfeito! Conforme vimos em aula, trata-se de um recurso de proteção de dados que se integra ao


sistema operacional a fim de enfrentar as ameaças de roubo de dados ou exposição de


computadores perdidos, roubados ou incorretamente descomissionados.


Em poucas palavras, pode-se afirmar que se trata de um recurso utilizado para criptografia de


unidades de disco e proteção de dados.


**Gabarito: Correto**


**64. (CESPE / IBAMA – 2022) O botão**


, localizado na barra de ferramentas do Windows 10,


permite que se visualizem em tela todas as janelas abertas, no momento, na máquina do


usuário.


**Comentários:**


Opa... esse botão representa a funcionalidade Visão de Tarefas (WinKey + TAB) e fica localizado na


Barra de Tarefas e, não, na Barra de Ferramentas! A banca viu que vacilou e, em vez de trocar o


gabarito preliminar, anulou a questão.


**Gabarito: Anulado**


**65. (CESPE / MJSP – 2022) A partir do menu Iniciar, acessível por meio da barra de tarefas ou da**


tecla


, é possível visualizar uma lista de ferramentas proprietárias, assim como aquelas


**instaladas pelo usuário.**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


140


176



<!-- Página 141 -->

**Comentários:**


Perfeito! Só achei que a questão faz uma pequena confusão ao dar a entender que ferramentas


instaladas pelo usuário não poderiam ser proprietárias: isso não existe! É possível encontrar


ferramentas proprietárias (cujo código-fonte pertence a alguma empresa) que tenham sido


instaladas pelo usuário.


**Gabarito: Correto**


**66.**


**(CESPE / MJSP – 2022) Ao se clicar com o botão direito do mouse sobre uma unidade de**


disco no Explorador de Arquivos, tem-se acesso à opção Propriedades, que apresenta na aba


Geral informações da capacidade da unidade, ou seja, a quantidade de espaço livre e de espaço


**utilizado na unidade.**


**Comentários:**


Perfeito! Conforme podemos visualizar na imagem seguinte:


**Gabarito: Correto**


**67. (CESPE / MJSP – 2022) No ambiente Windows, cada tipo de arquivo está associado a um**


programa padrão, não sendo possível alterar essa associação.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


141


176



<!-- Página 142 -->

Opaaaaa... é claro que é possível! Ex: um tipo de arquivo pode estar associado ao Microsoft Word e


você pode alterá-lo para o LibreOffice Writer.


**Gabarito: Errado**


**68.**


**(CESPE / MJSP – 2022) Na área de trabalho do Windows, estão disponíveis as ferramentas**


de configuração de rede, de hardware e de instalação e desinstalação de programas.


**Comentários:**


Essas ferramentas não estão presentes na Área de Trabalho e, sim, no Painel de Controle ou


Configurações (a partir do Windows 10). Além disso, não permite instalar – apenas desinstalar –


programas.


**Gabarito: Errado**


**69.**


**(CESPE / MJSP – 2022) Por meio de configuração adequada, um ícone de programa pode ser**


fixado à barra de tarefas do Windows, de modo que o programa possa ser acessado diretamente


por ali.


**Comentários:**


Perfeito! Um ícone de programa realmente pode ser fixado à barra de tarefas do Windows, de modo


que o programa possa ser acessado diretamente por ali.


**Gabarito: Correto**


**70. (CESPE / MJSP – 2022) No Explorador de Arquivos do Windows 10, é possível criar um atalho**


para acesso aos arquivos do usuário disponíveis na nuvem do Office 365.


**Comentários:**


Perfeito! O Microsoft Office 365 conta com um sistema de nuvem chamado OneDrive, com ele você


pode sincronizar arquivos entre o seu computador e a nuvem, para que você possa acessar seus


arquivos em praticamente qualquer lugar, em seu computador, em seu dispositivo móvel e até


mesmo no site OneDrive em OneDrive.com. Se você adicionar, alterar ou excluir um arquivo ou


pasta na sua pasta do OneDrive, o arquivo ou pasta será adicionado, alterado ou excluído no


siteOneDrive e vice-versa. Você pode trabalhar com os arquivos sincronizados diretamente no


explorador de arquivos e acessar os arquivos mesmo quando estiver offline. Sempre que estiver online,


quaisquer alterações que você ou outras pessoas fizerem serão sincronizadas automaticamente.


**Gabarito: Correto**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


142


176



<!-- Página 143 -->

**71. (CESPE / SECONT-ES – 2022) No sistema operacional Windows 10, ao se clicar com o botão**


direito do mouse sobre a Área de Trabalho e selecionar


, será disponibilizada,


entre outras, a opção Idioma.


**Comentários:**


Não aparece a opção idioma, porque essa opção permite criar novos arquivos, pastas, atalhos,


imagens, documentos, arquivos compactados, entre outros.


**Gabarito: Errado**


**72. (CESPE / MC – 2022) É possível abrir o Explorador de Arquivos a partir da combinação de teclas**


a seguir:


**Comentários:**


Perfeito! O atalho para o Explorador de Arquivos é o WinKey + E.


**Gabarito: Correto**


**73. (CESPE / MC – 2022) O recurso de acesso remoto denominado Conexão de Área de Trabalho**


**Remota fica disponível exclusivamente no Windows Server.**


**Comentários:**


O Windows Server é a plataforma para a criação de uma infraestrutura de aplicativos, redes e


serviços da Web conectados. O recurso de acesso remoto denominado Conexão de Área de


Trabalho Remota permite conectar e controlar seu computador de um dispositivo remoto usando


um Cliente de Área de Trabalho Remota da Microsoft. Ao permitir conexões remotas ao seu


computador, você pode usar outro dispositivo para se conectar ao seu computador e ter acesso a


todos os seus aplicativos, arquivos e recursos de rede, como se estivesse sentado em sua mesa.


O recurso de Conexão de Área de Trabalho Remota existe na maioria das versões do Windows. Para


ativá-la, basta acessar: Iniciar > Configurações > Sistema > Área de Trabalho Remota.


**Gabarito: Errado**


**74. (CESPE / MC – 2022) O Windows permite criptografar arquivos ou pastas, exceto na versão**


**Home.**


**Comentários:**


Perfeito! Como essa versão é mais simples, ela não possui a funcionalidade de criptografar arquivos


ou pastas.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


143


176



<!-- Página 144 -->

**Gabarito: Correto**


Paulo, servidor de determinado órgão público, recebeu a seguinte mensagem em seu email


corporativo.


**Assunto: Seu dispositivo está infectado e hackeado.**


Oi! Eu tenho más notícias para você, há alguns meses tive acesso aos dispositivos que você usa


para navegar na web. Instalei um cavalo de troia nos sistemas operacionais de todos os


dispositivos que você usa para acessar seu e-mail (celular, computador e tablete).


Eu bloqueei o cesso aos seus sistemas por meio de criptografia de todas as suas informações,


tais como impostos de renda, fotos e arquivos de trabalho, o arquivo curriculum.docx no diretório


Meus documentos. Para comprovar, veja a última dará de atualização desse arquivo – está


dando agosto deste ano.


Posso publicar todos os seus dados pessoais na nuvem, incluindo os dados financeiros e, ainda,


deixar seus arquivos indisponíveis para sempre.


Acho que você não vai querer que isso aconteça, pois será um verdadeiro desastre em sua vida.


Vamos resolver assim: você me transfere $ 1.000.00 (em bitcoin equivalente à taxa de câmbio


no momento da transferência) e, assim que a transferência for recebida, eu removerei


imediatamente o vírus da sua máquina e devolverei seu acesso.


Minha carteira bitcoin para pagamento é 123456789abcdef. Se eu descobrir que você


compartilhou esta mensagem com outra pessoa ou avisou à polícia, destruirei seus arquivos e


sua privacidade financeira para sempre e todos os seus dados se tornarão públicos.


Considerando essa situação hipotética e assuntos a ela relacionados, julgue os itens a seguir.


**75. (CESPE / PC-SE – 2021) Na verificação dos metadados do arquivo curriculum.docx no diretório**


Meus documentos no Windows 10, Paulo poderá conferir, além da data de modificação do


arquivo, a data de sua criação e do último acesso no arquivo.


**Comentários:**


É realmente possível conferir a data de modificação, data de criação e data do último acesso do


arquivo. No entanto, não existe diretório com nome “Meus Documentos” no Windows 10 e, sim,


“Documentos”. Logo, a questão está errada, mas a banca voltou atrás? Não :(


**Gabarito: Correto**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


144


176



<!-- Página 145 -->

**76. (CESPE / PC-SE – 2021) O bitlocker permite realizar criptografia de unidade de disco, por isso,**


em caso de roubo de dados, como o apresentado, a instalação e configuração do Bitlocker na


máquina com Windows 10 pode atenuar o acesso a dados não autorizados aos arquivos.


**Comentários:**


O BitLocker é um recurso utilizado para criptografia de unidades de disco e proteção de dados. De


fato, ele pode somente atenuar o acesso a dados não autorizados aos arquivos, mas não pode


impedir. De acordo com a documentação oficial:


“É possível usar o BitLocker para atenuar o acesso não autorizado a dados em computadores perdidos


ou roubados criptografando todos os arquivos do usuário e do sistema na unidade do sistema


operacional, inclusive os arquivos de permuta e hibernação, e verificando a integridade dos


componentes de inicialização antecipada e os dados de configuração da inicialização”.


**Gabarito: Correto**


**77. (CESPE / PC-AL – 2021) Em se tratando do sistema operacional Windows 10, os nomes de**


arquivos podem ter até 256 caracteres, desde que não incluam símbolos com os seguintes: ? ” /


**\ < > * | : “.**


**Comentários:**


Os nomes realmente não podem ter esses caracteres, mas a limitação correta é de 260 caracteres


e ela se refere ao caminho como um todo.


**Gabarito: Errado**


**78. (CESPE / PC-AL – 2021) No sistema operacional Windows 10, o nome de um arquivo é**


criptografado é apresentado no explorador de arquivos na cor verde.


**Comentários:**


Essa questão deve ser anulada, porque a redação está esquisita. Nomes não são criptografados –


arquivos são criptografados. Acredito que sobrou um “é” na questão. De toda forma, podemos


afirmar que o nome de um arquivo criptografado é apresentado no explorador de arquivos na cor


verde. Se você clicar com o botão direito do mouse, clicar em propriedades, na guia geral, botão


Avançados... e clicar em Criptografar o conteúdo para proteger os dados.


**Gabarito: Anulado**


**79. (CESPE / TRE-PI – 2016) O recurso do Windows 8 denominado BitLocker:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


145


176



<!-- Página 146 -->

a) é um dispositivo de segurança do sistema de arquivos do Windows que serve para bloquear


arquivos danificados.


b) corresponde a um antivírus que localiza e bloqueia vírus.


c) bloqueia e compacta arquivos nas unidades do computador, cujo acesso é liberado apenas por


meio de senha do dono do arquivo.


d) criptografa as unidades de disco no computador, fornecendo proteção contra roubo ou


exposição de dados nos computadores e nas unidades removíveis perdidas ou roubadas.


e) não pode ser utilizado em arquivos armazenados em unidades de dados removíveis, como


discos rígidos externos ou unidades flash USB.


**Comentários:**


(a) Errado, ele não serve para bloquear arquivos danificados; (b) Errado, não se trata de um


antivírus; (c) Errado, ele não bloqueia e compacta unidades de disco – ele as criptografa; (d) Correto;


(e) Errado, ele pode – sim – ser utilizado em arquivos armazenados em unidades de dados


removíveis.


**Gabarito: Letra D**


**80. (CESPE / STJ – 2015) O Windows 7 foi lançado em quatro versões, cada uma direcionada a um**


público específico. A versão Starter possibilita a encriptação de dados mediante o uso do


recurso conhecido como BitLocker.


**Comentários:**


Existem seis versões do Windows 7 e o Bitlocker está presente na versão Ultimate e Enterprise.


**Gabarito: Errado**


**81. (CESPE / MPE-PI – 2018) Foi solicitado a Paulo criptografar um pendrive, que contém arquivos**


sensíveis no sistema operacional Windows 10, de modo a proteger os dados desse dispositivo


contra ameaças de roubo. Nessa situação, uma das formas de atender a essa solicitação é, por


exemplo, utilizar a criptografia de unidade de disco BitLocker, um recurso de proteção de dados


**nesse sistema operacional.**


**Comentários:**


Perfeito! Essa é a função principal do bitlocker...


**Gabarito: Correto**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


146


176



<!-- Página 147 -->

**82. (CESPE / APEX BRASIL – 2021) Um usuário necessita de uma solução nativa do Windows 10**


que se integre ao sistema operacional e proteja os dados do usuário contra as ameaças de roubo


de dados, criptografando os dados conforme eles estão sendo gravados. Considerando-se essa


situação hipotética, é correto afirmar que, no Windows 10, o recurso de proteção de dados que


pode criptografar os dados conforme eles estão sendo gravados e resolver a necessidade desse


**usuário é o(a):**


a) BitLocker.


b) Proteção DMA de Kernel.


c) Proteção de Informações do Windows (WIP).


d) AppLocker.


**Comentários:**


Recurso de proteção de dados? Permite criptografar dados? Trata-se do BitLocker.


**Gabarito: Letra A**


**83. (CESPE / SEFAZ-CE – 2021) O gerenciamento de processos é responsável por executar**


simultaneamente vários processos nos sistemas operacionais Windows e Linux, por meio do


compartilhamento de tempo e processadores.


**Comentários:**


De acordo com Andrew Tanenbaum, no contexto de sistemas operacionais, um processo é


basicamente um programa em execução. Já de acordo com Peter Jandl, um processo pode ser


entendido como uma atividade que ocorre em meio computacional, usualmente possuindo um


objetivo definido, tendo duração finita e utilizando uma quantidade limitada de recursos


computacionais. Já o gerenciamento de processos busca definir como cada processo utilizará o


tempo de execução no processador.


Dito isso, tanto o Linux quanto o Windows são sistemas operacionais multitarefas, o que significa


que eles permitem a execução de mais de um processo concorrentemente. Esse gerenciamento de


processos simultâneos pode ser realizado por meio do compartilhamento de tempo ou por meio do


compartilhamento de processadores.


**Gabarito: Correto**


**84.(CESPE / PM-TO – 2021) Considere que, em uma máquina com Windows 10, na raiz da pasta**


Files, em F:\Backup\Files, havia dois arquivos, um .xlsx e um .docx, e que, na pasta


F:\Backup\Files\Home, havia dois arquivos de imagem, um .jpeg e em .gif. Considere, ainda, que


um usuário tenha movido o subdiretório Files em F: para a biblioteca de imagens do usuário em


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


147


176



<!-- Página 148 -->

C:\Users\Adm\Images. Nesse caso, considerando-se que nos drivers C: e F: havia espaço livre


para efetuar as operações descritas, é correto afirmar que foram movidos:


a) apenas os 2 arquivos de imagem e o subdiretório Home, ficando todos estes na raiz de Files,


da seguinte forma: C:\Users\Adm\Images\Files\Home.


b) os 4 arquivos e o subdiretório Home, ficando a mesma estrutura de diretórios e seus arquivos,


ou seja, dois arquivos na raiz de Files e os dois arquivos de imagem na raiz de Home, da seguinte


forma: C:\Users\Adm\Images\Files\Home.


c) apenas os 2 arquivos de imagem e o subdiretório Home, ficando todos estes na raiz de Home,


da seguinte forma: C:\Users\Adm\Images\Files\Home.


d) apenas os 2 arquivos de imagem, ficando ambos na raiz de Files, da seguinte forma:


C:\Users\Adm\Images\Files.


e) todos os 4 arquivos, ficando todos na raiz de Files, da seguinte forma:


C:\Users\Adm\Images\Files.


**Comentários:**


Na pasta F:\Backup\Files, havia dois arquivos (.xlsx e .docx) e uma subpasta (\Home) que continha


dois arquivos (.jpeg e .gif). Ao mover a pasta \Files para C:\Users\Adm\Images, os quatro arquivos


foram movidos e o subdiretório Home, ficando a mesma estrutura de diretórios e seus arquivos, ou


seja, dois arquivos na raiz de Files e os dois arquivos de imagem na raiz de Home, da seguinte forma:


**C:\Users\Adm\Images\Files\Home.**


**Gabarito: Letra B**


**85. (CESPE / Ministério da Economia – 2020) A visualização de arquivos do Windows Explorer, no**


modo lista, permite que um arquivo seja identificado e classificado por nome, tipo ou data de


modificação.


**Comentários:**


O Modo Lista não exibe colunas passíveis de classificação por nome, tipo ou data de modificação –


quem exibe essas colunas é o Modo Detalhes.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


148


176



<!-- Página 149 -->

No entanto, nada impede que você classifique os arquivos de uma pasta por nome, tipo ou data de


modificação por outros meios (Ex: Guia Exibir > Classificar Por).


Em suma: no modo lista, é possível que um arquivo seja classificado por nome, tipo ou data de


modificação. No entanto, não é possível que ele seja identificado por tipo ou data de modificação,


porque esses dados não exibidos nesse modo.


**Gabarito: Errado**


**86.**


**(CESPE / Ministério da Economia – 2020) No Windows Explorer, os arquivos são elementos**


de armazenamento de informação, e as pastas são objetos para a organização dos arquivos.


**Comentários:**


Perfeito! Arquivos são elementos de armazenamento de informação (Ex: um arquivo .doc


armazena um documento do MS-Word) e Pastas são objetos para organização dos arquivos (Ex: a


imagem seguinte exibe uma pasta onde eu armazeno meus arquivos de aula).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


149


176



<!-- Página 150 -->

**Gabarito: Correto**


**87. (CESPE / PGE-PE – 2019) Programas e arquivos que estejam abertos e em uso no ambiente**


Windows podem ser acessados pelo Painel de controle, que é uma barra horizontal localizada


na parte inferior da tela.


**Comentários:**


Tudo errado! Painel de Controle é um recurso utilizado para configurar parâmetros do sistema


operacional. Além disso, ele não é utilizado para acessar programas e arquivos abertos. Por fim, ele


não é uma barra horizontal localizada na parte inferior da tela – essa é a Barra de Tarefas.


**Gabarito: Errado**


**88.**


**(CESPE / TJ-AM – 2019) O acesso aos arquivos e diretórios no ambiente Windows é possível**


tanto por meio do utilitário Windows Explorer quanto pela opção Abrir Arquivo que é


disponibilizada nas ferramentas de editores de textos e planilhas.


**Comentários:**


Para acessar arquivos e diretórios, existem diversos procedimentos: (1) duplo clique em qualquer


pasta; utilizar o atalho CTRL+E; botão direito no Menu Iniciar > Explorador de Arquivos; ou em


editores de textos ou planilhas, acessar Abrir Arquivo (ou algum nome semelhante). Todos esses


modos permitem acessar arquivos e diretórios no Ambiente Windows.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


150


176



<!-- Página 151 -->

**Gabarito: Correto**


**89.**


**(CESPE / CGM – João Pessoa – 2018) O Windows 10 pode ser configurado para que, ao se**


clicar o menu Iniciar, seja disponibilizada uma lista de aplicativos instalados no computador,


classificados em ordem alfabética.


**Comentários:**


O menu iniciar é capaz de mostrar uma lista de todos os aplicativos instalados bastando clicar no


botão “Todos os aplicativos”. Nós também vimos que é possível configurar quais aplicativos e


pastas serão exibidos.


**Gabarito: Correto**


**90. (CESPE / EBSERH – 2018) Cortana é um aplicativo disponível no sistema operacional Windows**


desde a versão XP e que possibilita criar o efeito de dupla exposição, unindo vídeos ou fotos, ou


esses dois elementos juntos.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


151


176



<!-- Página 152 -->

**Comentários:**


Cortana é um assistente virtual inteligente do Windows e está disponível desde sua versão 10. É


análogo à Siri, da Apple e Google Assistente da Google.


**Gabarito: Errado**


**91. (CESPE / STJ – 2018) O Windows 10 permite que o usuário configure as opções de becape para**


um disco de rede. Assim, o becape copia, para o local definido, todo o conteúdo da pasta


C:\Users\<username>, em que <username> equivale ao nome do usuário que configurou o


becape.


**Comentários:**


De acordo com o suporte da Microsoft o bacape é feito em todos os arquivos da pasta


C:\Users\username\ para uma unidade que é escolhida pelo usuário.


Fonte: https://support.microsoft.com/pt-br/help/17143/windows-10-back-up-your-files


**Gabarito: Correto**


**92. (CESPE / Polícia Federal – 2018) Marta utiliza uma estação de trabalho que executa o sistema**


operacional Windows 10 e está conectada à rede local da empresa em que ela trabalha. Ela


acessa usualmente os sítios da intranet da empresa e também sítios da Internet pública. Após


navegar por vários sítios, Marta verificou o histórico de navegação e identificou que um dos sítios


acessados com sucesso por meio do protocolo HTTP tinha o endereço 172.20.1.1. Tendo como


referência essa situação hipotética, julgue o item a seguir.


O sistema operacional utilizado na estação de trabalho de Marta inclui nativamente a


plataforma Windows Defender, composta por ferramentas antivírus e de firewall pessoal, entre


outras.


**Comentários:**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


152


176



<!-- Página 153 -->

O Windows 10 inclui nativamente o Windows Defender, que oferece funcionalidades de antivírus e


firewall para defesa do computador contra ameaças como vírus e malware em e-mails e páginas da


web.


**Gabarito: Correto**


**93. (CESPE / Polícia Federal – 2018) Marta utiliza uma estação de trabalho que executa o sistema**


operacional Windows 10 e está conectada à rede local da empresa em que ela trabalha. Ela


acessa usualmente os sítios da intranet da empresa e também sítios da Internet pública. Após


navegar por vários sítios, Marta verificou o histórico de navegação e identificou que um dos sítios


acessados com sucesso por meio do protocolo HTTP tinha o endereço 172.20.1.1. Tendo como


referência essa situação hipotética, julgue o item a seguir.


A despeito das configurações dos ativos de segurança corporativos e do serviço de firewall


instalado na estação de trabalho, Marta poderá acessar remotamente sua estação de trabalho


usando a Conexão de Área de Trabalho Remota, a partir de outra estação conectada à Internet.


**Comentários:**


O recurso “Conexão de Área de Trabalho Remota” permite que um computador se conecte e


controle um outro computador na rede (rede interna ou mesmo a internet). Apesar disso, o firewall


de uma rede (que pode estar instalado na própria estação de trabalho) controla todos os dados que


trafegam na rede e pode permitir ou impedir o fluxo de acessos da Conexão de Área de Trabalho


Remota. Quando a questão diz “A despeito das...” significa que Marta poderia acessar


remotamente sua estação de trabalho independente das configurações de ativos de segurança e


firewall, fazendo com que a afirmação esteja errada.


**Gabarito: Errado**


**94. (CESPE / Polícia Federal – 2018) Foi solicitado a Paulo criptografar um pendrive, que contém**


arquivos sensíveis no sistema operacional Windows 10, de modo a proteger os dados desse


dispositivo contra ameaças de roubo.


Nessa situação, uma das formas de atender a essa solicitação é, por exemplo, utilizar a


criptografia de unidade de disco BitLocker, um recurso de proteção de dados nesse sistema


operacional.


**Comentários:**


De acordo com a Microsoft, o BitLocker é um recurso utilizado para criptografia de unidades de


disco e proteção de dados. A partir do Windows 7, há também o BitLocker To Go – mecanismo


semelhante que criptografa unidades de disco externos (Ex: HD Externo). Dessa forma, o ideal seria


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


153


176



<!-- Página 154 -->

a questão mencionar o BitLocker To Go, no entanto – como a redação da questão trata de modo


genérico – o uso do termo BitLocker engloba ambos os casos.


**Gabarito: Correto**


**95. (CESPE / PM-AL – 2018) Para liberar espaço em disco, o Windows 10 permite que arquivos**


temporários sejam excluídos pelo usuário.


**Comentários:**


O Windows 10 possui a função Limpeza de Disco que permite escolher arquivos que não estão mais


sendo utilizados para liberar espaço em disco. Uma das opções é excluir arquivos temporários do


Windows.


**Gabarito: Correto**


**96.**


**(CESPE / MPE-PI – 2018) Mateus tem em seu computador o Windows 10 e um firewall**


pessoal instalado que funciona corretamente. Nessa situação, embora esteja funcionando


corretamente, o firewall não é suficiente para conter vírus e(ou) perdas de arquivos devidas a


eventual falta de becape.


**Comentários:**


Perfeito! Firewall cuida do tráfego de entrada/saída de dados da rede – ele nada pode fazer contra


vírus (e outros malwares) nem é capaz de conter perdas de arquivos. Para esses casos, recomenda-


se utilizar respectivamente uma ferramenta antimalware e uma ferramenta de becape.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


154


176



<!-- Página 155 -->

**Gabarito: Correto**


**97. (CESPE / IFF – 2018) No Windows 7, utilizando o Windows Explorer, um usuário realizou as**


seguintes ações:


• clicou com o botão direto do mouse sobre o arquivo de nome instituto_federal.doc, localizado


na pasta C:\dados\;


• selecionou, na lista disponibilizada, a opção Recortar;


• navegou até a pasta C:\backup\ e clicou com o botão direito do mouse sobre uma área vazia;


• na lista disponibilizada, escolheu a opção Colar.


Nessa situação hipotética, após a conclusão com sucesso das ações mencionadas, o arquivo


instituto_federal.doc:


a) será transferido da pasta C:\dados\ para a pasta C:\backup\.


b) estará armazenado tanto na pasta C:\dados\ quanto na pasta C:\backup\.


c) será mantido apenas na pasta C:\dados\.


d) terá um atalho, localizado na pasta C:\backup\, apontando para ele.


e) será excluído da pasta C:\dados\ e enviado para a Lixeira do Windows.


**Comentários:**


A questão é sobre Windows 7, mas permanece válida para o Windows 10. O usuário utilizar as


opções Recortar e Colar. Nesse caso, o arquivo será transferido da pasta de origem para pasta de


destino, isto é, deixará de existir na pasta original e existirá apenas na pasta de destino. Vamos item


por item: (a) Correto; (b) Errado, ele não estará armazenado na pasta C:\dados\; (c) Errado, ele será


mantido apenas na pasta C:\backup\; (d) Errado, não terá atalho algum; (e) Errado, ele não será


excluído – ele será transferido para a pasta C:\backup\ e, não, para lixeira.


**Gabarito: Letra A**


**98.**


**(CESPE / TCE-PB – 2018) Acerca do uso do Windows Explorer (WE) para o gerenciamento**


de arquivos, pastas e programas sob os sistemas Windows Vista e Windows 7 Professional,


assinale a opção correta.


a) No WE, para ver a data de modificação de um arquivo, uma possibilidade é selecionar a opção


Lista entre as opções de visualização de pastas.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


155


176



<!-- Página 156 -->

b) No WE, para se verificar que processador e que quantidade de memória RAM estão instalados


no computador, uma opção é clicar o ícone Computador com o botão direito do mouse e, em


seguida, escolher a opção Propriedades.


c) Em sua configuração padrão, a área da janela do WE apresenta dois painéis: o do lado


esquerdo mostra a árvore de pastas e os arquivos; no do lado direito, visualiza-se o conteúdo


dos arquivos.


d) O WE permite que o usuário criptografe o conteúdo de uma pasta mediante a seguinte


sequência de procedimentos: clicar o botão direito do mouse, selecionar a opção Criptografar e


digitar a senha desejada.


e) O WE não permite que arquivos localizados na pasta c:\Windows\system32 sejam removidos,


pois eles são arquivos de configuração do sistema operacional.


**Comentários:**


A questão é sobre Windows 7, mas permanece válida para o Windows 10: (a) Errado, o modo de


exibição em lista não exibe a data de modificação de um arquivo; (b) Correto, o botão direito no


ícone Este Computador > Propriedades permite verificar que processador e que quantidade de


memória RAM estão instalados; (c) Errado, a árvore à esquerda mostra apenas pastas e, não,


arquivos e à direita mostra os arquivos e, não, seus conteúdos; (d) Errado, não há recurso nativo


para criptografar, apenas para compactar; (e) Errado, é possível – apesar de não recomendável –


**excluir arquivos dessa pasta.**


**Gabarito: Letra B**


**99.**


**CESPE / TRE-TO – 2017) O sistema operacional Microsoft Windows disponibiliza uma pasta**


que contém um conjunto de ferramentas para a configuração e a personalização do ambiente,


além de alguns dispositivos, como a instalação e a desinstalação de programas, a configuração


de redes e Internet, a realização de becape etc. Essa pasta é conhecida como:


a) Área de transferência.


b) Painel de Controle.


c) Windows Explorer.


d) Barra de tarefas.


e) Área de trabalho, ou desktop.


**Comentários:**


O conjunto de ferramentas que permite realizar diversas configurações e personalizações em um


ambiente é o Painel de Controle (há também o recurso Configurações no Windows 10).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


156


176



<!-- Página 157 -->

**Gabarito: Letra B**


**100. (CESPE / SEDF – 2017) Em geral, o tempo de duração para se transferir um arquivo**


compactado de um computador para outro ou para um dispositivo qualquer de armazenamento


é superior ao tempo de transferência dos arquivos descompactados.


**Comentários:**


Claro que não! Se o arquivo é compactado, ele é menor que o seu tamanho original. Por ser menor,


seu tempo de transferência também é menor do que o tempo de transferência de arquivos


descompactados.


**Gabarito: Errado**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


157


176



<!-- Página 158 -->

## LISTA DE QUESTÕES – CESPE


**1. (CESPE / TCE-AC – 2024) No Explorador de Arquivos do Windows, caso se renomeie um arquivo,**


clicando-se diretamente sobre o nome dele ou pela opção Renomear, será criada uma cópia do


**arquivo renomeado e mantida a sua versão anterior.**


**2. (CESPE / TCE-AC – 2024) No Explorador de Arquivos do Windows, a opção Compartilhar**


permite que um arquivo seja enviado para outro usuário, por meio de aplicativo de


compartilhamento instalado localmente no computador.


**3. (CESPE / TCE-AC – 2024) Na opção de configuração do Windows 10, é possível ajustar a**


pesquisa de arquivos nos modos clássico e avançado: no primeiro, a pesquisa é feita de forma


personalizada nas bibliotecas e área de trabalho; no segundo, é possível pesquisar o computador


inteiro.


**4. (CESPE / TCE-AC – 2024) No menu de segurança do Windows 10, é possível visualizar a que rede**


o computador está conectado por meio da opção Firewall e proteção de rede.


**5. (CESPE / TCE-AC – 2024) No Windows Explorer, por meio da opção Propriedades das unidades**


C: ou D:, são disponibilizadas ferramentas que permitem realizar limpeza de disco, como a


verificação de erros e a desfragmentação da unidade.


**6. (CESPE / Prefeitura de Mossoró-RN – 2024) O Windows Explorer possui um menu de contexto**


que auxilia a realizar tarefas como Copiar e Colar, Abrir e Abrir com, entre outras.


**7. (CESPE / Prefeitura de Mossoró-RN – 2024) Para localizar um arquivo armazenado localmente**


no computador, o usuário deve selecionar, na lista de opções Este Computador do Windows


Explorer, a unidade Disco Local (C:) e digitar o nome do arquivo no campo de pesquisa acessado


com auxílio do atalho Ctrl + F.


**8. (CESPE / SEPLAG-CE – 2024) No Windows Explorer, a opção Propriedades, quando selecionada**


sobre uma pasta, exibe informações como tamanho e permissões da pasta em uma unidade de


disco.


**9. (CESPE / Câmara de Maceió - AL – 2024) A funcionalidade Sensor de Armazenamento do**


**Windows 10 pode liberar espaço de unidade de armazenamento do usuário automaticamente,**


**10. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Como opção de entrada aos**


dispositivos do usuário, o Windows Hello permite conexão por meio de reconhecimento facial


ou impressão digital.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


158


176



<!-- Página 159 -->

**11. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, para mitigar o**


acesso não autorizado a dados, tornando os dados inacessíveis por meio de criptografia, é


correto utilizar o recurso denominado BitLocker.


**12. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) O Windows Explorer possui a**


ferramenta Backup On, que faz becape automático e garante a segurança dos arquivos.


**13. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Uma das vantagens do Microsoft**


Office 365 é sua capacidade de proteger arquivos e informações importantes com uma camada


extra de defesa.


**14. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) O Windows 10 é um aplicativo da**


Microsoft que permite controlar todos os aspectos da computação em nuvem.


**15. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, o Sensor de**


Armazenamento (storage sense) pode liberar espaço de unidade automaticamente, excluindo,


por padrão, Arquivos temporários, itens na Lixeira, na pasta de Downloads e no OneDrive do


usuário.


**16. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) No Windows 10, ainda que não**


se possa fazer becape de configurações como aplicativos instalados, informações de rede e


senha Wi-Fi, é possível fazer becape de pastas e arquivos do usuário, como documentos e


imagens no OneDrive.


**17. (CESPE / MPE-GO – 2024) No sistema operacional Windows, com o uso do Explorador de**


Arquivos, é possível efetuar backup de arquivos do computador para um dispositivo de


armazenamento externo, como um pendrive.


**18. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Tendo como referência a figura**


precedente, que ilustra uma árvore de diretórios e subdiretórios em um computador com o


Windows 10 instalado, julgue o próximo item.


Se o diretório 40-Organização-e-funcionamento for movido, então, por padrão, os seus


subdiretórios serão movidos juntamente com ele, mas não será movido, nessa operação, o


diretório 10-Planejamento-governança-gestao.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


159


176



<!-- Página 160 -->

**19. (CESPE / Prefeitura de Cachoeiro de Itapemirim - ES – 2024) Para uma estação de trabalho**


Windows 10 em que o Microsoft Defender esteja instalado, ativado e funcionando, não há


solução antimalware sendo executada, uma vez que o Defender funciona como antivírus e não


como antimalware.


**20. (CESPE / MPE-TO – 2024) O nome de uma nova pasta criada em um disco rígido deve obedecer**


a algumas regras, a exemplo da que limita o tamanho do nome a 64 caracteres.


**21. (CESPE / MPE-TO – 2024) O redimensionamento dos ícones da área de trabalho do Windows**


10 pode ser feito clicando-se com o botão direito do mouse na área de trabalho, escolhendo-se,


na janela disponibilizada, a opção Exibir e, em seguida, selecionando-se o tamanho desejado


para o ícone.


**22. (CESPE / MPE-TO – 2024) O aplicativo Fotos do Windows 10 permite editar uma fotografia e**


fazer ações como recortar, girar, ajustar a aparência e adicionar filtro, além de gravar ou


desenhar na própria foto para incluir contexto.


**23. (CESPE / MPE-TO – 2024) Para a correta organização e gerenciamento de arquivos em um**


computador, é recomendável que se altere o nome de todas as pastas existentes para nomes


que facilitem seu reconhecimento pelo usuário.


**24. (CESPE / MPE-TO – 2024) O aplicativo Fotos do Windows 10 permite editar uma fotografia e**


fazer ações como recortar, girar, ajustar a aparência e adicionar filtro, além de gravar ou


desenhar na própria foto para incluir contexto.


**25. (CESPE / MPE-TO – 2024) O redimensionamento dos ícones da área de trabalho do Windows**


10 pode ser feito clicando-se com o botão direito do mouse na área de trabalho, escolhendo-se,


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


160


176



<!-- Página 161 -->

na janela disponibilizada, a opção Exibir e, em seguida, selecionando-se o tamanho desejado


para o ícone.


**26. (CESPE / ITAIPU BINACIONAL – 2024) Na organização e no gerenciamento de arquivos no**


ambiente Windows, é possível usar o Windows Explorer para listar e excluir arquivos e pastas.


Nesse contexto, ao se selecionar um arquivo ou uma pasta (clicando-se com o botão direito do


mouse sobre o respectivo nome) e, na lista disponibilizada, se escolher a opção Excluir, o arquivo


ou a pasta selecionado será


a) removido de forma permanente.


b) movido para a Lixeira.


c) removido para um local temporário.


d) renomeado automaticamente.


e) movido para a pasta Windows.


**27. (CESPE / ITAIPU BINACIONAL – 2024) Assinale a opção correta, a respeito do sistema**


**operacional Windows 10.**


a) A instalação padrão do Windows 10 já conta com uma proteção contra vírus de computador


e ameaças.


b) Para se visualizar simultaneamente dois documentos ou aplicativos, é necessário ter duas


telas conectadas ao computador.


c) Não é possível criar pastas na Área de Trabalho do Windows 10.


d) O explorador de arquivos do Windows 10 não permite visualizar fotos ou imagens em


miniaturas.


e) O Google Chrome é um navegador web nativo do Windows 10.


**28. (CESPE / ITAIPU BINACIONAL – 2024) No sistema operacional Windows 10,**


a) não é possível configurar grupos de aplicativos que aparecem no menu Iniciar.


b) a Barra de Tarefas não pode ser personalizada.


c) a funcionalidade Modo Tablet otimiza a interface para dispositivos touchscreen, facilitando a


usabilidade em laptops híbridos.


d) a Barra de Pesquisa, localizada na Barra de Tarefas, permite realizar buscas apenas em


aplicativos e documentos existentes no computador.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


161


176



<!-- Página 162 -->

e) o papel de parede da Área de Trabalho só pode ser alterado caso se modifique também o


**tema nas configurações de personalização do Windows.**


**29. (CESPE / CAU-BR – 2024) Caso exista, em um computador com Windows 10, mais de uma conta**


de usuário, é possível que programas e aplicativos instalados para determinado usuário não


**fiquem disponíveis para os demais.**


**30. (CESPE / CAU-BR – 2024) A Barra de Pesquisa, localizada na Barra de Tarefas do Windows 10,**


**permite realizar buscas na Internet.**


**31. (CESPE / CAU-BR – 2024) Em um computador com sistema operacional (SO) Windows 10, se**


um novo periférico do tipo plug and play for conectado, o SO identificará o dispositivo e buscará


**os drivers adequados para o perfeito funcionamento.**


**32. (CESPE / CTI – 2024) Um sistema operacional tem como função principal gerenciar e dar suporte**


a operações de software, de hardware e de redes de computação.


**33. (CESPE / PC-AL – 2023) No Windows 10, o Windows Defender SmartScreen protege o**


computador contra conteúdo não seguro da Web, assim como contra softwares mal-


intencionados, e envia dados à Microsoft sobre os sites que o usuário acessa bem como sobre os


arquivos baixados.


**34. (CESPE / Prefeitura de Boa Vista-RR – 2023) Suponha que um arquivo da Área de Trabalho do**


**computador seja colocado na nuvem. Nesse caso, o arquivo ficará disponível**


a) em uma solução de armazenamento online.


b) na pasta Documentos do computador.


c) em um pendrive do usuário.


**d) no armazenamento interno do celular do usuário.**


**35. (CESPE / PC-AL – 2023) No Windows 10, o Windows Defender SmartScreen protege o**


computador contra conteúdo não seguro da Web, assim como contra softwares mal–


intencionados, e envia dados à Microsoft sobre os sites que o usuário acessa bem como sobre os


arquivos baixados.


**36. (CESPE / Prefeitura de Recife – 2023) Para facilitar o acesso a arquivos ou pastas de uso**


corrente, estes podem ser fixados na área de trabalho, ou desktop, do Windows.


**37. (CESPE / Prefeitura de Recife – 2023) O Explorador de Arquivos é a ferramenta do Windows**


utilizada para a navegação em arquivos da Internet.


**38. (CESPE / AGER-MT – 2023) No Windows 10, a ferramenta que exibe uma lista contendo os**


componentes de hardware conectados ao computador, os quais estão agrupados em


categorias, recebe o nome de:


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


162


176



<!-- Página 163 -->

a) Windows Update.


b) Windows Defender.


c) Gerenciador de tarefas.


d) Gerenciador de dispositivos.


e) Configurações de privacidade.


**39. (CESPE / CNMP – 2023) No OneDrive, um arquivo poderá ser aberto no modo online e, se**


necessário, ser editado em modo offline.


**40. (CESPE / CBM-TO – 2023) Um usuário do Windows 10 recebeu aviso de que seu computador**


estava com pouco espaço livre para armazenamento e, consequentemente, não seria possível


instalar atualizações importantes do Windows. Para resolver o problema, o usuário acessou a


ferramenta Limpeza de Disco, nativa do Windows 10. Nessa situação hipotética, a referida


ferramenta permitirá:


a) eliminar arquivos temporários e arquivos do sistema.


b) eliminar arquivos temporários da Internet e miniaturas, contudo não será possível eliminar


arquivos de programas baixados.


c) compactar todos os arquivos da pasta Meus Documentos e eliminar os arquivos da Lixeira.


d) mover os arquivos da pasta Meus Documentos para o drive externo ou para o diretório


correspondente no armazenamento em nuvem pessoal no OneDrive.


**41. (CESPE / PM-SC – 2023) Acerca do Windows 10, assinale a opção correta.**


a) Os ícones da Área de Trabalho são dispostos de acordo com a instalação do Windows 10, não


sendo possível alterar tal disposição.


b) A Cortana, assistente inteligente do Windows 10, responde a perguntas relacionadas ao


Windows em qualquer idioma.


c) No Windows 10, é denominada Central de Configurações a opção que permite explorar,


alterar e renomear arquivos.


d) No Windows 10, um item que for copiado ficará armazenado na Área de Trabalho.


e) O Windows 10 é um sistema operacional da Microsoft utilizável em desktops, laptops,


aparelhos de video game e dispositivos móveis como tablets.


**42. (CESPE / PC-AL – 2023) No Windows 10, caso haja necessidade de sincronizar tema e senha**


associados à conta do usuário, é possível escolher a opção Sincronizar configurações, nas


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


163


176



<!-- Página 164 -->

configurações de conta do aplicativo Configurações, a qual, uma vez ativada, permite a


sincronização dessas definições em todos os dispositivos Windows 10 em que o usuário iniciar a


sessão com a sua conta Microsoft.


**43. (CESPE / PM-SC – 2023) Considerando que o sistema operacional Windows 10 esteja instalado**


em um computador, assinale a opção correta.


a) O nome de um arquivo armazenado no computador pode ser alterado por meio do Explorador


de Arquivos, sem comprometer o seu conteúdo.


b) O Windows 10 é uma versão do sistema operacional da Microsoft disponível apenas para


computador do tipo notebook.


c) WordPad é um aplicativo padrão do Windows 10, desenvolvido exclusivamente para a criação


e a edição simples de imagens, em duas dimensões.


d) A ferramenta de busca padrão do Windows 10 permite a pesquisa de documentos que


estejam armazenados apenas no computador local, mesmo que este esteja conectado à


Internet.


e) Em qualquer versão do Windows 10, por meio do aplicativo Configurações, é possível alterar


a data e o horário do computador; no entanto, não é possível alterar o idioma após a instalação


do sistema operacional.


**44. (CESPE / SEE-PE – 2023) No Windows, é possível realizar a cópia de segurança dos arquivos do**


usuário diretamente na nuvem, usando–se, para tanto, a função de sincronizar arquivos com o


OneDrive da Microsoft.


**45. (CESPE / TJ-ES - 2023) Com base nas propriedades de rede exibidas na imagem a seguir,**


extraídas de um computador com Windows 10 conectado à rede por meio de apenas um


adaptador de rede, é correto afirmar que esse computador poderá conectar-se a uma rede com


velocidade de até 1.000 Mbps.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


164


176



<!-- Página 165 -->

**46. (CESPE / AGER-MT - 2023) Assinale a opção que indica a ferramenta do Windows 10 que**


permite ao usuário gerenciar os arquivos e as pastas no computador:


a) Gerenciador de Dispositivos


b) Gerenciador de Tarefas


c) Painel de Controle


d) Explorador de Arquivos


e) Configurações.


**47. (CESPE / Prefeitura de São Cristovão-SE - 2023) Assinale a opção que apresenta as teclas de**


atalho utilizadas no gerenciador de arquivos Windows Explorer para as operações de copiar,


renomear e excluir arquivos, respectivamente.


a) Ctrl + C, Ctrl + V, Del


b) Ctrl + V, Ctrl + R, F1


c) F1, F5, Ctrl + R


d) Ctrl + C, F2, Del


**48.(CESPE / Prefeitura de São Cristovão-SE - 2023) Assinale a opção que indica um sistema**


operacional utilizado em computadores domésticos.


a) Microsoft Office 365


b) Windows Explorer


c) Windows 10


**d) Google Chrome**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


165


176



<!-- Página 166 -->

**49. (CESPE / CNMP - 2023) No Windows, a opção Criar Imagem do Sistema permite que seja criada**


uma cópia do estado atual do sistema operacional para futura recuperação de configurações ou


de arquivos, em caso de perdas.


**50. (CESPE / CNMP - 2023) O Explorador de Arquivos do Windows 10 permite que se compacte e**


descompacte arquivos com extensão .zip.


**51. (CESPE / CNMP - 2023) O Windows 10 permite criar uma pasta com o nome CNMP:Serviços e,**


para isso, basta abrir o Explorador de Arquivos, acionar as teclas CTRL + SHIFT + N, digitar


CNMP:Serviços e teclar ENTER.


**52. (CESPE / CNMP - 2023) É possível criar novas áreas de trabalho no Windows 10 por meio do**


acionamento das teclas ALT + TAB e, no ambiente disponibilizado, clicando na opção Nova área


de trabalho.


**53. (CESPE / CNMP - 2023) No Windows 10, o usuário pode usar o recurso Visão de Tarefas para**


organizar as janelas abertas.


**54. (CESPE / Prefeitura de Boa Vista-RR - 2023) Em um computador com sistema operacional**


Windows, um documento baixado da Internet será salvo, por padrão, na pasta chamada:


a) Documentos.


b) Downloads.


c) Área de Trabalho.


d) Imagens.


**55. (CESPE / Prefeitura de Boa Vista-RR - 2023) Em um computador com o sistema operacional**


Windows, caso o Microsoft Office 365 não esteja instalado, o usuário poderá escrever um


documento de texto por meio do(a):


a) Gerenciador de Tarefas.


b) WordPad.


c) Windows Media Player.


d) Calculadora.


**56. (CESPE / Prefeitura de Boa Vista-RR - 2023) Assinale a opção que indica a ferramenta do**


Windows utilizada para ajuste de configurações do computador:


a) Explorador de Arquivos


b) Painel de Controle


c) Acessórios do Windows


d) Google Chrome


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


166


176



<!-- Página 167 -->

**57. (CESPE / TJ-CE - 2023) Assinale a opção que apresenta, respectivamente, a ferramenta do**


Windows utilizada para acesso a pastas no computador e a ferramenta da Microsoft utilizada


para armazenamento de arquivos na nuvem:


a) Google Drive, Dropbox


b) Facebook. Linkedin


c) Documentos, Downloads


d) Explorador de Arquivos, OneDrive


**e) Office 365, Bing**


**58. (CESPE / TJ-CE - 2023) Se um usuário ligar um computador com o Windows e realizar o login, a**


primeira tela apresentada ao usuário será:


a) a Área de Trabalho.


b) o Explorador de arquivos.


c) o Internet Explorer.


d) o Painel de Controle.


e) a área de transferência.


**59. (CESPE / SEE-PE - 2023) No Painel de Controle do Windows, a opção Backup e Restauração**


permite recuperar arquivos perdidos ou aqueles contidos em uma cópia de segurança realizada


anteriormente.


**60. (CESPE / SEE-PE - 2023) No Windows, é possível realizar a cópia de segurança dos arquivos do**


usuário diretamente na nuvem, usando-se, para tanto, a função de sincronizar arquivos com o


**OneDrive da Microsoft.**


**61. (CESPE / TJ-ES - 2023) Caso o usuário de um computador com Windows 10 deseje realizar**


backup em nuvem da pasta Documentos que possui várias subpastas, cada uma com vários


arquivos, é possível fazê-lo por meio do OneDrive, situação em que os arquivos ficarão


**protegidos e disponíveis ao usuário em outros dispositivos.**


**62. (CESPE / TJ-ES - 2023) O Visualizador de Eventos é uma ferramenta nativa do Windows 10 que**


permite ao administrador da máquina acessar dados dos logs de aplicativo, de segurança e do


sistema, com objetivo de investigar e identificar possíveis problemas de software e(ou) de


hardware.


**63. (CESPE / INSS – 2022) O recurso BitLocker, ferramenta de criptografia presente no Windows**


10, possibilita que o usuário proteja a privacidade de seus dados.


**64. (CESPE / IBAMA – 2022) O botão**


, localizado na barra de ferramentas do Windows 10,


permite que se visualizem em tela todas as janelas abertas, no momento, na máquina do


usuário.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


167


176



<!-- Página 168 -->

**65. (CESPE / MJSP – 2022) A partir do menu Iniciar, acessível por meio da barra de tarefas ou da**


tecla


, é possível visualizar uma lista de ferramentas proprietárias, assim como aquelas


**instaladas pelo usuário.**


**66.**


**(CESPE / MJSP – 2022) Ao se clicar com o botão direito do mouse sobre uma unidade de**


disco no Explorador de Arquivos, tem-se acesso à opção Propriedades, que apresenta na aba


Geral informações da capacidade da unidade, ou seja, a quantidade de espaço livre e de espaço


**utilizado na unidade.**


**67. (CESPE / MJSP – 2022) No ambiente Windows, cada tipo de arquivo está associado a um**


programa padrão, não sendo possível alterar essa associação.


**68.**


**(CESPE / MJSP – 2022) Na área de trabalho do Windows, estão disponíveis as ferramentas**


de configuração de rede, de hardware e de instalação e desinstalação de programas.


**69.**


**(CESPE / MJSP – 2022) Por meio de configuração adequada, um ícone de programa pode ser**


fixado à barra de tarefas do Windows, de modo que o programa possa ser acessado diretamente


por ali.


**70. (CESPE / MJSP – 2022) No Explorador de Arquivos do Windows 10, é possível criar um atalho**


para acesso aos arquivos do usuário disponíveis na nuvem do Office 365.


**71. (CESPE / SECONT-ES – 2022) No sistema operacional Windows 10, ao se clicar com o botão**


direito do mouse sobre a Área de Trabalho e selecionar


, será disponibilizada,


entre outras, a opção Idioma.


**72. (CESPE / MC – 2022) É possível abrir o Explorador de Arquivos a partir da combinação de teclas**


a seguir:


**73. (CESPE / MC – 2022) O recurso de acesso remoto denominado Conexão de Área de Trabalho**


**Remota fica disponível exclusivamente no Windows Server.**


**74. (CESPE / MC – 2022) O Windows permite criptografar arquivos ou pastas, exceto na versão**


**Home.**


Paulo, servidor de determinado órgão público, recebeu a seguinte mensagem em seu email


corporativo.


**Assunto: Seu dispositivo está infectado e hackeado.**


Oi! Eu tenho más notícias para você, há alguns meses tive acesso aos dispositivos que você usa


para navegar na web. Instalei um cavalo de troia nos sistemas operacionais de todos os


dispositivos que você usa para acessar seu e-mail (celular, computador e tablete).


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


168


176



<!-- Página 169 -->

Eu bloqueei o cesso aos seus sistemas por meio de criptografia de todas as suas informações,


tais como impostos de renda, fotos e arquivos de trabalho, o arquivo curriculum.docx no diretório


Meus documentos. Para comprovar, veja a última dará de atualização desse arquivo – está


dando agosto deste ano.


Posso publicar todos os seus dados pessoais na nuvem, incluindo os dados financeiros e, ainda,


deixar seus arquivos indisponíveis para sempre.


Acho que você não vai querer que isso aconteça, pois será um verdadeiro desastre em sua vida.


Vamos resolver assim: você me transfere $ 1.000.00 (em bitcoin equivalente à taxa de câmbio


no momento da transferência) e, assim que a transferência for recebida, eu removerei


imediatamente o vírus da sua máquina e devolverei seu acesso.


Minha carteira bitcoin para pagamento é 123456789abcdef. Se eu descobrir que você


compartilhou esta mensagem com outra pessoa ou avisou à polícia, destruirei seus arquivos e


sua privacidade financeira para sempre e todos os seus dados se tornarão públicos.


Considerando essa situação hipotética e assuntos a ela relacionados, julgue os itens a seguir.


**75. (CESPE / PC-SE – 2021) Na verificação dos metadados do arquivo curriculum.docx no diretório**


Meus documentos no Windows 10, Paulo poderá conferir, além da data de modificação do


arquivo, a data de sua criação e do último acesso no arquivo.


**76. (CESPE / PC-SE – 2021) O bitlocker permite realizar criptografia de unidade de disco, por isso,**


em caso de roubo de dados, como o apresentado, a instalação e configuração do Bitlocker na


máquina com Windows 10 pode atenuar o acesso a dados não autorizados aos arquivos.


**77. (CESPE / PC-AL – 2021) Em se tratando do sistema operacional Windows 10, os nomes de**


arquivos podem ter até 256 caracteres, desde que não incluam símbolos com os seguintes: ? ” /


**\ < > * | : “.**


**78. (CESPE / PC-AL – 2021) No sistema operacional Windows 10, o nome de um arquivo é**


criptografado é apresentado no explorador de arquivos na cor verde.


**79. (CESPE / TRE-PI – 2016) O recurso do Windows 8 denominado BitLocker:**


a) é um dispositivo de segurança do sistema de arquivos do Windows que serve para bloquear


arquivos danificados.


b) corresponde a um antivírus que localiza e bloqueia vírus.


c) bloqueia e compacta arquivos nas unidades do computador, cujo acesso é liberado apenas por


meio de senha do dono do arquivo.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


169


176



<!-- Página 170 -->

d) criptografa as unidades de disco no computador, fornecendo proteção contra roubo ou


exposição de dados nos computadores e nas unidades removíveis perdidas ou roubadas.


e) não pode ser utilizado em arquivos armazenados em unidades de dados removíveis, como


discos rígidos externos ou unidades flash USB.


**80. (CESPE / STJ – 2015) O Windows 7 foi lançado em quatro versões, cada uma direcionada a um**


público específico. A versão Starter possibilita a encriptação de dados mediante o uso do


recurso conhecido como BitLocker.


**81. (CESPE / MPE-PI – 2018) Foi solicitado a Paulo criptografar um pendrive, que contém arquivos**


sensíveis no sistema operacional Windows 10, de modo a proteger os dados desse dispositivo


contra ameaças de roubo. Nessa situação, uma das formas de atender a essa solicitação é, por


exemplo, utilizar a criptografia de unidade de disco BitLocker, um recurso de proteção de dados


**nesse sistema operacional.**


**82. (CESPE / APEX BRASIL – 2021) Um usuário necessita de uma solução nativa do Windows 10**


que se integre ao sistema operacional e proteja os dados do usuário contra as ameaças de roubo


de dados, criptografando os dados conforme eles estão sendo gravados. Considerando-se essa


situação hipotética, é correto afirmar que, no Windows 10, o recurso de proteção de dados que


pode criptografar os dados conforme eles estão sendo gravados e resolver a necessidade desse


**usuário é o(a):**


a) BitLocker.


b) Proteção DMA de Kernel.


c) Proteção de Informações do Windows (WIP).


d) AppLocker.


**83. (CESPE / SEFAZ-CE – 2021) O gerenciamento de processos é responsável por executar**


simultaneamente vários processos nos sistemas operacionais Windows e Linux, por meio do


compartilhamento de tempo e processadores.


**84.(CESPE / PM-TO – 2021) Considere que, em uma máquina com Windows 10, na raiz da pasta**


Files, em F:\Backup\Files, havia dois arquivos, um .xlsx e um .docx, e que, na pasta


F:\Backup\Files\Home, havia dois arquivos de imagem, um .jpeg e em .gif. Considere, ainda, que


um usuário tenha movido o subdiretório Files em F: para a biblioteca de imagens do usuário em


C:\Users\Adm\Images. Nesse caso, considerando-se que nos drivers C: e F: havia espaço livre


para efetuar as operações descritas, é correto afirmar que foram movidos:


a) apenas os 2 arquivos de imagem e o subdiretório Home, ficando todos estes na raiz de Files,


da seguinte forma: C:\Users\Adm\Images\Files\Home.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


170


176



<!-- Página 171 -->

b) os 4 arquivos e o subdiretório Home, ficando a mesma estrutura de diretórios e seus arquivos,


ou seja, dois arquivos na raiz de Files e os dois arquivos de imagem na raiz de Home, da seguinte


forma: C:\Users\Adm\Images\Files\Home.


c) apenas os 2 arquivos de imagem e o subdiretório Home, ficando todos estes na raiz de Home,


da seguinte forma: C:\Users\Adm\Images\Files\Home.


d) apenas os 2 arquivos de imagem, ficando ambos na raiz de Files, da seguinte forma:


C:\Users\Adm\Images\Files.


e) todos os 4 arquivos, ficando todos na raiz de Files, da seguinte forma:


C:\Users\Adm\Images\Files.


**85. (CESPE / Ministério da Economia – 2020) A visualização de arquivos do Windows Explorer, no**


modo lista, permite que um arquivo seja identificado e classificado por nome, tipo ou data de


modificação.


**86.**


**(CESPE / Ministério da Economia – 2020) No Windows Explorer, os arquivos são elementos**


de armazenamento de informação, e as pastas são objetos para a organização dos arquivos.


**87. (CESPE / PGE-PE – 2019) Programas e arquivos que estejam abertos e em uso no ambiente**


Windows podem ser acessados pelo Painel de controle, que é uma barra horizontal localizada


na parte inferior da tela.


**88.**


**(CESPE / TJ-AM – 2019) O acesso aos arquivos e diretórios no ambiente Windows é possível**


tanto por meio do utilitário Windows Explorer quanto pela opção Abrir Arquivo que é


disponibilizada nas ferramentas de editores de textos e planilhas.


**89.**


**(CESPE / CGM – João Pessoa – 2018) O Windows 10 pode ser configurado para que, ao se**


clicar o menu Iniciar, seja disponibilizada uma lista de aplicativos instalados no computador,


classificados em ordem alfabética.


**90. (CESPE / EBSERH – 2018) Cortana é um aplicativo disponível no sistema operacional Windows**


desde a versão XP e que possibilita criar o efeito de dupla exposição, unindo vídeos ou fotos, ou


esses dois elementos juntos.


**91. (CESPE / STJ – 2018) O Windows 10 permite que o usuário configure as opções de becape para**


um disco de rede. Assim, o becape copia, para o local definido, todo o conteúdo da pasta


C:\Users\<username>, em que <username> equivale ao nome do usuário que configurou o


becape.


**92. (CESPE / Polícia Federal – 2018) Marta utiliza uma estação de trabalho que executa o sistema**


operacional Windows 10 e está conectada à rede local da empresa em que ela trabalha. Ela


acessa usualmente os sítios da intranet da empresa e também sítios da Internet pública. Após


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


171


176



<!-- Página 172 -->

navegar por vários sítios, Marta verificou o histórico de navegação e identificou que um dos sítios


acessados com sucesso por meio do protocolo HTTP tinha o endereço 172.20.1.1. Tendo como


referência essa situação hipotética, julgue o item a seguir.


O sistema operacional utilizado na estação de trabalho de Marta inclui nativamente a


plataforma Windows Defender, composta por ferramentas antivírus e de firewall pessoal, entre


outras.


**93. (CESPE / Polícia Federal – 2018) Marta utiliza uma estação de trabalho que executa o sistema**


operacional Windows 10 e está conectada à rede local da empresa em que ela trabalha. Ela


acessa usualmente os sítios da intranet da empresa e também sítios da Internet pública. Após


navegar por vários sítios, Marta verificou o histórico de navegação e identificou que um dos sítios


acessados com sucesso por meio do protocolo HTTP tinha o endereço 172.20.1.1. Tendo como


referência essa situação hipotética, julgue o item a seguir.


A despeito das configurações dos ativos de segurança corporativos e do serviço de firewall


instalado na estação de trabalho, Marta poderá acessar remotamente sua estação de trabalho


usando a Conexão de Área de Trabalho Remota, a partir de outra estação conectada à Internet.


**94. (CESPE / Polícia Federal – 2018) Foi solicitado a Paulo criptografar um pendrive, que contém**


arquivos sensíveis no sistema operacional Windows 10, de modo a proteger os dados desse


dispositivo contra ameaças de roubo.


Nessa situação, uma das formas de atender a essa solicitação é, por exemplo, utilizar a


criptografia de unidade de disco BitLocker, um recurso de proteção de dados nesse sistema


operacional.


**95. (CESPE / PM-AL – 2018) Para liberar espaço em disco, o Windows 10 permite que arquivos**


temporários sejam excluídos pelo usuário.


**96.**


**(CESPE / MPE-PI – 2018) Mateus tem em seu computador o Windows 10 e um firewall**


pessoal instalado que funciona corretamente. Nessa situação, embora esteja funcionando


corretamente, o firewall não é suficiente para conter vírus e(ou) perdas de arquivos devidas a


eventual falta de becape.


**97. (CESPE / IFF – 2018) No Windows 7, utilizando o Windows Explorer, um usuário realizou as**


seguintes ações:


• clicou com o botão direto do mouse sobre o arquivo de nome instituto_federal.doc, localizado


na pasta C:\dados\;


• selecionou, na lista disponibilizada, a opção Recortar;


• navegou até a pasta C:\backup\ e clicou com o botão direito do mouse sobre uma área vazia;


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


172


176



<!-- Página 173 -->

• na lista disponibilizada, escolheu a opção Colar.


Nessa situação hipotética, após a conclusão com sucesso das ações mencionadas, o arquivo


instituto_federal.doc:


a) será transferido da pasta C:\dados\ para a pasta C:\backup\.


b) estará armazenado tanto na pasta C:\dados\ quanto na pasta C:\backup\.


c) será mantido apenas na pasta C:\dados\.


d) terá um atalho, localizado na pasta C:\backup\, apontando para ele.


e) será excluído da pasta C:\dados\ e enviado para a Lixeira do Windows.


**98.**


**(CESPE / TCE-PVB – 2018) Acerca do uso do Windows Explorer (WE) para o gerenciamento**


de arquivos, pastas e programas sob os sistemas Windows Vista e Windows 7 Professional,


assinale a opção correta.


a) No WE, para ver a data de modificação de um arquivo, uma possibilidade é selecionar a opção


Lista entre as opções de visualização de pastas.


b) No WE, para se verificar que processador e que quantidade de memória RAM estão instalados


no computador, uma opção é clicar o ícone Computador com o botão direito do mouse e, em


seguida, escolher a opção Propriedades.


c) Em sua configuração padrão, a área da janela do WE apresenta dois painéis: o do lado


esquerdo mostra a árvore de pastas e os arquivos; no do lado direito, visualiza-se o conteúdo


dos arquivos.


d) O WE permite que o usuário criptografe o conteúdo de uma pasta mediante a seguinte


sequência de procedimentos: clicar o botão direito do mouse, selecionar a opção Criptografar e


digitar a senha desejada.


e) O WE não permite que arquivos localizados na pasta c:\Windows\system32 sejam removidos,


pois eles são arquivos de configuração do sistema operacional.


**99.**


**CESPE / TRE-TO – 2017) O sistema operacional Microsoft Windows disponibiliza uma pasta**


que contém um conjunto de ferramentas para a configuração e a personalização do ambiente,


além de alguns dispositivos, como a instalação e a desinstalação de programas, a configuração


de redes e Internet, a realização de becape etc. Essa pasta é conhecida como:


a) Área de transferência.


b) Painel de Controle.


c) Windows Explorer.


d) Barra de tarefas.


e) Área de trabalho, ou desktop.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


173


176



<!-- Página 174 -->

**100. (CESPE / SEDF – 2017) Em geral, o tempo de duração para se transferir um arquivo**


compactado de um computador para outro ou para um dispositivo qualquer de armazenamento


é superior ao tempo de transferência dos arquivos descompactados.


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


174


176


==3d76e4==



<!-- Página 175 -->

## GABARITO – CESPE


**1.**


ERRADO


**2.**


CORRETO


**3.**


CORRETO


**4.**


ERRADO


**5.**


CORRETO


**6.**


CORRETO


**7.**


ERRADO


**8.**


CORRETO


**9.**


CORRETO


**10.**


CORRETO


**11.**


CORRETO


**12.**


ERRADO


**13.**


CORRETO


**14.**


ERRADO


**15.**


ERRADO


**16.**


ERRADO


**17.**


CORRETO


**18.**


CORRETO


**19.**


ERRADO


**20.**


ERRADO


**21.**


CORRETO


**22.**


CORRETO


**23.**


ERRADO


**24.**


CORRETO


**25.**


CORRETO


**26.**


LETRA B


**27.**


LETRA A


**28.**


LETRA C


**29.**


CORRETO


**30.**


CORRETO


**31.**


CORRETO


**32.**


CORRETO


**33.**


CORRETO


**34.**


LETRA A


**35.**


ERRADO


**36.**


CORRETO


**37.**


ERRADO


**38.**


LETRA D


**39.**


CORRETO


**40.**


LETRA A


**41.**


ANULADA


**42.**


CORRETO


**43.**


LETRA A


**44.**


CORRETO


**45.**


CORRETO


**46.**


LETRA D


**47.**


LETRA D


**48.**


LETRA C


**49.**


CORRETO


**50.**


CORRETO


**51.**


ERRADO


**52.**


ERRADO


**53.**


CORRETO


**54.**


LETRA B


**55.**


LETRA B


**56.**


LETRA B


**57.**


LETRA D


**58.**


LETRA D


**59.**


CORRETO


**60.**


CORRETO


**61.**


CORRETO


**62.**


CORRETO


**63.**


CORRETO


**64.**


ANULADO


**65.**


CORRETO


**66.**


CORRETO


**67.**


ERRADO


**68.**


ERRADO


**69.**


CORRETO


**70.**


CORRETO


**71.**


ERRADO


**72.**


CORRETO


**73.**


ERRADO


**74.**


CORRETO


**75.**


CORRETO


**76.**


CORRETO


**77.**


ERRADO


**78.**


ANULADO


**79.**


LETRA D


**80.**


ERRADO


**81.**


CORRETO


**82.**


LETRA A


**83.**


CORRETO


**84.**


LETRA B


**85.**


ERRADO


**86.**


CORRETO


**87.**


ERRADO


**88.**


CORRETO


**89.**


CORRETO


**90.**


ERRADO


**91.**


CORRETO


**92.**


CORRETO


**93.**


ERRADO


**94.**


CORRETO


**95.**


CORRETO


**96.**


CORRETO


**97.**


LETRA A


**98.**


LETRA B


**99.**


LETRA B


**100. ERRADO**


**Diego Carvalho, Renato da Costa, Equipe Informática e TI**


**Aula 07**


**INSS (Técnico do Seguro Social) Noções de Informática**


**www.estrategiaconcursos.com.br**


175


176

