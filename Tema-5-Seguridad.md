## PRÁCTICA 1

Realiza un manual incluyendo capturas de pantalla de la instalación y configuración del servidor proxy squid en Linux. 
Instala los paquetes necesarios con el siguiente comando:

Instalamos squid:

```console
apt-get install squid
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
gedit ERR_ACCESS_DENIE
```
En este archivo modificamos el mensaje de error:

```html
<div id="titles">

<h1>SQUID de Abel García Pérez</h1>

<h2>El URL solicitado no se ha podido conseguir</h2>

</div>
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bad2e78c-7f76-4c1b-af01-71763f14e0ed)

Y si recargamos la página web nos sale:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0c0caf1a-d5ff-4707-81e5-125fc62b9865)

Configura el navegador del cliente para que resuelva las direcciones conectándose al proxy que hemos instalado indicándole la ip del servidor y el puerto de escucha

-Cliente Linux

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b6c577e-d838-4388-b67b-6c24ca2d4aa0)

```console

````

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cebf169e-a097-4519-80e2-e2982786293f)

```console

````
```console

````
```console

````
```console

````
