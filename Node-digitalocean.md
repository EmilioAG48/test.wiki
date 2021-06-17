
***

https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module-es  

**teoría** y ejercicio: ****Cómo crear un servidor web en Node.js con el módulo HTTP****    
> Paso 1: Crear un servidor HTTP básico  
> Paso 2: Devolver tipos de contenido diferentes  
> Paso 3: Presentar una página HTML desde un archivo  
> Paso 4: Administrar rutas usando un objeto de solicitud HTTP.  


Esta página tiene enlaces a otras páginas con información muy interesante.  
Contiene mucha información  interesante sobre el **funcionamiento de servidores**.  
***
**TUTORIAL Cómo usar módulos Node.js con npm y package.json**  

https://www.digitalocean.com/community/tutorials/how-to-use-node-js-modules-with-npm-and-package-json-es  

> Paso 1: Crear un archivo package.json  
* _pide usar npm init_, pero no funciona, ( se ve que esta función es para GIT. )  
* Me funcionó con: **npm init -y**. _Este es mejor porque no hace preguntas_, crea el json automaticamente.  
> Paso 2: Instalar módulos  
* Interesante: si tenemos los json instalados, los podemos copiar a otro directorio y con ejecutar **npm i**, instalará todos los módulos necesarios según indiquen los archivos (**package.json, package-lock.json**).  
> Paso 3: Administrar módulos.  
***
**How To Use EJS to Template Your Node Application**  

https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application  

>  Step 1 — Setting Up the Project  
* initialize a new npm project: **npm init -y**  
* to install the express package: **npm install express@4.17.1** (Instalamos esta versión porque trabaja el ejemplo con ella).  
* install the ejs package: **npm install ejs@3.1.6**  

En este ejemplo se usan _variables_ :  
 *  <%- include('../partials/head'); %>  
 * <%= tagline %>    
 * <%- include('../partials/header', {variant: 'compact'}); %>  



***
**How To Define Routes and HTTP Request Methods in Express**  

https://www.digitalocean.com/community/tutorials/nodejs-express-routing  

* **npm init -y** : creamos package.json.  
* **npm install express --save**  
* **npm install nodemon --save-dev**  
> Modificamos package.json, para usar nodemon.  

Designing POST, PUT, and DELETE HTTP Request Methods  


***

https://www.digitalocean.com/community/tutorials/nodejs-express-basics  
https://www.digitalocean.com/community/tutorials/nodejs-res-object-in-expressjs  
https://www.digitalocean.com/community/tutorials/nodejs-jwt-expressjs  
https://www.digitalocean.com/community/tutorials/nodejs-getting-started-morgan  

***
