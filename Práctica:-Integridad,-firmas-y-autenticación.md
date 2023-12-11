###1 Manda un documento y la firma electrónica del mismo a un compañero.
Verifica la firma que tu has recibido.
En primer lugar tenemos que crear la llave para poder cifrar los documentos con el comando 

gpg --full-generate-key

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/0292574b-f9a3-437b-952e-3c936f6147d7)

para firmar un documento usaremos el comando 

gpg --sign "documento para firmar"

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/ab8c45ce-6f0d-4340-a124-697413c5bdbb)

### 2 ¿Qué significa el mensaje que aparece en el momento de verificar la
firma?
Que la  clave no está validada por una entidad,no se puede asociar la firma al propietario 

###3 Vamos a crear un anillo de confianza entre los miembros de nuestra
clase, para ello.

Primero subiremos las claves a un servidor 

gpg --keyserver keyserver.ubuntu.com  --send-key BE90F79E3DB5715B250665E2A2E0EBB

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/de8ee349-ce82-4f45-8ab9-68846b797a1e)

para bajar las claves de nuestros compañeros usaremos el papel que nos entregan 

gpg --keyserver keyserver.ubuntu.com   --recv-key fingerprint 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/52f2846e-b10e-41a2-afcc-3190f815622b)

Para firmar la clave del compañero 

gpg --sign-key 614C94907828D89BA3367F3F292F51D6D72E6F97

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/d5c45985-b536-4ff6-8854-f9ddc5882e52)

podemos ver las lista de las claves firmadas

gpg --list-sign

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/84b65fd7-9567-41b0-8f13-5af4313d27be)

# Tarea 2: Correo seguro con evolution/thunderbird (2 puntos)

Descargamos el administrador de correo y configuramos  el correo 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/5f497a58-2abd-41c7-a1c7-4427d1ab2c96)
y en preferencias del editor  añadimos la firma 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/c37c37d1-517e-4f75-b831-ab38b8b0614f)

###Tarea 3: Integridad de ficheros

para validar el contenido de la imagen lo realizaremos mediante el comando 

sha512sum -c SHA512SUMS 2> /dev/null | grep netinst


Previamente nos hemos descargado la iso 

###2 Verifica que el contenido del hash que has utilizado no ha sido
manipulado, usando la firma digital que encontrarás en el repositorio. 

para importar las claves publicas de debian podemos usar el siguiente comando  

 gpg --keyserver keyring.debian.org --recv-keys 6294BE9B

verificamos la firma

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/e68190fb-d224-43d3-bcf7-19c7365c920b)

Comprobar que ambos ficheros son iguales 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/ca158b5a-4333-4855-8017-ea24b90d68cf)

#Tarea 4: Integridad y autenticidad (apt secure)
### 1. ¿Qué software utiliza apt secure para realizar la criptografía asimétrica?

GPG (GNU Privacy Guard) es un software de encriptación que se utiliza para cifrar y firmar documentos digitales, especialmente correos electrónicos. Emplea una combinación de criptografía simétrica y asimétrica para lograr velocidad y seguridad, respectivamente. Este programa sigue el estándar OpenPGP del IETF y está integrado en diversas aplicaciones como Secure-APT, Kmail, Evolution, Mozilla Thunderbird, entre otras. Su función principal es garantizar la privacidad y autenticidad de la información digital mediante técnicas criptográficas avanzadas.

### 2. ¿Para que sirve el comando apt-key? ¿Qué muestra el comando apt-key
list?
para gestionar la lista de claves que APT usa para autenticar paquetes. Los paquetes autenticados mediante estas claves se consideran de confianza. apt-key list → lista nuestras claves de confianza.

### 3. En que fichero se guarda el anillo de claves que guarda la
herramienta apt-key?
El anillo de claves se guarda en el archivo /etc/apt/trusted.gpg

### 4. ¿Qué contiene el archivo Release de un repositorio de paquetes?. ¿Y el
archivo Release.gpg?. Puedes ver estos archivos en el repositorio http://ftp.debian.org/debian/dists/Debian10.1/. Estos archivos se descargan cuando hacemos un apt update.
Debian contiene un archivo llamado Release, el cual se actualiza cada vez que cualquiera de los paquetes en el archivo cambian. Entre otras cosas, el fichero Release contiene algunos md5sums por cada paquete listado en él.

### 5. Explica el proceso por el cual el sistema nos asegura que los ficheros que
estamos descargando son legítimos.

Secure Apt siempre descarga los ficheros Release.gpg cuando está descargando los ficheros Release, y si no puede descargar el archivo Release.gpg, o si la firma está mal, lo advertirá, y nos dirá que el fichero Packages al cual apunta el fichero Release, y todos los paquetes enumerados dentro, son de una fuente sin autentificar, la seguridad del sistema entero depende de que haya un fichero Release.gpg, el cual firma un fichero Release, y de APT comprobando que esa firma use gpg.

# Tarea 5: Autentificación: ejemplo SSH

###1 Explica los pasos que se producen entre el cliente y el servidor para que
el protocolo cifre la información que se transmite? ¿Para qué se utiliza la
criptografía simétrica? ¿Y la asimétrica?

## Pasos Cliente-Servidor:

SSH opera por defecto en el puerto TCP 22, aunque este puede cambiarse según sea necesario. El servidor escucha en este puerto para conexiones entrantes. El proceso de conexión segura comienza con la iniciación del protocolo TCP por parte del cliente hacia el servidor. La conexión implica autenticación del cliente y, si tiene éxito, la apertura del entorno de shell correspondiente.

La conexión se inicia con la negociación de estándares de cifrado para asegurar las comunicaciones futuras. Posteriormente, el usuario debe autenticarse, verificando si la identidad mostrada por el servidor coincide con registros anteriores almacenados en un archivo de almacén de claves RSA. El cliente presenta las credenciales de usuario necesarias para autenticar la conexión. Si las credenciales coinciden, se concede acceso al usuario. Este proceso de dos etapas garantiza una conexión segura mediante la combinación de cifrado y autenticación.

## Criptografía simétrica:

La criptografía simétrica solo utiliza una clave para cifrar y descifrar el mensaje, que tiene que conocer el emisor y el receptor previamente y este es el punto débil del sistema, la comunicación de las claves entre ambos sujetos, ya que resulta más fácil interceptar una clave que se ha transmitido sin seguridad

##Criptografía asimétrica:

La criptografía asimétrica se basa en el uso de dos claves: la pública (que se podrá difundir sin ningún problema a todas las personas que necesiten mandarte algo cifrado) y la privada (que no debe de ser revelada nunca).

###2 Explica los dos métodos principales de autentificación: por contraseña y
utilizando un par de claves públicas y privadas

Por contraseña:
Utilizando una contraseña antes generada.

Utilizando claves:
Generando una clave pública y privada. La pública se comparte con la máquina a la que queremos acceder.

Para realizar procesos que necesiten usar ssh por ejemplo, para hacer un script que realice una copia de seguridad y pasar esa copia por ssh si lo tenemos con contraseña se para el proceso sin embargo si los dispositivos conocen su clave permiten al usuario estar autentificado 

###3 En el cliente para que sirve el contenido que se guarda en el fichero ~/.ssh/know_hosts?
Se guardan los host a los que el dispositivo se puede conectar por ssh sin necesidad de poner una contraseña

###4 ¿Qué significa este mensaje que aparece la primera vez que nos conectamos a un servidor?
Al escribir yes o aceptar la advertencia en la ventana emergente, se agregará entonces la clave a la lista hosts conocidos (archivo known_hosts).

###5 En ocasiones cuando estamos trabajando en el cloud, y reutilizamos una ip flotante nos aparece este mensaje:

Que la clave que teníamos guardada para conectarse al equipo remotamente ya no podemos usarla posiblemente el usuario la ha cambiado 

###6 ¿Qué guardamos y para qué sirve el fichero en el
servidor ~/.ssh/authorized_keys?

archivo Authorized_keys en SSH específica las claves SSH que se pueden usar para iniciar sesión en la cuenta de usuario para la que está configurado el archivo. Es un archivo de configuración muy importante, ya que configura el acceso permanente mediante claves SSH y necesita una gestión adecuada.

