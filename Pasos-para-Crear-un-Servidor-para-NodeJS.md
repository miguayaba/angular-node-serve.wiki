## Pasos para crear un Servidor con Linux para NodeJS y Angular

1. Actualizar los paquetes apt escribiendo `apt-get update`
2. Instalamos `apt-get install aptitude`
3. Actualizamos aptitude `aptitude update`
4. Instalamos Git `aptitude install git`
5. Instalamos las siguientes dependencias: `aptitude install build-essential libssl-dev`
6. Instalamos nvm para administrar las versiones de NodeJS copiando la siguiente linea: 
`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash`
7. Copiar esta linea: `source ~/.profile`
8. Visualizamos las versiones disponibles de NodeJS con `nvm ls-remote`
9. Instalamos la version mas nueva mas estable `nvm install 8.10.0`
10. Podemos instalar la version mas nueva `nvm install 9.8.0`  
11. Para usar una version en especifico es: `nvm use 8.10.0`
12. Instalamos un servidor Proxi Nginx  `aptitude install nginx`
13. Instalamos Mongodb como base de datos `aptitude install mongodb`
14. Entramos al directorio home `cd /home`
15. Creamos una carpeta para colocar el proyecto `mkdir carpetaproyecto`
16. Entramos a la carpeta para Clonar el Repositorio
17. Escribimos `git clone https://github.com/xxxxxx/xxxxx.git`
18. Actualizamos las librerias y dependencias `npm update`
19. Instalamos `npm install pm2 -g` para tener un monitor al servidor
21. Redireccionamos a nuestro puerto: `iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080`

Si no funciona esa redirección esta otra si me funcionó:
`iptables -t nat -I PREROUTING --src 0/0 --dst 45.32.196.38 -p tcp --dport 80 -j REDIRECT --to-ports 3800`

20. Iniciamos el servidor con: `pm2 start index.js`
