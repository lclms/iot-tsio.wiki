## Instalar o Ubuntu

Esta máquina será o host onde vão estar os containers

Fazer o download do iso do ubuntu
[link para download](https://www.ubuntu.com/download/desktop)

Por forma a facilitar o utilizador a utilizar este tutorial, é possível ir seguindo passo a passo as instalações e configurações necessárias.

Escolher o método de instalação
![](https://github.com/lclms/iot-tsio/blob/master/img/1.JPG)

Selecionar o sistema operativo
![](https://github.com/lclms/iot-tsio/blob/master/img/2.JPG)

Selecionar o disco a instalar

![](https://github.com/lclms/iot-tsio/blob/master/img/3.JPG)

Antes de finalizarmos a criação da maquina virtual, precisamos personalizar as configurações. Para isso clicamos em Customize Settings
![](https://github.com/lclms/iot-tsio/blob/master/img/4.JPG)

Aceder as configurações da maquina virtual, precisamos adicionar o iso do Ubuntu à maquina virtual. Para isso clicamos no icon CD/DVD (SATA).

![](https://github.com/lclms/iot-tsio/blob/master/img/5.JPG)

Selecionamos a imagem iso.
![](https://github.com/lclms/iot-tsio/blob/master/img/6.JPG)

Iniciamos a instalação do sistema operativo ubuntu, na maquina virtual criada anteriormente. 
O primeiro passo é selecionar a linguagem do Ubuntu. Para isso selecionamos a linguagem pretendida, no nosso caso selecionamos português. Clicamos de seguida em Instalar Ubuntu.

![](https://github.com/lclms/iot-tsio/blob/master/img/7.JPG)

O passo seguinte selecionamos a transferência das atualizações enquanto instala o Ubuntu. O restante software, para efeitos deste tutorial não é necessário. Seguimos com a instalação.

![](https://github.com/lclms/iot-tsio/blob/master/img/8.JPG)

O tipo de instalação, no nosso caso é a instalação por defeito. Seguimos com a instalação.

![](https://github.com/lclms/iot-tsio/blob/master/img/9.JPG)

Surgirá uma nova janela para confirmar as alterações nos disco(s). Continuamos com a instalação.

![](https://github.com/lclms/iot-tsio/blob/master/img/10.JPG)

O passo seguinte diz respeito à localização, por defeito o sistema deteta automaticamente.

![](https://github.com/lclms/iot-tsio/blob/master/img/11.JPG)

O passo seguinte, trata-se da configuração do teclado. Esta configuração vai depender do teclado que o utilizador dispõe. No sentido de facilitar a configuração, o Ubuntu oferece uma ajuda. Existe um campo que se pode digitar carateres, assim, o sistema infere qual a disposição do teclado.

![](https://github.com/lclms/iot-tsio/blob/master/img/12.JPG)

O passo seguinte, solicita as credenciais de acesso ao sistema. Preencha de acordo.

![](https://github.com/lclms/iot-tsio/blob/master/img/13.JPG)

A instalação esta concluída, agora precisamos reiniciar o sistema operativo.

![](https://github.com/lclms/iot-tsio/blob/master/img/14.JPG)

De seguida vamos fazer o update e o upgrade ao Ubuntu. Aceder ao terminal.

![](https://github.com/lclms/iot-tsio/blob/master/img/15.JPG)

Atualizar o sistema, normalmente é relativamente rápido. Seguir os seguintes comandos.

`sudo apt-get update`

Este passo pode ser um pouco mais demorado que o update

`sudo apt-get upgrade`

Verificamos novamente se existe atualizações

`sudo apt-get update`

Remover os ficheiros desnecessário 

`sudo apt-get  - y autoremove` 

Reiniciar o sistema

`reboot`

