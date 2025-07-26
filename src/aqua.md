# LNbits en Cuba Bitcoin

1. [Introducción](#1-introducción)  
1.1. [¿Qué es Aqua Wallet?](#11-qué-es-aqua-wallet)  
1.2. [¿Por qué usar Aqua Wallet en Cuba?](#12-por-qué-usar-aqua-wallet-en-cuba)  
2. [Crear una billetera con Aqua Wallet](#2-crear-una-billetera-en-aqua-wallet)  
2.1 [Interfaz en Aqua Wallet](#21-interfaz-en-aqua-wallet)  
3. [Usando Aqua Wallet](#3-usando-aqua-wallet)  
3.1 [Recibir](#31-recibir)  
3.2 [Enviar](#32-enviar)  
3.3 [Escanear](#33-escanear)  
4. [Accediendo a Aqua Wallet desde Cuba](#4-accediendo-a-aqua-wallet)  
4.1 [¿Existen restricciones de acceso?](#41-existen-restricciones-de-acceso)  
4.2 [¿Es necesario usar VPN?](#42-es-necesario-usar-vpn)  
5. [Ventajas y Desventajas de Aqua Wallet](#5-ventajas-y-desventajas-de-aqua-wallet)  
5.1 [Ventajas](#51-ventajas)  
5.2 [Desventajas](#52-desventajas)  
6. [¿Cómo puedes ayudar a la comunidad?](#6-cómo-puedes-ayudar-a-la-comunidad)  
7. [Conclusión](#7-conclusión)  

## 1 Introducción
### 1.1 ¿Qué es Aqua Wallet?

[Aqua Wallet](https://aqua.net/) es una billetera **autocustodia** creada por la compañía [JAN3](https://jan3.com), que permite almacenar, enviar y recibir **Bitcoin (BTC)** tanto en la cadena principal como en la **Red Liquid**, además de **Lightning**, y **tokens estables** como **L-USDT** y **DePix**. Está diseñada para ser fácil de usar, rápida y segura, sin comprometer la privacidad ni requerir conocimientos técnicos avanzados.

La Red Liquid procesa transacciones aproximadamente cada **1 minuto**, y basta con **2 confirmaciones** para que los fondos estén disponibles, lo cual se traduce en una experiencia fluida, especialmente útil para pagos y remesas.

Además de Bitcoin, AQUA permite gestionar otros activos como **USDT en Liquid (L-USDT)**, que mantiene paridad 1:1 con el dólar estadounidense, y **DePix**, una moneda estable en Liquid con paridad al real brasileño. Estos tokens permiten mantener valor sin exponerse a la volatilidad de BTC y ofrecen **transacciones confidenciales**, una capa adicional de privacidad que protege al usuario.

AQUA también integra **Lightning Network** sin necesidad de abrir canales, gracias a una tecnología que usa **intercambios automáticos (submarine swaps)** a través de **Boltz**, facilitando la interoperabilidad entre Lightning y Liquid sin complicaciones para el usuario.

Por si fuera poco, AQUA admite **USDT en múltiples redes**: ERC20, TRC20, BSC, Polygon y Solana. Al recibir desde estas redes, se realiza automáticamente un **swap** para convertirlo en L-USDT dentro de AQUA. Lo mismo ocurre al enviar: se parte desde fondos en L-USDT y se extrae hacia esas redes.

	Servicios de intercambio

AQUA utiliza los siguientes servicios de intercambio:

* **SideSwap**: Permite intercambios entre tokens en la red Liquid (L-BTC, L-USDT, DePix)
* **Boltz Exchange**: Realiza los swaps entre la red Lightning y la red Liquid (submarine swaps)
* **Peg-in y Peg-out**: permiten mover fondos entre Bitcoin Onchain y Liquid (BTC <-> L-BTC)

**Nota importante:** Los intercambios dentro de AQUA pueden tener mínimos y máximos que varían, así como tarifas específicas según la red usada. Es recomendable revisar la sección de tarifas antes de hacer operaciones:
**NOTA** Para dudas sobre los swap visite [https://jan3.zendesk.com/hc/en-us] (https://jan3.zendesk.com/hc/en-us))

Además, al ser software de código abierto, permite a cualquier comunidad personalizarla según sus necesidades.

### 1.2 ¿Por qué usar Aqua Wallet en Cuba?

La comunidad Cuba Bitcoin ha tenido que enfrentarse a constantes barreras en su camino hacia la adopción de Bitcoin. Múltiples herramientas y servicios se ven restringidos debido a las sanciones impuestas al pueblo cubano ([Más información aquí](https://github.com/cuban-opensourcers/cuban-restricted)), lo que dificulta el acceso a la tecnología. Además, muchas plataformas requieren procesos KYC, y debido a las sanciones de la OFAC y las fuertes restricciones económicas, los cubanos son constantemente excluidos del sistema financiero internacional.

En el ámbito de Bitcoin, varias billeteras han bloqueado directa o indirectamente a los usuarios cubanos.  Aqua Wallet, no los bloquea directamente, pero requieren el uso de VPN dentro de Cuba para poder acceder a sus servicios.


Cuba Bitcoin siempre ha apostado por soluciones de auto custodia siguiendo el principio maximalista:

> “No tus llaves, no tus monedas”

Sin embargo, estas soluciones pueden crear una fricción inicial para nuevos usuarios, debido principalmente a la poca capacidad de fondos para poder abrir canales y pagar comisiones de red, que en ocasiones pueden ser altas para el salario promedio en Cuba (menos de 15 USD al mes), por eso Aqua surge como una solución en este entorno por las siguientes características:

* **Privacidad sin complicaciones**: transacciones confidenciales sin tener que configurar nada
* **Velocidad real**: Liquid confirma en 2 minutos, Lightning es instantáneo, y AQUA permite moverse entre ambas
* **Sin necesidad de abrir canales**: AQUA gestiona Lightning automáticamente.
* **Soporte para monedas estables**: útil para quienes quieren evitar la volatilidad del BTC
* **Acceso global**: puedes recibir USDT desde ERC20, TRC20, BSC, Polygon o Solana
* **Ideal para remesas**: desde Brasil, EE. UU. u otros países
* **Fácil de usar con VPN**: aunque requiere VPN en Cuba, el uso no se ve afectado y los fondos están siempre disponibles


## 2 Crear una billetera con Aqua Wallet

1. Dirígete a: [https://aqua.net/](https://aqua.net/)

![aqua 1](./assets/images/aqua/1.png)

2. Descarga la aplicación desde uno de los enlaces (recomendamos usar Dowload APK FILE) descarga directa desde GitHub.


3. Una vez descargada e instalada (Usar VPN si estás en Cuba) debes crear una nueva billetera.

![aqua 2](./assets/images/aqua/2.png)

4. Después de creada debes dirigirte al botón de Ajustes

![aqua 3](./assets/images/aqua/3.png)

5. Desplázate hasta Configuración Avanzada → Ver Frase de Recuperación

![aqua 4](./assets/images/aqua/4.png)

6. En la pantalla See Phrase click en Next para que se muestren las 12 palabras que debes **ANOTAR y GUARDAR**

![aqua 5](./assets/images/aqua/5.png)

7. ¡Listo! Ya tienes tu Billetera Aqua Creada.

### 2.1 Interfaz en Aqua Wallet

Vamos a desglosar las partes visibles de la interfaz de Aqua:



**1. Menú Billetera**

Aquí se encuentran las opciones principales de gestión de la billetera:

- **Precio de Bitcoin/Total del balance** → Se modifica al tocar sobre el elemento
- **Recibir** → Muestra los activos que se pueden Recibir (Tanto Activos Aqua como USDT de ETH, Tron, BSC, Solana y Polygon).
- **Enviar** → Muestra los activos que se pueden Enviar (Tanto Activos Aqua como USDT de ETH, Tron, BSC, Solana y Polygon).
- **Escanear** → Esta opción permite escanear tanto código QR como Factura de Texto y automáticamente detecta el activo y la cadena
- **Pantalla central** → Muestra una Cuenta de Ahorros (Bitcoin Onchain) y la Cuenta Corriente (Activos Aqua) 

![aqua 6](./assets/images/aqua/6.png)

**2. Menú Mercado**

Como indica su nombre aquí se gestionan las opciones de Mercado:

Después de escoger la Región tendrás acceso a las opciones provistas para la misma:

- **Comprar Bitcoin:** → Dependiendo de la región se puede realizar la compra o venta de Bitcoin mediante Tarjetas de Crédito o Débito.
- **Intercambios** → En esta sección se realizan Intercambio entre los Activos Liquid y Bitcoin.
- **BTC Map** → Muestra los negocios que aceptan Bitcoin en todo el mundo que están registrados en el mapa.
- **Dolphin Card** → Tarjeta Visa recargable con Bitcoin o Liquid sin KYC (Tiene restricciones de áreas geográficas).
- **My First Bitcoin** → Acceso al Libro de Texto del diplomado Mi Primer Bitcoin en diferentes idiomas.

![aqua 10](./assets/images/aqua/10.png)

**3. Menú Ajustes**

Aquí se muestran las opciones de ajustes de la billetera:

**Cuenta JAN3:**  
Necesaria para acceder a diferentes ofertas de la empresa como la Dolphin Card. Se utiliza un email para el registro y nada más.

**Configuración General:**
- **Idioma** → Seleccionar el idioma con el que se va a trabajar en la billetera.
- **Moneda de Referencia** → Seleccionar la moneda que se mostrará como referencia del valor de Bitcoin  y la fuente de rate.
- **Región** → Seleccionar la región desde la cual estás operando con la billetera.
- **Themes** → Seleccionar el tema visual de la billetera.
- **Explorador de Bloques preferido** → Seleccionar entre blockstream.info o mempool.space.
- **Consigue Ayuda** → Seleccionar entre Soporte y Preguntas Frecuentes.

![aqua 11](./assets/images/aqua/11.png)

**Configuración de Seguridad:**  
Se definen dos opciones:

-**Autenticación Biométrica** → Mediante Huella
-**Passcode** → Para utilizar esta opción debes introducir la Frase de Recuperación, de olvidar el Passcode debes introducir la Frase de Recuperación para desbloquear la billetera.

![aqua 38](./assets/images/aqua/38.png)

**Configuración Avanzada:**
- **Manejar Activos** → Puedes añadir activos Liquid que están disponibles en la billetera.
- **Ver Frase de Recuperación** → Si no lo hiciste al principio o perdiste la copia que tenías, aquí puedes volver a ver tu Frase.
- **Watch-Only** → Puedes exportar tu llave Pública (Bitcoin o Liquid) a otra billetera compatible para tener en ella una Billetera Solo Mirar.
- **Direct Peg-in** → Si se activa esta opción todos los depósitos Onchain se convertirán a L-BTC automáticamente.
- **Ficha Bitcoin** → Es un mecanismo de lectura mediante el cual se importan fondos en Bitcoin a partir de una Ficha Física que contiene algún código.
- **Share Logs** → Exporta un archivo .txt con los proceses de la billetera para si necesitan ser analizados por algún error.
- **Eliminar billetera** → Elimina la billetera completamente.

![aqua 39](./assets/images/aqua/39.png)

## 3. Usando Aqua Wallet

### 3.1 Recibir

En este apartado podremos recibir Bitcoin en Capa 1 (onchain), Activos Liquid, Lightning Network y USDT en cinco cadenas diferentes.

![aqua 12](./assets/images/aqua/12.png)

En el caso de Bitcoin Onchain será en direcciones Legacy. Se recibe en capa 1 si no está activado Peg-in automático, de lo contrario se hace swap directo a BTC-Liquid.

![aqua 15](./assets/images/aqua/15.png)

Los activos Liquid fundamentalmente son BTC-Liquid (1:1 con Bitcoin) y USDT-Liquid (1:1 con el USD). En Brasil de utiliza DePix (1:1 con el BRL). Existen al menos otros tres activos relacionados con Peso Mexicano, Euro y Yen Japonés.

![aqua 13](./assets/images/aqua/13.png)

En el caso de recibir en Lightning Network lo que ocurre es que se crea una factura Lightning, ya que Aqua no trabaja con Lightning address, y se realiza swap en Boltz llegando todo los fondos a la cuenta de BTC-Liquid.

Aqua puede recibir además USDT en 5 cadenas (ETH, Tron, BSC, Solana y Polygon); debe fijarse en los mínimos y máximos para cada uno y los fee de swap y de la cadena. Todos los fondos recibidos en USDT se convierten a USDT-Liquid, donde por protocolo no pueden ser bloqueados. En la actualidad el proveedor del swap es automático, los desarrolladores plantean una selección manual para el futuro.

![aqua 14](./assets/images/aqua/14.png)

### 3.2 Enviar

De igual manera podrás enviar Bitcoin Onchain, Activos Liquid, Bitcoin en Lightning Network y USDT en las mismas 5 cadenas mencionadas.

![aqua 40](./assets/images/aqua/40.png)

En el caso de Bitcoin Onchain se puede enviar directamente desde la "Cuenta de Ahorros" y haciendo Peg-out desde BTC-Liquid.

![aqua 25](./assets/images/aqua/25.png)

Los activos Liquid pueden enviarse a otras billeteras que los reciban, (Blockstream APK, otra Aqua Wallet, CoinOS enviando BTC-Liquid) o hacer intercambios entre ellos.

![aqua 28](./assets/images/aqua/28.png)
![aqua 26](./assets/images/aqua/26.png)
![aqua 29](./assets/images/aqua/29.png)

El envío de BTC Lightning se hace pagando una factura LIghtning desde el saldo de BTC-Liquid mediante un swap en sentido contrario, teniendo un fee base de 50 SAT, se agrega el fee de swap y de enrutamiento.

![aqua 27](./assets/images/aqua/27.png)

Los envíos de USDT de las diferentes cadenas se realizan desde el SALDO DE USDT-LIQUID, pagándose los fee correspondientes al swap y los de cada cadena.

![aqua 30](./assets/images/aqua/30.png)
![aqua 31](./assets/images/aqua/31.png)
![aqua 32](./assets/images/aqua/32.png)
![aqua 33](./assets/images/aqua/33.png)
![aqua 34](./assets/images/aqua/34.png)

### 3.3 Escanear

Al utilizar esta opción sencillamente escaneamos un código QR o una factura en texto y la billetera detecta automáticamente el activo que vamos a enviar y la cadena en la que se realizará.

![aqua 41](./assets/images/aqua/41.png)
![aqua 42](./assets/images/aqua/42.png)

## 4. Accediendo a Aqua Wallet desde Cuba

### 4.1 ¿Existen restricciones de acceso?

En **Cuba**, el acceso a servicios internacionales puede verse afectado por limitaciones en la infraestructura de internet. Sin embargo, la billetera puede ser utilizada como una alternativa más para poder cobrar, gastar y utilizar **Bitcoin** de forma sencilla, rápida y con bajas comisiones dentro del entorno cubano.

### 4.2 ¿Es necesario usar VPN?

Sí es estrictamente necesario usar **VPN** para acceder a la billetera, además el uso de **VPN** es una buena práctica en términos de **privacidad** y **seguridad**. 


## 5. Ventajas y Desventajas de Aqua Wallet

### 5.1 Ventajas

- Permite hacer uso de la billetera de manera sencilla y sin mucho conocimiento técnico. Solo instalar la aplicación para comenzar a recibir y enviar pagos.

- Es autocustodia, por lo que tienes el control de tus fondos, pero debes cuidar muy bien tu frase de recuperación.

- Posibilidad de tener monedas estables como USDT y DePix, lo que evita el temor por los comerciantes a la volatilidad de Bitcoin y en una cadena como Liquid donde por protocolo es improbable que sean bloqueados los fondos.

- Transferencias rápidas y privadas cuando Bitcoin en cualquiera de sus cadenas está congestionada.

- Tiene la opción de una tarjeta de Débito Visa para hacer pagos donde no se aceptan Bitcoin recargable con Bitcoin y sin KYC.

### 5.2 Desventajas

- Al utilizar Liquid, esta es una cadena lateral de Bitcoin, estás cediendo tus Bitcoins a una Federación que tiene control centralizado con servidores distribuidos en varias partes del mundo.

- Para los pagos en Ligtning no puedes utilizar Lightning address. Además al utilizar swap los fee son un poco más caros que en la red Lightning y un poco más demorados que esta última.

- No es compatible con Hardware Wallets.


## 6. ¿Cómo puedes ayudar a la comunidad?

El presente tutorial forma parte del programa educativo de la comunidad de **Cuba Bitcoin** y puedes contribuir de diversas maneras para fortalecer el uso de **Bitcoin** y **Lightning Network** en el país. A continuación, te mostramos algunas formas en las que puedes apoyar:


Participación en la educación y difusión sobre Bitcoin en Cuba:

La **educación** es el pilar fundamental de nuestra comunidad. Difundir el conocimiento sobre **Bitcoin** es clave para fomentar su adopción tanto en Cuba como en el resto del mundo.

Puedes contribuir compartiendo tus conocimientos sobre esta tecnología, organizando talleres, charlas o simplemente difundiendo información clara y precisa sobre su funcionamiento. Al hacerlo, ayudarás a empoderar a más personas para que aprovechen los beneficios de **Bitcoin** en su vida diaria. Si deseas organizar un taller, meetup o clase en tu comunidad, puedes contar con el apoyo y la experiencia de la comunidad **Cuba Bitcoin**.

Además, puedes colaborar creando contenido educativo, compartiendo recursos o participando en actividades comunitarias. Síguenos en nuestras redes sociales y apóyanos con un "like" o un "retweet". Tu apoyo ayuda a que nuestro trabajo educativo llegue a más personas.

### Redes Sociales:

- **X**: [Cuba_BTC](https://twitter.com/Cuba_BTC)
- **Nostr**: 
  - **NPUB**: `npub1huyn6ru55pv6l7p0sxvlu3vfpq7pan958sl4weft0kte6lvdvvksd5s34t`
  - **NIP05**: `cubabitcoin@btcpay.cubabitcoin.org`

## 7. Conclusión

AQUA Wallet es una solución práctica, eficiente y segura para enviar, recibir y almacenar Bitcoin y USDT en diferentes redes, con una experiencia de usuario simplificada. Gracias a su enfoque en la red Liquid, logra ofrecer transacciones rápidas y económicas, ideales para pagos cotidianos y remesas.

Aunque Aqua Wallet es una solución autocustodia, debemos recordar que utiliza Liquid como red y Liquid no es Bitcoin. Cuando hayas acumulado suficientes fondos para abrir un canal de Lightning, te recomendamos abrirlo hacia el nodo de Cuba Bitcoin o hacia cualquier otro nodo de tu elección. Además, si tienes los recursos, el conocimiento y la infraestructura necesaria, considera crear tu propio nodo. De ser necesario, la comunidad estará dispuesta a ayudarte en este proceso.

**El objetivo debe ser siempre: ser dueño de tu propio dinero.**  
Este servicio solo es un trampolín para alcanzar esa meta.

![aqua 45](./assets/images/aqua/45.png)

---

**Autor: BTCLNAT**

- Sígueme en X : [https://x.com/delgadoamaran](https://x.com/delgadoamaran)
- Sígueme en Nostr:
  - npub: `npub1dhttjg8sjk4arx0qywsu9s7c09sxagrz5kktvsl78dfqwy9er`
  - NIP05: `BTCLN@btcpay.cubabitcoin.org`

☕ **Regálame un cafecito con Lightning Network:**  
`btclnat@lnbits.cubabitcoin.org`

![aqua 44](./assets/images/aqua/44.png)
