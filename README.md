# Unraid licencia: ¿pago único o suscripción? Precios de Starter, Unleashed y Lifetime, qué pasa si dejas de pagar y cuál te conviene (con el coste real a 5 años)

Las licencias de Unraid se compran una vez y son tuyas para siempre. Ahora mismo hay tres: **Starter por $49** (hasta 6 dispositivos de almacenamiento), **Unleashed por $109** (sin límite de dispositivos por licencia) y **Lifetime por $249** (sin límite y con actualizaciones de por vida). Starter y Unleashed incluyen un año de actualizaciones; a partir de ahí, seguir recibiendo versiones nuevas cuesta $36 al año y es opcional. Si decides no pagarlo, el servidor sigue arrancando y funcionando con la versión que tengas instalada, sin fecha de caducidad.

La confusión viene de ahí: hay una cuota anual, pero no es una suscripción y no te apaga nada. Lo que compras es la licencia; lo que se renueva es el acceso a las versiones nuevas.

> **Decisión rápida:** si tu servidor va a tener 6 dispositivos o menos contando paridad y caché, **Starter ($49)** hace el trabajo. Si vas a pasar de 6, el salto obligatorio es **Unleashed ($109)**. **Lifetime ($249)** solo gana si piensas pagar actualizaciones durante cinco años o más, o si prefieres no volver a mirar este tema nunca. Ten en cuenta que todas las ventas son definitivas: no hay reembolsos, así que la prueba gratuita de 30 días es tu red de seguridad. 👉 [Ver los tres planes y sus precios actuales](https://unraid.net/pricing?via=a68991)

## Los tres planes, comparados

| Plan | Dispositivos de almacenamiento | Actualizaciones incluidas | Precio (USD, pago único) | Comprar |
| --- | --- | --- | --- | --- |
| **Starter** | Hasta 6 en total (paridad incluida) | 1 año; después $36/año opcional | **$49** | [Comprar Starter](https://unraid.net/pricing?via=a68991) |
| **Unleashed** | Sin límite por licencia (array de hasta 30) | 1 año; después $36/año opcional | **$109** | [Comprar Unleashed](https://unraid.net/pricing?via=a68991) |
| **Lifetime** | Sin límite por licencia (array de hasta 30) | De por vida, sin cuota anual | **$249** | [Comprar Lifetime](https://unraid.net/pricing?via=a68991) |

Ningún plan recorta funciones. Todas las licencias llevan lo mismo: almacenamiento con paridad y pools ZFS/BTRFS/XFS, contenedores Docker, máquinas virtuales con passthrough de GPU, Community Applications, acceso remoto por VPN o Tailscale y soporte de la comunidad. La única diferencia entre pagar $49 y $249 es cuántos discos puedes conectar y cuánto tiempo sigues recibiendo versiones nuevas.

## ¿Qué significa exactamente que la licencia sea perpetua?

Significa que puedes usar la versión que tengas instalada indefinidamente, aunque tu licencia de actualizaciones haya caducado. El array arranca, los shares funcionan, los Docker y las VMs siguen ahí. Lo que pierdes es el acceso a versiones nuevas, y ahí conviene entender la política real porque es más estricta de lo que sugiere la palabra "opcional".

Si dejas caducar Starter o Unleashed:

- Conservas la licencia y la versión actual sin límite de tiempo.
- No recibes nuevas funciones ni saltos de versión mayor.
- Sigues pudiendo instalar parches de la última versión de tu rama menor mientras esa rama esté soportada. Ejemplo: si caducaste en 7.1.0, puedes instalar cualquier 7.1.x.
- Lime Technology da soporte a las dos ramas menores públicas más recientes. Cuando aparece una nueva rama pública, incluida una beta o una release candidate, la más antigua llega a fin de vida y deja de recibir parches.
- Con tu rama en fin de vida puedes seguir funcionando para siempre, pero sin parches de seguridad ni correcciones de errores. Para volver a recibirlos hay que pagar la extensión y actualizar a una versión soportada.

Ese último punto es el que importa de verdad. Un NAS doméstico que lleva dos años sin actualizaciones no es un drama; un servidor con servicios expuestos a internet y sin parches sí. Si tu Unraid solo sirve películas y copias de seguridad en la red local, la extensión anual es perfectamente prescindible. Si tienes Nextcloud, un proxy inverso o cualquier cosa accesible desde fuera, esos $36 son la prima de seguro más barata del proyecto.

Con las versiones preliminares hay un detalle aparte: una beta o RC pública cuenta como rama actual a efectos de soporte, así que puede dejar fuera de juego a la rama que estabas usando. Y si tu licencia caduca antes de que salga la estable correspondiente, necesitarás extenderla para poder instalar esa estable o volver a una versión soportada.

## ¿Cuánto cuesta de verdad? El acumulado a 5 años

Aquí es donde la decisión se aclara. La tabla asume que pagas la extensión de $36 cada año, desde el primer aniversario.

| Año | Starter | Unleashed | Lifetime |
| --- | --- | --- | --- |
| 1 | $49 | $109 | $249 |
| 2 | $85 | $145 | $249 |
| 3 | $121 | $181 | $249 |
| 4 | $157 | $217 | $249 |
| 5 | $193 | $253 | $249 |

De ahí salen dos reglas concretas:

- **Unleashed vs. Lifetime:** la diferencia es de $140, o sea 3,9 extensiones. Si vas a pagar actualizaciones cada año, Lifetime ya ha salido más barato en el quinto año ($253 frente a $249).
- **Starter vs. Lifetime:** la diferencia es de $200, unas 5,6 extensiones. Lifetime adelanta a partir del séptimo año.

Y un detalle que casi nadie calcula: **actualizar después cuesta $9 más que comprar el plan superior de entrada**. Starter más el salto a Unleashed son $118 frente a $109; Unleashed más el salto a Lifetime son $258 frente a $249. No es dinero, pero desmonta la idea de "compro el barato y ya veré": si sabes que vas a necesitar más de 6 discos, comprar Starter primero y actualizar luego es la opción más cara de las tres.

## ¿Qué límites tiene "ilimitado"? Cómo se cuentan los discos

"Ilimitado" se refiere a la licencia, no al hardware. El sistema operativo pone sus propios topes, y son los mismos en Unleashed y en Lifetime.

|  | Starter | Unleashed / Lifetime |
| --- | --- | --- |
| Array con paridad | Hasta 6 (paridad incluida) | Hasta 30 (28 de datos + 2 de paridad) |
| Pools con nombre | Hasta 6 | Hasta 34 |
| Dispositivos por pool | Hasta 6 | Hasta 200 |
| Total de dispositivos conectados | 6 | Sin límite de licencia |

La parte que decide compras es cómo se cuentan esos dispositivos. Entran todos los que estén presentes antes de arrancar el array, con dos excepciones: **un dispositivo eMMC y un dispositivo USB no cuentan**. Es decir, el pendrive de arranque no te consume plaza, y si arrancas desde un eMMC interno, tampoco.

Todo lo demás sí cuenta: discos de paridad, discos de datos y discos de caché o de pool. Un ejemplo típico de alguien que se equivoca al comprar: paridad + 4 discos de datos + 1 SSD de caché = 6 dispositivos, justo en el tope de Starter. No queda hueco para un quinto disco de datos, y la salida es Unleashed. Si tu idea es un servidor pequeño y estable, Starter va sobrado. Si sospechas que vas a añadir un disco cada seis meses —que es exactamente lo que invita a hacer Unraid—, los $60 de diferencia se amortizan solos.

## La prueba de 30 días y la letra pequeña que casi nadie lee

La prueba dura 30 días, da funcionalidad completa sin límite de dispositivos y no pide tarjeta. Necesitas un pendrive USB de calidad y la herramienta USB Flash Creator, y una conexión a internet en el arranque para la validación inicial. Cuando expira, el array se detiene y decides: compras la licencia o pides una extensión.

Las extensiones son dos, de 15 días cada una, hasta un máximo de 60 días. Se solicitan parando el array y entrando en **Tools → Registration → Request Extension**. Y hay una limitación que conviene saber antes de montar nada: **la prueba está atada al dispositivo de arranque original y no se puede transferir**. Puedes mover tu configuración a otro pendrive y comprar una licencia, pero la prueba no continúa en el dispositivo nuevo.

Dos avisos prácticos que ahorran disgustos:

- **Todas las ventas son definitivas.** No hay reembolso. La prueba de 30 días existe precisamente para que no compres a ciegas; úsala con tus discos reales, monta un Docker, prueba una VM, mira cómo se comporta tu hardware.
- **El pendrive necesita un GUID único.** Si al registrar ves un error del tipo "####-####-####-############# ya está registrado por otro usuario", ese dispositivo no tiene identificador único y no sirve. Cambia de pendrive en lugar de pelearte con el soporte.

Con la compra hecha, instalar la clave son dos minutos: **Tools → Registration**, pegas la URL de la clave desde el portal de cuenta y pulsas instalar. También puedes copiar el archivo `.key` en la carpeta `config` del share `flash` y reiniciar el array, o hacerlo desde otro ordenador metiendo el archivo en `/config` del USB, con la precaución de que sea el único `.key` presente. 👉 [Comparar planes antes de gastar](https://unraid.net/pricing?via=a68991)

## Comprar, cambiar de USB y no perder la licencia

La licencia es por servidor, no por persona: una clave, un equipo. Se compra desde el propio WebGUI si ya tienes la prueba en marcha, o como código de activación desde la web, que no caduca y puedes canjear cuando quieras.

Si el dispositivo de arranque muere, no compras otra licencia. Preparas un USB nuevo, instalas Unraid, arrancas con él y vas a **Tools → Registration → Replace Key**. La primera transferencia se puede hacer en cualquier momento; las siguientes, una cada 12 meses por el sistema automático. Si necesitas otra antes de ese plazo, toca abrir ticket con los GUID del USB viejo y del nuevo.

Dos cosas que valen la pena aquí: la licencia va ligada al dispositivo de arranque (desde la versión 7.3 también existe el arranque interno y la posibilidad de vincular la licencia al TPM de la placa, lo que evita que un pendrive muerto se lleve la clave por delante), y hacer copia de seguridad del USB de arranque es gratis. Un pendrive clonado convierte una tarde de pánico en un reinicio.

## Actualizar de Starter a Unleashed o a Lifetime

Las actualizaciones se hacen desde **Tools → Registration** en el WebGUI o desde el portal de cuenta, y el precio es la diferencia entre planes, no el precio completo otra vez.

| Ruta | Coste único |
| --- | --- |
| Starter → Unleashed | $69 |
| Starter → Lifetime | $209 |
| Unleashed → Lifetime | $149 |

Como decía antes, el total sale $9 más caro que haber comprado el plan superior directamente. Si ya tienes Starter y el límite de 6 dispositivos te aprieta, la ruta natural es Starter → Unleashed por $69: pagas por quitar el tope, no por funciones nuevas. 👉 [Consultar los precios vigentes antes de actualizar](https://unraid.net/pricing?via=a68991)

## ¿Y las licencias Basic, Plus y Pro? Por qué ves precios que ya no existen

Si buscas información en español sobre "unraid licencia" te vas a encontrar con artículos que hablan de Starter por $59, Plus por $89 y Pro por $129. Esos números corresponden al sistema anterior y están desactualizados: Basic, Plus y Pro dejaron de venderse a clientes nuevos, y los planes actuales son Starter, Unleashed y Lifetime.

Lo que sí sigue vigente es para quien ya tiene una de esas claves: conserva su licencia con actualizaciones de por vida, como se prometió, y puede seguir actualizando. Basic permitía 6 dispositivos, Plus 12 y Pro no tenía tope de licencia. Las rutas de actualización heredadas, según la tabla oficial vigente, son Basic → Plus $89, Basic → Pro $139, Basic → Unleashed $49, Plus → Pro $109 y Plus → Unleashed $19. Si tienes una clave antigua y quieres pasar al sistema nuevo, esas son las cifras que aplican, no las de los anuncios de 2024.

## ¿A quién no le conviene pagar Unraid?

A quien solo quiere un NAS básico y no piensa pagar por software. Unraid no tiene versión gratuita permanente: hay prueba de 30 días y después hay licencia. Si tu caso es "guardar archivos y poco más", hay alternativas sin coste de licencia que conviene mirar antes, como TrueNAS (centrado en ZFS, más rígido con el hardware y con el crecimiento del pool) o OpenMediaVault (base Debian, más manual, más barato). Las dos te piden más tiempo y más conocimiento a cambio de $0.

Tampoco le conviene a quien espera un RAID clásico. Unraid guarda archivos completos en cada disco, con uno o dos discos de paridad por encima, y eso significa que la lectura de un archivo va a la velocidad de un solo disco y la escritura tiene que actualizar la paridad. Para un servidor doméstico de medios, fotos y copias de seguridad es más que suficiente, y la caché tapa casi toda la lentitud. Para bases de datos o edición de vídeo en red, no es la herramienta.

Y hay un punto a favor que no se paga: Unraid funciona con discos de tamaños y marcas mezclados, sin lista de compatibilidad que perseguir, y crece añadiendo un disco cada vez sin reconstruir el array. Para quien recicla un PC viejo y un cajón de discos sueltos, ese ahorro en hardware suele valer más que la licencia.

## Preguntas frecuentes

**¿Puedo usar la misma licencia en dos servidores?** No. Cada licencia es para un servidor. Si quieres un segundo equipo, necesitas una segunda licencia; en el checkout existe la opción de comprar para otra persona (OEM) introduciendo sus datos, y para volúmenes de 10 licencias o más hay precios especiales.

**¿Hay reembolsos si no me gusta?** No, todas las ventas son definitivas. Prueba los 30 días completos, con extensiones hasta 60, antes de pagar.

**¿En qué moneda están los precios?** En dólares estadounidenses, tal como aparecen en la página oficial. El cargo final puede variar según tu banco y tu país.

**¿La licencia caduca si dejo de pagar la extensión?** No. La licencia es perpetua; lo que caduca es el derecho a recibir versiones nuevas.

**¿Qué pasa si mi rama de Unraid llega a fin de vida?** Puedes seguir usándola indefinidamente, pero sin parches de seguridad. Para volver a recibirlos, paga la extensión y actualiza a una versión soportada.

## Qué licencia comprar según tu caso

Cuenta tus discos primero, incluyendo paridad y caché, y réstale el USB de arranque. Con ese número claro, la decisión es corta:

- **Hasta 6 dispositivos y un servidor que no va a crecer:** Starter, $49. Es el plan correcto para la mayoría de primeras instalaciones y no tiene nada que envidiar a los demás en funciones.
- **Más de 6 dispositivos, o intención de añadir discos con el tiempo:** Unleashed, $109. Los $60 extra te quitan el techo para siempre y evitan la actualización de $69 más adelante.
- **Servidor a largo plazo con actualizaciones continuas, o acceso desde fuera de casa:** Lifetime, $249. Si vas a pagar la extensión cada año, en el quinto año ya has empatado o perdido con Unleashed, y dejas de decidir cada doce meses.
- **Todavía no lo tienes claro:** 30 días de prueba, extensibles a 60. Cero riesgo y ves tu hardware real funcionando.

Antes de pagar, confirma tres cosas: que el pendrive de arranque tiene GUID único, que has contado bien los dispositivos que vas a conectar y que aceptas que no hay reembolso. Si el servidor va a estar expuesto a internet, añade la extensión anual a tu presupuesto desde el principio en lugar de descubrirla en el segundo año. 👉 [Elegir y comprar tu licencia de Unraid](https://unraid.net/pricing?via=a68991)
