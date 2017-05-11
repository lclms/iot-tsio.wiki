## Container do mongoDB

Seguir com o comando

`sudo docker run -it -p 27017:27017 --name mymongo bitnami/mongodb`

Seguir com as combinações de teclas `ctrl+p` e `ctrl+q` para deixar o processo correr em background

Por ultimo vamos fazer o attach

`sudo docker attach mymongo`

Seguir com as combinações de teclas `ctrl+p` e `ctrl+q` para deixar o processo correr em background

Fim da instalação do container do mongodb