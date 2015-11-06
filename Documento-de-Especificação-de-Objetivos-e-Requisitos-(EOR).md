Documento de Especificação de Objetivos e Requisitos (EOR)
===================

Índice Analítico
-----------------

* 1. [Introdução](#1-introdução)
    * 1.1 [Objetivos](#11-objetivos)
    * 1.2 [Público Alvo](#12-público-alvo)
    * 1.3 [Definição de Siglas e Nomenclaturas](#14-definição-de-siglas-e-nomenclaturas)
* 2. [Descrição do problema e do sistema](#2-descrição-do-problema-e-do-sistema)
    * 2.1 [Identificação e missão do Sistema](#21-identificação-e-missão-do-sistema)
    * 2.2 [Domínio do problema e contexto de sua aplicação](#22-domínio-do-problema-e-contexto-de-sua-aplicação)
    * 2.3 [Descrição dos interessados do sistema](#23-descrição-dos-interessados-do-sistema)
* 3. [Requisitos Funcionais - (Casos de Uso)](#3-Requisitos-Funcionais - (Casos de Uso))
* 4. [Requisitos Não-Funcioniais](#4-Requisitos-Não-Funcionais)
<!--* 5. [Requisitos Futuros (RFUT)](#5-requisitos-futuros-RFUT)
* 6. [Referências cruzadas complementares](#6-referências-cruzadas-complementares)-->

1. Introdução
-------------
Este é um documento que tem por objetivo especificar os vários tipos de requistos referentes ao software AVD-Launcher, bem como fornecer informações referentes ao público-alvo e os casos de uso elaborados.

### 1.1 Objetivos
Este documento tem os seguintes objetivos:
•	Prover a partir da leitura do software uma compreensão de sua concepção, e criação de artefatos de documentações para o software.
•	Definir os interessados no sistema e as suas necessidades que deu o surgimento ao Avd-Launcher.
•	Definir a partir do codigo fonte os casos de uso e requisitos do sistema de forma a orientar os interessados no programa, afim de facilitar o trabalho de continuação do sistema bem como sua manutenção;

### 1.2 Público Alvo
Esse software(AVD-Launcher) visa como público alvo os desenvolvedores em plataforma android, que utilizam da IDE Android Studio para o desenvolvimento dos seus projetos.

### 1.3 Definição de Siglas e Nomenclaturas
AVD: Android Virtual Device  
CS: Caso de Uso  
RFUN: Requisito Funcional  
RNFUN: Requisito não funcional  
RFUT: Requisito futuro  

2. Descrição do problema e do sistema
-----------------------------------------

### 2.1 Identificação e missão do Sistema

O sistema nomeado de AVD-Launcher tem como objetivo facilitar o trabalho dos desenvolvedores em plataforma Android, que utilizam da IDE chamada de Android Studio para codificar e visualizar o resultado das suas aplicações.                                                                                     

### 2.2 Domínio do problema e contexto de sua aplicação

Os desenvolvedores na plataforma android tem um pequeno problema em ver suas aplicações, que é ter atrelado a execução do emulador de um celular à execução da IDE Andoid Studio, ou seja, para executar somente o emulador, é necessário que seja executado a IDE, o que tomaria uma grande quantidade de recursos do PC em que se encontra, que as vezes não são necessárias.

### 2.3 Descrição dos interessados do sistema

Descrever os perfis de cada interessado envolvido com o sistema.

| Interessado(s)| Descrição|
|---------------|----------|
|Programador| Pessoa capacitada e responsável por desenvolver aplicativos android. O que o torna o principal interessado no programa, uma vez que sua solução é agilizar e otimizar o trabalho do programador. |
|Usuario| Pessoal comum que queira conhecer ou ate mesmo usar o programa|

3. Requisitos Funcionais - (Casos de Uso)
--------------------------------------------

### 3.1 Diagramas de Caso de Uso e Lista de casos de uso

![](https://raw.githubusercontent.com/gustavosotnas/avd-launcher/master/assets/diagrams/avd-launcher_use_case_diagram.png)

| Cor | Descrição |
|-----|-----------|
|Cinza|já implementado
|Vermelha|á implementar


### 3.2 Descrição de Casos de Uso

**CSU1**- Selecionar AVD's

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário poderá escolher qual AVD deseja emular.
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|---------------|--------|
| RFUN 1.1 | Abrir lista de AVDs encontrados para o usuário escolher qual deseja executar | Evidente |Alta  |


**CSU2**- Definir diretório do android SDK

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário poderá definir, durante aprimeira execução, qual diretório contém o SDK do android.
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 2.1 | Abrir janela para o usuário escolher o diretório do android SDK | Evidente |Alta |  
| RFUN 2.2 | Após RFUN 2.2, verificar automaticamente se o diretório informado pelo usuário é válido | Oculta |Alta |



**CSU3**- Definir diretório dos AVD's

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário poderá definir qual diretório contém os AVD' que poderão ser emulados.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 3.1 | Abrir janela para o usuário escolher o diretório dos AVDs | Evidente |Alta  |  
| RFUN 3.2 | Após RFUN 3.2, verificar automaticamente se o diretório informado pelo usuário é válido| Oculta |Alta  |


**CSU4**- Usar emulador do android SDK

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário inicializa o sistema com base no AVD selecionado previamente.
	**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 4.1 | Após CSU1, abrir o emulador do Android SDK | Evidente |Alta  |


**CSU5**- Instalar APK

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de instalar aplicativos no AVD que está sendo emulado.
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 5.1 | Abrir janela para o usuário escolher o .apk que deseja instalar | Evidente |Alta  |


**CSU6**- Desinstalar APK

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de desinstalar aplicativos no AVD que está sendo emulado.

**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 6.1 | Abrir lista dos .apks instalados para o usuário escolher qual deles deseja desinstalar | Evidente |Alta  |


**CSU7**- Upload de arquivos para o AVD

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de enviar arquivos para o AVD que está sendo emulado.

**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 7.1 | Abrir janela do gerenciador de arquivos para o usuário escolher quais arquivos deseja enviar para o AVD | Evidente |Alta  |


**CSU8**- Download de arquivos do AVD

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de baixar arquivos do AVD que está sendo emulado.

**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 8.1 |Abrir janela listando os arquivos do AVD, para o usuário escolher quais deles deseja adicionar adicionar a sua máquina| Evidente |Alta  |


**CSU9**- Instalar aplicativos google

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de instalar os aplicativos padrões da google no AVD que está sendo emulado.
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 9.1 | Abrir janela para o usuário selecionar o .zip dos aplicativos padrões da Google | Evidente |Alta  |  
| RFUN 9.2 | Verificar se o .zip escolhido realmente é o correto e se é compatível com a versão do Android do AVD | Oculta |Alta  |


**CSU10**- Enviar comandos abd para o AVD

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário deverá ser capaz de enviar linhas de comando para o AVD que está sendo emulado utilizando o Android Debug Bridge (abd).
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 10.1 | Possibilitar ao usuário inicializar o sistema para sua utilização. | Evidente |Alta  |


**CSU11**- Abrir janela "sobre"

	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário clica na opção "sobre" para ver detalhes da aplicação
**Requisitos Funcionais:**

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|----------|------------------------------------------------------------|-----------|------------|
| RFUN 11.1 | Abrir janela mostrando detalhes do Avd-launcher | Evidente |Alta  |

4. Requisitos Não-Funcionais
--------------------------------
##### [RNF1] O programa deve ser executado em interface gráfica  
O programa deverá ser usado apenas em interface gráfica, senão ele mostra a seguinte mensagem "This program needs to be run in GUI mode." e é fechado.

##### [RNF2] Usar pouca quantidade de memória RAM
O programa foi desenvolvido com o foco de resolver o
problema do grande uso memória do Android Studio
aberto junto com o emulador, logo o AVD-lancher não
deve usar uma grande quantidade de memória RAM.

<!-- 5. Requisitos Futuros (RFUT)
---------------------------------

| Ref.| Descrição | Caso de Uso |
|-----|-----------|-------------|
||||

6. Referências cruzadas complementares
---------------------------------------------

Nesta seção são colocadas algumas referências cruzadas que podem ajudar o rastreamento futuro dos requisitos. Estes mapeamentos podem ser feitos em forma de matrizes de rastreabilidade como mostram os exemplos a seguir:

|Requisitos Funcionais | Requisitos Não-Funcionais|
|---------------------|--------------------------|
|Colocar identificação do requisito funcional|Colocar a identificação do requisito não funcional vinculado|

|Requisitos Funcionais | Origem do Requisito |
|---------------------|--------------------------|
| Colocar identificação dos requisitos funcionais | Colocar a origem do requisito. Pode ser uma entrevista, um questionário, ou outra técnica qualquer de elicitação de requisito aplicada. |

|Requisitos Não-Funcionais | Origem do Requisito |
|---------------------|--------------------------|
| Colocar identificação dos requisitos não-funcionais | Colocar a origem do requisito. Pode ser uma entrevista, um questionário, ou outra técnica qualquer de elicitação de requisito aplicada. |

| Casos de Uso | Origem do Caso de Uso |
|---------------------|--------------------------|
| Colocar a identificação do requisito funcional |
Colocar a origem do caso de uso. Pode ser uma entrevista, um questionário, ou outra técnica  qualquer de elicitação de requisito aplicada. |-->
