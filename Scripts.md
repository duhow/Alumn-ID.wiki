# Introducción
En la carpeta de **scripts** están todos los scripts principales que generan y modifican el contenido.

Antes de ejecutar un script, editar el archivo **config.php** con todos los datos necesarios.

# Estructura LDAP
A través del documento XML del SAGA, podemos generar la estructura de usuarios y grupos LDAP de forma automática.
El script está ubicado en **scripts/saga.php**.

```bash
php saga.php > datos.ldif
```

El archivo `.ldif` lo podremos importar a través del comando `ldapadd` o usando un gestor, como [phpLdapAdmin](http://phpldapadmin.sf.net/).

