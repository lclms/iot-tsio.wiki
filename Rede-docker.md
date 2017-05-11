## Rede docker

Criar a rede isolada, para os containers Para isso siga os comandos descrito de seguida.

`sudo docker network create --driver bridge isolated_nw`

Para visualizarmos a rede criada digitamos o commando

`sudo docker network list`

Para adicionar os containers à rede seguimos com os comandos

`sudo docker network connect isolated_nw mynored`

`sudo docker network connect isolated_nw mymosquitto`

`sudo docker network connect isolated_nw mymongo`

Para visualizar o conteudo da rede, seguimos com o comando.

`sudo docker network inspect isolated_nw`

Deve surgir um resultado idêntico ao da imagem seguinte

![](https://github.com/lclms/iot-tsio/blob/master/img/17.JPG)