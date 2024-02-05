## Práctica 5.2

Instalamos el servicio evolution:

``` console
apt-get install evolution
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/580c32be-3204-4b6e-9890-7fe57a8c897f)

Instalamos el servicio Postfix:

``` console
apt install postfix
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/62d3452e-38fc-44d5-8fb4-fde4eb928856)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/48461e78-a87a-44d3-9692-28e4f7434a7b)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/417fec26-9056-4d81-b02d-8dcce827f448)

Instalamos el paquete Mailutils:

```console
apt install maiutils
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/75c43308-84bd-4956-9cac-e42b86337b2d)

Creamos los usuarios mortadelo, filemon, diego y david:
```console
adduser mortadelo
```

Comprobamos que funciona el servicio dns:
```console
nslookup linux.tema5.abel.org
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6fb21a3f-f55c-4876-844b-765489463841)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a9067679-2d9f-4df5-a27f-d976f9b68748)

Mandamos un mensaje de mortadelo a filemon:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/64761594-f46f-40b5-964a-fa6b15cffdeb)

```console
su filemon
```
```console
cd /var/mail
```
```console
cat filemon
```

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

```console
cd /var/mail
```
```console
cat diego
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d8780b2f-d330-4723-b303-7e8ff67eca75)

## Práctica 5.3

```console
telnet localhost 25
```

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

## Práctica 5.4

```console
cd /etc/postfix
```


![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c608f478-b524-4eec-b258-54958e9242ec)

```console
gedit main.cf
```

Saludará a los clientes con el mensaje: 

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d7fb194e-7988-4448-b97d-7b708bfe7b94)

Gestionará el dominio tunombre.net como local:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3e789067-9a34-46c3-be22-314692577ce7)

Solo permitirá el reenvío de correos enviados desde la red 180.180.X.0/16 y desde el equipo local. (Lo realicé en casa, por lo que la ip en este caso es 192.168.x.0/24)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2ac9a9a3-a04b-484d-9576-2105d9912a42)

Los buzones de los usuarios se almacenan en formato maildir en el directorio Maildir dentro del home de cada usuario y su tamaño máximo será de 1 GBytes. Y el tamaño máximo de los mensajes de correo será de 5 MBytes.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d8dd156e-c230-440a-aa23-c411511d0a90)

Reiniciamos el servicio postfix:

```console
systemctl reload postfix
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/067d3c58-8149-40ee-be92-c234b657e92a)

Ahora vamos al gestor de correos evolution y añadimos la cuenta de David y de Diego para que permitan conexiones SMTP y conexiones SMTPS en el puerto 25 usando STARTTLS (usará un certificado digital autofirmado).

Ya tenemos las cuentas creadas de antes, por lo que mando un mail de diego a david:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6cabe1bc-2154-42bd-9a4e-01a3acbf8e0a)

Comprobamos que en evolution no puede ver el correo pero si en su carpeta de maildir:

```console
su david
```
```console
cd /home/david/Maildir/new
```

Y hacemos un cat al archivo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5a197114-b47f-4191-b807-c4ad05def08d)

## Práctica 5.5

Instalación y configuración del servidor Dovecot POP/IMAP en Linux.

```console
apt install dovecot-imapd dovecot-pop3d
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d4226371-9bea-40b4-9b36-63a6df078463)

```console
cd /usr/share/dovecot/
```
```console
gedit dovecot-openssl.cnf
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2dcdefe1-ddb5-41e1-9e3a-a3a10097e9a7)

Creamos el siguiente directorio:

```console
mkdir /etc/dovecot/ssl
```

```console
./mkcert.sh
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/31d0bfc2-10d9-482f-b689-e6ba9f487d2c)

Configura el servidor Dovecot POP/IMAP en Linux con las siguientes configuraciones:

```console
cd /etc/dovecot/conf.d/
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/021b4410-0510-4f62-b336-7ebdb542fba8)

Permitirá a los usuarios de la red virtual acceder a sus buzones de correo. Para ello hay que configurar el parámetro mail_location en el fichero /etc/dovecot/conf.d/10-mail.conf para que recoja los correos de la ruta maildir del home de cada usuario (tal y como se configuró el servidor smtp):

```console
gedit 10-mail.conf
```

Comentamos la línea 30 y descomentamos la 24:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/da5100ce-3600-4e9f-a862-1e639d8ddb97)

Solo se permitirán conexiones seguras:

```console
gedit 10-ssl.conf
```

Comprobamos que la línea 12 y 13 existen:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/91073778-a9e1-4cf9-b2a5-47ee1271a3b5)

Comprobar que existen los siguientes ficheros:

```console
cat /etc/dovecot/private/dovecot.pem
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8b29c147-d3f0-4c93-9267-5981d759f0bb)

```console
cat /etc/dovecot/private/dovecot.key
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c2b373d1-6fba-4a69-b8d1-9c31ce9964a2)

Los métodos de autenticación permitidos serán PLAIN y LOGIN:

```console
gedit 10-auth.conf
```

Descomentamos la línea 10 y ponemos no:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/33b141a4-0e52-4d89-8c78-540307c1022c)

Reiniciamos el servicio postfix:

```console
systemctl reload postfix
```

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

## Práctica 5.6

Cliente webmail Roundcube en Linux:

En primer lugar configuramos un nuevo alias en nuestra zona dns:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4f589377-ca5f-4a9b-88f0-c4d15d9a8d27)

Y comprobamos que funciona:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/baa152a0-2b16-4d5e-aa35-576271aa2151)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4e4401a3-80eb-4592-b9c3-9690e605f23b)


Vamos a instalar MariaDB y vamos a configurarlo:

```console
apt install mariadb-server
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/12f2ca05-787a-4949-a806-6f931e8b59cd)

```console
mysql -u root -p
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c521ff36-e628-4018-b072-34153c213dec)

```console
create database roundcubedb default character set utf8 collate utf8_general_ci;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fb1c57c4-653e-4072-b6ba-da7dbc13d35f)

```console
create user dbuser@localhost identified by 'alumno';
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dfd47299-dbdc-4254-aefa-388b7085b14a)

```console
grant all privileges on roundcubedb.* to dbuser@localhost;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8e4ab76e-cea7-44c1-b88e-5c7c0f9f05a2)

```console
flush privileges;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4c25b977-8316-406f-bca2-f5575c18d85e)

```console
exit
```
Ahora instalamos apache2 y luego php php8.1:

```console
apt install apache2
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f235c756-d48a-4c43-b898-2d5866276e5c)

```console
apt install php php8.1-gd php8.1-common php8.1-phpdbg php-imagick php8.1.imap php8.1.xml php8.1-opcache php8.1-mbstring php8.1-curl php8.1-zip php8.1-bz2 php8.1-intl php-mysql
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/993d9571-8f1c-444e-9a80-81fca68eda93)

*Nota: si diese algún error y no encontrase alguno de los paquetes, se instalan de uno en uno y listo.

Vamos a la carpeta de sites-available:

```console
cd /etc/apache2/sites-available/
```

Hacemos un cp del archivo base:

```console
cp 000-default.conf webmail.conf
```

Y ahora editamos el nuevo archivo:

```console
gedit webmail.conf
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2cfa4875-aac2-4e56-9a18-bb705b1e37eb)

```console
a2ensite webmail.conf
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/daa076ca-c08a-4c12-b54a-7ac76e71978d)

Ahora debemos reiniciar el servicio de apache2:

```console
systemctl reload apache2
```

Vamos a un navegador y descargamos roundcube:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/558b29a0-c9e6-4b89-a290-571bf5332089)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cc4ad41c-1acf-483f-86f0-6cebbeb84530)

Ahora lo descomprimimos con el comando:

```console
tar -xf roundcubemail-1.6.6-complete.tar.gz 
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/87b07a36-2f0f-4e09-8c80-60bef3cc6190)

Y ahora creamos en /var/www una carpeta llamada roundcube y metemos los archivos descomprimidos en ella:

```console
mv roundcubemail-1.6.6/* /var/www/roundcube/
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/90813aaa-1bb7-4e41-8376-1d1cd5303dee)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3ae6c394-05fd-4869-8624-4782497ddb42)

Ahora ponemos el comando para abrir el mysql:

```console
 mysql -u dbuser -p roundcubedb < /var/www/roundcube/SQL/mysql.initial.sql 
```

Ahora vamos a un navegador y buscamos:

http://webmail.tema5.abel.org/installer/

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bea0a23c-af68-4d7f-a2a4-3e77dfc7e857)

Nos sale la instalación de roundcube.
Comprobamos que no haya nada en rojo y damos a siguiente.

Después tenemos que configurar la base de datos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1e262abb-a494-42b9-9549-dc607be8c100)

Configuramos también el servicio imap y el smtp:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b06f8453-330d-4965-b2c6-43bac2b466a8)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/399a06b8-8ddb-4b2d-a105-fc734a6f9f55)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e3297d02-8287-4691-acfa-348b0b714276)

Confirmamos que podemos entrar con Diego:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b51a904e-aa27-47e8-ab74-3db31895a226)

Puede ver los correos:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/50de8c93-7e46-4894-a1d5-e3fdd1f5d758)

## Práctica 5.7

Instalación y configuración del servidor hMailServer en Windows

Se instala .NET Framework en el servidor hMailServer

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1b2dd75b-3dee-445c-89ee-7c770266ed4c)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f84fba21-7aa0-4ce8-8fec-219a66e07461)

A continuación, instalamos hMailServer:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/12153ff1-93c3-41fb-9894-557a4770f01a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a3a15a08-dc09-4109-85bf-d16587ea7aab)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/85f64396-22f6-47e5-9739-adeba3de4bd1)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ca031232-1265-421f-90b0-175cdeb4dca1)

Instala y configura el servidor hMailServer con las siguientes configuraciones:

El servidor SMTP saludará a los clientes con el mensaje “WS2022.tunombre.net ESMTP hMailServer (Windows)”.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cc498770-7d7f-41d0-ba94-9120f24e90f0)

Gestionará el dominio tunombre.net como local:
Vamos a domain --> add:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2c877ec6-270d-4eb8-b2ad-42c576314745)

El tamaño máximo de los mensajes de correo será de 5 MBytes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a706f9cf-8f52-4cf2-a214-5b76defdbdb5)

Se crearán las cuentas de correo y los buzones tendrán un tamaño máximo de 1GBytes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/000a4f63-1791-40a2-9f33-eff5bfdf513a)

Hacemos lo mismo con Zape.

Solo permitirá el reenvío de correos enviados desde la red 180.180.X.0/16 y desde el equipo local.
-Establecer el rango de IPs y no permitir las conexiones POP3:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a0fdf487-fa32-4fe6-a707-e0977a6f57ea)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cadecb11-de6f-435c-ab62-0cea0d5e8a49)

Permitirá conexiones SMTP en el puerto 25:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/74a7cc01-0fab-456c-bdca-e6df312978c7)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b18937c6-8862-4dd5-8a4b-b574c298ffdb)

Se requerirá autenticación SMTP para enviar correos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f4683ff2-f462-4202-ac68-1b397c8a55e6)

Permitirá a los usuarios de la red virtual acceder a sus buzones de correo usando el protocolo IMAP (no estará disponible POP):

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/00e62cd7-cfa8-4c52-957e-089ec3d60c79)

Desactivamos el Auto-ban porque puede dar problemas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d2408681-83b3-4a0f-8588-54b144ad2daa)

Configura tu servidor DNS para que resuelva smtp.tunombre.net e imap.tunombre.net.
-En el servidor DNS creamos una zona nueva:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5a38ff34-d750-4e81-ac37-4a9ea418549c)

Sincronizamos las cuentas de Zipi y Zape en Evolution:

Desactivar Firewall hMailServer:

Sincroniza las cuentas de correo de zipi y zape en mozilla thunderbird y envía un correo electrónico de zipi a zape y otro de zape a zipi.
Verifica que ambos usuarios tienen correos electrónicos entrantes y pueden visualizarlos a través de mozilla thunderbird.
-Configuramos SSL para poder utilizar Thunderbird.
-Requerir SSL en la red local y my computer:

Requerir SSL en la red local y my computer:

Hay que generar un certificado SSL y agregarlo:

-Activamos STARTTLS en Evolution y ya podemos enviar correos con SSL:

Instalamos Thunderbird y configuramos la cuenta del usuario zape:






