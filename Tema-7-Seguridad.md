## PRÁCTICA 1

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un sistema tolerante a fallos Activo/Activo para una granja de servidores web utilizando HAPROXY mediante balanceo de carga. Realiza las comprobaciones necesarias para comprobar que el sistema funciona correctamente.

Creamos un host y un alias en el DNS:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c39c0a27-497a-47a5-9884-9eab932da3e2)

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
		server web1 180.180.200.225:80 check
		server web2 180.180.200.226:80 check
		server web3 180.180.200.227:80 check
		server web4 180.180.20.110:80 check
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6dce7563-3431-4d3e-a90e-12ddd6dccce6)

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


```console

```

```console

```

```console

```

```console

```