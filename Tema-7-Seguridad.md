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

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un cluster Hadoop en modo Multi-Nodo.
• En esta práctica vamos a configurar el sistema Hadoop en modo Multi-Nodo; el cual incluye el sistema de archivos distribuidos de Hadoop (HDFS) y el framework YARN en un esquema también conocido como Multi-Nodo o cluster:

```console
sudo apt install ssh
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3067dae9-7b34-42e0-a8f3-097a49fc2c54)

```console
gedit ~/.bashrc
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/56ce4e0e-d6cf-4e0f-8414-f6f0a0ed0e9b)

```sh
export PDSH RCMD TYPE=ssh
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e1b1aa34-3034-4e73-b9bd-aab6e1ed1a76)

```console
ssh-keygen -t rsa -P ""
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c0712eb3-01e4-44f2-abea-fb52448e3fee)

```console
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b08ec476-54a8-4e7a-a8ab-e676f63e9b3d)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cf45b64b-a72c-4b64-98d4-7e912cf3578a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d63c6472-ccda-418b-a42e-d2a02afe3e7b)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/01fbfd76-31f2-4bba-97bd-40be08acae56)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7caf2aa2-9859-4426-b955-9ca7b536344c)

```console
gedit hadoop-env.sh
```
Añadimos y descomentamos en la línea 54:
```sh
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cd995315-9e83-4c52-af45-8a3bf83d4c54)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cf0ef646-644d-46c1-9939-1228301a7d65)

-Agregamos las líneas siguientes:

```sh                         
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/l>

JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/jre"
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3f09da86-3bfe-4dbe-aa9d-486d5c974982)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/030fb180-0d77-46ce-b139-0521110cd80f)

```console
gedit /etc/hosts
```
-Ponemos la IP de la misma máquina y de las máquinas esclavas:

```sh
192.168.246.20 hadoop-master
192.168.246.200 hadoop-slave1
192.168.246.201 hadoop-slave2
```

• Para configurar el cluster necesitamos tres máquinas virtuales con una versión actual de Linux, donde una va a ser el nodo maestro y las otras dos serán nodos esclavos. En ellas se deberá instalar la última versión de Java, SSH y Hadoop.
-Clonamos la máquina maestra dos veces para crear las máquinas esclavas.

-Configuramos las IPs de las máquinas y cambiamos el hostname.
-Reiniciamos las máquinas y comprobamos que hacen ping:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/af8c2b29-3027-4e96-87f6-53b1e7b817a1)

-En la máquina maestra accedemos con el usuario “hadoopuser”.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2f15b2aa-3c5d-4956-ab04-93fe6490e2a8)

-Editamos los ficheros siguientes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ded9cbc8-5321-4a7d-bfd1-03a449530623)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4267973e-9ec0-4d06-bf67-631c999b4199)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/22962993-9450-4278-978a-8ab2fb33906e)

-Podemos acceder sin contraseña:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1d623d1e-fa6b-47ae-a8ad-27e2428f896b)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c34501dd-f1eb-4a61-ba16-9f0103e9c045)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2889e52a-c648-4c33-b686-9b9facac7c61)

```sh
<configuration>
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://hadoop-master:9000</value>
	</property>
</configuration>
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ac0bdf6f-9f5c-40c7-af8f-761e7b9a2da1)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4d54ba70-7aba-4fb1-bcde-6ffcf54f2b24)

```sh
<configuration>
	<property>
		<name>dfs.namenode.name.dir</name>
		<value>/usr/local/hadoop/data/nameNode</value>	
	</property>
	<property>
		<name>dfs.namenode.data.dir</name>
		<value>/usr/local/hadoop/data/nameNode</value>	
	</property>
	<property>
		<name>dfs.replication</name>
		<value>2</value>	
	</property>
</configuration>
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0f17e38e-485d-44f2-9918-45c1c268f778)

-Agregamos el hostname de las máquinas esclavas al fichero workers:

```console
gedit workers
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c2fbf29f-ad06-4f51-bd68-42a3deb84b78)

-Copiamos los ficheros a las máquinas esclavas:

```console
scp /usr/local/hadoop/etc/hadoop/* hadoop-slave1:/usr/local/hadoop/etc/hadoop/
```
```console
scp /usr/local/hadoop/etc/hadoop/* hadoop-slave2:/usr/local/hadoop/etc/hadoop/
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/11fecb2a-c911-4d66-8988-65b0962a441a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f4e51b93-7218-4583-b8ff-f16a85ccfcc9)

-Formateamos el sistema de archivos hdfs:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/36180a9b-8cdb-48b4-9127-11e4fff7881e)

-Vemos los procesos Java que hay en cada máquina con el comando “jps”:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f528d96c-258d-4c0f-980e-5d9c00e30d04)

-Podemos ver las dos máquinas esclavas y el espacio de disco.

-Agregamos estas líneas:
-En las máquinas esclavas agregamos las siguientes líneas en el fichero “yarn-site.xml”

-Arrancamos “yarn” en la máquina maestra.
• Una vez finalizada la instalación y configuración del cluster se debe de comprobar el funcionamiento del mismo. Para ello vamos a emplear los ejemplos que vienen incluidos en la instalación de Hadoop. Es necesario ejecutar por lo menos 3 ejemplos.
Realiza las comprobaciones necesarias para comprobar que el sistema funciona correctamente.
-Ejemplo sudoku.

-Ejemplo número Pi:


```console

```

```console

```

```console

```