### teórico.  
**node**: motor de v8 de google chrome. código abierto, asíncrono,(enviamos y podemos seguir haciendo otras cosas mientras tanto.)  
no es estático. está basado en javascript y del lado del servidor.  
se puede programar en distintos dispositivos no hace falta hacerlo en consola.  
multiplataforma.  

con node va npm que sirve para instalar paquetes, coge del package.json.  
para crear un servido sin express uso módulo http.  

plantillas usadas en node: ejs (pug, mustache, jade,jambree....)  
express: crear rutas, plantillas,  
bases de datos : sql(relacional), mongo(no relacional).  

npm: si ponemos - solo ponemos una letra, -- para poner nombre entero, npm i -v, npm i --version.  

**sql**.  
sentencias: select, delete, update,  
toma de requisitos.  
modelo conceptual,(E/R). 
pasamos al modelo relacional.  
diseño físico.  

reglas formales: son 6. para eliminar dependencias, inconsistencias (proceso normalizar.  
cuando no hay valor hay null(vacío)  
clave primaria son valores únicos.  

sistema relacional tiene tablas:  
filas y columnas: intensivo(exquema), extensivo(datos).  
filas: tuplas, registros  
columnas: campos o atributos.  
dominio: tipos de valores que puede coger.  

**mongo**.  
base de documentos  
vistas: representaciones temporales de los datos,  
join: left, right, inner, fullouter.  

**web distribuidas**.  
req: se pide  
res: se envía una respuesta.  
codigos.  
200: todo bien.  
400: mal.  

SOAP: aplicaciones orientadas a servicios.  

soap.  
se usa para compañías, es más empresarial.  

rest: servicios web ben estos ficheros.  

metodos http:  
get, post, put, delete,  

***
### practico.  
***
**Node js.** servidor  

servidor web normal:  nodejshttpmodule en node w3schools  
**en modulo2 repaso de borja hay lo importante para repasar.**  
https://www.w3schools.com/nodejs/nodejs_http.asp  

crear servidor web con express.  
configurar express. (Motor plantillas y estático).  

Enviar json con nuestros datos.  
crear página 404. (¿en bluuweb? debe estar)  

***
base de datos sql.  
tiene dos partes: creación y consulta  

**creación**:  
usuario  
crear base datos  
tablas.  
añadir registros.  

**consulta**:  
select todo de una tabla,  
select campos de una tabla. será con la tienda online.  
select where, order by, join,  

***
api rest.  
usar rutas  
adaptar plantilla.  

***

***


***
