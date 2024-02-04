## Práctica 5.2

Instalamos el servicio evolution:

`apt-get install evolution`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/580c32be-3204-4b6e-9890-7fe57a8c897f)

Instalamos el servicio Postfix:

`apt install postfix`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/62d3452e-38fc-44d5-8fb4-fde4eb928856)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/48461e78-a87a-44d3-9692-28e4f7434a7b)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/417fec26-9056-4d81-b02d-8dcce827f448)

Instalamos el paquete Mailutils:

`apt install maiutils`
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/75c43308-84bd-4956-9cac-e42b86337b2d)

Creamos los usuarios mortadelo, filemon, diego y david:
`adduser mortadelo`

Comprobamos que funciona el servicio dns:

`nslookup linux.tema5.abel.org`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6fb21a3f-f55c-4876-844b-765489463841)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a9067679-2d9f-4df5-a27f-d976f9b68748)

Mandamos un mensaje de mortadelo a filemon:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/64761594-f46f-40b5-964a-fa6b15cffdeb)

su filemon

`cd /var/mail`

`cat filemon`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ff7ad943-334f-4fc1-87fd-db16410dd3e4)

Sincronizamos las cuentas de diego y david en evolution:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0ef6297a-61fb-4659-afe1-efd95ae2d863)

En receptor de correo ponemos ninguno:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2cee844c-17c8-475a-b515-192c8478a90e)

En “Envío de correo” se selecciona “El servidor requiere autenticación” y “STARTTLS”. Poner puerto “25” y clicar en “Comprobar tipos soportados”.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ae0bbe74-64c6-41fb-9ab8-b37205ebd141)

Enviamos mail de david a diego:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/56df71f8-829b-49a3-909e-b041ee6f1477)

Desde terminal entramos en diego:

`cd /var/mail`
`cat diego`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d8780b2f-d330-4723-b303-7e8ff67eca75)

## Práctica 5.3

`telnet localhost 25`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b1a8317-d728-4120-b55c-8a5a5c231b1a)

EHLO:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1b816857-7da4-4da6-b8d9-ed8f8b1e0549)

MAIL FROM:<mortadelo@tema5.abel.org>

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ed25b735-3c38-4f1c-b928-d68ba1288e25)

RCPT TO:<david@tema5.abel.org>

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f73634bd-b518-480e-bfd0-55855a139a5c)

DATA:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e382c449-0a59-4c28-bb70-314cd2dff529)

SUBJECT:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0ca81b8e-14ee-4a56-9347-ab581d215d13)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/81297b04-1195-4e0c-9557-923150ad81fe)

## PRACTICA 5.4

`cd /etc/postfix`


![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c608f478-b524-4eec-b258-54958e9242ec)

`gedit main.cf`

Saludará a los clientes con el mensaje: 

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d7fb194e-7988-4448-b97d-7b708bfe7b94)

Gestionará el dominio tunombre.net como local:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3e789067-9a34-46c3-be22-314692577ce7)


Solo permitirá el reenvío de correos enviados desde la red 180.180.X.0/16 y desde el equipo local. (Lo realicé en casa, por lo que la ip en este caso es 192.168.x.0/24)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2ac9a9a3-a04b-484d-9576-2105d9912a42)

Los buzones de los usuarios se almacenan en formato maildir en el directorio Maildir dentro del home de cada usuario y su tamaño máximo será de 1 GBytes. Y el tamaño máximo de los mensajes de correo será de 5 MBytes.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d8dd156e-c230-440a-aa23-c411511d0a90)

Reiniciamos el servicio postfix:

`systemctl reload postfix`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/067d3c58-8149-40ee-be92-c234b657e92a)

Ahora vamos al gestor de correos evolution y añadimos la cuenta de David y de Diego para que permitan conexiones SMTP y conexiones SMTPS en el puerto 25 usando STARTTLS (usará un certificado digital autofirmado).

Ya tenemos las cuentas creadas de antes, por lo que mando un mail de diego a david:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6cabe1bc-2154-42bd-9a4e-01a3acbf8e0a)

Comprobamos que en evolution no puede ver el correo pero si en su carpeta de maildir:

su david

`cd /home/david/Maildir/new`

Y hacemos un cat al archivo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5a197114-b47f-4191-b807-c4ad05def08d)

## Práctica 5.5

Instalación y configuración del servidor Dovecot POP/IMAP en Linux.

`apt install dovecot-imapd dovecot-pop3d`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d4226371-9bea-40b4-9b36-63a6df078463)

`cd /usr/share/dovecot/`

`gedit dovecot-openssl.cnf`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2dcdefe1-ddb5-41e1-9e3a-a3a10097e9a7)

Creamos el siguiente directorio:

`mkdir /etc/dovecot/ssl`

`./mkcert.sh`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/31d0bfc2-10d9-482f-b689-e6ba9f487d2c)

Configura el servidor Dovecot POP/IMAP en Linux con las siguientes configuraciones:

`cd /etc/dovecot/conf.d/`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/021b4410-0510-4f62-b336-7ebdb542fba8)

Permitirá a los usuarios de la red virtual acceder a sus buzones de correo. Para ello hay que configurar el parámetro mail_location en el fichero /etc/dovecot/conf.d/10-mail.conf para que recoja los correos de la ruta maildir del home de cada usuario (tal y como se configuró el servidor smtp):

`gedit 10-mail.conf`

Comentamos la línea 30 y descomentamos la 24:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/da5100ce-3600-4e9f-a862-1e639d8ddb97)

Solo se permitirán conexiones seguras:

`gedit 10-ssl.conf`

Comprobamos que la línea 12 y 13 existen:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/91073778-a9e1-4cf9-b2a5-47ee1271a3b5)

Comprobar que existen los siguientes ficheros:

`cat /etc/dovecot/private/dovecot.pem`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8b29c147-d3f0-4c93-9267-5981d759f0bb)

`cat /etc/dovecot/private/dovecot.key`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c2b373d1-6fba-4a69-b8d1-9c31ce9964a2)

Los métodos de autenticación permitidos serán PLAIN y LOGIN:

`gedit 10-auth.conf`

Descomentamos la línea 10 y ponemos no:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/33b141a4-0e52-4d89-8c78-540307c1022c)

Reiniciamos el servicio postfix:

`systemctl reload postfix`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/067d3c58-8149-40ee-be92-c234b657e92a)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b922bee0-9de5-472e-8da2-9a7fc29ae7d1)

Sincronizamos las cuentas de david y diego en evolution:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/187969f5-6242-4a27-ac99-8bf8003cbace)

Y aceptamos el certificado de forma temporal:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/48bb5663-e049-4c21-b390-2fc7298c39f6)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1f4634e6-0530-403f-834b-161643ee47b1)

Verifica que david tienen correos electrónicos entrantes en su buzón en su directorio Maildir, y que también puede visualizarlos a través de Evolution:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/37320882-c52c-4de8-b005-b4cb1b3faa3d)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/53370dc1-41dc-49de-ba61-c62614e5ac0e)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c665818f-6846-49f7-bb59-a09b0bdd1d31)

Y listo.




