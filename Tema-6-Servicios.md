## Práctica 6.1

Instalación y configuración básica del servidor de mensajería instantánea ejabberd sobre Windows Server 2022. Para ello sigue los siguientes pasos:
• Instala y configura el servicio ejabberd.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/301b427d-9cf2-42f6-8597-cf9eef51ac87)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/95075498-5360-4c6b-a54b-1ef01ef4a946)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3ff47c02-4493-4752-b653-6527087e51c0)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/77b6c78b-5dfb-4b7d-91ee-bc9add53fccf)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d7ae5a19-9051-42e0-abd3-ef42a8b4b495)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5bbbbdf3-c5e5-4eae-807a-f1b6628decc4)

Vamos a dominios virtuales:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0a444e05-dc20-400a-a4b1-876f46109215)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/644770d4-42e6-47fd-a8a3-87fbd3c0f7c5

Ahora entramos en usuarios:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c621da58-b228-4844-a8e0-93d96ca4de18)

Y añadimos los usuarios solicitados:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d4c0dd74-024f-4b77-8687-e9be13bd0e4d)

Instalamos pidgin:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c69c659b-d161-4799-97d0-6d24f5c10a1f)

Añadimos cuenta de usuarios en pidgin:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8bc3fe41-d8b6-4f77-baae-1ea747af2911)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/249dcb14-18e1-4c7d-ab08-2c95c1967975)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/412b2689-b044-416c-bf68-8cfed9ad7d5b)

Hacemos lo mismo con diego, mortadelo y filemon:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c7786377-fd33-4848-a79e-8fd0a8aa8825)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9013dc4b-c418-4394-a60a-4a45ad031975)

Instalamos en Xubunuto el pidgin:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ccb3a45c-272b-4c27-9174-02eb49d87543)

Y añadimos también aquí los usuarios y aceptamos el certificado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6d46f0b7-f152-4d29-849f-ad3bc0f627ca)

Ahora creamos por ejemplo una sala:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/484c4bff-350e-4ce8-ae20-e631e7ac29da)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/db844b1e-df89-4438-8fdc-2ee302a21832)

Podemos comprobar que entre usuarios pueden hablar:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/03f8fbc3-31f1-4ae6-aca5-b0a060217840)

## Práctica 6.2
Realizar un manual incluyendo capturas de pantalla de los pasos a realizar para llevar a cabo la instalación del servicio de mensajería instantánea openfire en Linux. Para ello sigue los siguientes pasos:

Debemos instalar Java en primer lugar y después descargar Openfire desde la página web.

_**Nota: en este caso al usar la versión xubuntu 22.04 instalamos la versión 11:**_

`apt install openjdk-11-jre`

```console
apt install openjdk-11-jre
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9524422f-afa4-499b-a628-908dba83f55c)

Una vez instalado vamos al navegador y descargamos Openfire:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c0f2b785-0ff1-43c5-b69b-cde625ef8a14)

Vamos a descargar y descomprimimos el archivo:

`tar -xvf openfire_4_8_0.tar.gz`

```console
tar -xvf openfire_4_8_0.tar.gz
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/295ffcfb-95bf-4b04-948d-85192921900d)

Ahora movemos openfire a la carpeta /opt:

`mv openfire /opt`

```console
mv openfire /opt
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/48fa63d2-1f2e-45fc-99ee-4bb4a4487e44)

Nos movemos a la ruta /opt y comprobamos que se ha movido correctamente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ff06f76f-c642-49c1-a258-5c6a0bb80257)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d7c0e7ef-53c5-4600-8b77-60871a2b18b1)

Ahora accedemos a la ruta openfire/bin:

`cd openfire/bin`

```console
cd openfire/bin
```

Y aquí iniciamos el servicio openfire:

`/opt/openfire/bin/openfire start`

```console
/opt/openfire/bin/openfire start
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/eb2fad82-1231-4742-bff2-094dae0a13bb)


Ahora vamos al navegador y accedemos al servicio poniendo _“localhost:9090”_ o _“dominio:9090”_

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cd4d54ee-aa60-4077-a352-9201fe475d40)

Elegimos como idioma el español y configuramos el dominio y el host:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/04675c38-1d02-4493-bc35-ae6891ff9478)

Elegimos base de datos interna:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/77245fdb-ca7a-4d82-9fd0-b38323ff0360)

Y el perfil lo dejamos por defecto:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9cf1d92f-fd86-4e7d-95e3-a6794a0b6c59)

Creamos la cuenta de administrador:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/891f7e41-7fe5-4dbd-a919-93670ddae60e)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1fd1324f-c077-445e-9e37-7686d9350acc)

Ahora vamos a crear los usuarios diego, david, zipi y zape:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ce53134d-0b1d-440c-83ca-f04f5613ed70)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cf3240c7-4aac-41c7-86ea-0c81898abb34)

Ahora en el servidor de windows nos descargamos el cliente de mensajería instantánea PSI:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5e3a1c0c-2cbb-4ad1-aa26-2a820f5cd148)

Lo descomprimimos y damos a psi-portable:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/94ed5a09-c6ca-48fe-a1c2-a2b37a4b0210)

Antes de añadir una cuenta nueva nos vamos a linux y descargamos Spark:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4e78b5fe-26c9-4b99-8e7e-89bf5b51f82c)

Y lo descompromismos:

`tar -xvf spark_3_0_2.tar.gz`

```console
tar -xvf spark_3_0_2.tar.gz
```

Y lo movemos a /opt:

`mv Spark/ /opt/`

```console
mv Spark/ /opt/
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/99bfd7e7-22f7-4237-abd0-7c2e72c0c716)

Ahora usamos el comando:

`/bin/bash Spark`

```console
/bin/bash Spark
```

Sincronizamos dos cuentas en Spark y dos en PSI:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/882ca3c6-4021-4383-993d-355704924fea)


```console

```
```console

```
```console

```
```console

```
```console

```
```console

```


## Práctica 6.4

Instalación de un chat en un sitio web. Añade una página al sitio web creado en el tema 4 que contenga un chat. Comprueba el funcionamiento.
-Instalamos Xampp en una máquina:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d3aa4016-f69f-46c1-934b-b3ba5e9886ef)

Modificamos el archivo de configuración de apache para que la ruta del directorio sea la que hemos puesto nosotros:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2c66f006-ff57-4202-b8bb-f5061347ac4d)

Arrancamos MySQL y Apache y accedemos a phpmyadmin

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/267fe7b1-37e6-42f4-8744-db3d822babf9)

Accedemos a phpmyadmin y creamos una base de datos para el chat:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fd343aa2-8625-489e-b886-decede731014)

En un proyecto en github de chat en php, mysql y javascript podemos descargar la base de datos y la importamos:

[https://github.com/configuroweb/chat_project](https://github.com/configuroweb/chat_project)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7733c531-874e-48d8-89b1-a2393e5a07a0)

Importamos la base de datos del proyecto que hemos descargado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/044d902c-c1a4-4f74-80e7-882bc7b53ee1)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/11832de0-e33f-4952-9af6-854f151054fb)

Descargamos los archivos de php y los pegamos en el sitio web en “c:\xampp\htdocs”:

[Archivos de configuración:](https://github.com/configuroweb/chat_project)

Podemos modificar los ficheros php con un editor:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b16c164d-b5b0-44b0-aa92-08f1aaf63e4a)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/038fb980-0f77-4e65-9904-d36bb85a48e8)

Accedemos al sitio web y ya podemos crear usuarios y chatear:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/56ab0661-fba4-46e8-8081-4afb5777233e)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3f77abd0-ea81-434d-a84e-ca281ac42199)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ee547cdf-6379-4662-ad2c-564f78fabad9)

Ahora podemos comprobar con dos usuarios que llegan mensajes al chat:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5546d5cb-ecbb-41fd-b29e-976457b8c809)

Y podemos ver en la base de datos tanto el chat como el registro:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/29113355-35d7-4ca9-b0b2-e45d21a36d58)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6775fb30-21f2-4155-9739-9df7ba5165d4)
