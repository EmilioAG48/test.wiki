
Posible dirección para comprobar: http://localhost:3000/  

**Node**: https://www.w3schools.com/nodejs/  

_**Realizando curso de Microsoft**_: https://docs.microsoft.com/es-es/learn/modules/intro-to-nodejs/  

***
***
Teoría y ejercicios prácticos:  

https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application  
https://www.digitalocean.com/community/tutorials/nodejs-express-template-engines  
https://www.digitalocean.com/community/tutorials/nodejs-express-routing  
https://www.digitalocean.com/community/tutorials/nodejs-express-basics  
https://www.digitalocean.com/community/tutorials/nodejs-res-object-in-expressjs  
https://www.digitalocean.com/community/tutorials/nodejs-jwt-expressjs  
https://www.digitalocean.com/community/tutorials/nodejs-getting-started-morgan  

***
***
Tenemos un proyecto que funciona:  

* **node** (nombre del archivo con/sin extensión) : ejecuta el archivo js en el terminal.: node script.js  
* Podemos **instalar el archivo json** para organizar el proyecto: **npm init -y** desde el terminal cmd.  
* Si instalamos un paquete externo **no olvidar los required**.  
* **npm i nodemon** : para instalar nodemon.  
* **npm install -g nodemon** : para instalarlo a nivel global. por lo que he comprobado lo tengo que instalar cada vez que empiezo un proyecto. _(con este me funcionó mejor)_.  
* **npm i express**: para instalar express desde el terminal, (necesario si lo requerimos dentro de la aplicación).  
* **npm i ejs** : para instalar EJS.  

Instalar en visual studio:  
* ejs language support  
* ejs snippets  

***
***
## Curso Node.js, (bluuweb)  
***

Página con teoría:  
https://bluuweb.github.io/node/01-fundamentos/#%C2%BFque-es-node-js  
En YouTube está curso completo de node:  
https://www.youtube.com/watch?v=gXFS4OQ34UI&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=5  
https://www.youtube.com/watch?v=mG4U9t5nWG8&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=2  

***
**Video 2**  

**exports, require** : importar de otros archivos (js). https://www.youtube.com/watch?v=eyFlEH6cwFQ&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=2  

***
**Video 3**  

al instalar **node.js**, se instaló **npm**, que contiene muchos paquetes (express).  
**package.json**: Si ejecutamos: **npm init -y**, Se nos creará un archivo el cual tendrá información sobre nuestro proyecto, un listado de los paquetes que vamos a usar.   
 
Dentro del json:
* en Scripts se pueden poner rutas para ejecutar.  
* en dependencias irán los paquetes que vayamos instalando.  

Todos los paquetes deben tener una página donde el desarrollador explica como utilizar el paquete.  

_**Cuando instala un paquete con npm**_, puede realizar 2 tipos de instalación:  
Local: **npm install** _package-name_ (se crea la carpeta node_modules)  
Local: **npm i** _package-name_ (version corta)  

Desde el terminal.  
_(**ejp: npm i cowsay**)_. en la página nos ha indicado el desarrollador como se hace.  
Esta acción instala los paquetes. y en las **dependencias** del json  se ha añadido el (nombre, versión) del paquete que hemos instalado.  
Nos indica el desarrollador que debemos hacer un **require** en el (xxx.js) principal, y tambien un **console.log**. Al ejecuar en la consola
node (nombre del archivo), ahora nos sale dibujada una vaca.  
**si borramos la carpeta que nos descargó, ejecutamos (npm i) y como tiene el json, sabe los paquetes que tiene que instalar.**  
para ver el js desde el terminal ...> **node app.js**, que se llama asi en este ejemplo, y veremos la vaca.  

Global: **npm install -g** _<package-name>_  
Si lo instalamos de forma global, podemos desde el terminal en cualquier directorio poner (cowsay hola) y la vaca dice hola.  

**npx**: esto ejecuta un paquete de npm _sin necesidad de instalarlo de forma global o local_.
Por ejemplo si ejecutamos en la terminal CMD: npx cowsay "Hola mundo" 

***
**video 4. Fundamentos de HTTP**.  

https://www.youtube.com/watch?v=gXFS4OQ34UI&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=5  
* requerimos el http, que node ya lo trae, no hace falta instalar el paquete.  
* Creamos el servidor, a través de una función de flecha con los parámetros ( **req res**).Requerimiento y Respuesta. Nosotros requerimos y obtenemos una respuesta. (ojo, ahora desde el terminal nosotros somos la respuesta.).  
* creamos un puerto.  
* ponemos el **servidor** a la escucha por si recibe algo por el **puerto**. (hacemos un **listen** con una función de flecha.).  
* si ejecutamos (node app.js) desde la terminal, nos devuelve el contenido del listen.  
* si abrimos el navegador y ponemos (localhost 3000), recibe "escuchando".. que es la respuesta del servidor. Hubo un **requerimiento** y recibe una **respuesta**.   
Cada vez que modificamos algo, debemos reiniciar la llamada desde el terminal.(de momento). **Para evitar esto instalamos** un paquete de forma global, **Nodemon**.  

**Nodemon**: Esta herramienta se instala a través de npm y nos sirve para estar escuchando cambios en nuestra configuración de node.js y reinicia automáticamente el servidor.  

**npm i nodemon** Desde el terminal para instalarlo.  
* **Ahora para utilizar el paquete pondremos : (nodemon app.js).** Y de esta forma cualquier modificación en (app.js) será reiniciado automáticamente el servidor, y al actualizar la página web se actualiza. **lo hemos hecho dinámico**.  

**Todo este proceso se ha hecho mucho más sencillo con express**.  

***
**video 5. Introducción a Express**  

https://www.youtube.com/watch?v=VmH4tPbbDsM&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=6  
Mediante express hacemos nuestro sitio web dinámico, conectarnos a base de datos.  
**npm i express**: instalaremos primero express desde el terminal.  

**get**: mediante esta función el cliente hace una petición. Es lo que solicitamos mediante el navegador, solicitamos información al servidor, y respondemos con lo que  hay dentro del get.  

Tenemos los archivos generales de nuestra aplicación que subiremos a un servidor.  
**Creamos una carpeta public** que es donde accederán los usuarios. Allí almacenamos los archivos estáticos (imágenes, vídeos..) y archivos dinámicos.  
Para el servicio de archivos estáticos como, por ejemplo, imágenes, archivos CSS y archivos JavaScript, **utilizamos la función de middleware** incorporado **express.static** de Express.
* Cree una carpeta public.  
* **app.use(express.static(__dirname + "/public"))**; (_Esto se llama middleware porque ejecutamos la funcion antes de hacer las solicitudes 'get, post..'_.

En el ejemplo que esta haciendo el vídeo:  
* _en el terminal ejecutamos: nodemon app_
* _ponemos en el navegador (http://localhost:3000/404.html) y lee el html que tenemos en el directorio public_.  
* _ponemos en el navegador (http://localhost:3000) y lee el **index.html** que tenemos en el directorio public_.  

***
**video 6 Template Engines (EJS) con Express**  

https://www.youtube.com/watch?v=1cHUZQFb4bo&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=7  

* Instalar EJS: **npm i ejs** desde el terminal.  
Crea carpeta view para almacenar archivos EJS para luego trabajar con ellos (**express los renderiza para convertirlos en archivos que el navegador pueda leer**. HTML,CSS,JS). los ejs el navegador no los lee.  

* <%= _titulo_ %> : estos símbolos con el ( = )nos permiten recibir parámetros (dinámicos) de otros archivos. solo datos puros.  
* <%- **include**("templates/cabecera__") %> : este símbolo con el  (- ) Y ( include ) permite recibir también HTML.  


**Renderizar y plantillas**.  

* bootstrap  

Ojo: en el buscador sale versión 5.0 y **en el video trabaja con versión 4.5.**  
https://getbootstrap.com/docs/4.5/getting-started/introduction/  


***
**video 7: Navbar Responsive con Bootstrap**  

https://www.youtube.com/watch?v=a_hdvhq1KBs&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=9  

***
_el video 8 no lo hacemos._  
***

**video 9: Router Express**  

* **modificar script** en package.json y usar: **npm run dev** , ejecutando así la script que queremos.  

cuando vemos app.**use**, estamos usando middleware  

**Instalar en visual studio:**  
* ejs language support  
* ejs snippets  





***
***

**teoría** y ejercicio servidor node:  
https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module-es  

TUTORIAL Cómo usar módulos Node.js con npm y package.json  
https://www.digitalocean.com/community/tutorials/how-to-use-node-js-modules-with-npm-and-package-json-es  

***
**?** : indica un atributo en la lista del navegador.  
h ttp://localhost:3000/products **?** page=2&pageSize=2

***

## _Comandos usados_.  

_**Inicialización de un archivo package.json**_  (inicializar un proyecto de Node.js).  

**npm init -y**. Este comando, con la marca -y, es una versión más rápida de npm init. Es más rápido en el sentido de que no es interactivo. En su lugar, asigna valores predeterminados para todos los valores que se le pedirían si ejecutara npm init.  

**node -h**: con esta instrucción en la _consola/terminal_ nos da ayuda.  

**node -v** : nos da la versión del node instalado.  

en la configuración dicen de poner este comando: tsc --init , pero no funcionaba.  
en vez de esto tuve que poner: _**cmd**_. para crear el archivo **tsconfig.json**  

**node** (_**nombre del archivo con/sin extensión**_) : ejecuta el archivo js en el terminal.: _node script.js_  
 
***
***
### En el ejercicio de microsoft:  

https://docs.microsoft.com/en-us/learn/modules/build-web-api-nodejs-express/5-exercise-route-management  

npm install  

node client-get.js  

node client-post.js  

node client-put.js  

node client-delete.js  

node client-delete-route.js  

app.use((req, res, next) => {})  

***


