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

## PRÁCTICA 5.3

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy squid en Linux para que no permita el acceso a una lista que contenga uno o más nombres DNS mediante la directiva dstdomain. Este ejercicio se ha de realizar de dos formas:

_**Nota: debemos comentar las líneas creadas en el ejercicio 2, ya que los usuarios sí que tendrían acceso.**_

### 3.A: Sin crear un fichero que contenga los dominios y subdominios a los que queremos denegar el acceso. Para ello hay que seguir estos pasos:
1. Crea la acl que contenga los dominios y subdominios a los que queremos prohibir el acceso.

```sh
acl dominios_denegados dstdomain www.google.es
acl dominios_denegados dstdomain elpais.com
acl dominios_denegados dstdomain moodle.cmaleon.es
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0b2c4c4b-4af5-40ab-b6ae-7eb3201f2fe1)

2. Crea la regla para denegar el acceso a la acl creada:

```sh
http_access deny dominios_denegados
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/be78c352-c22c-41a3-bfd0-8b196d2eef13)

3. Comprueba el funcionamiento:
```console
systemctl reload squid
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/77c1bf73-d7a4-47e9-8e48-086c0bdb27fd)


![image](https://github.com/KibaStark89/ServiceA/assets/158571166/76c994c8-e91d-41fd-89a9-db9e1f2ac229)


### 3.B: Crear un fichero que contenga los dominios y subdominios a los que queremos denegar el acceso. Para ello hay que seguir estos pasos:

1. Crea un fichero que contenga los dominios y subdominios a los que queremos prohibir el acceso:

```console
gedit /etc/squid/dominios_denegados.acl
```

```sh
www.marca.com
moodle.cmaleon.es
www.facebook.com
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e2c71139-5034-435b-800c-e60bf48b0bfd)

2. Crea la acl para el fichero creado en el apartado anterior.

```sh
acl dominios_denegados dstdomain "/etc/squid/dominios_denegados.acl"
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ce2d2b87-2af5-420b-a8af-dbdadeefa23f)

3. Crea la regla para denegar el acceso a la acl creada:

```sh
http_access deny dominios_denegados
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/809ea58e-1835-482a-a91e-16fa1d87581f)



4. Comprueba el funcionamiento:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/730a5ffb-f5c9-490f-900c-850cd04764f8)

5. Se puede denegar el acceso a la acl creada únicamente a la subred añadiendo “loc_subnet”:

```sh
http_access deny loc_subnet dominios_denegados
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6d8d18b7-6aad-49a8-afe7-2b5ccd3eb9c5)
-Desde la subred no podemos acceder a los dominios denegados y desde fuera sí podemos.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4c4b90aa-6f93-4200-bc28-8c73e43bd61f)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0616b587-4136-42cf-a58f-510753fbcbce)

## PRÁCTICA 5.4

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy squid en Linux para que no permita el acceso a unas urls prohibidas que han de pasarse al servidor mediante un fichero de texto que contenga las urls a las que no queremos dar acceso.

* Se agrega al fichero de configuración de squid la acl y la regla de denegación:

```sh
acl urls_proibildas url_regex "/etc/squid/urls_prohibidas.acl"
```
```sh
http_access deny urls_prohibidas
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1470f720-ef45-4526-889c-51ab34a2fbb8)

-Se crea el fichero url_prohibidas.acl con las urls:

```console
gedit urls_prohibidas.acl
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/25af5a7f-9737-4249-944c-5dcffb75f230)

-Se reinicia el servicio squid y podemos comprobar que no se puede acceder a esas urls desde los clientes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b4d12f90-3ef1-44e6-b111-83fb3fda1347)


## PRÁCTICA 5.5

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy squid en Linux para que no permita el acceso a unas URLs prohibidas que contengan cadenas de caracteres que han de pasarse al servidor mediante un fichero de texto que contenga las cadenas de caracteres a las que no queremos dar acceso. Por ejemplo, prohibir el acceso a las páginas que contengan la cadena “moodle” en su URL.

* Se agrega al fichero de configuración de squid la acl y la regla de denegación:

```sh
acl palabras_prohibidas url_regex "/etc/squid/palabras_prohibidas.acl"
```

```sh
http_access deny palabras_prohibidas
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2f7208be-8741-4fb6-9a53-64953cad3cbd)


* Se crea el fichero url_prohibidas.acl con las palabras prohibidas para las urls:

```console
gedit palabras_prohibidas
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f92bff75-1690-493e-9a44-e9bbaa1229b6)

* Se reinicia el servicio squid y podemos comprobar que no se puede acceder a las urls con esas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5d4af0ad-334d-4c0a-9584-bd390885b5ea)

## PRÁCTICA 5.6

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy ccproxy en Windows. Configura las siguientes reglas:

* Primero descargamos CCProxy y lo instalamos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4cf2a5a5-19a2-48e6-966d-5182fef66b3d)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4fdbae4b-0bc8-4e64-ab3c-0202d6f8c6ea)

* Configuramos el acceso proxy de los clientes.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/88a832ac-e134-4417-a74c-4114568909ba)

Vamos a configuración de red --> conexión --> configuración de lan:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b3497f56-529a-459b-907e-77408173e9aa)

* Regla que permita la autenticación básica. Crea dos usuarios y comprueba que puedes acceder a internet con ellos.

En el programa CCProxy creamos dos cuentas de la siguiente manera:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/37726666-6daa-4e57-a3aa-96c6ad1748c0)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/60556f4e-af82-4538-aa2c-5bfdefd38fad)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3af4ce28-11a3-4b90-8e01-5963c1973b15)

-Hay que reiniciar el servidor, detenemos el CCProxy y lo iniciamos de nuevo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/edef149a-ee5b-4f41-9ae1-441fb6b83860)

Como vemos ahora nos pide usuario y contraseña al acceder a internet.

* También podemos añadir cuentas por IP

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/696f1c20-ba2c-4af4-9625-cb01e12eb558)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b1fa7a0-7edb-49d2-b36a-3564f74e4e61)

• Regla que deniegue el acceso a dominios y subdominios a los que queremos denegar el acceso.
-Primero creamos la regla y después se la añadimos al usuario:

En acount --> web filter:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1953d330-ee42-479c-893c-687ac9726aea)

Ahora entramos en el usuario y seleccionamos el filtro:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c1d6c5c1-1bc8-4239-95e3-0d212c810d59)

* Reiniciamos el servicio y comprobamos que el usuario “David” no puede acceder a www.marca.com.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/95c26acb-0cd7-460e-80bc-6c73a5a65b0f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/be8518e9-db42-4d6f-823c-ccb045768ebb)


• Regla que deniegue el acceso a URLs prohibidas que debemos pasarle mediante un fichero de texto. Y regla que deniegue el acceso a URLs prohibidas que contengan cadenas de caracteres que han de pasarse mediante un fichero de texto (he creado un fichero en el que aparecen ambos casos).

-Ponemos en el fichero las cadenas de caracteres que no queremos que contengan las URLs.

Primero creamos un fichero de texto con las URLs prohibidas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1099f730-e924-4ba4-8f47-c8ff78efd9b7)

Creamos una regla con el fichero y se la añadimos a un usuario. Reiniciamos el servicio.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fbba5c4c-739d-492f-8b9d-e3b348065bae)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3db80231-28d0-45c3-88b2-4d538ce50561)

El usuario david no puede conectarse a las url que hemos indicado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/eaefdfab-58a3-4736-83a9-bbf43dc56261)


## PRÁCTICA 5.7

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy con ipFire. Configura las siguientes reglas:

* Habilitamos dos adaptadores de red para la máquina y configuramos Ipfire:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7696d33f-319e-4c9d-a3d9-bdb6c6f4b571)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/de6dd548-49d7-48bb-8396-f5fe786d0fbd)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b1d8157b-0ba0-4cf0-9fd6-aee4795d462d)

Debemos seleccionar el lenguaje y aceptar la licencia:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7df0cc54-95fa-4598-811d-e65444ffbf9d)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9d378147-2b4f-4b93-bddc-b71128181a7f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cb6825df-80b2-4b83-8b42-3597fb2737b1)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4df2fee2-5881-4ee7-a856-119e6dcbae87)

Nos pide reiniciar y luego ya damos a instalar:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/88d7408c-f638-46b4-b3a4-9dd2cd54d626)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0f117dee-ce22-450a-b4fe-5b1939d5ac12)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4fe1e202-2a45-443e-849a-25dcce48017a)

Los dos siguientes no se modifica nada. Luego pones la contraseña alumno dos veces. Tipos de configuración de red Green + red:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d1b82254-4298-4126-89d3-c8e369bb118d)

Asignación de controladores y tarjetas. Primero eligimos green y luego red:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6adb6b36-9e5d-46b7-946a-bd83dddea428)

Configuración de dirección. Primero la green. Y ponemos la ip y la máscara:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1da02eba-be55-44fe-a4ea-e895d226a810)

*Nota, he puesto esta ip porque lo hago con una red propia.

Y luego la red. Ahí seleccionar estático y ponemos la ip, la máscara de red y la Gateway:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a27139f6-587d-4a8e-80a1-91e0b0e35e2e)
 
Y le damos a OK.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9c659b8e-bab3-49a9-b3b9-33422b4856f7)

_**Nota: No habilitamos dhcp**_
 
Después de que se haya configurado solo tenemos q poner root y contraseña alumno:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d669cd62-b571-45a5-91ac-96785c150376)

Con ifconfig podemos ver las ips para comprobar que está correcto:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/20bb764b-ef68-4510-976f-e2010924a477)

A continuación en otra máquina de Linux le ponemos una ip de la red (por ejemplo en mi caso 192.168.61.95.

En internet buscamos https://192.168.61.90:444 (la red green y el puerto 444) y accederemos al menú de configuración de ipfire:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/11fc0cc5-1fc2-4ae3-8d1b-cefc4ef2f8bd)

Damos en avanzado, aceptar el riesgo y nos pide usuario y contraseña:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b0aec14e-ea8c-4d79-a89e-7d143b09103b)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6739787c-6a02-46f7-91a3-64e63ce176ca)

• Regla que deniegue el acceso a URLs prohibidas.

Activamos el proxy y el filtro de URLs. A continuación, guardamos la configuración y reiniciamos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/24ab38e3-0c74-414c-8b39-c18a36755f13)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/021982b3-46fd-4dfb-8ae6-c0729928ba75)

En el cliente ponemos de puerta de enlace la IP GREEN y configuramos el navegador proxy:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1e09e081-d020-4426-8f7e-244339788af0)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/816f9817-78dd-4949-b639-70e63acd44e2)

En el proxi ponemos la red green de ipfire:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0839b101-54fa-4480-a549-90fd6aec67af)

Configuramos el filtro agregando los dominios que vamos a bloquear y activamos la lista negra. Guardamos y reiniciamos.
Para ello vamos a RED --> Filtros de url:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8b5e2b6e-be82-4441-b781-3a807495972b)

Abajo guardamos y reiniciamos.

El cliente no puede acceder a los dominios bloqueados, pero puede entrar en otras páginas.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6d4fa0cd-a045-4030-be0d-821e352faddf)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/634a0447-8d6a-4e10-8899-0d970f0495a3)

• Regla que deniegue el acceso a URLs prohibidas que contengan cadenas de caracteres.

Activamos la lista de frases personalizadas y ponemos la cadena de caracteres:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4c5af389-1100-48cf-ad66-d73829816645)

El cliente no puede acceder a ninguna página que contenga esa palabra:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/622252af-d6d1-456b-b0a6-8af6d957edee)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0461b6f3-40e8-4be0-b966-110c8d2a3f16)

## PRÁCTICA 5.8

Realiza un manual incluyendo capturas de pantalla de la configuración del servidor proxy con pfSense. Configura las siguientes reglas:
-Instalamos pfSense en una máquina con los dos adaptadores de red en modo “Adaptador puente”
- Antes de reiniciar extraemos de la unidad óptica la ISO de pfSense.

-Configuramos las IPs.
-Entramos desde el navegador de la máquina anfitriona para finalizar la instalación. http://IP
-Configuramos una máquina cliente con la puerta de enlace de la IP LAN de pfsense y comprobamos que se puede acceder a Internet.

-Instalamos Squid en pfsense para configurar el proxy. En el navegador vamos a Package Manager y buscamos squid.

-Instalamos squid.

-Accedemos a la configuración de Squid Proxy Server en “Services”.

-Entramos en la pestaña “Local Cache” y hacemos click en “Clear Disk Cache Now”

-Habilitamos el proxy en la pestaña “General”, comprobamos que es para LAN y ponemos en español los errores. Guardamos la configuración.

-Configuramos el acceso proxy en el navegador del cliente con la IP LAN y el puerto 3128.

• Regla que deniegue el acceso a URLs prohibidas.

-En el apartado Blacklists de ACLs ponemos las URLs prohibidas.

-El cliente no puede acceder a esas páginas, pero puede entrar al resto.

• Regla que deniegue el acceso a URLs prohibidas que contengan cadenas de caracteres.

-Podemos crear un usuario y requerir autenticación. Vamos a “Users” y creamos el usuario.
-Configuramos autenticación local.
-Solo podemos acceder con el usuario “david” a las páginas que no están bloquedas.



