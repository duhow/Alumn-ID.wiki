En las pruebas realizadas, hemos utilizado los siguientes materiales: 
- Lector NFC [**ACS ACR122U**](http://www.acs.com.hk/en/products/3/acr122u-usb-nfc-reader/).
- Ordenador [**Orange Pi Zero**](http://www.orangepi.org/orangepizero/) con [**Armbian**](https://www.armbian.com/) 5.27.
- Tarjetas de débito de bancos Mastercard / Visa, con **contactless** (NFC).
- Tarjetas NFC Mifare Classic 1K.

Se requiere el siguiente software:
- [**libnfc**](https://github.com/nfc-tools/libnfc) [1.7.1](https://github.com/nfc-tools/libnfc/releases/tag/libnfc-1.7.1)
- **pcscd**
- **Python** 2.7
- **nfcpy** 0.13

## Funcionamiento
El ordenador debe abrir el script **Alumn-ID/lector/fichaje.py** y quedarse en ejecución contínua. En caso de que el script falle por algún error de desconexión, o reinicio del dispositivo, se debería volver a llamar con un script en bucle, para asegurar su funcionamiento.

El script se quedará a la espera hasta detectar una tarjeta. Actualmente sólo reconoce **tarjetas bancarias contactless**.
También puede detectar **DNI 3.0**, pero no es capaz de procesar o leer el contenido, así que se descarta la tarjeta.
Las demás tarjetas se ignoran y se detectarán como erróneas o inválidas.

Una vez detectada una tarjeta bancaria, se obtiene el **UID** de la tarjeta, se hacen consultas de archivo y se reconoce el número de la tarjeta, del cual se extraen los primeros y los últimos 4 dígitos (8 en total).

Teniendo todos los datos necesarios, se genera un hash SHA1 único, utilizando el UID de la tarjeta y el número de la tarjeta, y se envía a la función que comprueba y valida los hashes.

La función **check_user** tiene la URL HTTP a la cual llamará, para solicitar la validación de datos en el servidor con LDAP. Deberá apuntar hacia el script **Alumn-ID/lector/login.php** . Al enviar el hash de la tarjeta, devuelve estado y nombre del usuario validado, a la vez que hace la inserción en la DB, indicando que la persona ha fichado.

En función del resultado de la validación de la tarjeta, el lector recibirá el comando para cambiar el color de LED y emitir pitidos sonoros, indicando error o éxito. Se estima un tiempo de 0.2s de lectura de tarjeta y 0.5 - 2 segundos para validar la sesión / tarjeta con éxito.

## Errores
Hay algunos errores de uso que pueden interrumpir o ralentizar el funcionamiento adecuado del sistema.

- Si el usuario pasa la tarjeta por el lector, y la retira demasiado deprisa, el lector se quedará congelado debido a la interrupcción de la lectura, y el script se cerrará. Por este motivo, es importante asegurarse de que el script se ejecute de forma contínua.