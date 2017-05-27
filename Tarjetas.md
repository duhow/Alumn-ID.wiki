Dentro de la radiofrecuencia, existen distintas frecuencias, y en función de éstas, se utiliza un estándar u otro.
Los más comunes son:

- RFID, de varios tipos:
  - Estándar, 125 kHz.
  - Internacional, 134.5 kHz.
  - De frecuencia ultraelevada (UHF), entre 868-956 MHz.
- NFC, 13.56 MHz.

## RFID
El RFID de baja frecuencia es utilizado comúnmente en entradas de Parking y en algunas etiquetas aplicadas en productos de tiendas. El equipo lector / escritor no es muy común, pero tampoco es complicado de adquirir.
Tiene muy poco espacio para almacenar memoria. No incluye un identificador por cada etiqueta, aunque la lectura es bastante rápida por la poca información que contiene.
No ofrece ningún tipo de protección frente a copias o lecturas.

## NFC
El estándar que se está volviendo muy popular en muchos ámbitos, existe desde 2006 pero ha sido en los últimos años cuando se está incorporando en muchos sitios, desde tarjetas de identificación o de empleado, tarjetas bancarias, pegatinas para anuncios o **smartposters** de información, y muchos otros usos.
Dentro de la frecuencia NFC, existen distintos tipos de *tecnología*, que ofrecen distintas funciones, compatibilidades, etc.
Los más comunes suelen ser **Mifare y NTAG**. Exponemos los distintos ejemplos de tecnologías NFC que hay disponibles.

### Mifare
Las tarjetas Mifare tienen a su vez distintos tipos, pero en general todas ellas destacan por la seguridad que ofrecen.
Incluyen un **identificador único **entre 4 y 7 bytes (8-14 dígitos hex).
Las comunes son las **Mifare Classic 1k**, que ofrecen un 1KB de datos (716 bytes), divididos en:

- 16 sectores
- 4 bloques por cada sector
- 16 bytes por bloque

El último bloque se reserva para guardar las **claves de acceso**, que permiten el acceso al contenido de ese bloque. Hay unas cuantas claves genéricas que se utilizan por defecto para tarjetas en blanco, de forma que se pueda leer el contenido, que entre otras son:

```
000000000000
FFFFFFFFFFFF
A0B0C0D0E0F0
A1B1C1D1E1F1
A0A1A2A3A4A5
B0B1B2B3B4B5
D3F7D3F7D3F7
AABBCCDDEEFF
4D3A99C351DD
1A982C7E459A
```

Se pueden poner **2 claves independientes** por cada bloque, y asignar permisos para cada clave, pudiendo hacer que la clave A sea sólo para lectura, y la clave B para escritura.

Desafortunadamente, Mifare Classic se ha clasificado como una _tarjeta insegura_, ya que existen vulnerabilidades para descubrir las claves, y poder acceder al contenido de la tarjeta.

También existen otros tipos de tarjetas **Mifare**, como la **Classic 4k**, **Ultralight** (64 bytes) o las nuevas **DESFire**, que incluyen la posibilidad de cifrar los mensajes con AES, para dificultar el espionaje o clonación.

### NTAG
Este formato es el más extendido para etiquetas de información, URLs, posters y demás. Es compatible con la gran mayoría de lectores y dispositivos.
Incluyen un identificador único de 7 bytes.
Los principales a destacar son los **NTAG 213**, con 144 bytes de memoria, y los **NTAG 216**, con 888 bytes de memoria disponibles.

A diferencia de la serie 20X, los 21X incluyen la posibilidad de proteger el contenido con una **contraseña para escritura**, de forma que para poder hacer cambios en la tarjeta, es necesario conocer la contraseña.
También incluyen un **contador** por cada vez que se lee el contenido de la tarjeta, que irá incrementando.
Y por último, la función de **UID Ascii Mirroring**, en la que se copia el UID de la tarjeta / pegatina en el mensaje, por ejemplo para generar una URL automáticamente incluyendo el propio UID de la tarjeta.

### DNI 3.0
El nuevo **Documento Nacional de Identidad** Español, incluye tecnología NFC, para que los ciudadanos puedan utilizar su documento para realizar gestiones administrativas, consulta de información o incluso firma digital. Se basa en el estándar de la **Organización de Aviación Civil Internacional** (OACI), por lo que se podría validar también con pasaportes y documentos de otros países.
La tarjeta es única, personal e intransferible, además de que cada persona ya tiene la suya, por lo que no hay más costes por material.
Por otra parte, hay varios _inconvenientes_ para poder utilizarla en el proyecto:

- No todas las personas disponen de este modelo 3.0, además de que tampoco se ha obligado a renovarse el documento, por lo que pueden pasar unos años hasta que todo el mundo lo tenga ya.
- El identificador único de la tarjeta **cambia** cada vez que se establece una comunicación, de forma que es imposible validar de forma única la tarjeta.
- El acceso a la información está **limitado**, y se requiere una de las dos claves impresas físicamente:
  - El número CAN, de 6 dígitos.
  - La zona MRZ, impresa en la parte trasera del documento.
- Estas claves deberían obtenerse a través de otros medios, OCR o escrito a través de un teclado, cosa que ralentiza el acceso al contenido.
- Existe muy poca documentación que explique los métodos de acceso y validación a través de NFC / APDU.

### Tarjetas bancarias / Contactless
Finalmente, las nuevas tarjetas bancarias también incluyen la tecnología NFC - Contactless, para poder realizar pagos.
Estas tarjetas incluyen un identificador que es único, además de que se puede acceder fácilmente al contenido de la tarjeta, que incluye el número, titular y demás.

Dando por hecho que las tarjetas bancarias por NFC serán imposibles de clonar, estas tarjetas servirían para tener un identificador único, además de que es un medio del cual mucha gente ya dispone, por lo que no habría gastos de expedición de tarjetas nuevas.

## Comparación de tipos

| Tipo | Precio | Cantidad | Precio/Unidad |
|------|--------|----------|---------------|
| [Mifare Classic 1k](https://www.aliexpress.com/item/link/32812284369.html) | 23.43€ | 100 | 0.23€ |
| [NTAG 216](https://www.aliexpress.com/item/link/32802367004.html) | 16.92€ | 50 | 0.34€ |
| [NTAG 213](https://www.aliexpress.com/item/link/32795968031.html) | 6.70€ | 50 | 0.14€ |
| [DNI 3.0](https://www.dnielectronico.es/PortalDNIe/) | 10.60€ (personal) | 1 | 10.60€ (personal) |
| Tarjeta bancaria | ---€ (personal) | 1 | ---€ (personal) |


## Selección final
Con motivos de costes de material, tiempo de investigación y desarrollo, se ha optado por hacer desarrollar inicialmente el soporte a **tarjetas bancarias**, para que los alumnos no necesiten tener otra tarjeta. En un futuro y con ayuda de la documentación correspondiente, el sistema se podría ampliar al uso del **DNI 3.0**.

El segundo soporte candidato sería la **Mifare Classic 1k**, por su bajo coste de fabricación, y por el hecho de incluir claves de seguridad para limitar el acceso al contenido.