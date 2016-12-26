Clonar repositorios supone bajarte una copia del mismo en los archivos locales de tu ordenador. El comando que necesitarás usar es `git clone`.

#  Clonar por HTTPS:

**Comando:**
`git clone <url_repositorio> <carpeta_local>`

Este comando clonará el repositorio de la *URL* especificada en una carpeta con el nombre *carpeta_local*. Este último parámetro es optativo, si no aparece, el directorio tendrá el nombre de la carpeta del repositorio.

En GitHub podéis encontrar la URL del repositorio haciendo click en el botón verde *Clone or download* y seleccionando la opción *HTTPS*.


#  Clonar por SSH:

**Comando:**
`git clone <ssh_uri> <carpeta_local>`

En GitHub podéis encontrar la URL del repositorio haciendo click en el botón verde *Clone or download* y seleccionando la opción *Use SSH*.

## Generar clave SSH:

Una clave SSH se compone de una clave pública y otra privada. Podemos acceder a máquinas en remoto a través de una conexión SSH, pero aquí utilizaremos estas conexiones para autenticarnos al clonar repositorios desde los servidores de Git. Cada usuario del sistema ha de generarse una, si no la tiene ya.

Por defecto, las claves de cualquier usuario SSH se guardan en la carpeta `~/.ssh`. Has de buscar un par de archivos con nombres tales como 'iddsa' o 'idrsa' y ese mismo archivo con extensión .PUB. El archivo .PUB  es tu **clave pública**, y el otro archivo es tu **clave privada**.

Si estos archivos o su directorio no existiesen significa que no tienes una clave público-privada generada. Tendrás que seguir los siguientes pasos:

`$ ssh-keygen`

Acto seguido, te pedirá que introduzcas un archivo en el que almacenar la clave. La ruta por defecto será `/c/Users/user_name/.ssh/id_rsa`, así como una contraseña (*passphrase*) con la que protegerla.

**Nota:** Algunas acciones de Git se bloquearán si añades dicha passphrase, por lo que la recomendación es dejar el campo vacío.

## Añadiendo claves públicas a una cuenta de Git

Para clonar repositorios desde una cuenta de Git en distintos dispositivos es necesario añadir cada una de las claves públicas a tu cuenta. Pasos:

Click en **Perfil > Settings > SSH keys > New SSH key**

Añadimos un título identificativo y pegamos el contenido del archivo id_rsa/id_dsa. Click en **Add SSH Key** y listo!

**Fuente:** [Generando tu clave SSH](https://git-scm.com/book/es/v1/Git-en-un-servidor-Generando-tu-clave-p%C3%BAblica-SSH)
