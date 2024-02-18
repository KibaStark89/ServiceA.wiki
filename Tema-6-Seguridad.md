## PRACTICA 6.1

1. Inicia sesión en Windows 10 y abre el centro de redes y recursos compartidos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9b2e4bb2-7281-4d63-8635-a486449d4bfb)

2. En la parte izquierda pincha en Cambiar configuración del adaptador:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/78646bb2-8a09-4b17-929f-5285a2f7e783)

3. En la siguiente ventana saca el menú́ oculta pulsado la tecla ALT. Una vez visible ve a Archivo → Nueva conexión entrante:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b92a7060-4377-4589-b08d-00db39c07e89)

4. A continuación, se iniciará un asistente en el que el primer paso será indicar los usuarios que tendrán acceso a la VPN. Pincha en Agregar a alguien:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dcd76ff2-daca-4f12-93a4-861394c0fea8)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/775f2f5e-20b2-49d9-a79f-5bad18038b58)

5. Ingresa los datos del nuevo usuario como son Nombre de usuario, nombre completo y contraseña:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5cd9c207-dcd8-48c7-b0d1-27cda1d17770)

6. Una vez agregado marca la casilla del usuario creado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b3e681db-4804-462a-9deb-0df11e2c5a97)

7. El siguiente paso especificara donde se realizan las conexiones. Selecciona A través de Internet:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f5e85ce4-d418-4355-8697-b36202167fc6)

8. A continuación, selecciona la opción Protocolo de Internet versión 4 y posteriormente pincha en propiedades:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cc82a5ff-bc2c-47fb-adaa-580a22869a05)

9. En este paso se configurará el acceso a la red y el rango de direcciones IP:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fa0942cd-fb1d-4efa-864c-d7563293e428)

10. Pincha en permitir acceso y en el siguiente paso pincha en cerrar:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a74b8051-abe1-49c4-a882-6d02d134bd64)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8f23df98-1038-4483-a3a3-468c12f8e267)

11. Abre una máquina cliente y accede a Centro de redes y recursos compartidos. Dentro pincha sobre Configurar una nueva conexión de red.
12. Al abriste el asistente da la opción de elegir entre diversos tipos de conexión, en esta caso elige Conectarse a un área de trabajo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5a6ca5dc-f742-4e51-9e5f-c484123ef439)

13. En el siguiente paso elige Usar mi conexión a Internet:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e27f76ff-ce27-4386-bb5d-a8809a5c2af6)

14. En la siguiente ventana indica la dirección IP del servidor VPN y un nombre:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dfaa2dfd-8b4d-4421-bb74-e6c067f898b8)

15. Finalmente accede con el nombre de usuario y contraseña:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/66d827e9-e6dc-4e28-b94e-7136b7e61ccb)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/95e15f7b-c574-43f9-8a76-facb85d06e1d)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1d4b8b86-86dd-47c0-adc9-efec28f717e4)

* Ya estamos conectados a la VPN pero para poder acceder a Internet tenemos que seguir los siguientes pasos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/596257a1-fe55-4bb8-b1dc-cec30f1bcfee)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ea54178b-0e66-4d2d-a644-d5a827b64036)

* Hacemos clic en opciones avanzadas y desmarcamos “Usar la puerta de enlace predeterminada”.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9ed300a6-a3ee-4ac3-8792-b0a25208967c)

* Nos desconectamos de la VPN y nos volvemos a conectar, ya podemos acceder a Internet.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3a6463ea-aa4f-40df-8127-8addc23ac5ef)

## PRACTICA 6.2

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un servidor VPN pptpd en Linux. Comprueba el funcionamiento del servicio conectándote desde una máquina cliente al servidor VPN creado.
1. Inicia sesión en xubuntu y abre un terminal como root:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e2344520-6737-47a3-a028-84a97266767d)

2. Instala el paquete pptpd con apt-get install pptpd

```console
apt-get install pptpd
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/71c12db8-65f1-4abc-8e19-f17955fcced2)

3. Inicia la configuración editando el fichero /etc/pptpd.conf

```console
gedit /etc/pptpd.conf
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/050da32c-823a-4083-bf80-a80228ee7edb)

4. Al final del fichero incluye las líneas localip 180.180.XX.XX y remote ip 180.180.250.147, 180.180.250.148:

```sh
localip 192.168.61.20
remote ip 192.168.61.100-120
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/25f65d85-85e6-4a8d-ba1f-f457b7ecd8bf)

5. Añade un usuario a la VPN. Para ello modifica el archivo /etc/ppp/chap-secrets. Añade la siguiente línea.
Usuariovpn pptpd Password123 *

```console
gedit /etc/ppp/chap-secrets
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/54bf7672-d72c-43a4-9d76-5961c31f3b28)

Y añadimos:

```sh
david pptpd alumno *
diego pptpd alumno 192.168.61.200
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/eb394559-2401-47d6-9d76-b32628338259)

6. Edita el fichero /etc/sysctl.conf y descomenta la línea (28) net.ipv4.ip_forward=1

```console
gedit /etc/sysctl.conf
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a93c7c0a-dab5-4f9e-b724-a1589fe2808f)

```console
systemctl restart pptpd
```
```console
systemctl status pptpd
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/694561cd-9453-4919-bfaf-92a7ec335888)

7. Comprueba el funcionamiento conectando una maquina cliente
-Configuramos la conexión del cliente Linux:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/41c4d77c-69a0-406b-8189-d447a4857180)

-En red vamos a conexiones VPN y clicamos en “Añadir una conexión VPN”:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c4751297-ceba-4f39-bf83-c06d9304efb7)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d5d36ba5-8081-4136-b882-c5cd78c3f68f)

-Ponemos la IP del servidor VPN y el usuario creado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9e05ce19-b3ce-448d-b6f3-a86081fdbbd9)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1744154a-a01a-4ba3-9cc9-c8d289887a9b)

-Hacemos clic en “Avanzado” y marcamos las dos primeras casillas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b2792aa5-0094-44bb-b345-8adf1c530ed4)

-Guardamos y nos conectamos a la VPN:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/550c5399-570d-46e4-afd5-6ffc74be7766)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e5fe8b8f-a99b-452c-b1d0-45031c3aa151)

-No tenemos conexión a Internet:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5061e8e1-03dd-4f4c-a038-c24b32327595)

-Para poder conectarnos a Internet hay que editar la conexión VPN. En “Ajustes de IPv4” accedemos a “Rutas” y marcamos las dos casillas.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b171d47-b30e-44f9-b525-2c89afba86fc)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f5eef9ba-3c9c-46b1-80c9-19c2f3be7440)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8f884674-73d1-4a44-b931-7e15de469671)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/90efc118-a172-4dae-8a9d-3947dea64fc5)

-Ya tenemos acceso a Internet:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/07f71c4f-8161-422a-a746-02d4fe2bdfca)

-En cliente Windows:

-En el servidor VPN podemos ver las dos conexiones

## PRACTICA 6.3

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un servidor VPN en Windows Server 2012. Comprueba el funcionamiento del servicio conectándote desde una máquina cliente al servidor VPN creado.

1. En la maquina virtual de Windows server añade 2 interfaces de red:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/807b1d1c-0cbd-4447-8403-002d089b4e07)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2bb52776-2ec4-4809-af5d-1a7ef1afa07d)

2. Inicia sesión en Windows server como administrador y configura una dirección IP estática en ambas redes. Una de ella será la red LAN y la otra WAN

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/78da2634-ad06-46e4-a07b-b0f1880bdb29)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f649d643-1ff5-4591-af4b-5eb5a8fb884a)

3. Agrega la característica Acceso remoto desde el administrador de servidor. El resto de opciones se dejan por defecto

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/22beda6a-6c02-456a-9649-7fb6c74f904c)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9d15d98b-9a28-4967-bb6b-9ea67ed20def)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/59ac20f7-de29-4d13-bf22-446db754e96d)

4. Tras finalizar la instalación pincha sobre Abrir el Asistente para introducción
-El asistente aparece escondido en la esquina izquierda.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/63cc403b-52b4-43fe-96f7-d20cd09b764d)
5. Selecciona Implementar solo VPN.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a0603678-6e14-4b56-b444-bd46f1e4d77a)

6. Haz clic derecho sobre el servidor y pincha en Configurar y habilitar Enrutamiento y acceso remoto:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d2992d91-614d-4983-8ee8-b48f424b55ae)

7. Avanza por el asistente y selecciona Acceso a red privada virtual:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/76763d43-3f75-4442-a50a-8a59b1ea21af)

8. Selecciona la red WAN:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/64b49fd8-a243-4bcb-ae01-04a4aa0f3eb8)

9. Elige De un intervalo de direcciones especificado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1810190e-6b48-4e07-bbe5-04fe8db26abe)

10. Pincha en nuevo y agrega un intervalo de red:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f4543c7b-6737-4887-b797-e903f37d6c40)

11. Finaliza el asistente seleccionando No, usar Enrutamiento:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0d4f5626-512f-4d3d-8199-c373584489c3)

12. Pincha en Herramientas y posteriormente en Administración de equipos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b632948c-3c22-491a-bbb9-47102041b816)

13. Crea un nuevo usuario:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/020ccc76-2f32-43c4-a4c7-3bfb50199c81)

14. Entra en sus propiedades y en la pestaña Marcado selecciona Permitir acceso:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1e58b6ba-2e6d-4497-aa1c-4db7e10ae9fb)

15. Accede a la VPN desde un cliente:
-En un cliente Linux:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a5ec36a7-4cec-4240-ad26-4932c7696de6)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2c776002-dff2-44f7-b520-c8933d065932)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/16fe8223-2e5a-447f-aaf3-f8756b4c49b7)

## PRACTICA 6.4

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un servidor Radius con OpenVPN. Comprueba el funcionamiento del servicio conectándote desde una máquina cliente al servidor VPN creado.

1-Instalamos y configuramos en una máquina un servidor Radius.
-Primero instalamos Apache:

```console
apt install apache2
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a690772e-7ea9-4b5d-a0d6-aa0ebbe22806)

```console
systemctl enable --now apache2
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/26c675e1-aaee-4d54-a979-10e41c2f3ca8)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dec53711-8a80-4807-bb8d-3d80288d2a49)

-Instalamos PHP.

-Comprobamos la versión de PHP:

```console
apt install php libapache2-mod-php php-{gd,common,mail,mail-mime,mysql,pear,db,mbstring,xml,curl}
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/482ca11f-0934-46c4-b21c-aac987822df3)

```console
php -v
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c1ddb8e0-d4c4-4a85-acca-00e876d8f143)

-Instalamos mariaDB:

```console
apt install mariadb-server
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7db66559-85f3-4830-a95c-74af870cc993)

-Hay que establecer la contraseña del root de mariaDB:

```console
mysql_secure_installation
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7a6f0ec8-b1bc-4d8f-afea-d24516d5425e)

-Instalamos FreeRADIUS que es una versión libre de servidor Radius:

```console
apt install freeradius freeradius-mysql freeradius-utils
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/479832d1-6b39-46d0-a14f-485f62654552)

-Paramos el servidor para testearlo:

```console
systemctl stop freeradius
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4ec8dbe1-0b37-46d8-8ce9-f6605f2a10af)

-Realiza correctamente la escucha de puertos:

```console
freeradius -X
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5c9e8aba-864a-44de-bfba-12064bca12ab)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a5a4c5d6-171c-4b12-ba35-bdd27c4b8868)

-Volvemos a habilitar Freeradius:

```console
systemctl enable --now freeradius
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b1f917d7-41d2-486b-aa6e-5e411e56a64d)

-Hay que habilitar en el Firewall los puertos de escucha:

```console
ufw allow to any port 1812 proto udp
```

```console
ufw allow to any port 1813 proto udp
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/161418a4-8f58-44b8-9de5-16ceeb37b4c0)

-Hay que acceder a mariaDB, creamos las bases de datos y el usuario que utilizará Freeradius:

```sql
mysql -u root -p
```

```sql
CREATE DATABASE radius;
```
```sql
CREATE USER 'radius'@'localhost' IDENTIFIED by 'alumno';
```
```sql
GRANT ALL PRIVILEGES ON radius.* TO 'radius'@'localhost';
```
```sql
flush privileges;
```
```sql
quit;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/df67db95-34c5-4604-b072-c8d3bd5e12c8)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cdf14b30-169e-4a7a-9120-b4843ee7d9b8)

-Hay que importar la base de datos de Freeradius:

```console
mysql -u root -p radius < /etc/freeradius/3.0/mods-config/sql/main/mysql/schema.sql
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c7259294-7926-480b-b496-80c21b6a90f2)

-Debemos tener las siguientes tablas en la base de datos radius:
```console
mysql -u root -p -e "use radius;show tables;"
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a26acef5-4736-4dad-a1ec-e977b2197a56)

-Creamos un enlace blando al módulo SQL:

```console
ln -s /etc/freeradius/3.0/mods-available/sql /etc/freeradius/3.0/mods-enabled/
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5843c5ac-f805-4d79-a389-7c4db5e2e871)

-Configuramos el módulo sql:

```console
gedit /etc/freeradius/3.0/mods-enabled/sql
```
-Ponemos “mysql” en “dialect” (línea 40). Comentamos la línea 60 y quitamos comentario de la línea 61:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fbf3478d-41ad-49f5-9ce3-4fbafa4815d5)

-Hay que comentar todas las líneas en “mysql”, desde la línea 85 hasta la línea 100:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/da24a9d7-1d9e-40f3-ba0d-a285acdd69ae)

-Quitamos los comentarios de la información de conexión y ponemos la contraseña que hemos establecido, desde la línea 167 a la 170:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0838ed0d-1376-4d78-bd72-6181be5a7a29)

-Comprobamos que está bien el nombre de la base de datos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6cb3a843-8a6f-4bd0-9255-fe342cb475e8)

-Descomentamos esta línea:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0a700eb6-e896-4dd7-877a-309f93b6a261)

-La línea de cliente NAS debe estar descomentada:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/686e7bfa-347e-40ad-ae84-052c486082f5)

-Cambiamos los derechos de grupo del fichero “sql”:
```console
chgrp -h freerad /etc/freeradius/3.0/mods-available/sql
```

```console
chown -R freerad:freerad /etc/freeradius/3.0/mods-enabled/sql
```
-Hay que reiniciar Freeradius:

```console
systemctl restart freeradius.service
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/41b51b07-014d-4529-86a7-6299cfda176b)

-Comprobamos el funcionamiento:

```console
systemctl stop freeradius.service
```
```console
freeradius -X
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9cd669e3-c8f3-4ffb-8619-e60b9e24e5b5)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d84a252c-566c-4dbd-89c2-a27f1843ba81)

```console
systemctl stop freeradius.service
```
-Instalamos Daloradius que es una interfaz gráfica para gestionar Freeradius:

```console
apt install wget unzip
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4fad0186-bf58-4cec-afdd-e2f65a0ac939)


```console
wget https://github.com/lirantal/daloradius/archive/master.zip
```
```console
unzip master.zip
```
-Ingresamos los datos de Daloradius en la base de datos “radius”:


```console
 mysql -u root -p radius < contrib/db/fr3-mariadb-freeradius.sql
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6700117a-9840-43ee-a464-042fd161f488)

```console
mysql -u root -p radius < contrib/db/mariadb-daloradius.sql 
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/44b11bc2-e174-4e89-85cc-486056c8bbcd)

-Movemos Daloradius a la carpeta del servidor web:

```console
mv daloradius-master/ /var/www/html/daloradius
```

-Se cambia el propietario y el grupo:
```console
chown -R www-data:www-data /var/www/html/daloradius/
```
-Copiamos un ejemplo del archivo de configuración y le cambiamos los permisos:

```console
cp /var/www/html/daloradius/app/common/includes/daloradius.conf.php.sample /var/www/html/daloradius/app/common/includes/daloradius.conf.php
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bc2926bb-f4f2-41cc-adaf-5a2b74a6c4d5)

```console
chmod 664 /var/www/html/daloradius/app/common/includes/daloradius.conf.php
```
-Editamos el archivo de configuración “daloradius.conf.php”:

```php
$configValues['FREERADIUS_VERSION'] = '3';
$configValues['CONFIG_DB_ENGINE'] = 'mysqli';
$configValues['CONFIG_DB_HOST'] = 'localhost';
$configValues['CONFIG_DB_PORT'] = '3306';
$configValues['CONFIG_DB_USER'] = 'radius';
$configValues['CONFIG_DB_PASS'] = 'alumno';
$configValues['CONFIG_DB_NAME'] = 'radius';
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2b7ee3ef-a708-47a8-b7de-4af65abc180b)

-Reiniciamos Freeradius y Apache:

```console
systemctl restart freeradius.service apache2
```
-Ya podemos acceder desde un navegador al servidor Radius: 

En el navegador ponemos: http://192.168.61.30/daloradius/app/operators/login.php

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e250a766-77a7-42b5-860d-2cd7478a1ad8)

-Accedemos como administrador con la contraseña “radius” y el usuario “administrator”:


-En “Management >> Nas” creamos un NAS con la IP de una máquina Windows para comprobar que funciona correctamente.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/58df9fe2-66b7-47e7-b639-6de5c30b2f7f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/71dbd6a3-e091-455d-b43e-db00fb691495)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/418457e3-ffb4-4058-91c7-1a7881475fb8)

_**Nota: Cada vez que se crea un NAS hay que reiniciar el servicio**_

-A continuación, creamos un usuario:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7f2f7bfa-eac2-4cb2-9b5e-b874f8ce6432)

-Descargamos “NTRadPing Test Utility” en la máquina Windows para testear la conexión:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/402d0d2b-50b0-4268-afb5-5144f0bbd25a)

-Ponemos la contraseña del NAS, el usuario y la contraseña del usuario y comprobamos que funciona correctamente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/416b58fe-4781-4e7c-a71a-cc2f378c8042)

2-En otra máquina instalamos OpenVPN y configuramos la autenticación Radius.

Hemos descargado el .sh de:  https://github.com/baardoon/OpenVPN-AS-Script/blob/main/openvpn.sh. Lo ejecutamos:

```sh
#!/bin/bash

echo "Openvpn installation program"

if [[ $EUID -ne 0 ]]; then

   echo "THIS SCRIPT MUST BE RUN AS ROOT!!!!" 

   exit 1

fi

echo "Updating the system..."

sudo apt update -y && sudo apt upgrade -y

echo "Installing features..."

sudo apt -y install ca-certificates wget net-tools gnupg

sudo wget https://as-repository.openvpn.net/as-repo-public.asc -qO /etc/apt/trusted.gpg.d/as-repository.asc

sudo touch /etc/apt/sources.list.d/openvpn-as-repo.list

sudo echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/as-repository.asc] http://as-repository.openvpn.net/as/debian bookworm main" > /etc/apt/sources.list.d/openvpn-as-repo.list

sudo apt update && sudo apt -y install openvpn openvpn-as

echo "All set, enjoy Openvpn!!!!"
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/589fca51-2004-4934-983c-2835b7d38171)

-Al finalizar la instalación tenemos la contraseña del administrador.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/49bb0457-76ca-4b07-b5c5-4d4a504e1838)

-Ya podemos acceder desde el navegador a OpenVPN con la contraseña del administrador:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3183842a-272e-442c-b583-11a7d22a213a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/efd2b0d3-456c-4d1c-b82a-31ec1231abfe)

-Por otra parte, entramos en la máquina del servidor Radius y creamos un NAS con la IP del servidor OpenVPN:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b032244-4b67-4218-b9d6-992c86142b9f)

-En OpenVPN vamos a la sección de autenticación:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/52e7f025-4cc2-47d3-9497-418b2a563587)

-Habilitamos la autenticación RADIUS y ponemos la IP del servidor RADIUS con la contraseña NAS:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/caf76cfa-7685-44fd-b709-1c031f107a33)

-Método de autenticación “CHAP” y guardamos la configuración:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fdd5226f-ad69-43fa-957b-5aad010b099f)

-Entramos en “Settings” y habilitamos por defecto la autenticación Radius:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ba31d2e3-af28-40dd-b7bb-bfefe961e572)

3-Comprobamos que podemos conectarnos a la VPN con la autenticación Radius.
-Desde el navegador ya podemos acceder como cliente con el usuario creado en Radius:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f73d65d4-30d0-4eee-9bf1-622efd3dffa8)

-Descargamos la aplicación para conectarnos desde Windows y la instalamos en una máquina:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/015d67d4-8bff-4e79-83aa-36dcfb964af9)

-Accedemos con la contraseña del usuario Alumno creado en RADIUS:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/12242d5a-6950-453f-b794-b5c2b4f6e4c7)

-En OpenVPN podemos comprobar que el usuario está conectado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/398925ec-2e81-4b3a-b06d-a1d38b6424f6)
