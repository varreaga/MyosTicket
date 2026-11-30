<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mihelpdesk/marca/mihelpdesk-logo-oscuro.png">
    <img src="assets/mihelpdesk/marca/mihelpdesk-logo.png" alt="MiHelpdesk" width="260">
  </picture>
</p>

Configurar el correo
====================

Con el correo configurado, los clientes pueden **abrir solicitudes
escribiendo a una dirección** (por ejemplo `soporte@tuempresa.com`). Cada
correo nuevo se convierte en una solicitud. Si el cliente responde un
correo de una solicitud, su respuesta se agrega a esa misma solicitud.

Hacen falta tres cosas:

1. **Entrada:** el sistema lee un buzón por IMAP.
2. **Salida:** el sistema envía las respuestas por SMTP desde esa misma
   dirección, para que el cliente conteste al buzón correcto.
3. **Revisión automática:** algo que le diga al sistema cada pocos minutos
   que revise el buzón.

Esta guía usa **Gmail**. Con otro proveedor los pasos son iguales: cambian
el servidor, el puerto y la forma de crear la contraseña.

---

1. Preparar la cuenta
---------------------

**Usa una cuenta solo para el sistema.** El sistema convierte en solicitud
**cada correo no leído** de la carpeta que lee, responde automáticamente a
quien lo envió y mueve el correo al terminar. Si lee una bandeja personal,
convertirá en solicitudes boletines, avisos y correos personales.

En Gmail:

1. Activa la **verificación en dos pasos**
   (Cuenta de Google → Seguridad).
2. Crea una **contraseña de aplicación** en
   <https://myaccount.google.com/apppasswords>, con el nombre `MiHelpdesk`.
   Google muestra una clave de 16 letras, una sola vez: guárdala.
   El sistema usa esa clave, nunca tu contraseña normal.
3. Crea dos **etiquetas**: `MiHelpdesk` (lo que el sistema lee) y
   `MiHelpdesk-procesados` (adonde mueve lo que ya convirtió).

### Si tienes que usar una cuenta que también recibe otros correos
Gmail entrega en la misma cuenta lo que llega a `tucuenta+algo@gmail.com`.
Usa esa dirección para el sistema y crea un **filtro** que separe esos
correos:

1. Gmail → ⚙️ → Ver todos los ajustes → **Filtros y direcciones
   bloqueadas** → Crear un filtro.
2. En **Contiene las palabras**:
   `deliveredto:tucuenta+mihelpdesk@gmail.com`
   (con el campo *Para* a veces no detecta las direcciones con `+`).
3. Acciones: ✅ **Omitir Recibidos (Archivarlo)** y ✅ **Aplicar la
   etiqueta: MiHelpdesk**.

Gmail no siempre aplica filtros a los correos que te mandas a ti mismo:
prueba desde **otra cuenta**.

### Microsoft 365, Outlook y Hotmail
Microsoft ya no permite entrar con contraseña (autenticación básica).
Hace falta OAuth2, con el complemento de autenticación de osTicket. Esa
configuración todavía no está probada en MiHelpdesk.

---

2. Dar de alta el correo en MiHelpdesk
--------------------------------------

**Administración → Correos electrónicos → Añadir nuevo Email.**

**Pestaña Cuenta**

| Campo | Valor |
|---|---|
| Correo Electrónico | la dirección que usarán los clientes |
| Nombre de Email | por ejemplo `Soporte` |
| Departamento, Prioridad, Temas de ayuda | los que tendrán las solicitudes que lleguen por correo |
| Respuesta automática | casilla **sin marcar** (marcarla la *desactiva*) |

Guarda. Después de guardar aparecen las otras pestañas.

**Pestaña Buzón Remoto** (entrada)

| Campo | Gmail |
|---|---|
| Nombre de host | `imap.gmail.com` |
| Número de puerto | `993` |
| Carpeta De Correo | `MiHelpdesk` (o `INBOX` si la cuenta es solo para el sistema) |
| Protocolo | `IMAP` |
| Autenticación | Autenticación Básica → **Configuración**: tu correo de Gmail **sin** el `+algo`, y la contraseña de aplicación **sin espacios** |
| Estado | **Habilitar** (primero guarda con la autenticación configurada) |
| Frecuencia de obtención | `2` a `5` minutos |
| Emails por búsqueda | `10` a `30` |
| Emails obtenidos | **Archivar - Mover al directorio** → `MiHelpdesk-procesados`. No uses *Borrar* hasta que todo funcione |

**Pestaña Saliente (SMTP)** (salida)

| Campo | Gmail |
|---|---|
| Nombre de host | `smtp.gmail.com` |
| Número de puerto | `587` |
| Autenticación | Autenticación Básica, con el mismo usuario y contraseña de aplicación |
| Estado | **Habilitar** |

Sin SMTP, el sistema intenta enviar con el programa de correo del
servidor (Sendmail). Si no está configurado, en *Registros del Sistema*
aparece «Error de Mailer: No se puede enviar un correo electrónico a
través de Sendmail».

---

3. Usar el correo en el departamento
------------------------------------

**Agentes → Departamentos → (el departamento)**:

* **Email saliente**: el correo nuevo. Así salen por él las
  respuestas de los agentes.
* **Email de respuesta automática**: el correo nuevo.
* Respuesta automática de nueva solicitud: casilla **sin marcar**.

Para que las **alertas** a los agentes (nueva solicitud, solicitud
vencida…) también salgan por este correo: **Administración → Correos
electrónicos → Configuración → Correo electrónico de alerta por defecto**.

**Administración → Configuración → Solicitudes → Respuesta automática**:
marca **Nueva solicitud: Propietario de la solicitud** y, si quieres que el
cliente reciba confirmación de sus respuestas, **Nuevo mensaje: Remitente**.

---

4. Revisión automática del buzón
--------------------------------

**Administración → Correos electrónicos → Configuración → Correos
entrantes → Buscar correo electrónico**: ✅ **Habilitar**.

Hay dos formas de que el sistema revise el buzón:

### Auto-cron (para pruebas)
✅ **Buscar en auto-cron**, en la misma línea. El sistema revisa el buzón
**solo mientras algún agente tiene el panel abierto**. Sirve para probar.
En producción, los correos que lleguen de noche no se procesan hasta que
alguien entre al panel.

### Tarea programada (para producción)
Desmarca *Buscar en auto-cron* y programa el archivo `api/cron.php` para que
se ejecute cada 2 a 5 minutos.

**Debian / Ubuntu.** Crea `/etc/cron.d/mihelpdesk` con una línea:

    */2 * * * * www-data /usr/bin/php /var/www/myosticket/api/cron.php

**Windows (XAMPP).** Abre el **Programador de tareas → Crear tarea**:

* *General*: nombre `MiHelpdesk cron`; «Ejecutar tanto si el usuario
  inició sesión como si no».
* *Desencadenadores*: Diariamente, «Repetir la tarea cada **5 minutos**»
  durante **Indefinidamente**.
* *Acciones*: Iniciar un programa.
  - Programa: `C:\xampp\php\php.exe`
  - Argumentos: `C:\xampp\htdocs\myosticket\api\cron.php`

Para probarlo a mano: `php api/cron.php` en la carpeta del sistema. No debe
mostrar nada.

---

5. Probar
---------

1. Desde **otra cuenta**, escribe a la dirección del sistema.
2. En 2 a 5 minutos aparece la solicitud en la cola, el correo pasa a
   `MiHelpdesk-procesados` y al remitente le llega la respuesta automática
   con el número.
3. Responde desde el panel: al cliente le llega la respuesta.
4. Contesta ese correo desde la cuenta del cliente: la respuesta se agrega
   a la misma solicitud.

### Si algo no funciona
Revisa **Administración → Estado del sistema → Registros del Sistema**.

| Síntoma | Causa probable |
|---|---|
| No se crean solicitudes | *Buscar correo electrónico* desactivado; buzón en *Deshabilitar*; la carpeta no se llama igual que la etiqueta; no hay auto-cron ni tarea programada |
| Error de autenticación | se usó la contraseña normal en lugar de la de aplicación, o el usuario lleva el `+algo` |
| Error de Mailer / Sendmail | el correo no tiene SMTP configurado (pestaña Saliente) |
| La respuesta al cliente no llega | el departamento sigue usando otro *Email saliente* |
| No llega la respuesta automática | está desactivada en Configuración → Solicitudes → Respuesta automática, en el departamento o en el correo |

---

6. Desactivar (al terminar las pruebas)
---------------------------------------

1. En el correo: **Buzón Remoto → Estado: Deshabilitar** (o borra el
   correo). Cambia el departamento a su correo anterior.
2. En **Configuración** de correos: desmarca *Buscar correo electrónico*.
3. En Google: **borra la contraseña de aplicación**. Es el paso
   importante: esa clave da acceso a la cuenta.
4. En Gmail, si quieres: borra el filtro y las etiquetas.
