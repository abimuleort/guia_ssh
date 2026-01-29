# GIT GUIA
crear y establecer llave ssh

1. Abrir la terminal/PowerShell e ingresar el siguiente comando con la direccion de email corespondiente:
 
    > ssh-keygen -t ed25519 -C "your_email@example.com"
2. Cuando aparezca un mensaje como 
> Enter a file in which to save the key 

> Enter passphrase (empty for no passphrase): [Type a passphrase]

> Enter same passphrase again: [Type passphrase again]

Sin ningun ingreso de datos, presionar "Enter"

3. Confirma que tu ssh key se haya creado correctamente con el siguiente comando:
> ls ~/.ssh

deberias ver algo como:
>id_ed25519 

 >id_ed25519.pub

4. Ejecutar uno de los siguientes comandos segun lo que tengas (del paso 3):

>cat ~/.ssh/id_ed25519.pub

>cat ~/.ssh/id_rsa.pub

5. Copia todo el texto que empieza con ssh-ed25519 o ssh-rsa y termina en la direccion de email, se ve algo asi:

> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFeQ7IoDjGSvGg6C3gEe6UD28gsM1MoBdjrTIY6cS7W9 your_email@example.com 


# Agregar SSH Key a Github

1. Abrir GitHub en el navegador

2. En el apartado de arriba a la derecha, en la lista de opciones bajo la foto de perfil seleccione "Settings"

3. En el menu izquierdo SSH and GPS Keys

4. Haga click en New SSH key

5. En titulo agregue algo descriptivo o de utilidad

6. en Key pega la clave que copiaste anteriormente

7. Add SSH Key
