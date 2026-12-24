# Coadd

Última actualización / Last updated: 2026-12-24 · Versión / Version 0.2

[Español](#es) · [English](#en) · [Normas / Rules](normas.html)

## Política de privacidad {#es}

Publica: **Fastersing** · Contacto: coadd.fastersing@gmail.com

**Coadd** es un programa para Windows que junta computadoras comunes para correr entre todas un modelo de IA que no entra en una sola. Podés usar redes privadas (por invitación, con clave) o redes públicas que cualquiera con Coadd puede encontrar.

### Lo más importante

- **Tus conversaciones quedan solo en tu PC** (`%LOCALAPPDATA%\Coadd`). No hay cuentas, publicidad ni telemetría.
- **En una red pública, la app nunca manda tu texto:** tu PC lo convierte en números, calcula el primer y el último paso del modelo y elige cada palabra. Las otras PC reciben solo números intermedios, de los que **alguien con conocimientos técnicos puede reconstruir tu texto casi por completo**. No escribas en una red lo que no le contarías a quienes la integran.
- En una red privada, si usás el modo texto, la PC que recibe tu pedido lo ve completo.

### Qué guarda Coadd en tu PC

Conversaciones, tu identidad de red (una clave generada en tu PC, sin nombre ni correo), las partes del modelo que bajaste, tus ajustes y registros técnicos (no incluyen el texto de los pedidos). Si sos anfitrión de una red pública, además: miembros admitidos y bloqueados, cuánto aportó cada uno y un registro de qué PC calculó cada parte de cada respuesta y el resultado de cada control. Ese registro no tiene texto: el resumen por miembro se guarda 30 días, el detalle ocupa como mucho unos 20 MB y lo más viejo se reemplaza solo, y todo se puede borrar en Ajustes.

### Qué sale de tu PC

1. **Red de equipos.** El tráfico entre PC va cifrado. Por defecto pasa por el relay compartido del proyecto (servidor en Hetzner, `2.29.186.152`), que ve direcciones IP, tamaño y momento del tráfico, pero no el contenido, y no guarda IPs en sus registros. Cuando dos PC logran conectarse directo, **cada una ve la IP de la otra**.
2. **Directorio de redes públicas** (mismo servidor). Solo si publicás una red: el identificador de tu PC en la red, el nombre, país y ciudad si los ponés, el modelo (nombre, cuantización, tamaño, contexto, código de control y enlace a su ficha), la velocidad medida, nodos, plazas y versión. No se publica tu IP. La ficha la ve cualquier usuario de Coadd y se borra sola 90 segundos después de que dejás de publicarla. Cuando buscás redes, el servidor ve tu IP como en cualquier consulta.
3. **Entrar a una red pública.** El anfitrión ve el identificador de tu PC y tu demora, y puede aceptarte, rechazarte o expulsarte.
4. **Controles de calidad.** El anfitrión recalcula al azar partes del trabajo de otras PC para detectar equipos rotos o que no calculan; no detecta a un equipo que altere la respuesta con sutileza. Con modelos grandes, si al anfitrión no le alcanza la memoria, la app muestra «sin verificar» en esos nodos y la red funciona igual.
5. **Decodificación especulativa.** Un modelo chico propone varias palabras y el grande las confirma de una vez. En modo privado corre en tu PC y solo agrega más números intermedios por paso. Con modelos grandes la respuesta es equivalente, pero puede cambiar alguna palabra cuando dos opciones están casi empatadas.
6. **Otras descargas.** Modelos desde su sitio de origen (por ejemplo Hugging Face), el archivo firmado de avisos `coadd-remoto.json` (se puede apagar en Ajustes) y el juego opcional desde GitHub: esos sitios ven tu IP, como en cualquier descarga.

### Qué usa de tu equipo

CPU, memoria y red solo mientras aportás, con el tope que elijas. Coadd no mina criptomonedas.

### Contenido de otros usuarios y de la IA

Los nombres de las redes los escriben sus anfitriones y las respuestas las genera un modelo de IA, que puede equivocarse o producir contenido inapropiado. Podés denunciar una red o una respuesta con el botón «Denunciar»: se abre tu programa de correo con un mensaje armado y vos decidís si lo mandás. Revisamos las denuncias y podemos quitar redes del directorio. Normas: [normas.html](normas.html).

### Tus derechos

Lo que está en tu PC lo controlás vos: borrar conversaciones y registros desde la app, desinstalar y borrar la carpeta de datos. Lo del directorio se borra solo al dejar de publicar; también podés pedir acceso o baja por correo. Base legal del directorio: tu decisión de publicar la red.

### Menores

Coadd no está dirigido a menores de 16 años.

### Cambios

Se publican acá con fecha nueva y se avisan en la app.

## Privacy Policy {#en}

Published by: **Fastersing** · Contact: coadd.fastersing@gmail.com

**Coadd** is a Windows program that pools ordinary computers to run an AI model that doesn't fit in any one of them. You can use private networks (by invitation, with a key) or public networks that anyone with Coadd can find.

### The key points

- **Your conversations stay only on your PC** (`%LOCALAPPDATA%\Coadd`). No accounts, ads or telemetry.
- **In a public network, the app never sends your text:** your PC turns it into numbers, runs the model's first and last steps and picks each word. The other PCs receive only intermediate numbers, **from which someone with technical knowledge can reconstruct your text almost completely**. Don't type into a network anything you wouldn't tell the people in it.
- In a private network, if you use text mode, the PC that receives your request sees it in full.

### What Coadd stores on your PC

Conversations, your network identity (a key generated on your PC, with no name or email), the model parts you downloaded, your settings and technical logs (they don't include request text). If you host a public network, also: admitted and blocked members, how much each one contributed, and a log of which PC computed each part of each answer and the result of each check. That log contains no text: the per-member summary is kept for 30 days, the detail takes at most about 20 MB and the oldest part is overwritten automatically, and all of it can be deleted in Settings.

### What leaves your PC

1. **Network of computers.** Traffic between PCs is encrypted. By default it goes through the project's shared relay (a Hetzner server, `2.29.186.152`), which sees IP addresses and the size and timing of traffic, but not its content, and does not store IP addresses in its logs. When two PCs manage to connect directly, **each one sees the other's IP address**.
2. **Public network directory** (same server). Only if you publish a network: your PC's network identifier, the name, country and city if you add them, the model (name, quantization, size, context, checksum and link to its page), measured speed, nodes, slots and version. Your IP is not published. Any Coadd user can see the listing, and it disappears 90 seconds after you stop publishing. When you search for networks, the server sees your IP, as with any request.
3. **Joining a public network.** The host sees your PC's identifier and your latency, and can accept, reject or remove you.
4. **Quality checks.** The host randomly recomputes parts of other PCs' work to catch broken or idle machines; it does not catch a machine that subtly alters the answer. With large models, if the host lacks free memory, the app shows "not verified" on those nodes and the network keeps working.
5. **Speculative decoding.** A small model proposes several words and the large one confirms them at once. In private mode it runs on your PC and only adds more intermediate numbers per step. With large models the answer is equivalent, but a word may change when two options are almost tied.
6. **Other downloads.** Models from their source site (for example Hugging Face), the signed notice file `coadd-remoto.json` (can be turned off in Settings) and the optional game from GitHub: those sites see your IP, as with any download.

### What it uses from your computer

CPU, memory and network only while you contribute, up to the limit you set. Coadd does not mine cryptocurrency.

### Content from other users and from the AI

Network names are written by their hosts, and answers are generated by an AI model that can be wrong or produce inappropriate content. You can report a network or an answer with the "Report" button: your email program opens with a prepared message, and you decide whether to send it. We review reports and may remove networks from the directory. Rules: [normas.html](normas.html).

### Your rights

You control what is on your PC: delete conversations and logs from the app, uninstall, and delete the data folder. Directory data disappears when you stop publishing; you can also request access or removal by email. Legal basis for the directory: your choice to publish the network.

### Children

Coadd is not directed at children under 16.

### Changes

Published here with a new date and announced in the app.

---

Contacto / Contact: [coadd.fastersing@gmail.com](mailto:coadd.fastersing@gmail.com)
