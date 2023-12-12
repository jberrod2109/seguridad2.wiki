## 1. Selecciona un documento pdf y encríptalo y fírmalo (opción --sign).
Envíalo a un compañero, que debe en primer lugar verificar la firma y
posteriormente descifrar el documento.

Para firmar un documento necesitamos usar 

gpg --sing bus.pdf

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/7ab16811-e401-44e6-9b48-56c0cd76c108)

para verificar la firma 

gpg --verify bus.pdf.gpg

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/10784daf-2ea6-4000-a879-10c93b27f842)

Para descifrar el documento 

gpg --decrypt archivo_cifrado.gpg


2. Realiza el mismo ejercicio pero obteniendo una firma ASCII
gpg --detach-sign -a tu_archivo.pdf

![image](https://github.com/jberrod2109/seguridad2/assets/146191304/59e1a8f6-e646-43a2-90a2-e1abc1acbd40)




