## Para cargar un certificado SSL en un servidor Linux con NodeJS realizamos:

Al comprar el certificado hay que respaldar el certificado.key (ejmplo: wlc.com.key) ya que lo vamos a necesitar mas adelante.

Para poder crear la carpeta de validacion del certificado `dominio/.well-known/pki-validation/7E08BCC355229FFAD529E213B04533BB.txt` hay que hacerlo por ssh y crearla dentro de la carpeta de **client** que es la que tenemos por asi decirlo publica en el navegador 

Luego que nuestro dominio y certificado estén validados la plataforma generará los archivos **certificate.ca-bundle** y el **certificate.crt** y nosotros debemos tener cuando generamos el csr el **certificado.key**

y para finalizar esta parte creamos una carpeta en nuestro directorio raiz de la plataforma a la misma altura de app.js que se llamará **ssl** y dentro de ella subimos los tres archivos del certificado.

Cuando ya tengamos listo esos pasos, nos vamos a nuestros archivos de la aplicación:
1. Editamos app.js de la aplicacion de produccción
2. Agregamos: 
````
var fs = require('fs');
var https = require('https');

var credentials = {
   ca: fs.readFileSync(__dirname + "/ssl/certificate.ca-bundle", 'utf8'), //la certification authority o CA
   key: fs.readFileSync(__dirname + "/ssl/wlc.com.key", 'utf8'), //la clave SSL, que es el primer archivo que generamos ;)
  cert: fs.readFileSync(__dirname + "/ssl/certificate.crt", 'utf8') //el certificado
};


// CODIGO DE LAS RUTA Y DEMAS DE NUESTRA APP

var httpsServer = https.createServer(credentials, app);
httpsServer.listen(443);

app.use(function (req, res, next) {
  if (req.headers['x-forwarded-proto'] == 'http') {
    res.redirect('https://www.dominio.com' + req.url, next)
  } else {
    return next()
  }
})

````
Otra alternativa puede ser la siguiente porque a veces la redirección de arriba no funciona y no se porque, pero esta me funcionó:

````
var httpsServer = https.createServer(credentials, app)
httpsServer.listen(443)

app.use(function (req, res, next) {
  if (!req.secure) {
    var secureUrl = 'https://www.dominio.com' + req.url
    res.writeHead(301, { 'Location': secureUrl })
    res.end()
  }
  next()

})
````

3. Editamos el archivo Global.ts de la carpeta services y colocamos:
````
export var GLOBAL = {
    url: 'https://www.dominio.com:443/api/'
}
````

## Importante 
> Para que todo funcione correctamente se debe cambiar la ruta y el puerto del URL Global, es decir colocar el https y el puerto :443

