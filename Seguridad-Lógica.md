# Seguridad Lógica
## Actividad 1.- Búsqueda de Información
## Actividad 2.- Configuración de Contraseñas Seguras en Windows y Linux
### Windows
Para poder cambiar la política de contraseñas tenemos que acceder al administrador del servidor al apartado de herramientas y nos dirigimos a políticas de seguridad local
Administrador del servidor  Herramientas  Directivas de seguridad local  Directivas de cuenta  Directivas de contraseña

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/4c27933d-4b19-4b58-9864-2b8e19b0035a)

### Linux
Para cambiar la política de contraseñas en el servidor Linux
Tenemos que instalar el servicio libpam-pwquality, una vez tenemos instalado el servicio tenemos que editar el fichero de configuración /etc/security/pwquality.conf
Para cambiar las políticas los Parámetros más relevantes que podemos cambiar son 
Minlen  Longitud mínima de la contraseña
MinClass  Numero mínimo de caracteres diferentes que tiene que tener la contraseña 
Tenemos que añadir estos archivos al servicio pam para poder incluirlas en el sistema

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/f9a42d45-83cf-4100-bc93-0eb005f2b412)

Y cambiar el fichero que utiliza para las políticas de contraseña 
Cambiar la línea password requisite pam_unix.so    a   password requisite pam_pwquality.so

Permitir intentos de inicio de sesión 
password requisite pam_pwquality.so retry=3 (Permitir 3 intentos al usuario)
Para aplicar esos cambios tenemos que reiniciar el servicio mediante el comando 
sudo service pam restart

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/cd8760c2-76a7-47ac-a226-c1bd3087e08e)

## Actividad 3 Ataques contra contraseñas en Sistemas Windows 
## Actividad 4- Ataques contra contraseñas en Sistemas Windows
## Actividad 5.- Ataques contra contraseñas en Sistemas Linux
En primer lugar unificaremos los ficheros donde se almacenan de forma segura las  contraseñas en un archivo que llamaremos contrase.out

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/8de1856d-8ad3-45b0-a5c1-fa36bfe140ff)

Accedemos a la ruta de la carpeta que acabamos de crear y usamos el comando 

jonh --format=crypt ./contrase.out

nos dice el nombre de usuario y la contraseña 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/4fcd3b64-00c6-4af9-a88c-9d1294bff07d)

Añadimos el parámetro show para poder ver las contraseñas que hemos descifrado 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/859ec72d-4ee3-44dc-aa71-74251bb36a19)

## Actividad 6.-Configurar congeladores
### RollBackRx Pro
Para usar esta aplicación tenemos que descargar la prueba gratuita de 30 días desde el siguiente enlace
https://list-manage.agle1.cc/click?u=https%3A%2F%2Fhorizondatasys.com%2Fdownloads%2FRollBackRxPro12.zip&c=5706365792157696&s=5455093387034624&p=2&ns=horizondatasys
Ejecutamos el instalador y cuando tenemos instalada la aplicación podemos ejecutarla en un nivel básico de crear una instantánea modificar el sistema y revertir la instantánea a la versión inicial 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/494e0d67-3c97-476c-9932-46906fd455cd)

En el momento que deseemos volver a la versión anterior es tan fácil como dirigirnos a la lista de instantáneas y seleccionar a la que queramos volver, mediante la opción rollback

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/40e213ed-f7cb-46ce-ba19-eb09f145a777)

## actividad 7.-GRUB.

Para proteger el grub y permitir el acceso a los usuarios que necesiten acceder al sistema,para  proteger el grub tenemos que acceder al fichero 
/etc/grub.d/00_header

introducimos las siguientes líneas donde definimos el usuario y la contraseña del grub  la contraseña la podemos meter en texto plano que no sería lo recomendable lo recomendable es utilizar el comando "Sudo grub-mkpasswd-pbkdf2" para crear un fichero hash a partir de una contraseña que indiquemos 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/646b9ad3-2759-4631-bbdd-545cf4936cb3)

por último actualizamos el grub para que se apliquen los cambios 

sudo update-grub

ahora al iniciar el grub he intentar realizar alguna acción  nos pedirá introducir el nombre de usuario y la contraseña

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/702bd849-5951-400f-a0c3-8a38291441f1)

  







 
