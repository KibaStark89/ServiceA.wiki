## PRÁCTICA 1

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un sistema tolerante a fallos Activo/Activo para una granja de servidores web utilizando HAPROXY mediante balanceo de carga. Realiza las comprobaciones necesarias para comprobar que el sistema funciona correctamente.

Creamos un host y un alias en el DNS:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3c3d7342-5c92-4a5d-9d1a-fdbc3e02c096)

Instalamos Haproxy en una máquina Linux:

```console
apt install haproxy
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4be28091-2f35-4302-b627-94239cf98185)

Comprobamos el estado del servicio haproxy:

```console
systemctl status haproxy
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/365619a6-8b8e-4ef7-89d2-91c79dc7463c)

En el fichero de configuración de haproxy agregamos al final el frontend y el backend con las direcciones de los servidores web de la granja:

```console
gedit /etc/haproxy/haproxy.cfg
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ca34e082-6e83-41d0-b03b-1265dddc1404)

```sh
frontend http_front
		bind *:80
		stats uri /haproxy?stats
		default_backend http_rear
backend http_rear
		balance roundrobin
		server web1 192.168.246.220:80 check
		server web2 192.168.246.221:80 check
		server web3 192.168.246.222:80 check
		server web4 192.168.246.110:80 check
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c48ed4bf-ce8a-4729-8240-6af77e1213b8)

Accedemos al fichero “/etc/default/haproxy” y agregamos la línea 12 para habilitarlo:

```console
gedit haproxy
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7377f268-3a4c-4d00-b33c-c9c65f176c7e)

```sh
ENABLED=1
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2089dd3c-5dbc-438b-9c3c-4eb8e624fcca)

Reiniciamos el servicio haproxy:

```console
systemctl reload haproxy
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3241214b-cb6b-4e9e-8621-17dca1a86585)

## PRACTICA 7.4

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un sistema tolerante a fallos Activo/Pasivo con alta disponibilidad por balanceo de carga para una granja de servidores web utilizando NLB (Network Load Balancing) en Windows Server 2022. Balancea dos servicios a tu elección de los vistos durante el curso (FTP, Correo electrónico, mensajería instantánea,….) y realiza las comprobaciones necesarias para comprobar que el sistema funciona correctamente.
-Configuramos dos máquinas Windows Server en modo adaptador puente.

-Creamos dos hosts con las IPs de las máquinas en el DNS:

![3](https://github.com/KibaStark89/ServiceA/assets/158571166/44b5a989-ee7d-45cd-a4a5-f8f3b83a721b)

Cambiamos el nombre de los equipos y reiniciamos.

-Agregamos el rol de servidor web ISS a las dos máquinas:

![1](https://github.com/KibaStark89/ServiceA/assets/158571166/115a798a-dfc0-42d0-ada9-53ad2223e5a9)

-Marcamos la característica “Equilibrio de carga de red”:

![2](https://github.com/KibaStark89/ServiceA/assets/158571166/947672c0-91b5-4846-b5c9-dd722f6854a0)

Creamos el fichero “web.html” en cada máquina en “c:\inetpub\wwwroot”. Indicamos en cada fichero el número de la máquina.

-En una máquina accedemos al “Administrador de equilibrio de carga de red” y creamos un cluster nuevo:

![4](https://github.com/KibaStark89/ServiceA/assets/158571166/1ceeae59-3940-420e-8b78-a369c58c5e23)

-Conectamos la IP de la máquina donde nos encontramos:

![5](https://github.com/KibaStark89/ServiceA/assets/158571166/80ffb144-13cf-4b83-a8fa-b10c8c994904)

-En la siguiente ventana indicamos la prioridad:

![6](https://github.com/KibaStark89/ServiceA/assets/158571166/17e898f5-7f98-486d-9028-3918b89b659e)

-Creamos la IP virtual:

![7](https://github.com/KibaStark89/ServiceA/assets/158571166/94ce389e-28fb-4a49-ac98-66ab12f7b816)

En el servidor DNS creamos un host con la IP virtual.

-Indicamos el dominio y marcamos “Multidifusión”:

![8](https://github.com/KibaStark89/ServiceA/assets/158571166/9acaa626-5428-47dd-b86a-ef3f91a79e5b)
![9](https://github.com/KibaStark89/ServiceA/assets/158571166/61ce34ef-7964-4cca-8c1a-d2d1cb526fec)

-Agregamos otro host al clúster con la IP de la otra máquina:

![10](https://github.com/KibaStark89/ServiceA/assets/158571166/a3bf55f8-a79e-418d-b64c-7489525c957c)
![11](https://github.com/KibaStark89/ServiceA/assets/158571166/883daf99-b3af-4646-944d-75ba324824be)
![12](https://github.com/KibaStark89/ServiceA/assets/158571166/9f8d62fa-d794-47a4-9848-8469f471ca0b)

-Si entramos en “Administrador de equilibrio de carga de red” de la otra máquina podemos ver que ya aparece el clúster con los hosts:

![13](https://github.com/KibaStark89/ServiceA/assets/158571166/5c482c7a-c389-4377-9688-df8785a67884)

-Desde el navegador de una tercera máquina (DNS) si accedemos a la IP virtual nos aparece la página de la máquina que tiene más prioridad, en este caso la 2:

![15](https://github.com/KibaStark89/ServiceA/assets/158571166/c881a3cc-f283-4be3-b39e-f6590e565427)

-Si desactivamos el adaptador de red de la máquina 2 nos aparece la página de la máquina 1:

![14](https://github.com/KibaStark89/ServiceA/assets/158571166/1ec31126-af68-450c-9ed7-c74b7bd32389)

Y si volvemos a conectar el adaptador de red aparece de nuevo la página de la máquina 2.

## PRACTICA 7.5


```console

```

```console

```

```console

```

```console

```