Documento de Arquitetura de Software (DAS)
==========================================

1. Introdução
-------------

### 1.1 Finalidade
Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

### 1.2 Escopo
Este documento de Arquitetura de Software se aplica ao sistema [AVD Launcher versão 1.0](https://github.com/gustavosotnas/avd-launcher/releases/tag/v1.0).

### 1.3 Definições, Acrônimos e Abreviações
* **MVC** (*Model-View-Controller*): estilo arquitetural que tem como objetivo separar a representação da informação com a interação do usuário. Sendo o *Model* ou Modelo, responsável pelos dados da aplicação, negócios, lógica e funções, a *View* ou Visão, é qualquer saída de dados, interface de usuário, etc, e o *Controller* ou Controle faz a mediação dos dados da entrada, qual *model* usar, quais pedidos a realizar para o *model*, qual será a combinação de *View* para retornar, por exemplo.

* Demais definições, juntamente com os termos, acrônimos e abreviações necessárias à adequada interpretação e entendimento deste documento podem ser encontradas na [seção 1.1 do Documento de Visão do Projeto](https://github.com/gustavosotnas/avd-launcher/wiki/Documento%20de%20Vis%C3%A3o#11-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es).

### 1.4 Referências
* Template de Documento de Arquitetura de Software do projeto DroidMetronome (baseado no do RUP): https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20Arquitetura%20de%20Software
* Repositório oficial do projeto AVD Launcher: https://github.com/gustavosotnas/avd-launcher
* Página oficial do Android SDK Emulator: http://developer.android.com/intl/pt-br/tools/devices/emulator.html

### 1.5 Visão Geral
Após a definição da finalidade e escopo deste documento, abaixo está a descrição detalhada da arquitetura que melhor se encaixa às soluções para os problemas e necessidades encontrados neste projeto, através da aplicação de Engenharia Reversa feita anteriormente. Assim, está apresentado abaixo a arquitetura do AVD Launcher em 5 visões, sendo elas: casos de uso, lógica, processo, implantação e implementação.

2. Representação da Arquitetura
-------------------------------
A arquitetura do AVD Launcher é baseada em componentes e seu código fonte foi feito parcialmente no padrão de arquitetura *MVC*. Ela está representada nas visões de **Casos de Uso** (Diagrama de Casos de Uso e Diagrama de Atividade), **Lógica** (Diagrama de componentes) e **Implantação** (Diagrama de Implantação).

### Observações
* A **Visão de Implementação** foi fundida com a **Visão Lógica** pois, por ser um projeto feito no paradigma estrutural (não orientado a objetos), um Diagrama de Classes não se aplica a este projeto.
* A **Visão de Processos** foi fundida com a seção de **Realizações de Casos de Uso**, no qual temos um Diagrama de Atividade que se aplica às duas visões.


3. Metas e Restrições de Arquitetura
------------------------------------
* O AVD Launcher tem a estratégia de ser o mais leve possível, tanto em tamanho quanto em tempo de execução, devendo usar métodos e tecnologias que garantam facilidade de uso e confiabilidade ao usuário.
* Para atender mais rapidamente as necessidades de usuários de sistemas UNIX, como Linux e Mac OS X, a implementação é feita na linguagem [Bash](http://www.gnu.org/software/bash) (nativa desses sistemas) e distribuído e implantado com pacotes [.deb](https://en.wikipedia.org/wiki/Deb_%28file_format%29), para sistemas Linux baseados no *Debian*.


4. Visão de Casos de Uso
------------------------
Abaixo estão relacionadas as funcionalidades do AVD Launcher, sendo os casos de uso **em vermelho** funcionalidades que serão implementadas completamente pelo grupo de Leitura de Software do semestre 2015/2.   
![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_use_case_diagram.png)

### 4.1 Realizações de Casos de Uso / Processos
Podemos ver o funcionamento do sistema através do Diagrama de Atividade a seguir:

![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_activity_diagram.png)

5. Visão Lógica / Implementação
-------------------------------
A seguir está o Diagrama de Componentes do AVD Launcher, mostrando sua divisão de componentes em scripts *.sh* e relacionamentos entre eles.

###5.1 Visão Geral
![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_components_diagram.png)

###5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
* **/usr/bin/avd-launcher**: Neste arquivo (avd-launcher) realiza o comando para o programa entra no diretório em que se encontra o executável, e realiza a execução por meio do comando "./"
* **/usr/share...**:
  * *avd-launcher-helper.sh*: Este arquivo possui as funções responsáveis pelo interfaceamento com o usuário, ou seja, representa a *View* do Model-View-Controller, desde a apresentação da versão do aplicativo e sua descrição até o encerramento do programa.
  * *avd-launcher.sh*: Este arquivo possui as funções responsáveis pelas tomadas de decisões dentro do projeto e pela verificação do tipo do comportamento que o sistema apresenta(localização das pastas, se a aplicação está sendo utilizado em interface gráfica, definição de diretório, etc.), logo representa o *Controller* da aplicação.

##6. Visão de Implantação
A classe "control" que faz definições de como será a interação com a arquitetura dos computadores que irão executar o  AVD Launcher, no qual executa tanto na arquitetura 32bt como 64bt, utiliza a ferramenta [Quick DEB Builder](https://github.com/gustavosotnas/quick-deb-builder) para o empacotamento e implantação do sistema, bem como outras configurações que são necessárias no hardware para que a execução ocorra de forma satisfatória. O diagrama de implantação segue aprensentado abaixo:

![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_deployment_diagram.png)

##7. Tamanho e Desempenho
Tendo 53.7Kb de tamanho, sendo que instalado possui tamanho de 92Kb. Possuindo desempenho superior comparado ao emulador do android studio, tornando a emulação mais fluida.

|Sistema|Consumo de Mémoria RAM|
|-------|----------------------|
|Android Studio|1 Gb|
|AVD Launcher|1 mb |

##8. Qualidade
Extensibilidade: Fácil integração com outras ferramentas, bem como o ADB.
Confiabilidade: Reproduz uma emulação de acordo com o código, gerando uma execução fidedigna.
Portabilidade: Funcionamento nos sistemas operacionais Linux e MAC.
Legibilidade: Os comandos dos scripts do sistema esta bem documentado e identado, facilitando a leitura dos próprios, tornando mais fácil sua compreensão tendo os usuários conhecimento sobre a linguagem shell.
