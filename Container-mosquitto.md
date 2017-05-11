## Container do mosquitto (mqtt)

Seguimos pelo seguinte comando.

`sudo docker run -it -p 1883:1883 --name mymosquitto ecplise-mosquitto`

Por fim vamos fazer o attach

`sudo docker attach mymosquitto`

siga com a combinação de teclas `ctrl+p` e `ctrl+q` para deixar o processo correr em background

Fim da instação do container do mosquitto