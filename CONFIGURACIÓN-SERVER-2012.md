## CONFIGURACIÓN DE ROLES Y CARACTERÍSTICAS

## ¿QUE SON LOS ROLES Y CARACTERÍSTICA?

### Roles
Un rol de servidor es un conjunto de programas de software que, una vez que se instalan y configuran correctamente, permiten a un equipo realizar una función específica para varios usuarios u otros equipos de una red. En términos generales, los roles comparten las siguientes características.

### Características
Las características son programas de software que, aunque no forman parte directamente de los roles, pueden complementar o aumentar su funcionalidad, o mejorar la funcionalidad del servidor, independientemente de los roles que estén instalados. Por ejemplo, la característica Clúster de conmutación por error aumenta la funcionalidad de otros roles, como Servicios de archivo y Servidor DHCP, ya que permite a estos roles unirse a clústeres de servidores para obtener una mayor redundancia y rendimiento. Cliente Telnet es otra característica que le permite comunicarse de forma remota con un servidor telnet a través de una conexión red, una funcionalidad que mejora las opciones de comunicación del servidor.

## EMPEZANDO CONFIGURACIÓN 

### En esta primer configuración lo que vamos hacer es configurar los roles y características para lo cual vamos a seguir los siguientes pasos:
### Lo que vamos hacer sera en la pantalla escogeremos la de agregar roles y características:

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/1.jpg?raw=true)

### Tenemos que  asegurarnos de que la computadora este conectada directamente al Internet.

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/2.jpg)

### Tenemos que configurar el protocolo de Internet version 4 de acuerdo a lo requerido y damos clic en "Aceptar".

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/4.jpg)

### Podemos observar las propiedades del sistema,observamos que el nombre de equipo es: WIN-9SLVFN223EP

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/5.jpg)



![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/6.jpg)

### Hacemos los cambios en el dominio o el nombre del equipo, nosotros elegimos dar clic en "Aceptar" sin hacer cambios y continuamos.

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/7.jpg)
### Iniciamos la configuración del servidor  dando doble clic en el paso numero 2 que dice "Agregar roles y características".

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/8.jpg)
### En la ventana emergente tenemos que verificar la cuenta del administrador, que estén correctas las configuraciones de red y que contemos con las actualizaciones correspondientes, cuando ya verificamos lo anterior damos clic en siguiente.
     


![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/9.jpg)
### Seleccionamos el tipo de instalación nosotros elegimos la opción que dice:"Instalación básica en características o en roles", continuamos.


![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/10.jpg)
### Selecionamos el servidor del grupo de servidores en este caso seleccionamos el que se  creo al inicio en propiedades del sistema llamado "DC1".

     
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/11.jpg)
### Se seleccionan todos los roles del servidor  continuamos.


![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/12.jpg)
### En esta ventana el asistente, para agregar  roles y características  nos pide que se instale lo siguiente:
### 1.-Herramientas de administración remota.
### 2.-Herramientas de administración de roles.
### 3.-Herramientas de AD DS y AD LDS.
### 4.-Herramientas de AD DS.
### una vez seleccionados podemos continuar.
 
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/13.jpg)
### En esta ventana de configuracion de AD CS  no cambiamos nada, continuamos dando clic en siguiente.
  

    
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/14.jpg)
### En esta ultima ventana de configuración de roles y características esperamos el proceso de la instalación tarda uno minutos.

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/15.jpg)
### Continuamos con la configuración de implementacion, seleccionamos la operación de implementacion: elegimos la primera opción y el dominio: DC1 que se creo anteriormente y continuamos.
   


![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/16.jpg)
### En esta especificamos las características del controlador de dominios cuando se ha especificado, agregamos una contraseña que nos permita la restauración de servicios de directorios(DSRM) y damos clic en siguiente.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/17.jpg)
### No hacemos cambios en esta ventana de la opciones de DNS damos clic en siguiente.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/18.jpg)
### En este paso  se especiffica el periodo de validacion que tendra el certificado generado, no hacemos cambios y contunuamos.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/19.jpg)
### En la comprobación  de requisitos previos nos arroja una alerta que dice que todos los componentes de requisitos previos se realizaron correctamente en caso de lo contrario se tendrá que volver a verificar  cuando ya se  a verificado podemos continuar.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/20.jpg)
### El  equipo se reiniciara automáticamente, para poder  guardar los cambios  previamente realizados.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/21.jpg)

### Cuando ya reinicio el equipo nos pide que iniciemos secion para ello  debemos agregar la contraseña de administrador.
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/22.jpg)

### Despues de ingresar las contraseña ya tendremos acceso a los roles y características 
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/23.jpg)

###  Posterior mente nos dirigimos al apartado de   IIS servidores  y le damos clic en  en DC1 y nos desplegara un menu  y le daremos clic en  Administradores de internet  information  services IIS
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/25.jpg)

###  Nos aparecerá   la siguiente pantalla y   donde nos preguntara  si deseamos utilizar la plataforma  y le damos en la opción  si  
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/26.jpg)

### Después seleccionamos  la opción de  seleccionar usuarios o grupos   llenamos todos los campos  y creamos el FTP
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/29.jpg)

###   nos aparecerá  la siguiente  imagen la cual   es de los archivos compartidos de FTP y nos dirá que la carpeta esta compartida ya que cambiamos los permisos y le damos en la opción de listo 
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/30.jpg)

###  Después nos dirigimos a la carpeta D/FTP y  estando en ella nos encontramos la carpeta prueba 
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/32.jpg)

###  Estando en la carpeta de prueba  la abrimos y  la vamos a  a compartir  con la otra maquina  y vamos a compartir   el documento que dice  hola y veremos que se compartio a la otra maquina con mucho éxito 
![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/34.jpg)

![](https://github.com/EnseAlarcon/TareasEnEquipo/blob/master/32.jpg)

