## PRÁCTICA 5.1

Realiza un manual incluyendo capturas de pantalla de la instalación y configuración del servidor proxy squid en Linux. 
Instala los paquetes necesarios con el siguiente comando:

Instalamos squid:

_***Nota: el paquete que se pide en la documentación (squid3 no es compatible con xubuntu 23.10, que es la versión que estoy utilizando)***_
```console
apt-get install squid squidclient squid-cgi systemd-resolved
```

Accedemos al fichero de configuración squid.conf y revisamos que el puerto de escucha de squid es el 3128:

```console
cd /etc/squid/
````

```console
gedit squid.conf
````

Buscamos acl ssl (borramos lo anterior), buscamos http_port 3128 (borramos todo lo siguiente y lo que hay entre acl ssl y http_port:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c480b7e4-9246-455e-83d9-b9c6647e460c)

*La línea 12 si no está hay que añadirla*

```sh
acl SSL_ports port 443
acl Safe_ports port 80		# http
acl Safe_ports port 21		# ftp
acl Safe_ports port 443		# https
acl Safe_ports port 70		# gopher
acl Safe_ports port 210		# wais
acl Safe_ports port 1025-65535	# unregistered ports
acl Safe_ports port 280		# http-mgmt
acl Safe_ports port 488		# gss-http
acl Safe_ports port 591		# filemaker
acl Safe_ports port 777		# multiling http
acl CONNECT method CONNECT

http_port 3128
```

Se reinicia el servicio:

```console
systemctl reload squid
````
Tenemos que configurar el navegador, la opción de red:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cd361f7a-3afe-475e-af40-c658c47800cc)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5827b357-49cf-4e45-bbdb-5d138cf7c71d)

```console
cd /usr/share/squid/errors/es
````

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/05351898-bc00-43f5-bfbf-48e0836835cb)

Editamos el archivo de denegación:

```console
gedit ERR_ACCESS_DENIED
```
En este archivo modificamos el mensaje de error:

```html
<div id="titles">

<h1>SQUID de Abel García Pérez</h1>

<h2>El URL solicitado no se ha podido conseguir</h2>

</div>
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bad2e78c-7f76-4c1b-af01-71763f14e0ed)

Modifica la página de error del servidor squid para que aparezca tu nombre.

```console
gedit  /etc/squid/squid.conf
```
Añadimos la siguiente línea

```sh
error_directory /usr/share/squid/errors/es
````

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cebf169e-a097-4519-80e2-e2982786293f)


Y si recargamos la página web nos sale:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0c0caf1a-d5ff-4707-81e5-125fc62b9865)

Configura el navegador del cliente para que resuelva las direcciones conectándose al proxy que hemos instalado indicándole la ip del servidor y el puerto de escucha

-Cliente Linux

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b6c577e-d838-4388-b67b-6c24ca2d4aa0)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/667b98b2-8dae-4c44-927a-90884a2f8f77)

Crea las siguientes ACLS para habilitar la navegación a los clientes de una red (al final del fichero de configuración):

*Nota: he cambiado las ips, puesto que he realizado la práctica en casa.

```sh
acl localhost src 199.168.199.100/24
````

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/85a70ea3-d72e-48a6-8b50-7882f6f1dd2d)

* Definición de los puertos no-ssl seguros

```sh
acl SSL_ports port 443
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8d75e257-a041-43b1-b908-3ad40f069603)

_***Nota, la línea "acl SSL_ports port 443" la he comentado, por si hiciese falta en el futuro***_

* Definición de los puertos ssl seguros

```sh
acl Safe_ports port 80		# http
acl Safe_ports port 21		# ftp
acl Safe_ports port 443		# https
acl Safe_ports port 70		# gopher
acl Safe_ports port 210		# wais
acl Safe_ports port 1025-65535	# unregistered ports
acl Safe_ports port 280		# http-mgmt
acl Safe_ports port 488		# gss-http
acl Safe_ports port 591		# filemaker
acl Safe_ports port 777		# multiling http
````
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/463efa9f-ee7f-407d-921c-02a72d556a15)

* Definición de la subred local a la que daremos servicio de navegación
```sh
acl loc_subnet src 192.168.199.0/24
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4d644df8-5096-4dd0-9006-025f6b2c1a56)


* Lista de direcciones IP que no dispondrán del servicio de navegación que se almacenará en la siguiente ruta: /etc/squid/ip_sin_internet.acl

```sh
acl ip_sin_internet src "/etc/squid/ip_sin_internet.acl"
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5d183053-159e-45fe-b0df-0bdabb2be0dc)

La configuración final del fichero nos debe quedar así:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/10039c36-8b3c-4bea-93e2-6b15951811ec)

* Define las siguientes reglas de acceso para las ACLS creadas anteriormente:
    1. Deniega la navegación a los nodos cuyas IP están contenidas en la ACL ip_sin_internet:

```sh
http_access deny ip_sin_internet
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/24ade340-9a1a-4d5c-bd5b-7dc7d08b6d16)

    2. Permitir a los puertos incluidos en Safe_ports

Esto podemos realizarlo de dos maneras, o bien bloqueando el acceso a todos los puertos que sean distintos de los puertos Safe o dando acceso solo a los puertos Safe, ya que los demás no están definidos:

```sh
http_access deny !Safe_ports
```

```sh
http_access allow Safe_ports
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0ca8bcfd-e761-4c4e-9e78-430ffd675b1d)

    3. Deniega los puertos del método http connect para los puertos ssl inseguros
```sh
http_access deny CONNECT !SSL_ports
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/98962c54-6ad9-4a8a-b377-6f56c2049479)

    4. Permite la navegación al localhost

```sh
http_access allow localhost
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1fb5355a-cc72-4b14-b080-ed916ee70bc9)

    5. Permite la navegación a la subred local (salvo aquellos denegados en la anterior directiva)

```sh
http_access allow loc_subnet
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/71d95eb0-1c80-4da2-8137-3722ca5e7b0b)

    6. Deniega la navegación al resto

```sh
http_access deny all
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/aed32e36-c80b-4827-9563-3121a0216b64)

* Crea el fichero /etc/squid3/ip_sin_internet.acl y asegúrate que el usuario squid que se crea por defecto al instalar el servicio puede leer el fichero. Una vez creado edítalo para que contenga las IP de los sistemas a los que se les denegará el acceso.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/91509d10-8621-4402-9d11-33968ed64e53)

* Comprueba que no hay errores en la configuración con: 

```sh
squid -k parse
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/46a69005-8db9-4d97-9cc4-e90674da3f32)

* Cargamos la configuración con:

```sh
squid –k configure
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/41e7d219-22a9-44bf-863a-85cc63eddfb0)


* Reiniciamos el servicio.

```sh
systemctl reload squid
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1bee9dfe-100a-48f4-8619-adf6d8f27b5e)

* Comprobamos el funcionamiento del servicio desde los clientes

_****Nota: he usado el mismo cliente, cambiando la ip, para comprobarlo****_

Accede desde un cliente que tiene prohibida la navegación:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6084ee5c-fc43-49c8-b730-eb5ca111386b)


Accede desde un cliente que no tiene prohibida la navegación:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7b4da601-0989-4b24-b3cc-16aace24e5e4)


## PRÁCTICA 5.2

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy squid en Linux para que permita la autenticación básica NCSA. Para ello sigue los siguientes pasos:

2.1.-Borra las reglas creadas en el ejercicio propuesto 1.

Comentar las líneas de la lista de IPs que no tienen acceso a Internet:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/05a13f0c-7acb-4346-9939-aee1036afc32)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6cde431a-ec97-4e3e-a5d1-6da8cda0cd34)

* Añade a la configuración las directivas de autenticación

auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/usuarios-proxy-passwd

2.2.- Añade a la configuración las directivas de autenticación:
* auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/usuarios-proxy-passwd

```sh
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/usuarios-proxy-passwd
```
* auth_param basic children 5

```sh
auth_param basic children 5
```
* auth_param basic realm Squid proxy-caching web server

```sh
auth_param basic realm Squid proxy-caching web server
```
* auth_param basic credentialsttl 2 hours

```sh
auth_param basic credentialsttl 2 hours
```
* auth_param basic casesensitive off

```sh
auth_param basic casesensitive off
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b355ef12-3a2f-4c81-8c36-3bb5a398b86d)

2.3.-Crea el fichero de usuarios “usuarios-proxy-passwd” y añade los usuarios mortadelo y filemon.

```console
apt install apache2-utils
```

```console
htpasswd -c /etc/squid/usuarios-proxy-passwd mortadelo
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2d1e6b50-9d64-4b44-b737-598b14f474f2)

```console
htpasswd  /etc/squid/usuarios-proxy-passwd filemon
```

_***NOTA: los siguientes usuarios van sin la opción -c ya que si no eliminamos al resto de usuarios***_

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/338f6b68-f969-42ee-b6d2-fded07381d26)

Podemos comprobar en el archivo que están ambos usuarios con contraseña encriptada:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fca77710-a9e4-4707-b1b8-aec17433ded8)

2.4.- Añade las ACL de autenticación

```sh
acl Usuarios_NCSA proxy_auth REQUIRED
```

2.5.- Añade las reglas de acceso para usuarios autenticados

```sh
http_access allow loc_subnet Usuarios_NCSA
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7c3e1a81-ce0c-453c-a407-49f751d9e209)

6.- Comprueba el funcionamiento del servicio:

El archivo nos squid.conf nos queda así:

```sh

# 1.6.3.- Definición de los puertos no-SSL seguros 
acl Safe_ports port 80		# http
acl Safe_ports port 21		# ftp
acl Safe_ports port 443		# https
acl Safe_ports port 70		# gopher
acl Safe_ports port 210		# wais
acl Safe_ports port 1025-65535	# unregistered ports
acl Safe_ports port 280		# http-mgmt
acl Safe_ports port 488		# gss-http
acl Safe_ports port 591		# filemaker
acl Safe_ports port 777		# multiling http
acl CONNECT method CONNECT

acl localhost src 199.168.199.100/24

# 1.6.5.- Definición de la subred local
acl loc_subnet src 192.168.199.0/24


# 2.2.- Añade a la configuración las directivas de autenticación:

auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/usuarios-proxy-passwd
auth_param basic children 5
auth_param basic realm Squid proxy-caching web server
auth_param basic credentialsttl 2 hours
auth_param basic casesensitive off

# 2.4.- ACL de autenticación
acl Usuarios_NCSA proxy_auth REQUIRED

# 2.5.- Reglas de acceso para usuarios autenticados
http_access allow loc_subnet Usuarios_NCSA

http_port 3128

error_directory /usr/share/squid/errors/es
```
Antes de nada reiniciamos el servicio.

• Demuestra que nos pide autenticarnos y que una vez que nos autenticamos correctamente nos permite navegar correctamente.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6a18f67b-cf0a-4e04-80b9-b35944ff63b2)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/96c85f4a-824c-4f1e-9b03-760fc2553732)


• Demuestra que cuando nos autenticamos erróneamente no nos permite navegar.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/56daae32-3e22-41ba-9c89-819bbc3f97b9)

Me pide de nuevo introducir la contraseña, es decir, no me deja navegar. (esto se ve mejor en el vídeo)


```console

````
