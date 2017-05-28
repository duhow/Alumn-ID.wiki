# Introducción
En la carpeta de **scripts** están todos los scripts principales que generan y modifican el contenido.

Antes de ejecutar un script, editar el archivo **config.php** con todos los datos necesarios.

El nombre del XML que cargará por defecto es **dades-saga.xml**.

# Estructura LDAP
A través del documento XML del SAGA, podemos generar la estructura de usuarios y grupos LDAP de forma automática.
El script está ubicado en **scripts/saga.php**.

Tener en cuenta también que el XML tiene más campos de los que hay por defecto en la estructura **inetOrgPerson**. Por esta razón, se ha creado otra estructura llamada **persona**, que incluye los siguientes campos:
- **DNI**, obligatorio.
- **Birthdate**, fecha de nacimiento.
- **Gender**, género de la persona.

En el momento de generar el archivo `.ldif`, se incluirá esta información si está disponible, y se cargará el _objectClass_ correspondiente.

```bash
php saga.php > datos.ldif
```
El archivo `.ldif` lo podremos importar a través del comando `ldapadd` o usando un gestor, como [phpLdapAdmin](http://phpldapadmin.sf.net/).

# Matriculación de usuarios
Si hemos configurado el **Moodle** correctamente para la validación de usuarios a través de LDAP, ejecutamos el script ubicado en **scripts/alumnos-populate.php**. Esto recorrerá el XML del SAGA, cargará los grupos que hay definidos y los consultará en LDAP, buscando todos los usuarios registrados.

Una vez hecho, por cada ID de usuario único, se creará en Moodle, asociando **LDAP uidNumber** con **Moodle idnumber**, siempre y cuando el usuario exista en LDAP. La contraseña se guardará en LDAP.
(Puede ser que el ID esté insertado en el grupo, pero que aún no se haya creado el usuario, o bien se haya eliminado)

# Cursos de Moodle
El script **scripts/cursos-populate.php** cargará el XML de SAGA, y hará las siguientes operaciones:
- Crear **categorías de curso** en base a los _planes de estudio_.
- Crear los **cursos** en base al contenido listado como _módulo_ y insertar **n** secciones, contando los _créditos_ asociados a los _módulos_.
- Se cargarán los grupos clase y se realizan las siguientes operaciones:
  - Se realiza una asociación de _crédito_ con _módulo_ y su correspondiente **curso de Moodle**.
  - Se cargan todos los alumnos, los profesores y los cursos.
  - Si no hay cursos disponibles creados, salta al siguiente grupo.
  - Se crea el grupo clase en cada curso / módulo.
  - Se matriculan a los alumnos en cada curso, en su respectivo grupo.
  - Se matriculan a los profesores en sus cursos.

Tener en cuenta que el SAGA tiene **módulos y créditos**, y los profesores y alumnos están matriculados por **créditos** - Unidades Formativas.

# Limpieza
Si ha ocurrido algún error a la hora de crear los cursos, o por temas de mantenimiento, el script **scripts/cleanup.php** borrará **todos los cursos y categorías** que existan.