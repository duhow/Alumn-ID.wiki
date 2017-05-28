# Introducción
El fichaje de personas, deja constancia de **quién** ha marcado su presencia, **cuándo, dónde y cómo**.

No resulta óptimo hacerlo en LDAP, debido a que la estructura de LDAP no está preparada para este tipo de datos, así que recurrimos a una base de datos, en este caso MySQL / MariaDB, vinculada a la app de gestión que forma parte del proyecto.

# Funcionamiento
En el momento de pasar la tarjeta por el lector, el lector realiza una petición de búsqueda a través de un script PHP, que buscará en el LDAP configurado, para ver si encuentra un resultado de ese ID de tarjeta.

Actualmente el ID de tarjeta es un hash codificado dentro del usuario como campo **userPassword**, pero se ha creado una estructura independiente llamada **identificables**, que incluye los siguientes campos opcionales:
- **key**, para hashes de tarjetas.
- **MACBluetooth**, para identificar en base a la presencia de un dispositivo Bluetooth.
- **MACWifi**, para identificar en base a la presencia de un dispositivo Wi-Fi.

Si la búsqueda LDAP devuelve un resultado, entonces se carga la información de perfil de esa persona, y se realiza un **INSERT** en la base de datos, indicando los siguientes campos:
- **UID** de la persona cargada.
- **Dia y hora** a la que se ha realizado el fichaje.
- **Dirección IP** desde la que se ha realizado el fichaje.
- **Hash** utilizado, en caso de que tuviese múltiples tarjetas o dispositivos de reconocimiento.

Finalmente, se devuelve un JSON indicando:
- **Estado** de la petición.
- **Tiempo** utilizado para realizar la petición.
- **Nombre completo** - cn - del objeto encontrado.