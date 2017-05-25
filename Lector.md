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

El ordenador debe abrir el script **Alumn-ID/lector/fichaje.py** y quedarse en ejecución contínua. En caso de que el script falle por algún error de desconexión, o reinicio del dispositivo, se debería volver a llamar con un script en bucle, para asegurar su funcionamiento.

El script se quedará a la espera hasta detectar una tarjeta. Actualmente sólo reconoce **tarjetas bancarias contactless**.
También puede detectar **DNI 3.0**, pero no es capaz de procesar o leer el contenido, así que se descarta la tarjeta.
Las demás tarjetas se ignoran y se detectarán como erróneas o inválidas.