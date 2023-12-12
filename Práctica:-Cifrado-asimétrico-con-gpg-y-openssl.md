# Cifrado asimétrico con gpg
## Tarea 1: Generación de claves
### 1. Genera un par de claves (pública y privada). ¿En que directorio se guarda
las claves de un usuario?

Generamos las claves usando el comando 
gpg --gen-key 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/0c74266e-32b1-484d-96bb-4872c248b403)

Las claves se almacenan dentro de un directorio oculto ".gnupg" que se crea en el directorio de trabajo 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/7f74a85c-4a79-402d-8512-8126fe93ea9e)

### 2. Lista las claves públicas que tienes en tu almacén de claves. Explica los
distintos datos que nos muestra. ¿Cómo deberías haber generado las
claves para indicar, por ejemplo, que tenga un 1 mes de validez?

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/b314ca9c-3d75-432f-a3bc-8c3515f0694a)

pub: Indica que es una clave pública.
2048R: Tamaño de bits de la clave y tipo de clave.
<ID_CLAVE>: Identificador único de la clave.
YYYY-MM-DD: Fecha de creación de la clave.
[vencimiento: YYYY-MM-DD]: Fecha de vencimiento de la clave (si está establecida).

Para especificar la caducidad en el momento de crearlas le añadimos el tiempo de duración

 gpg --gen-key --expire-date 1m

### 3. Lista las claves privadas de tu almacén de claves

gpg --list-secret-keys


![image](https://github.com/jberrod2109/seguridad2/assets/146191304/96855242-18ff-4bc1-99d3-d8009b3a3880)

##Tarea 2: Importar / exportar clave pública

##1. Exporta tu clave pública en formato ASCII y guardalo en un
archivo nombre_apellido.asc y envíalo al compañero con el que vas a
hacer esta práctica.

Usamos la opción export de gpg como previamente hemos listado las claves copiamos el id de la clave a exportar y lo añadimos al archivo deseado

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/d29f814c-8160-4dd3-bd43-c69e26855240)

##2. Importa las claves públicas recibidas de vuestro compañero.

para importar las claves usamos la opción import 

gpg --import jorgeMolina.asc

###3. Comprueba que las claves se han incluido correctamente en vuestro
keyring.

volvemos a listar y comprobamos que las claves de mi compañero aparecen en la lista 

##Tarea 3: Cifrado asimétrico con claves públicas

###1. Cifraremos un archivo cualquiera y lo remitiremos por email a uno de
nuestros compañeros que nos proporcionó su clave pública.

voy a usar uno de los ficheros firmados anteriormente 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/ba56fc94-9f52-4443-8781-3743bb3312cd)


###2. Nuestro compañero, a su vez, nos remitirá un archivo cifrado para que
nosotros lo descifremos.
###3. Tanto nosotros como nuestro compañero comprobaremos que hemos
podido descifrar los mensajes recibidos respectivamente.
lo hemos descifrado mediante

gpg -d nombre fichero y la clave 

###4. Por último, enviaremos el documento cifrado a alguien que no estaba en
la lista de destinatarios y comprobaremos que este usuario no podrá
descifrar este archivo.

Este compañero no ha sido capaz de descifrarlo no tiene la clave 

###5. Para terminar, indica los comandos necesarios para borrar las claves
públicas y privadas que posees.

Para borrar las claves públicas usaremos el comando gpg --delete-key  ID y 
para borrar las claves privadas --delete-secret-key 


##Exportar clave a un servidor público de claves PGP 
###1. Genera la clave de revocación de tu clave pública para utilizarla en caso
de que haya problemas.

pada generar una clave de revocación  lo hacemos enviando al servidor la clave 

pg --keyserver pgp.rediris.es  --send-keys BE90F79E3DB5715B250665E2A2E0EBBEBF6DD95C 


###2. Exporta tu clave pública al servidor pgp.rediris.es

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/67049d7e-b659-41eb-8a1e-3cfbbb80c9e7)

###3. Borra la clave pública de alguno de tus compañeros de clase e impórtala
ahora del servidor público de rediris.

para borrar la clave de uno de mis compañeros 

gpg --delete-key ID_CLAVE
![image](https://github.com/jberrod2109/seguridad2/assets/146191304/4334ac59-2d2a-4a47-8498-cc50044bb4d0)

Para importarla  de nuevo al sistema 

gpg --import-options import-show --import pgp.rediris.es  --recv-keys E90F79E3DB5715B250665E2A2E0EBBEBF6DD95C

##Tarea 5: Cifrado asimétrico con openssl 

1. Genera un par de claves (pública y privada).

Para generar las claves privadas y publicas con openssh las generamos con ssh-keygen -t rsa -b 2048

y podemos ver esas claves
    -privada ~/.ssh/id_rsa
    -pública ~/.ssh/id_rsa.pub

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/0873a888-01d4-4e02-88b5-f729bb495df3)

2. Envía tu clave pública a un compañero.


![image](https://github.com/jberrod2109/seguridad2/assets/146191304/b0a5f623-4683-4227-8695-d41058ccdbb2)



3. Utilizando la clave pública cifra un fichero de texto y envíalo a tu
compañero.

sudo openssl rsautl -encrypt -inkey  ~/.ssh/id_rsa.pub
  -pubin -in bus.pdf-out bus.ssh

4. Tu compañero te ha mandado un fichero cifrado, muestra el proceso
para el descifrado

openssl rsautl -decrypt -inkey /home/jose/.ssh/id_rsa.pub  -in bus.ssh -out bus.pdf

