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
A finalidade deste documento é coletar, analisar e definir necessidades e recursos de alto nivel do [**AVD Launcher**](https://github.com/gustavosotnas/**AVD Launcher**).

### 1.1. Definições, Acrônimos e Abreviações
 * IDE: Ambiente de Desenvolvimento Integrado, ferramenta utilizada para auxiliar na codificação de software em determinada linguagem de programação.
 * Android: sistema operacional Linux para dispositivos móveis, da Google.
 * SDK: Kit de Desenvolvimento de Software, conjunto de softwares essenciais para desenvolver algum software em determinada plataforma.
 * AVD: Dispositivos Virtuais Android, máquinas virtuais de dispositivos Android da Google, tais como da linha Nexus, executados apenas no emulador do Android SDK.

### 1.2. Referências
 * Template de Documento de Visão Simplificado do RUP: http://www.wthreex.com/rup/portugues/webtmpl/templates/req/rup_vision_sp.htm
 * README do repositório do código-fonte do projeto **AVD Launcher**: https://github.com/gustavosotnas/**AVD Launcher**/blob/master/README.md

2. Posicionamento
-----------------

### 2.1 Descrição do Problema
Existe uma dificuldade que programadores Android sofrem ao usar a IDE Android Studio ao mesmo tempo que precisam executar o emulador do Android SDK para testar seus aplicativos, consumindo assim muita memória RAM da máquina, causando dificuldades e travamentos no sistema, assim desperdiçando tempo e custos no desenvolvimento.

Pensando nesses problemas o **AVD Launcher** vem com a finalidade de minimizar este impacto no desenvolvimento mobile e permitir que o usuário utilize o emulador de sem precisar mexer com a linha de comando, sendo está a única forma atualmente de utilizá-lo.

### 2.2. Sentença de Posição do Produto
Para desenvolvedores de aplicações Android que necessitam de praticidade e eficiência na execução de seus projetos, o **AVD Launcher** é um front-end que facilita e agiliza a emulação dos AVDs pelo emulador do Android SDK, permitindo usar mais recursos da máquina com o leve menu de funcionalidades do **AVD Launcher**, ao invés de usar um emulador de máquinas virtuais de propósito geral, como o [VMware Player](https://en.wikipedia.org/wiki/VMware_Player) ou o [Genymotion](https://www.genymotion.com).

3. Descrições dos Envolvidos e dos Usuários
-------------------------------------------

### 3.1. Resumo dos Envolvidos

|       Nome        |                            Descrição                            |         Responsabilidades         |
|-------------------|-----------------------------------------------------------------|-----------------------------------|
| Gustavo Moraes    | Programador, Designer, Engenheiro de software                   | Líder do projeto, Desenvolvimento |
| Paulo de Oliveira | Programador, Engenheiro de software                             | Arquitetura                       |
| Julianny Alves    | Programador, Engenheira de software, Testadora                  | Requisitos                        |
| Pedro Henrique    | Programador, Engenheiro de software                             | Desenvolvimento                   |
| Renan Ofugi       | Programador, Engenheiro de software                             | Desenvolvimento                   |

### 3.2. Resumo dos Usuários

O projeto possui como público-alvo pessoas que desenvolvem para a plataforma android, visando atender desde grandes equipes de desenvolvimento, até aspirantes que visam estudar o funcionamento desta plataforma.

### 3.3. Ambiente do Usuário

O projeto avd launcher é um produto voltado para usuários com interesse em desenvolvimento para a plataforma android. Pensando nisso, o projeto foi desenvolvido voltado para o ambiente tanto empresarial, com o uso de grandes equipes de desenvolvimento, quanto para o ambiente pessoal e acadêmico, aonde o desenvolvimento é realizado por equipes pequenas.O projeto também foi desenvolvido visando suportar as plataformas que utilizam de distribuições linux e macOS e possuindo integração com a IDE android studio.

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos

O projeto visa solucionar problemas comuns encontrados durante ambiente de desenvolvimento voltado para a plataforma android, tais como, redução no consumo gasto da memória RAM devido a inicialização automática do emulador android ao executar um projeto no android studio sem o auxílio de um aparelho externo.

### 3.5 Alternativas e Concorrência

A vantagem do avd launcher em relação á outras ferramentas utilizadas para o desenvolvimento android é a facilidade de instalar e configurar o sistema, de forma a permitir sua execução em sistemas com configurações mais baixas. Visa auxiliar também a execução do emulador sem o uso do terminal ou de qualquer tipo de linha de comando que seja necessário a escrita pelo usuário, com um sistema de interfaceamento gráfico, por meio da biblioteca YAD, e textual de forma a automatizar comandos rotineiros na inicialização externa do emulador. 

4. Visão Geral do Produto
-------------------------

 * O **AVD Launcher** é um front-end para o emulador de Dispositivos Virtuais Android (AVDs) da Google.
 * Desenvolvida em Bash.
 * Execução do emulador SDK a partir de um terminal linux.
 * Possui como principal função a execução do emulador Android independente da execução de uma IDE para o seu desenvolvimento.
 * Distribuído sob os termos da GNU General Public Licence, com sua versão 2 ou posterior
 * Possui pacote instalável para sistemas baseados em Debian (pacotes .deb).
 * Utiliza a biblioteca de interface gráfica [YAD]()

### 4.1 Perspectiva do Produto

O **AVD Launcher** é similar em sua principal funcionalidade com um outro front-end de emulador de Android conhecido como [Genymotion](https://www.genymotion.com), porém esta última ferramenta necessita que o [VirtualBox](https://www.virtualbox.org) esteja pré instalado no sistema para ser executado; diferentemente do **AVD Launcher**, não necessita desta *virtual machine* mais pesada para realizar sua função, mas sim de uma AVD própria para ser emulada pelo **Android SDK**, consequentemente poupa desempenho do computador que está sendo executado, por ter um consumo muito baixo de memória (1MB de consumo de memória RAM pelo programa, aproximadamente).

### 4.2 Suposições e Dependências

O **AVD Launcher** foi concebido para ser executado em quaquer distribuição Linux, especialmente nas distribuições baseadas em Debian, ou Mac OS, com uma memória RAM de no mínimo 2 GB, sem comprometer o desempenho do sistema operacional em si, caso tente ser executado em um computador com um sistema operacional diferente como Windows, FreeBSD, Solaris, NetBSD, dentre outros, ou executando uma distribuição como o bodhi linux, Porteus, Puppy linux, slax linux, dentre outras distribuições que se executa em PCs com baixo desempenho (128MB de RAM), muda-se totalmente o cenário do documento de visão. Este programa é dependente de um outro programa que deverá estar pré-instalado no sistema chamado YAD para ser executado.

5. Recursos do Produto
----------------------

O **AVD Launcher** deve conter os seguintes recursos:

#### Prioridade máxima:
 * O **AVD Launcher** deve ser capaz de abrir o emulador android presente no Android Studio sem que seja preciso usar linha de comando, ou abrir o próprio Android Studio. 

#### Prioridade média:

 * Ter o recurso de instalar avd’s sem precisar do Android Studio
 * Ser capaz de instalar e desinstalar apks
 * Ter opçao de enviar comandos adb para os avd’s

#### Prioridade mínima:

 * AVD Launcher poder ser compatível com Mac OS X
 * Ter opção de instalar Google Apps

6. Outros Requisitos do Produto
-------------------------------

 * Padrão arquitetural aplicável para o produto: MVC (Model-View-Controller);
 * O produto deve atender padrões de usabilidade principalmente em relação à interface gráfica e tolerância a falhas no software (back-end: emulador do Android SDK e ADB).
 * Ícones devem estar na linguagem de design [Material Design](http://www.google.com/design/spec/style/icons.html)
 * A documentação do software deve estar na linguagem de marcação [Markdown](https://guides.github.com/features/mastering-markdown) e deve ser feita uma [Man page](https://en.wikipedia.org/wiki/Man_page) do programa como manual para utilização do programa.
 * O programa poderá ter tradução para o Português, Espanhol e Inglês por [i18n](https://pt.wikipedia.org/wiki/Internacionaliza%C3%A7%C3%A3o_%28software%29)
 * Preferencialmente o programa deve estar disponível para download e instalação via [repositório PPA](http://www.diolinux.com.br/2013/02/como-adicionar-um-ppa-no-ubuntu.html), para facilitar a instalação de suas dependências.

