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


