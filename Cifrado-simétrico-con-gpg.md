### 1. Crea un documento de texto con cualquier editor o utiliza uno del que
dispongas.

### 2. Cifra este documento con alguna contraseña acordada con el compañero
de al lado.

gpg --sign simetrico.pdf

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/0ed00e41-7d43-4476-9ff7-4dd152df8b31)

### 3. Haz llegar por algún medio al compañero de al lado el documento que
acabas de cifrar.

### 4. Descifra el documento que te ha hecho llegar tu compañero de al lado.

descifrado del dispositivo que me ha pasado mi compañero

gpg --decrypt simetrico.pdf.gpg

### 5. ¿Con qué algoritmo se ha cifrado el fichero? Vuelve a cifrar el fichero
usando el algoritmo AES256. ¿Puedes hacer permanente esta
configuración?

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/0ec37c72-8e18-4f74-87d7-7c5490b27869)


### 6. Instala gpg en windows (Gpg4win), repite el ejercicio en Windows.
Puedes encriptar un mensaje en linux y desencriptarlo en windows y al
contrario.


Para instalar el programa lo hacemos desde la pagina oficial a la que podemos acceder usando este link  https://www.gpg4win.org/

Una vez lo tenemos instalado firmamos el fichero  que nos hemos descargado 

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/bd9b2644-9c41-4290-aca1-4543744518d4)

Para desencriptarlo seleccionamos la opción descifrar y añadimos el archivo con extensión gpg

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/d35e6255-0d20-4827-b1ff-18bedc29c34b)

Para desencriptar con el linux un archivo que compartimos necesitamos la contraseña y viceversa


