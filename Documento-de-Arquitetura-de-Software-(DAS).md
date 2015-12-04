#***Documento de Arquitetura de Software - AVD Launcher***
##1. Introdução
###1.1 Finalidade
Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.
###1.2 Escopo
Este documento de Arquitetura de Software se aplica ao sistema AVD Launcher versão 1.0.
###1.3 Definições, Acrônimos e Abreviações
Todas as definições, juntamente com os termos, acrônimos e abreviações necessárias à adequada interpretação e entendimento deste documento podem ser encontradas na seção 1.1 do Documento de Visão do Projeto.
###1.4 Referências
●	Template de Documento de Arquitetura de Software do projeto DroidMetronome (baseado no do RUP): https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20Arquitetura%20de%20Software   
●	Repositório oficial do projeto AVD Launcher: https://github.com/gustavosotnas/avd-launcher   
●	Página oficial do Android SDK Emulator: http://developer.android.com/intl/pt-br/tools/devices/emulator.html   
###1.5 Visão Geral
Após a definição da finalidade e escopo deste documento, abaixo está a descrição detalhada da arquitetura que melhor se encaixa às soluções para os problemas e necessidades encontrados neste projeto, através da aplicação de Engenharia Reversa feita anteriormente. Assim, está apresentado abaixo a arquitetura do AVD Launcher em 5 visões, sendo elas: casos de uso, lógica, processo, implantação e implementação.
##2. Representação da Arquitetura
[Esta seção descreve qual é a arquitetura de software do sistema atual e como ela é representada. Nas Visões de Casos de Uso, Lógica, do Processo, de Implantação e de Implementação, este documento enumera as visões necessárias e, para cada uma delas, explica os tipos de elementos do modelo que contém.]
##3. Metas e Restrições de Arquitetura
[Esta seção descreve os requisitos de software e os objetivos que têm um impacto significativo na arquitetura, como proteção, segurança, privacidade, uso de um produto desenvolvido internamente e adquirido pronto para ser usado, portabilidade, distribuição e reutilização. Ela também captura as restrições especiais que podem ser aplicáveis: estratégia de design e implementação, ferramentas de desenvolvimento, estrutura das equipes, cronograma, código-fonte legado e assim por diante.]
##4. Visão de Casos de Uso
![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_use_case_diagram.png)
###4.1 Realizações de Casos de Uso
Podemos ver o funcinamento do sistema atraves dos casos de uso nos detalhamentos de cada casos de uso descritos no [Documento de Especificaçõa de Requisits do AVD Launcher](https://github.com/gustavosotnas/avd-launcher/wiki/Documento%20de%20Especifica%C3%A7%C3%A3o%20de%20Objetivos%20e%20Requisitos%20%28EOR%29).
##5. Visão Lógica
[Esta seção descreve as partes significativas do ponto de vista da arquitetura do modelo de design, como sua divisão em subsistemas e pacotes. Além disso, para cada pacote significativo, ela mostra sua divisão em classes e utilitários de classe. Apresente as classes significativas do ponto de vista da arquitetura e descreva suas responsabilidades, bem como alguns relacionamentos, operações e atributos de grande importância.]
###5.1 Visão Geral
[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]
###5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.
Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]
##6. Visão de Processos
[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]
##7. Visão de Implantação
[Esta seção descreve uma ou mais configurações da rede física (hardware) na qual o software é implantado e executado. Ela é uma visão do Modelo de Implantação. Para cada configuração, ela deve indicar no mínimo os nós físicos (computadores, CPUs) que executam o software e as respectivas interconexões (barramento, LAN, ponto a ponto e assim por diante.) Inclua também um mapeamento dos processos da Visão de Processos nos nós físicos.]
##8. Visão de Implementação
[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]
###8.1 Visão Geral
[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas.]
###8.2 Camadas
[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]
##9. Visão de Dados (opcional)
[Uma descrição da perspectiva de armazenamento de dados persistentes do sistema. Esta seção será opcional se os dados persistentes forem poucos ou inexistentes ou se a conversão entre o Modelo de Design e o Modelo de Dados for trivial.]
##10. Tamanho e Desempenho
[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]
11. Qualidade
[Uma descrição de como a arquitetura do software contribui para todos os recursos (exceto a funcionalidade) do sistema: extensibilidade, confiabilidade, portabilidade e assim por diante. Se essas características tiverem significado especial, como, por exemplo, implicações de proteção, segurança ou privacidade, elas devem ser claramente delineadas.]

