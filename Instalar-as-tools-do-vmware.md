## Instalar as tools do vmware. 

Para isso inserir os seguintes comandos.
`sudo apt-get install open-vm-tools-desktop`

`sudo apt-get update`

`sudo apt-get –y autoremove`

`reboot`

Fim da instalação do Ubuntu
Instalar docker
Aceder ao link [https://get.docker.com](https://get.docker.com)

E seguimos uma instalação através do comando

`sudo curl -sSL https://get.docker.com/ | sh`

De seguida, é recomendado que seja autorizado ao utilizador utilizar o docker. Para isso inserimos o comando sugerido. Neste caso o comando seria.

`sudo usermod –aG docker tsio`

Terminado a instalação do docker