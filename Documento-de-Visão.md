Documento de Visão
==================

Índice Analítico
----------------
- 1. [Introdução](#1-introdução)
    - 1.1. [Definições, Acrônimos e Abreviações](#11-definições-acrônimos-e-abreviações)
    - 1.2. [Referências](#12-referências)
- 2. [Posicionamento](#2-posicionamento)
    - 2.1 [Descrição do Problema](#21-descrição-do-problema)
    - 2.2 [Sentença de Posição do Produto](#22-sentença-de-posição-do-produto)


1. Introdução
-------------
A finalidade deste documento é coletar, analisar e definir necessidades e recursos de alto nivel do [**AVD Launcher**](https://github.com/gustavosotnas/AVD Launcher).

### 1.1. Definições, Acrônimos e Abreviações
 * **IDE**: *Ambiente de Desenvolvimento Integrado*, ferramenta utilizada para auxiliar na codificação de software em determinada linguagem de programação.
 * **Android**: sistema operacional Linux para dispositivos móveis, da Google.
 * **SDK**: *Kit de Desenvolvimento de Software*, conjunto de softwares essenciais para desenvolver algum software em determinada plataforma.
 * **AVD**: *Dispositivos Virtuais Android*, máquinas virtuais de dispositivos Android da Google, tais como da linha *Nexus*, executados apenas no emulador do Android SDK.
 * **CLI**: *Interface de linha de comando*
 * **ADB**: *Android Debug Bridge*, ferramenta de comunicação entre computador e dispositivo Android via CLI
 * **APK**: pacote de aplicativo Android
 * **DEB**: pacote de aplicativo Linux Debian, Ubuntu, Mint

### 1.2. Referências
 * Template de Documento de Visão Simplificado do RUP: http://www.wthreex.com/rup/portugues/webtmpl/templates/req/rup_vision_sp.htm
 * Página oficial do *Android SDK Emulator*: http://developer.android.com/intl/pt-br/tools/devices/emulator.html
 * README do repositório do código-fonte do projeto **AVD Launcher**: https://github.com/gustavosotnas/avd-launcher/blob/master/README.md

2. Posicionamento
-----------------

### 2.1 Descrição do Problema
Existe uma dificuldade que desenvolvedores Android sofrem ao usar a IDE *Android Studio* ao mesmo tempo que precisam executar o emulador do *Android SDK* para testar seus aplicativos: ambos consomem muita memória RAM do computador (só a *IDE*, executada na plataforma *Java*, consome pelo menos 1GB de RAM), causando lentidão e travamentos no sistema, assim desperdiçando tempo e custos no desenvolvimento.

Outro problema enfrentado por alguns desenvolvedores Android é o fato de o emulador do Android SDK ser pouco usável (poucas opções de utilização) e ter apenas uma única forma de utilização sem ser pela IDE: por linha de comando (CLI). Os comandos necessários para utlização do emulador do Android SDK não são fáceis, mesmo para quem tem alguma familiaridade com o *Terminal*.

Pensando nesses problemas o **AVD Launcher** vem com a finalidade de minimizar este impacto no desenvolvimento *mobile* e permitir que o usuário utilize o emulador do Android SDK de sem precisar mexer com a linha de comando, sendo atualmente esta a única forma  de utilizá-lo.

### 2.2. Sentença de Posição do Produto
Para desenvolvedores de aplicações Android que necessitam de praticidade e eficiência na execução de seus projetos, o **AVD Launcher** é um front-end que facilita a emulação de AVDs pelo emulador do Android SDK, permitindo usar mais recursos da máquina com o leve menu de funcionalidades do **AVD Launcher**, ao invés de usar um emulador de máquinas virtuais de propósito geral, como o [VMware Player](https://en.wikipedia.org/wiki/VMware_Player) ou o [Genymotion](https://www.genymotion.com).

3. Descrições dos Envolvidos e dos Usuários
-------------------------------------------

### 3.1. Resumo dos Envolvidos

| Nome                                                                  | Descrição                                      | Responsabilidades                 |
|-----------------------------------------------------------------------|------------------------------------------------|-----------------------------------|
| Gustavo Moraes [**@gustavosotnas**](https://github.com/gustavosotnas) | Programador, Designer, Engenheiro de software  | Líder do projeto, Desenvolvimento |
| Paulo de Oliveira [**@pauloXtr3m**](https://github.com/pauloXtr3m)    | Programador, Engenheiro de software            | Arquitetura                       |
| Julianny Alves [**@juliannyas**](https://github.com/juliannyas)       | Programador, Engenheira de software, Testadora | Requisitos                        |
| Pedro Henrique [**@PedroDrim**](https://github.com/PedroDrim)         | Programador, Engenheiro de software            | Desenvolvimento                   |
| Renan Ofugi [**@RenanOfugi**](https://github.com/RenanOfugi)          | Programador, Engenheiro de software            | Desenvolvimento                   |

### 3.2. Resumo dos Usuários

O projeto possui como público-alvo pessoas que desenvolvem *software* para a plataforma Android, visando atender desde grandes equipes de desenvolvimento, até aspirantes que visam estudar o funcionamento desta plataforma.

### 3.3. Ambiente do Usuário

O **AVD Launcher** é um produto voltado para ambientes tanto empresarial, por médias e grandes equipes de desenvolvimento, quanto pessoal e acadêmico, aonde o desenvolvimento é realizado esporadicamente por equipes pequenas. O *software* foi desenvolvido visando as plataformas ***Linux*** e ***Mac OS X*** e fazendo integração com o Android SDK.

4. Visão Geral do Produto
-------------------------

 * O **AVD Launcher** é um front-end para o emulador de Dispositivos Virtuais Android (AVDs) da Google.
 * Desenvolvida em Bash.
 * Execução do emulador SDK a partir de um terminal Linux.
 * Possui como principal função a execução do emulador Android independente da execução de uma IDE para o seu desenvolvimento.
 * Possui pacote instalável para sistemas baseados em Debian (pacotes .deb).
 * Utiliza a biblioteca de interface gráfica YAD
 * Distribuído sob os termos da GNU General Public Licence, com sua versão 2 ou posterior

### 4.1 Perspectiva do Produto

O **AVD Launcher** é similar em sua principal funcionalidade com um outro *front-end* de máquinas virtuais chamado [***Genymotion***](https://www.genymotion.com), cujo *back-end* é o [***VirtualBox***](https://www.virtualbox.org), um emulador de máquinas virtuais de propósito geral. Assim com o **AVD Launcher** necessita do ***Android SDK Emulator*** pré-instalado no sistema para ser executado, o ***Genymotion*** necessita do ***VirtualBox*** pré-instalado para ser executado.

Apesar de ser mais rudimentar que o ***Genymotion***, a maior vantagem do **AVD Launcher** em relação a outras ferramentas utilizadas para a emulação de sistemas Android é a facilidade de instalação e utilização no sistema, além de consumir quantidade muito menor de memória RAM (1MB de RAM, aproximadamente), de forma a permitir sua execução em sistemas com configurações de *hardware* mais modestas. O **AVD Launcher** visa auxiliar também a execução do emulador do Android SDK sem o uso de qualquer tipo de linha de comando que exija a escrita de comandos pelo usuário; com um sistema de interfaceamento gráfico por meio da biblioteca YAD, e com pequenos textos de ajuda via parâmetros de *Terminal* (`--help`, `--version`).

### 4.2 Suposições e Dependências

Como **AVD Launcher** foi escrito na linguagem ***Bash***, usa a biblioteca de interface gráfica ***YAD*** e é instalável via pacotes *.deb*, ele pode ser executado em qualquer distribuição Linux que utilize o sistema de gerenciamento de pacotes ***Dpkg/Apt***, como *Debian, Ubuntu, Linux Mint, eOS, Kali Linux*, no entanto, ele pode ser usado em qualquer distribuição Linux desde que instale via código-fonte disponível no [repositório do projeto](http://github.com/gustavosotnas/avd-launcher). Ele também pode ser usado no Mac OSX, desde que compile a biblioteca ***YAD*** seja compilada a partir do código-fonte disponível no [SourceForge](https://sourceforge.net/projects/yad-dialog) e seja feita adaptações no código-fonte específicas para o sistema (ainda não implementado, está em discussão este assunto [nesta *issue* do GitHub](http://github.com/gustavosotnas/avd-launcher))

Requisitos e Dependências:

* Computador com no mínimo 1GB de memória RAM (Google recomenda 2GB para executar o *Android SDK Emulator*);
* [**YAD**](http://www.webupd8.org/2010/12/yad-zenity-on-steroids-display.html) previamente instalado;
* [**Android SDK**](https://developer.android.com/intl/pt-br/sdk/index.html) previamente instalado;
* Um *AVD* previamente criado pelo [Android SDK's **AVD Manager**](http://developer.android.com/intl/pt-br/tools/devices/managing-avds.html).


5. Recursos do Produto
----------------------

O **AVD Launcher** deve conter os seguintes recursos:

#### Prioridade máxima:
 * O **AVD Launcher** deve ser capaz de abrir o emulador android presente no Android Studio sem que seja preciso usar linha de comando, ou abrir o próprio Android Studio.

#### Prioridade média:

 * Ter o recurso de instalar APK's sem precisar da IDE ou de CLI
 * Ser capaz de instalar e desinstalar APK's
 * Ter opção de enviar comandos adb para os avd’s

#### Prioridade mínima:

 * AVD Launcher poder ser compatível com Mac OS X
 * Ter opção de instalar [**Google Apps (*GApps*)**](https://wiki.cyanogenmod.org/w/Google_Apps)

6. Outros Requisitos do Produto
-------------------------------

 * Padrão arquitetural aplicável para o produto: MVC (Model-View-Controller);
 * O produto deve atender padrões de usabilidade principalmente em relação à interface gráfica e tolerância a falhas no software (back-end: emulador do Android SDK e ADB).
 * Ícones devem estar na linguagem de design [Material Design](http://www.google.com/design/spec/style/icons.html)
 * A documentação do software deve estar na linguagem de marcação [Markdown](https://guides.github.com/features/mastering-markdown) e deve ser feita uma [Man page](https://en.wikipedia.org/wiki/Man_page) do programa como manual para utilização do programa.
 * O programa poderá ter tradução para o Português, Espanhol e Inglês por [i18n](https://pt.wikipedia.org/wiki/Internacionaliza%C3%A7%C3%A3o_%28software%29)
 * Preferencialmente o programa deve estar disponível para download e instalação via [repositório PPA](http://www.diolinux.com.br/2013/02/como-adicionar-um-ppa-no-ubuntu.html), para facilitar a instalação de suas dependências.
