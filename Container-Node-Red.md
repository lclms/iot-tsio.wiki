## Container Node Red

Para isso acedemos ao site da documentação do node red via docker

Pode ser acedida aqui [http://nodered.org/docs/platforms/docker](http://nodered.org/docs/platforms/docker)

Seguimos a documentação e inserimos o comando

`docker run -it -p 1880:1880 --name mynodered nodered/node-red-docker`

Atualmente o container já se encontra em execução. Podemos testar, acedendo ao seguinte endereço

[http://localhost:1880](http://localhost:1880)

![](https://github.com/lclms/iot-tsio/blob/master/img/16.JPG)

Para seguirmos a instalação do container, precisamos deixar o container a correr em background. Pressionamos em simultâneo as teclas `ctrl+p` e de seguida `ctrl+q`.

![](https://github.com/lclms/iot-tsio/blob/master/img/17.JPG)

![](https://github.com/lclms/iot-tsio/blob/master/img/18.JPG)

O passo seguite é fazer o attach do container. Seguimos pelo seguinte comando. 

`sudo docker attach mynodered`

Para desligar o container use o comando

`sudo docker stop mynodered`

Para iniciar o container use o mando

`sudo docker start mynodered`

Fim da instalação do container do node red
