
![Captura de pantalla 2021-08-03 141355](https://user-images.githubusercontent.com/82203957/128013560-f2125ef3-cfec-4d2f-b0d4-12ff4b639154.png)  

![](![Captura de pantalla 2021-08-03 141355](https://user-images.githubusercontent.com/82203957/128013560-f2125ef3-cfec-4d2f-b0d4-12ff4b639154.png))
***
### 3/8/2021 Martes.  
WordPress https://www.ciudadano2cero.com/crear-tienda-online-woocommerce/  

tutoriales git.  
En el libro hay temario.  

***
**Continuación con el vídeo de ayer**:  
Raquel Campuzano Godoy.  
herramientas populares en crear documentación.  

trabajando en una rama. hago "pull request".  
en cada rama es interesante poner nombres muy explícitos.  
en caso de conflictos nos pide editar y elegir cual queremos. Es mejor que cada uno edite archivos distintos.  
esto puede ocurrir al hacer los merge.  

recapitulación:  
crear repositorio, clonar el original en el equipo (git clone), creamos rama, crear archivos para trabajar, un push,  
creamos un "pull request" para provocar un error, lo hemos corregido desde GitHub.  

**lo importante es hacerlo muchas veces, equivocarse, y aprender**.  

***
### 2/8/2021 Lunes.  
continuar con tutorial GitHub.  
https://www.ciudadano2cero.com/crear-tienda-online-woocommerce/  
Como optimizar imágenes con WordPress, ciudadano 2.0: buscar en Google para saber más.  

***
git  
seguridad con la cabra y el lobo.  
practicamos la vulnerabilidades: inyección, el OWASP(la avispa) es un listado con las vulnerabilidades más comunes.  
desarrollo seguro, devops, dar los menos permisos necesarios, que la aplicación haga lo estrictamente necesario, para evitar ataques.  
programar es solucionar problemas.  

los formularios hay que securizarlos, a la hora de introducir datos.  
un mail no puede estar sin (@).  
si solo podemos introducir números, creamos input numérico.  
playholder: los ? que ponemos en ciertas instrucciones.  
verificar que los datos que introducimos están dentro de los límites que pedimos: no llevar 10 caracteres si el máximo es 9...  

ORM: convierte a un modelo de objetos.  
https://es.wikipedia.org/wiki/Asignaci%C3%B3n_objeto-relacional  
CVE:  
https://es.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures  
CVSS:  
https://en.wikipedia.org/wiki/Common_Vulnerability_Scoring_System  

***
javascript, node,  
hay mejoras.  
**npm**: gestor de paquetes de node. hay más: **yarn**  

***
BUENAS PRACTICAS EN LA PROGRAMACIÓN. (Raquel Campuzano Godoy)  

La documentación técnica:(manuales de uso).  

se explica lo que hay que hacer para usar el programa, no cómo funciona.  
la documentación no vende el producto, explica cómo usarlo, debemos usar las palabras clave. 
lo que va a conseguir,  
se debe documentar mientras se desarrolla. lo deben hacer todos los miembros del proyecto.  
La documentación técnica no es solo para el usuario, también para el equipo, los que se puedan unir en mitad del proyecto.  
Un producto bien documentado se vende mejor.  

¿Qué hace un escritor técnico?  
pensar como traducir de un modo sencillo las instrucciones.  

2. Tipo de documentación: por qué vamos a crear este contenido. Cuáles son los problemas a solucionar. qué necesitamos para satisfacer a la audiencia.  
no es lo mismo para alguien que usa el producto usa por primera vez.  
nivel de cocimiento requerido para usar esa documentación.  
se puede complementar con otros recursos: vídeos, 
guía de inicio rápido, luego manuales más avanzados, para solucionar problemas comunes.  
FAQ: Preguntas frecuentes.  
video tutoriales como ayuda a la documentación.  
si usamos software libre estar al corriente de fallos y actualizaciones.  

3. Experiencia de usuario. UX.  
la peor documentación es la que no existe o no podemos encontrar.  
se puede publicar en GitHub, es muy usado por desarrolladores.  
si lo hacemos en web:  
debe ser usable, accesible, consistente.  
**Miguitas de pan:** el recorrido que hemos ido haciendo: Principal/hombre/moda/…  

la web:  
cabecera con menú del sitio web de la compañía y buscador.  
categorías navegables.  
tipos de documentación por categorías.  
footer con enlaces.  

la escritura:  
difícil de encontrar o está en un lugar incorrecto.  
sin capturas de pantalla, o demasiadas.  
demasiada narrativa o solo vídeos.  
instrucciones no están separadas por pasos.  
títulos largos y poco descriptivos.  
desactualizada. mejor borrarla si ya no está al corriente.  

Documentación como código:  
sistema de control de versiones. (Git, GitHub).  
evitar pasos manuales,  

recomendaciones a la hora de escribir.  
**las 7 Ces**:  
Clara, Concreta, Concisa, Cohesiva, Consistente, Completa, Coherente.  

Facilitar contexto a las  instrucciones,  
Escribir instrucciones cortas,  
Separar ideas en bloques o párrafos,  
Introducir las acciones en pasos (máximo 8 pasos por bloque),  
**Usar infinitivo y voz activa**,  
Usar la actitud del "tu". Apelar al lector.   

Usar la estructura en paralelo.  Usar la misma sintaxis.
Escribir títulos cortos que describan una acción.  
introducir listados y/o tablas.  
usar vídeos, capturas de pantalla, ejemplos de código.  
Usar links a otros procesos que sirvan de ayuda.  
Usar negritas, espacios en blanco y notas.  

Saber si nos está siendo útil lo que hacemos:  
suele ser caro, tenemos algunas herramientas: Google Analytics, hotjar(de pago),  
ver: tasa de rebote, tiempo en página, encuestas, NPS, CTR, Soporte, Atención al cliente.  

para establecer la eficiencia:
Satisfacción de los usuarios,  
Usabilidad y ayuda,  
Calidad de la documentación.  

KPI: indicadores clave de rendimiento.  

MÉTRICAS EN GOOGLE ANALYTICS(PARA FAQs)  
Tiempo en página: bueno si es de menor de 2minutos.  
Tasa de rebote: bueno si menor del 40%.  
Salidas: ha resuelto el problema. bueno si mayor del 50%.  

MEJORAR LA UX DE TU DOCUMENTACIÓN.  
Revisa los casos de soporte.  
Crea nueva doc, mejora la existente, borra la desactualizada.  
Test A/B  
Mide resultados.  

***
Raquel Campuzano Godoy.  
herramientas populares en crear documentación.  

Sistema de control de versiones,  Cadena de revisiones,  Publicación automática.  

Sistema de control de versiones: Git,  
Lenguaje de Marcas: Markdown,  
Alojar proyectos:  GitHub.  

Lenguaje adecuado: -Dónde se va a publicar el contenido: web. -Necesidad de dar formato al texto. -Codificar ese formato para dar consistencia.  
El más usado: HTML, XML en decadencia, para texto web, Markdown: no usa etiquetas, es una herramienta que convierte en html.  

markdown y GitHub utilizan el mismo lenguaje.  
evitamos cerrar etiquetas.  

GIT Y GITHUB.  
Para trabajar en el mismo contenido muchas personas al mismo tiempo.  
pull request: Muy bueno GitHub, contribuciones a tu proyecto, feedback de usuarios, conversaciones sobre tu proyecto.  

conceptos básicos.  
**repositorio**: es como una carpeta en la que se encuentran archivados los ficheros de tu proyecto: código, documentación o ejemplos.  
Pueden ser Público o Privado (solo nosotros o a quienes se les permita).  

Archivo README:  
Nombre del proyecto, descripción/créditos, tabla de contenidos, uso del proyecto, contribución, licencia. 

RAMA:  
Son como las copias del proyecto.
la rama master contiene el original.  
rama remota: copia del proyecto original en la que trabajamos paralelamente.   (git clone).  
el clone es una copia instantánea.
fork: copia del proyecto original creada en tu perfil de GitHub.  
commit: vamos guardando los cambios, hacerlo antes de cerrar.  
push: enpujar los cambios hacia la rama master.  
pull request solicitar la integración de tus cambios.  
merge: fusión de todo el proyecto.  
pull: obtener los cambios que hay en el GitHub hacia nosotros.  

_Publicar en GitHub_:  
repositorio GitHub: Crea carpetas, un README y archivos.  
Wiki GitHub.  
GitHub Pages. aloja el repositorio en una web.  

CREA UN REPOSITORIO: 
Lo hace con Linux y comandos.  

***
### 30/7/2021 Viernes.  
Entramos en virtual box, accedemos a Kali, abrimos navegador y ponemos la siguiente dirección para entrar en portainer.io  
http://localhost:9000/#!/auth  

para entrar en WordPress abrimos otra pestaña y ponemos:  
localhost:8001/wp-login.php   

para ver la página como esta quedando: http://localhost:8001/  

***
tutorial de wordpress con vídeos:  
https://www.ciudadano2cero.com/crear-tienda-online-woocommerce/  

***
### 29/7/2021 Jueves.  
angular, react, veu, Python, sql, ¿hacer cursos?  

**LTS**: **L**ong **T**ime **S**upport. en microsoft son los que van a seguir teniendo soporte en los siguientes años.  

***
prestashop.  
wordpress.  

***
### 28/7/2021 Miércoles.  
entramos en virtualbox  
entramos en kali linux.  
en el navegador abriremos portainer.io (puertos 9000)
en containers activamos lo que queremos para buscar en el navegador (puerto 8080 con extensión).  

luego tutorial:  
https://www.arbexam.blog/webgoat-sql-injection-intro/  

***
instalar prestashop en docker.  

***
https://wiki.owasp.org/images/5/5e/OWASP-Top-10-2017-es.pdf  
los 10 ataques más habituales en la red.
Es como en las casas dejar la puerta abierta. Lo ventanales.  
Poner muros, rejas en las ventanas. Esto es la comparación con una vivienda.  

Inyección: un select all en una base de datos.  
inyección sql. el más fácil. importante sanitizar, validar los datos, que sean correctos.  
filtrar datos, quitar espacios,  

pérdida de autenticación.  
ataques de bebedero, ataques donde todo el mundo coge recursos. Una página donde las empresas cogen recursos.  


***
### 27/7/2021 Martes.  
**Este tutorial puede caer en el examen**:  
https://docs.microsoft.com/es-es/visualstudio/docker/tutorials/docker-tutorial  
docker compouse:

para entrar en **Kali**:  
kali  
kali  

**Portainer**.io:  
admin  
contraseña  
contraseña  
contraseña  

**webGoat**:  
focyl1   
focyl1

instalar docker en kali.  
https://www.kali.org/docs/containers/installing-docker-on-kali/  
solo:Installing Docker on Kali Linux, el siguiente párrafo con (docker-ce) no.  

En la página: https://github.com/WebGoat/WebGoat Copiar e instalar: **docker run -p 127.0.0.1:8080:8080 -p 127.0.0.1:9090:9090 -e TZ=Europe/Madrid webgoat/goatandwolf**  
más abajo tiene para abrir los puertos.  
ojo: hacerlo dentro del docker, **no** en el navegador de windows.  

https://documentation.portainer.io/v2.0/deploy/ceinstalldocker/  

***
ERP (Enterprise Resource Planning)  
Sistema de planificación de recursos empresariales.  
sectores de un ERP:  
Automoción, Forja, laminación, estampaión, ingeniería, alimentación, química, construcción, servicios, acerías y fundición, energía.  

Tipos de ERP:  

***
### 26/7/2021 Lunes.  
seguir con el ejercicio de Microsoft.  
localhost:3000  
localhost:80  

***
Descargar/Instalar imagen ova: kali-linux-2021 virtual box.  
https://images.kali.org/virtual-images/kali-linux-2021.2-virtualbox-amd64.ova  

traen todo preparado,

***
### 23/7/2021 Viernes.  
Ejercicio de Microsoft, instalar y trabajar con Docker en Oracle Virtual Box.  
https://docs.microsoft.com/es-es/visualstudio/docker/tutorials/docker-tutorial  

***
### 22/7/2021 Jueves.  
Instalar visul studio code en ubuntu.  

***
Explicaciones del curso, como vendernos, como obtener el certificado y las ayudas al transporte.  

***
### 21/7/2021 Miércoles.  
**LAMP** (Linux, Apache, MySQL y PHP)  
**WAMP** (Windows, Apache, MySQL y PHP)  
**XAMPP** (X = Cualquier OS, Apache, MariaDB/MySQL, PHP y Perl)  
***
**uniqoders**.  
David Gómez. CTO.  
muchas horas programando, autodidacta, aprender de todo.  
coger el perfil que más te guste en programación, no se trata de aprender un lenguaje, sino **metodologías, los conceptos**.  
trucos: **codecademy**: para aprender. imitar otros programas, proyectos,  
trabajar las softskills, predisposición para aprender.  
no tener miedo a preguntar las dudas. así se aprende,  

hacer un piedra, papel, tijera en consola.  

apuesta mucho por javascript, de todas formas investigar y probar.  
vue más soportado por la comunidad.  

no está muy claro que está con más futuro, tal vez el backend.  
casi todo es apirest, hay mucho GRAPHQL, POSTMAN, HUGO ID.  

SHOPIFY,  

Metodologías ágiles, los OKR,  

contenedores: docker... : le gusta, aunque cuando da problemas, tela.  
gestionar los git. usan Gitrow,  


***
### 20/7/2021 Martes.  
Entrevista trabajo green projects,  
seguir con virtualBox.  

https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-18-04-1-es  
https://www.digitalocean.com/community/tutorials/como-instalar-docker-compose-en-ubuntu-18-04-es  

instalar docker.  
para poder copiar/pegar usamos el navegador que trae el virtualbox, sino a mi no me funcionaba.  

***
### 19/7/2021 Lunes.  
**Empezamos módulo III**.  

Instalar VirtualBox.  

Nos entrega libro del módulo:  IMPLANTACION DE APLICACIONES WEB EN ENTORNOS INTERNET, INTRANET Y EXTRANET.  
MF0493_3.  
***
### 16/7/2021 Viernes.  
Retrospectiva del examen.  
Tecnologías ágiles:  
dispuesto al cambio, el error es una forma de mejorar.  
***
OWASP  

***
### 15/7/2021 Jueves.  
Repasar para el examen:  
select * from..  
select dd, dd, gg **as** from where  

Repasar:  
DISTINCT, COUNT, AS, MAX, MIN, AVERAGE, JOIN.  

**Examen práctico módulo II**.  

Entrevista en Randstad para técnico de mantenimiento.  
***
### 14/7/2021 Miércoles.  
**Examen teórico módulo II** y repaso.  

**Herramienta recortes** de windows.  para recortar y guardar las capturas en directorio **public**.  

para practicar las sql:  
https://rua.ua.es/dspace/bitstream/10045/28358/2/fbdSQLejersolu.pdf  

***
### 13/7/2021 Martes.  
12 CRUD - Crear documentos en MongoDB]  
https://bluuweb.github.io/node/06-crud-mongo/#bodyparser  
https://www.youtube.com/watch?v=arvX_TitsCY&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=15  
npm run dev : desde el terminal.  

mañana examen teórico.  

***
### 12/7/2021 Lunes.  
11 Variables de Entorno - dotenv    
https://www.youtube.com/watch?v=jywsdGzwcyg&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=14    
https://github.com/bluuweb/curso-node-youtube/tree/03-mongodb  

para ejecutar: **npm run dev**.  

continuar con videos 11 Variables de entorno y 12 CRUD.  

***
shard: esquirla, una base de datos grande se divide en pedazos más pequeños.  
se duplica, si tengo a,b,c puedo almacenar ab, ac, bc,  

Bases nosql:  
Documentos: no tienen una estructura fija. (mongo)  
grafos: las redes sociales.  

***
### 9/7/2021 Viernes.  
ORM: Modelo Vista Controlador.  
Objetos, Modelizar, 
convertir una tabla en un objeto.  
crear instancias,  
**koa** es un framework for node.js, no lo veremos. estamos con express.  
algo asíncrono es importante para la web, poder seguir haciendo algo mientras se ejecuta, recibo las tareas a medida que se cumplen.  
**Babel** es un traductor de diferentes versiones para js.  
handlebars: motores de vista, nosotros usamos ejs.  
**flutter** de google se está poniendo de moda???  

***
curso de node.js 10 conexion mongodb  
https://www.youtube.com/watch?v=IpQSsb-1N1g&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=14  
https://bluuweb.github.io/node/05-db/#cluster  
https://github.com/bluuweb/curso-node-youtube/tree/03-mongodb  

Nos damos de alta en mongoDB.  

***
### 8/7/2021 Jueves.  
MVC.: Modelo Vista Controlador.  
ORM: Modelo de Relación Objeto.  
SWagger: Testeo.  

https://github.com/bjlanza/NodeJS_MySQL_API_Rest : Descargamos esta api en el ordenador y nos instala el siguiente directorio:  
NodeJS_MySQL_API_Rest: trabajaremos en este directorio, creado en web.   
hacemos npm install.  

En config están las configuraciones. Todo muy bien estructurado.  
**server.js**: bodyparser sale difuminado porque esta anticuado.  
linea 10: parámetros generales.  
linea 16: empieza el enrutado.  
linea 22: importa las rutas.  

***
### 7/7/2021 Miércoles.  
**Instalar**:  
Git. GitHub.  
Descargar e Instalar Git  
https://git-scm.com/download/win  

Descargar e Instalar GitHub Desktop  
https://desktop.github.com/  

***
Git: es el servicio,  
el servicio más popular es GitHub, lo compró Microsoft.  

Realizamos:  
commit y después push para subir los cambios al GitHub.  

Recomienda trabajar con el repositorio principal, las ramas con nombres significativos.  
si estamos haciendo una tarta:  
emilio/cobertura chocolate.  
antonio/base tarta.  
Así sabemos quién y en qué está trabajando cada uno.  

El pullrequest hacerlo desde una rama.(PRs).  
Tipos de pull:  
Squash: ramas muy grandes los junto en uno. Cuando eres el único autor y has hecho muchos cambios, solo mandas el final.  
Merge commit: reescribe toda la historia de la rama (evitarlo en la medida de lo posible.),  
resolviendo conflictos: normalmente si cada uno toca su rama no hay conflictos,  
pull requests: no hacerlo muy grande, para evitar modificación de muchos ficheros a la vez.  
tagging y releasing: etiquetar y entregar. Esencial en desarrollo ágil: entrega frecuente.  

***
### 6/7/2021 Martes.  
**Módulo Nuevo**.  

Tema 9 Arquitecturas distribuidas orientadas a servicios.  
Libro página 222. 232.9.3.2  


***
require: importar librerías.  
modelo entidad/relación es abstracto.  
página 148  y sucesivas son importantes.  
usar heidi para crear base de datos y tablas.  
Ejemplos: https://bbdd.dlsi.ua.es/FBDweb/SQLf/dar.php?sesion=T02&ver=Ver  
sql es un standar.  
claves. candidatas, foraneas, primaria....  
pagina 223 características, soap.  
ACID.  
soap usa xml, aunque puede usar json.  
swagger : forma de documentar las apis.  


***
### 5/7/2021 Lunes.  
Instalar : **AdvancedREST client**. Para hacer CRUD.  
En aplicaciones de google Chrome sale esta aplicación después de instalarla.  

Con esta instrucción borramos el A0050:  http://localhost:3000/articulos/A0050  


***
### 2/7/2021 Viernes.  
practicar visual studio code, base de datos y node.  
hacer distintas pruebas y versiones sacando fuera funciones.  

Para consultar una referencia en la base de datos: http://localhost:3000/articulos/A0003  

***
### 1/7/2021 Jueves.  
Falté a clase por los efectos secundarios de la vacua.(fiebre, dolores musculares..).  

***
### 30/6/2021 Miércoles.  
Segunda dosis de la vacuna moderna.  
Practicar node y mysql,  


***
### 29/6/2021 Martes.
Seguir usando node y sql desde visual studio.  
https://www.w3schools.com/nodejs/nodejs_mysql.asp  
focyl ---- focyl  
focyl2 ---- focyl  

***
RIESGOS LABORALES. (Ismael).  

"pantalla de visualización"  
un usuario es aquel que supera 4 horas diarias trabajando.  
trabajo efectivo no supera 2 horas diarias, 10 horas semanales.  

**Fatiga física**  
Cuello: tensión cervical, torticolis. Hombro. Codo. Antebrazo, muñeca, columna dorsal,  
Piernas,  

**Molestias oculares**,  
trastornos extra oculares(cefaleas, mareos).  

**fatiga mental**.  
Provoca trastornos neurovegetativos...
perturbaciones psíquicas,  
trastornos del sueño.  

**Medidas preventivas**.  
* Equipo de trabajo: 
* Pantalla: 
distancia entre 40 y 90cm,  
Enfrente, máximo en 120º,  
Regulable en altura e inclinación,  
Ajustar brillo y contraste  
caracteres en pantalla que se lean con facilidad, al menos 3mm  
imagen estable,  

* Mesa  
* Silla  
* Iluminación  

* Pausas:  
hacer pausas antes de sentir la fatiga.  
hacer las pausas fuera de la pantalla.  

* **Puntos básicos**:  
configurar el espacio de trabajo, ordenado, límpio  
orienta tu ordenador adecuadamente.  
contraste y brillo, color suave.  
distancia pantalla,  
postura adecuada en la silla.  
pausas periódicas,  
ejercicio físico, descanso y alimentación adecuados.  

***
(Jaime) Embudo de ventas.  

Mal servicio los clientes se van.  
Optimizar la página.  
Carga lenta.  
Dudas en la seguridad.  

Objetivos de Marketing:  
cuota de mercado  
clientes que os recomiendan.  
captación de clientes.  
fidelidad y recuperación de clientes.  
vinculación con clientes,  
rentabilidad y valor: áreas geográficas, clientes canales productos, canales intermediarios, productos diversificados.  
Ventas por: áreas geográficas  
Interactividad, vinculación emocional retroalimentación.  

Marketing: transmitir emociones,  

**Embudo de ventas**.
Actúa como un colador, muchos clientes se pierden por el camino.  
Conoce a tu cliente, podemos provocar su comportamiento.  
conocimiento, reflexión, decisión, acción.  

Venta cruzada: los clientes nos piden algo y nosotros les ofrecemos más productos.  

En el embudo debemos evitar perder clientes por el camino.  
Hay que traer tráfico a la red.  

Visitantes: página atractiva, segura y de confianza, tiempo de carga rápida,  

buscar que compren,  
Fiabilidad: testimonios de otros clientes,  
facilidad en la respuesta,  
detonante, seguridad, servicio de contacto.  

Sencillez: precios claros y transparentes, almacenamiento de tarjetas, páginas responsive,
no obligatorio registrarse, conocer horas de visitas, importe de compras, tipo de devoluciones, motivos.  

Conclusiones: saber qué les motiva, evitar que se vayan antes de comprar.  


***
### 28/6/2021 Lunes.  
https://www.w3resource.com/mysql-exercises/subquery-exercises/index.php  

Empezar a usar node y sql desde visual studio.  
https://www.w3schools.com/nodejs/nodejs_mysql.asp  

***

npm install mysql  : instalado desde el terminal de visual studio.  

***
### 23/6/2021 Miércoles.  
Practicar ejercicios con Heidi y phpMyadm.  
https://www.w3resource.com/mysql-exercises/basic-simple-exercises/index.php#PracticeOnline  

***
wordpress  
**Jetpack**: nos avisa si estamos recibiendo un ataque, se ha caído la página.., pero no nos defiende.  
phpMyAdmin.  

***

**Prestashop**: instalar.  
hemos tenido que hacer modificaciones y cargar una versión más antigua.  

https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.1.32/xampp-portable-windows-x64-7.1.32-2-VC14.zip/download  
de el portable de esta página hemos copiado directorios (php, apache) al xampp que teníamos. los otros los hemos renombrado.  
editar php.ini y activar archivo (línea 898): extension=php_intl.dll  
ejecutar xampp instalado.  

***
### 22/6/2021 Martes.  
https://www.w3resource.com/mysql-exercises/basic-simple-exercises/index.php#PracticeOnline  
Ejemplo Base de Datos HR(recursos humanos): https://paiza.io/projects/0TBtM7gnk2k-6DbWG9Yoiw  

Instalar en visual studio code: SQLTools MySQL/MariaDB Driver  

Matías nos dio clase de instalar y manejar wordpress.  
Instalar: wordpress, prestashop. 
descargar instalar wordpress  
cpanel: crear subdominio:  
plugins: hacer galerías, crear botoneras, etc.  
Joast Seo: para posicionar la página, nos dice cosas que hacemos bien...  
Jetpack: control de estadísticas.  

descomprimir wordpress en : C:\xampp\htdocs\dashboard  

***
### 21/6/2021 Lunes.  
lint: revisores de código, a medida que vamos escribiendo.  
BroadcastChannel: uno difundiendo a varios. (la tv, difunde a muchos, en redes: mandamos un mensaje a todos.)  

Practicar sql con heidi y phpmyadm.  

Rellenar test de calidad: RG-055-CONTROL DE CALIDAD INTERMEDIODELC CURSO.  

https://www.w3resource.com/mysql-exercises/basic-simple-exercises/index.php#PracticeOnline  

***
### 18/6/2021 Viernes.  
descargar XAMPP  
phpMyAdmin: popular para bases de datos.  
heidi: bastante práctico.  


***
### 17/6/2021 Jueves.  
Jaime, Ismael : También han venido a hacer prácticas.  

consultas:  
https://gestionbasesdatos.readthedocs.io/es/latest/index.html  
https://www.w3schools.com/sql/sql_join.asp  

***
### 16/6/2021 Miércoles.  
Matías: ha venido a hacer prácticas.  
mafer: deja el curso para trabajar en una residencia.  

página 164: Unidad 6. Sistemas de gestión de bases de datos. _leido tema entero_.  

***
### 15/6/2021 Martes.  
https://gestionbasesdatos.readthedocs.io/es/latest/Tema2/Teoria.html#diseno-de-bd  
2.6. NORMALIZACIÓN  
***
https://materials.campus.uoc.edu/daisy/Materials/PID_00267039/html5/PID_00267039.html#w31aac17c23  
3.2.El proceso de normalización  
3.2.6.Conclusiones sobre dependencias funcionales en las formas normales  
***
Gestión de Bases de Datos, 3.1. INTRODUCCIÓN  
https://gestionbasesdatos.readthedocs.io/es/latest/Tema3/Teoria.html  

**BLOB (Binary Large OBject)**
Utilizado para guardar datos binarios de hasta 128 TB de tamaño. Se utilizan para almacenar datos binarios, típicamente imágenes, vídeos, documentos con formato como PDF o similares.  
***

libro  
página 152 Normalización  
página 153 5.5 Construcción del modelo lógico de datos. _Leer hasta final del tema_.  
página 164 Sistemas de gestión de bases de datos. _leer tema entero_.  

***

https://www.w3schools.com/sql/sql_join.asp  
**join : entender bien**. y join en temas sucesivos.   

***
### 14/6/2021 Lunes.  
https://josejuansanchez.org/bd/unidad-02-er/index.html  

con drawio hay diseños (ejercicios).  
> proveedores.drawio  
> proveedores-1.drawio  
> transportes.drawio  
> editorial.drawio  

***
https://gestionbasesdatos.readthedocs.io/es/latest/Tema1/index.html  

https://gestionbasesdatos.readthedocs.io/es/latest/Tema2/Teoria.html#modelo-relacional  
2.5. MODELO RELACIONAL  

***

libro pagina 152 y adelante.  

***
### 11/6/2021 Viernes.  
https://www.w3schools.com/sql/default.asp  

***

https://issuu.com/unioneditorialformacion.es/docs/uf1845-issuu  
página 14.  
**implícito**: se da por supuesto.  
**explícito**: además se dice.  
funcional: lo que tiene que hacer el programa.  
no funcional: dónde lo va a hacer.  
Modelo conceptual.  
pág. 30: cardinalidad. Tipos de clave.  


***

libro de clase:  
pág. 137: programación de transacciones. ACID.  
pág. 144: Modelos de datos, y páginas sucesivas.  
pág. 150: relaciones, tipos, subtipos. Cardinalidad.  

***
**Diseñar base datos para ajedrez**.  
Consultar wiki de ifc0210.  


***
### 10/6/2021 Jueves.  

EMPEZAMOS CON SQL.  

leyendo y haciendo el Yourself.  
https://www.w3schools.com/sql/default.asp  

https://issuu.com/unioneditorialformacion.es/docs/uf1845-issuu  

libro: capítulo 5 en adelante.  

***

**Explicados estos temarios** de la UOC:  

Fundamentos de bases de datos  
https://materials.campus.uoc.edu/daisy/Materials/PID_00255959/html5/PID_00255959.html  

Diseño conceptual de bases de datos  
https://materials.campus.uoc.edu/daisy/Materials/PID_00255964/html5/PID_00255964.html  
1.2.Los atributos  

Diseño lógico de bases de datos. Transformación a relacional a partir del modelo ER  
https://materials.campus.uoc.edu/daisy/Materials/PID_00267039/html5/PID_00267039.html  
Importante: superclave, clave foránea, 

***
https://www.google.com/search?q=piramide+de+conocimiento&tbm=isch&source=iu&ictx=1&fir=9cBjpp82lnSeJM%252Cn7XzmvjjmdoMFM%252C%252Fm%252F07lgm3&vet=1&usg=AI4_-kRz_Vyu0rLFJEPL8q-W3rw4JQpQRw&sa=X&ved=2ahUKEwiu4seOxYzxAhUuz4UKHauVALkQ_B16BAgeEAE#imgrc=9cBjpp82lnSeJM  
Datos/información/Conocimiento/Sabiduría.  


***
### 9/6/2021 Miércoles.  

https://bluuweb.github.io/node/03-vistas/#motores-de-plantilla  
https://www.youtube.com/watch?v=VmH4tPbbDsM&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=6  

***

https://bluuweb.github.io/node/04-router/#rutas  
https://www.youtube.com/watch?v=bab8b2Ix4K0&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=11  
Consultar el github para **descargar código**: https://github.com/bluuweb/curso-node-youtube/tree/02-router  


***
**express** soporta plantillas, ejs, nos viene bien porque usa el html como lo conocemos.  

**ejs snippets**: pequeños fragmentos de código, instalado en visual studio code.  


***
### 8/6/2021 Martes.  
MEVN  
MEAN  

CDN: Content Delivery Network  

#EJS y Express: https://bluuweb.github.io/node/03-vistas/#include  
https://www.youtube.com/watch?v=mG4U9t5nWG8&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=2  
Continuar con video navbar.  
video 9. rutas.  

***
https://tailwindcss.com/  
bootstrap: Descargar.  consultar ejemplos.   

instalar EJS Language Support.  

***

### 7/6/2021 Lunes.  
Creación de una API web con **Node.js** y **Express** (Estudiar la teoría).  
https://docs.microsoft.com/es-es/learn/modules/build-web-api-nodejs-express/  

el fichero app.js, crea un servidor,  
get: obtener datos.  
post: añadir, enviar datos al servidor.  
put: hace el update, poner los nuevos datos, modificar.  

***

Vistas  
https://bluuweb.github.io/node/03-vistas/  
https://www.youtube.com/watch?v=1cHUZQFb4bo&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=7  

SPA: páginas de una sola pagina.  (el gmail), 


***

### 4/6/2021 Viernes.  
tema 3 del curso microsoft: **debugear**. muy complicado.  
si intersante la parte que usa visual studio en ese tema. https://docs.microsoft.com/es-es/learn/modules/debug-nodejs/6-use-vs-code-debugger  

Ejercicio clase: Cómo crear un servidor web en Node.js con el módulo HTTP  
https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module-es  

***

### 3/6/2021 Jueves.  
ver vídeos de este curso Node:  
https://www.youtube.com/watch?v=mG4U9t5nWG8&list=PLPl81lqbj-4IEnmCXEJeEXPepr8gWtsl6&index=2  

practicar:  
https://docs.microsoft.com/es-es/learn/modules/create-nodejs-project-dependencies/3-exercise-package-json  

***

### 2/6/2021 Miércoles.  
primera vacuna.  

ejercicio video y teoría: https://bluuweb.github.io/node/01-fundamentos/#%C2%BFque-es-node-js  

***

### 1/6/2021 Martes.  
hay una nueva tanda de lenguajes orientados a internet, seguridad, conexiones,: ballerina,

concurrencia: peticiones a la misma vez, tenemos miles de peticiones para gestionar a la vez.
procesado de streams: flujo de bits, cuando abrimos un fichero hay un flujo de datos.  
el streaming de YouTube  o ver en streaming, viene de esto.  
_gRPC_: enviar mensajes entre programas,  
_Asíncrono_: no sincronizado, por ejemplo el correo electrónico, (WhatsApp es síncrono).  
_paralelo_: puedo hacer varias cosas a la vez.  

***

**TypeScript**  

**espacios de nombres**: https://es.wikipedia.org/wiki/Espacio_de_nombres  
**clases abstractas**: no puedes instanciar, son muy generales. (la clase animal).  

***
**ildefe**, _montar tu negocio por internet (monta tu negocio en 5 minutos)_.  

comprar los dominios: en joker.com  
si queremos montar un dominio, antes de nada comprarlo para que no nos lo quiten.  
interesante saber manejar el **cpanel**.  

***

instalar node y typescript.  

***

### 31/5/2021 Lunes.  
**UOC**, repasar tipos de **pruebas**:  
pruebas unitarias, de caja negra, manuales.  
de integración, de sistema, de aceptación (cumple los requisitos que han pedido),  
buen mantenimiento del código, que se pueda modificar fácilmente.  

desarrollo ágil.  

repasar clases y herencias de Borja.  

***
orientación a objetos.:  
https://materials.campus.uoc.edu/daisy/Materials/PID_00275616/html5/PID_00275616.html  

***
tambien en página 53 libro.  
visibilidad de atributos y metodos. : **publica, privada, protegida, de paquete**,  

**Linter**: sirve para mejorar nuestro código, cuando escribimos código la rayita roja que nos sale debajo si está mal escrito el código.  

***

### 28/5/2021 Viernes.  
npm: gestor de paquetes de node.  
typescript.  

continuar pág 174.  
https://issuu.com/unioneditorialformacion.es/docs/uf1844-issuu  

libro de clase capítulos: 3, 4.  

**consultar diario de Borja.**  

***

IMPORTANTE, repasar **clases** en: https://www.w3schools.com/js/js_class_intro.asp  

Herencia en JavaScript: https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/Inheritance  
lo importante empieza desde **ECMAScript 2015 Classes**, lo primero del principio es un poco como se hacía antes.  

https://fullstackseries.com/es6-clases-y-herencias/  

***

typescript, superset de javascript.  
nodejs para el lado del servidor.  

Lenguajes de guion, son mas lenguajes de hacer cosas no de programar.  
laravel = framework  

***

estamos con objetos.  
datos : propiedades.  
asociaciones.  
métodos.  
las propiedades pueden ser de instancia y de clase.  
generamos las clases más o menos generales, o especialización.  
con abeja, hacia arriba tendría insecto, hacia abajo podría especializar diciendo : abeja europea,  
hacia arriba **superclase**, hacia abajo **subclase**, se puede heredar de otras clases pero no es muy común.  
polimorfismo: todos hacen algo, pero de distinta forma, por ejemplo pollo pia, pájaro canta, gallo...  
sobrecarga: la cantidad de cosas que se pueden hacer con unos parámetros.
el interface (implementación) es con lo que interactuamos, un coche lo conducimos, pero puede ser de gasolina, diésel, gas, eléctrico … nos da igual.  
abstracción: cuando giro el volante no me preocupo de girar las ruedas, y los engranajes.  
al trabajar con objetos, trabajamos con clases.  

***

### 27/5/2021 Jueves.  
https://issuu.com/unioneditorialformacion.es/docs/uf1844-issuu   
vamos por pagina 66 ya.  
pág. 22, en V, ese sistema le parece bueno.  
dos v importantes validar, verificar.  
pág. 28, requisitos de producto y de proceso,
proceso: en esta película no se daño ningún animal.....
funcional lo hace el programa, tengo una base de datos, el correo, 
no funcional: multi idioma, que cumpla ciertos requisitos.  
pág. 30: requisitos, quiero dos baños, igual es mejor uno por planta.  
paradigma de programación, programación orientada a objetos. 
las decisiones se toman lo mas tarde posible para tener la máxima información,  
técnicas de modelado. pág. 34.  
vertical: le meto más memoria ram, horizontal: meto máquinas para ayudar.  
pág. 46: UML.  
pág. 60: saber testear.  
pág. 62,63,64.. **IMPORTANTE**. Manuales, automáticas.....  
pág. 72. más pruebas.  
pág. 96..98.. **proyecto** : Tiene principio y fin. Está definido, cuantitativo,  
pág. 102. orientación a objetos.  
pág. 106. objetos, solemos compararlo con un coche, el motor transmisión, la electrónica.. hay abstracción.  
para hacer objeto partimos de las clases.  
pág.. 110. nos habla de java porque antes JavaScript no estaba orientado a objetos, pero ahora sería JavaScript. los ejemplos pueden
ser válidos, la clase persona.  
pág. 116. **excepciones**, aquí quedaron ayer. try and catch en java.  
pág. 130. 144, 154, 155,  
pág. 162, arquitectura web.  

***

https://www.w3schools.com/js/js_errors.asp  
https://es.javascript.info/try-catch  

https://materials.campus.uoc.edu/daisy/Materials/PID_00275616/html5/PID_00275616.html  
UML: Lenguaje de modelado.  
2.1.Clasificación  
2.2.Abstracción  
2.3.2.Asociaciones  
2.3.3.Operaciones  
3.Ocultación de información y encapsulamiento  
3.2.Encapsulamiento  
4.Herencia y polimorfismo  
4.1.1.Generalización y especialización  
4.2.Polimorfismo  
4.2.2.Asociaciones polimórficas  

https://es.wikipedia.org/wiki/Duck_typing  
**CIA** :https://es.wikipedia.org/wiki/Seguridad_de_la_informaci%C3%B3n  
NOS ENTREGARON LIBRO DEL MODULO II.  

***

### 26/5/2021 Miércoles.  

***

### 25/5/2021 Martes.  

***

### 24/5/2021 Lunes.  

***

### 21/5/2021 Viernes  
https://issuu.com/unioneditorialformacion.es/docs/uf1844-issuu   

***

### 20/5/2021 Jueves.  
Comenzamos nuevo módulo.: Desarrollo de aplicaciones web en entorno servidor.  
Empezar a leer:  
SQL: https://www.w3schools.com/sql/default.asp  
Desarrollo de aplicaciones web en entorno servidor:
https://issuu.com/unioneditorialformacion.es/docs/uf1844-issuu  
Ayer la clase de al lado, la de inglés, dio positivo una chica, han aislado a dos, han suspendido el curso 15 dias.  

***

### 19/5/2021 Miércoles.  

Examen teórico/práctico del Módulo: HTML, CSS, JavaScript.  

***

### 18/5/2021 Martes  
pag 190 temas 10,11 del libro que nos dieron, accesibilidad  
accesible para que la puedan ver todas las personas.  
la www es global no podemos dejar fuera a personas discapacitadas.  
no hay un usuario típico, al diseñar debemos pensar en todos los usuarios, personas con y sin experiencia.  
valorar la accesibilidad web.
pag 193  
discapacidades visuales , auditivas conginitvas...  
accesibilidad a la web es muy importante.  

***

### 17/5/2021 Lunes  
packt: hay libro gratuito css para descargar.  

https://materials.campus.uoc.edu/daisy/Materials/PID_00280562/html5/PID_00280562.html#w31aab5b7  

antes pensaban que el uso eficiente del ordenador se conseguía con un arduo entrenamiento. dilema de huderback?  

la mayoría de las funciones deben ser aprendidas rápidamente, luego la profesionalidad ya se tarda más. sería los menus mas profundos. se dice
que el 80% se aprende rápido, luego el 20% se tarda mucho más.  

cada herramienta tiene su contexto. el tenedor es para pinchar, pero no se usa para comer sopa. es el usuario quién hace uso correcto de él.  
lo mismo puede pasar con un móvil usado con guantes y no funciona tactil si llevamos guantes.... no se ve la pantalla si estamos baja mucho sol o 
mucha claridad...  

2.Contextualización, perspectivas y dimensiones de la usabilidad  
un producto no siempre tiene que ser fácil, debe ser usable. por ejemplo pilotar un avión se necesita mucha formación.  

2.1.Contextualizando desde la complejidad de los sistemas  

no debemos aumentar la complejidad de un producto si no es necesario. si tenemos un cuchillo para pelar no necesitamos un elemento más complejo.  
la máquina de Goldberg: hacer un largo recorrido para obtener algo simple, (complicar las cosas).  
https://es.wikipedia.org/wiki/M%C3%A1quina_de_Rube_Goldberg  
Esto en programación sería el poner un exceso de funciones. llamar un exceso de funciones.  
HCI: interaccion con el ser humano. https://albertolacalle.es/hci.htm  

lo que nosotros como programadores pensamos que funciona, puede no estar tan claro para los usuarios, siempre hay sorpresas. 
los usuarios siempre van a buscar el camino más corto y fácil para ellos.  
evitar el exceso de funciones, opciones innecesarias.  
2.1.1.La paradoja de Bricklin o el caso Shiva  
una herramienta que solventa un problema no tiene que ser compleja.  
GTD: conseguir que las cosas sucedan.  

2.1.2.El terminal Bloomberg  
el terminal es viaja, aburrida, pero muy productiva, destinada a usuarios muy expertos.  
a los expertos les gusta tener muchas opciones, tener la sensación de control  
aunque tenga mucha información ellos son capaces de procesarlo.  
a veces mucha simplicidad no es más usable.  

2.1.3.Utilidad, usabilidad y aceptabilidad  
2.2.Perspectivas en usabilidad  
2.3.**Dimensiones en usabilidad**   
facilidad de aprendizaje, eficiencia, facilidad para ser recordado, eficacia, satisfacción  
3.Principios y objetivos de la usabilidad  
https://es.wikipedia.org/wiki/Principio_de_Pareto  

***

### 14/5/2021 Viernes.  
Comenzamos con **accesibilidad.** **usabilidad**  

**accesibilidad:** fácil acceso, tenemos 5 sentidos, distinguimos bien los colores, oímos bien, movemos el raton, pero hay gente que no distingue los colores o no puede usar la voz...  
como se quiere que todo el mundo pueda acceder hay que facilitarlo.  

**Usabilidad**: que sea fácil de usar, no necesario explicar mucho.  
las acciones estén juntas, botones cercanos etc.  

necesitamos saber que es importante y que no, no hacer un puzle.  
no siempre será simple, a veces se necesitará formación, por ejemplo pilotar un avión, pero es usable.  

https://developer.mozilla.org/es/docs/Web/Accessibility  

https://materials.campus.uoc.edu/daisy/Materials/PID_00280562/html5/PID_00280562.html  
1.El concepto de usabilidad  
1.2.Definición de usabilidad  
1.3.Estándares internacionales  
1.3.1.La calidad en el uso  

***

### --------- preparar para el examen. ------------------

cuando nació internet  
donde..  
HTML tiene hipervínculos lo diferencia de otros lenguajes . la (a) es típica de HTML. el enlazar con otras páginas.  
en el 95 se lanza Windows 95, cambio el mercado, hubo un boom.  

insertar elementos en selector. desplegable. https://github.com/DorianDesings/js2018/commit/15b70dbdaf3d1fbd141b7552c9fd15a990a3368a  
evento en 6 divs pintando de color al pulsar.. https://github.com/DorianDesings/js2018/commit/ebb02be43aedff10f707643b2e6fce17d766e8ad  
usar los colores rgb, hls....  
video los controls  

***

### --------------------------------------------------------  

### 13/5/2021 Jueves  
comparar números, usar (parseInt), prompt, el if, else if, else mayor, menor, igual.  
while  
usar GitHub de Dorian para buscar funciones o ayudas con lo que tiene hecho.  
repasar : fragment.  
https://github.com/DorianDesings/js2018/blob/d79de46300cf3e00a5b5c436acf149875b02eb37/Clase%2028/scripts.js  
estudiar las clasess..  

***

### 12/5/2021 Miércoles  
preparar currículo.  
validador html practicar.  validator.  
estado de los enlaces....  
tablegenerator.  
https://divtable.com/generator/ ... mejor para stylos.  
https://www.tablesgenerator.com/html_tables .. mejor para diseñar.  
en youtube  compartir sacamos enlaces para video.  
prompt  
en el github se puede buscar por ejemplo prompt y te sacaa todos los contenido que lo contienen. podemos sacar subrutinas.  
https://github.com/DorianDesings/js2018  para encontrar algunas rutinas hechas.  
repasar con Dorian en YouTube.  

repasar las tabla con todas las funciones. 
clases.  
 
***

### 11/5/2021 Martes.  
https://www.w3schools.com/js/tryit.asp?filename=tryjs_dom_htmlcollection_loop  
https://www.youtube.com/watch?v=_aMg42Zqxa8&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=25  
https://github.com/DorianDesings/js2018/commit/a01a639bc874fded90b257f866cbb0a812fc3e72  
css seudoclases y selectores css. buscar su video.  
https://github.com/DorianDesings/js2018/tree/master/Clase%2025  
https://developer.mozilla.org/es/docs/Web/API/Element/classList  

cambiar pulsador intro.  
logotipo google, color de fondo.  
repasar atajos teclas crear listas. sintaxis.  
objetos en javascript  

***

### 10/5/2021 Lunes.  
funciones flecha o lambda.  
**DOM:** https://www.w3schools.com/js/js_htmldom.asp  
**selectores:** https://www.w3schools.com/cssref/css_selectors.asp  
 ............ https://developer.mozilla.org/es/docs/Learn/CSS/Building_blocks/Selectors  
31 - Objetos nativos y timers - Curso básico de JavaScript 2019   
https://github.com/DorianDesings/js2018/commit/d514a3907e4dac7f23a2d6052d988f72db2543af  
https://www.youtube.com/watch?v=DxcnQD-fmOg&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=33  

linkedin: activar notificaciones,  
Magento, Pretashop, shopyd.  
Ajax, soar, rest.  
Angular es framework de javascript.  
react: librería.  

***

### 7/5/2021 Viernes.  
**tipo datos** en javascript.  
https://developer.mozilla.org/es/docs/Web/JavaScript/Data_structures  
https://github.com/leonardomso/33-js-concepts  
Symbol.... 
https://google.github.io/styleguide/jsguide.html  
Clase 28:  
https://www.youtube.com/watch?v=XydYN4ZQL9s&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=29  
clase 29:  
https://www.youtube.com/watch?v=ZgomZF_Eaao&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=30  
clase 30:  DOM - Insertar, clonar y borrar elementos - Curso básico de JavaScript 2019  
https://www.youtube.com/watch?v=NnRd-glMupU&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=31  
31 - Objetos nativos y timers - Curso básico de JavaScript 2019  
https://www.youtube.com/watch?v=DxcnQD-fmOg&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=32  
para repasar.  
https://www.w3schools.com/js/js_window.asp  

***

### 6/5/2021 Jueves.  
"conexion tierrina". en linkedin, trabajo como amigos. parecido boca a boca.  
scds de hp.  seguir en linkedin a trabajadores.  

https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Map  
https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax  
https://developer.mozilla.org/es/docs/Web/API/Document/querySelector  
https://developer.mozilla.org/es/docs/Web/API/Document/querySelectorAll  
clase 25..  atributos y clases.  
setAttribute.  
dom https://www.youtube.com/watch?v=OqfhPpJeJ-c    
https://github.com/DorianDesings/js2018  
https://www.youtube.com/watch?v=_aMg42Zqxa8  
clase 26 eventos.  
https://www.youtube.com/watch?v=Up67WpXIy70&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=27  
https://developer.mozilla.org/es/docs/Web/Events  
clase 27 eventos.

***

### 5/5/2021 Miércoles.  
https://developer.mozilla.org/es/docs/Web/JavaScript/Guide  
math.. estudiar.  
https://materials.campus.uoc.edu/daisy/Materials/PID_00220496/html5/PID_00220496.html#w31aab9b5b3  
dom https://www.youtube.com/watch?v=OqfhPpJeJ-c    
https://github.com/DorianDesings/js2018  
https://www.youtube.com/watch?v=_aMg42Zqxa8  
speed operator.  
https://www.w3schools.com/js/js_functions.asp  

***

### 4/5/2021 Martes.  
https://blog.enriqueoriol.com/wp-content/uploads/2016/05/Aprende-ES6-Javascript-moderno-Gu%C3%ADa-pr%C3%A1ctica.pdf  
https://www.youtube.com/watch?v=AvkyOrWkuQc  
https://medium.com/@manjuladube/understanding-deep-and-shallow-copy-in-javascript-13438bad941c  
https://www.w3schools.com/JS/js_object_constructors.asp  

***

### 3/5/2021 Lunes.  
https://materials.campus.uoc.edu/daisy/Materials/PID_00220498/html5/PID_00220498.html#w31aab7b5  
2.1.El modelo orientado a objetos  
2.1.3.Herencia  
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions  
https://www.youtube.com/watch?v=TAFKy1DWVuk  

***

### 30/4/2021 Viernes  
read, angular, vue.js,  
UOC... : 4.2.Funciones predefinidas  

***

### 29/4/2021 Jueves  
mi tienda de arte.... vende mucho por internet.  Víctor Juárez.. seguir en LinkedIn??  
Héctor rubio Fernández.  
hp scds.  Miguel Ángel Fernández Gómez.  

UOC... 3.6 operadores... Estudiar.  
3.6.5.Operadores de bits (no hace falta estudiar)  
3.7.Estructuras de control condicionales  
prestashop  

***

### 28/4/2021 Miércoles  
ciberseguridad.  

***

### 27/4/2021 Martes  
return  
let, const,  
hoisting videos youtube.  
JavaScript Functions  

***

### 26/4/2021 Lunes  
JavaScript Data Types  
JavaScript Operators  
push en freecodecamp.  
pop..  shift  

***

### 22/4/2021 Jueves  
javascript  
tablas, arrays... [0]  
.length - 1  
 multi-dimensional array.  
Manipulate Arrays With push()  
JavaScript Variables  let constantnn

***

### 21/4/2021 Miércoles  
JavaScript  
practicar javascript en freecodecamp.  

***

### 20/4/2021 Martes  
selectores css  
3 Unidades de medida y colores...  
HTML Media/video/audio..javascript dentro  en w3schools  
seguir haciendo... freecodecamp, html, css.

***

### 19/4/2021 Lunes  
formularios  
CSS  
consultar web: uniwebsidad para aprender CSS.  
flukeout.. programa para practicar selectores. buscar en google.  
seguir con ejercicios de freecodecamp...  

***

### 16/4/2021 Viernes  
trabajar con visual studio code. creando: página WEB.  
CSS Selectors
asterisco que  afecta a todo el documento  

***

### 15/4/2021  Jueves  
HTML Head    
HTML Classes  
HTML id  
CSS  

***

###  14/4/2021 Miércoles  
hacer ejercicios con todo lo que vamos dando.  

***

### 13/4/2021 Martes  
Estamos con Tablas y seguimos con Formularios  
Ya empieza a haber mucho con lo que trabajar.  

***
###  12/4/2021 Lunes  
Hemos dado un montón de etiquetas nuevas.  
hemos intentado hacer una página web, 

***

###  9/4/2021 Viernes.
Llevamos tres días de clase  
estamos con introducciones generales sobre todo lo que va ha ser el curso.  
Nos hemos dado de alta en GitHub.  
Comenzamos con etiquetas HTML, en w3shools.com  

***
