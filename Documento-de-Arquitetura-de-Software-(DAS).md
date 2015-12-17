Documento de Arquitetura de Software (DAS)
==========================================

1. Introdução
-------------

### 1.1 Finalidade
Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

### 1.2 Definições, Acrônimos e Abreviações
* **MVC** (*Model-View-Controller*): estilo arquitetural que tem como objetivo separar a representação da informação com a interação do usuário. Sendo o *Model* ou Modelo, responsável pelos dados da aplicação, negócios, lógica e funções, a *View* ou Visão, é qualquer saída de dados, interface de usuário, etc, e o *Controller* ou Controle faz a mediação dos dados da entrada, qual *model* usar, quais pedidos a realizar para o *model*, qual será a combinação de *View* para retornar, por exemplo.

* Demais definições, juntamente com os termos, acrônimos e abreviações necessárias à adequada interpretação e entendimento deste documento podem ser encontradas na [seção 1.1 do Documento de Visão do Projeto](https://github.com/gustavosotnas/avd-launcher/wiki/Documento%20de%20Vis%C3%A3o#11-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es).

### 1.3 Referências
* Template de Documento de Arquitetura de Software do projeto DroidMetronome (baseado no do RUP): https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20Arquitetura%20de%20Software
* Repositório oficial do projeto AVD Launcher: https://github.com/gustavosotnas/avd-launcher
* Página oficial do Android SDK Emulator: http://developer.android.com/intl/pt-br/tools/devices/emulator.html

### 1.4 Visão Geral
Após a definição da finalidade e escopo deste documento, abaixo está a descrição detalhada da arquitetura que melhor se encaixa às soluções para os problemas e necessidades encontrados neste projeto, através da aplicação de Engenharia Reversa feita anteriormente. Assim, está apresentado abaixo a arquitetura do AVD Launcher em 5 visões, sendo elas: casos de uso, lógica, processo, implantação e implementação.

2. Representação da Arquitetura
-------------------------------
A arquitetura do AVD Launcher é baseada em componentes e seu código fonte foi feito parcialmente no padrão de arquitetura *MVC*. Ela está representada nas visões de **Casos de Uso** (Diagrama de Casos de Uso e Diagrama de Atividade), **Lógica** (Diagrama de componentes) e **Implantação** (Diagrama de Implantação).

### Observações
* A **Visão de Implementação** foi fundida com a **Visão Lógica** pois, por ser um projeto feito no paradigma estrutural (não orientado a objetos), um Diagrama de Classes não se aplica a este projeto.
* A **Visão de Processos** foi fundida com a seção de **Realizações de Casos de Uso**, no qual temos um Diagrama de Atividade que se aplica às duas visões.


3. Metas e Restrições de Arquitetura
------------------------------------
* O AVD Launcher tem a estratégia de ser **o mais leve possível**, tanto em tamanho em memória de armazenamento quanto em tempo de execução (memória RAM), devendo usar métodos e tecnologias que garantam facilidade de uso e confiabilidade ao usuário.
* Para atender mais rapidamente as necessidades de usuários de sistemas UNIX, como Linux e Mac OS X, a implementação é feita na linguagem [Bash](http://www.gnu.org/software/bash) (nativa desses sistemas) e distribuído e implantado com pacotes [.deb](https://en.wikipedia.org/wiki/Deb_%28file_format%29), para sistemas Linux baseados no *Debian*.


4. Visão de Casos de Uso
------------------------
Abaixo estão relacionadas as funcionalidades do AVD Launcher, sendo os casos de uso **em vermelho** funcionalidades que serão implementadas posteriormente em alguma próxima versão do sistema e [ainda não foi implementada completamente](https://github.com/gustavosotnas/avd-launcher/issues/8).   
![Diagrama de Casos de Uso AVD Launcher](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_use_case_diagram.png)

### 4.1 Realizações de Casos de Uso / Processos
Podemos ver o funcionamento do sistema através do Diagrama de Atividade a seguir:

![Diagram de Atividade AVD Launcher](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_activity_diagram.png)

5. Visão Lógica / Implementação
-------------------------------
A implementação foi feita no padrão "*Model-View-Controller*", com o padrão de nomenclatura **camelCase** para nomes de scripts.sh e o padrão **UPPER_CASE_WITH_UNDERLINES** para os nomes de variáveis bash.

A seguir está o Diagrama de Classes do AVD Launcher, mostrando sua divisão "*Model-View-Controller*" em scripts *.sh* e relacionamentos entre eles.

###5.1 Visão Geral
![Diagrama de Componentes AVD Launcher](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_components_diagram.png)

###5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
* **[`/usr/bin/avd-launcher`](https://github.com/gustavosotnas/avd-launcher/blob/v1.0.1/avd-launcher/usr/bin/avd-launcher)**: Neste script de inicialização é obtido os parâmetros de linha de comando passados pelo usuário para encaminhar para o executável principal, que se encontra no caminho de pasta `./../usr/share/avd-launcher`.
* **`/usr/share/avd-launcher...`**:
  * **[`avd-launcher.sh`](https://github.com/gustavosotnas/avd-launcher/blob/v1.0.1/avd-launcher/usr/share/avd-launcher/avd-launcher.sh)**: Este arquivo possui as funções responsáveis pelas tomadas de decisões dentro do projeto e pela verificação do tipo do comportamento que o sistema apresenta (localização das pastas, se a aplicação está sendo utilizado em interface gráfica, definição de diretório, etc.), logo, representa o *Model* e o *Controller* da aplicação.
  * **[`avd-launcher-helper.sh`](https://github.com/gustavosotnas/avd-launcher/blob/v1.0.1/avd-launcher/usr/share/avd-launcher/avd-launcher-helper.sh)**: Este arquivo possui as funções responsáveis pelo interfaceamento com o usuário, ou seja, representa a *View* do *Model-View-Controller*, desde a apresentação da descrição do aplicativo e sua versão, até o feedback para o usuário do carregamento de um novo AVD no sistema.

##6. Visão de Implantação
O AVD Launcher é distribuido na forma de [pacotes .deb](https://en.wikipedia.org/wiki/Deb_%28file_format%29) instaláveis. O arquivo [`control`](https://github.com/gustavosotnas/avd-launcher/blob/v1.0.1/avd-launcher/DEBIAN/control) dentro da pasta `DEBIAN` no repositório do código fonte, traz definições de forma será feita a implantação do pacote de acordo com a arquitetura dos computadores que irão executar o AVD Launcher (no qual executa tanto na arquitetura 32-bit quanto 64-bit), bem como as dependências necessárias para que a execução do aplicativo ocorra de forma satisfatória, entre outras coisas. O AVD Launcher utiliza a ferramenta [Quick DEB Builder](https://github.com/gustavosotnas/quick-deb-builder) para o empacotamento do pacote .deb e implantação do sistema. O diagrama de implantação segue aprensentado abaixo:

![Diagrama de implantação AVD Launcher](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_deployment_diagram.png)

##7. Tamanho e Desempenho
Tendo 53.7KB de tamanho, sendo que instalado possui tamanho de 92Kb, o AVD Launcher possuindo desempenho superior em tempo de execução, comparado ao aplicativo semelhante a ele ([Genymotion](https://www.genymotion.com)) e ao lançador de AVDs do Android Studio, proporcionando assim, para o usuário de AVDs, a emulação mais fluida.

|Sistema|Consumo de Memória RAM|
|-------|----------------------|
|Android Studio|1GB|
|AVD Launcher|1MB|

##8. Qualidade
Extensibilidade: Fácil integração com outras ferramentas, bem como o ADB.  
Confiabilidade: Reproduz uma emulação de acordo com o AVD escolhido, gerando uma execução fidedigna, sendo uma opção muito mais leve do que outros lançadores de emuladores de Android.  
Portabilidade: Funcionamento nos sistemas operacionais Linux e Mac OS X ([precisa de adaptações](https://github.com/gustavosotnas/avd-launcher/issues/10)).  
Legibilidade: Os comandos dos scripts do sistema estão bem documentados e identados, facilitando a leitura dos próprios, tornando mais fácil sua compreensão, e manutenção, exigindo dos desenvolvedores que queiram contribuir para o software apenas conhecimento sobre a linguagem Shell.
