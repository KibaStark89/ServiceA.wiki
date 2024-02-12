## PRÁCTICA 7.1


Configuramos una dns para esta máquina:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/532ffe41-3caf-4c3f-88b4-5aaf921880ed)


Instalamos el servicio:

```console
apt install icecast2

```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/68403715-d733-4df4-b7be-7b67933d1167)


Configuramos el servicio icecast2:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9640f4e3-67e7-41d3-85fb-da34ce93e9fd)

Ponemos nuestro servidor:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1c876a56-64f5-40fc-9ded-1f5e87a783d2)

Configuramos la contraseña:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5ce780ac-64cc-4963-b93b-035f4182b65a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/95d2fb85-7f27-4cca-81fc-c10c13856d0f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a564e4b1-8b3d-481d-b54f-afc8e5d355da)

Ahora en el navegador accedemos con el puerto 8000:

http://icecast.tema7.abel.org:8000/

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/30afd7fd-9e70-4dfe-a789-e05fd783147e)

Entramos en administración:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/89de0717-3912-4a5f-9187-7ebab56b4229)

Crea una playlist, para ello instalamos vorbis-tools:

```console
apt install ices2 vorbis-tools
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/25220614-f850-45f5-9d6e-f8d39e6231f8)

Instalamos también rar:

```console
apt install rar
```
Una vez que tenemos las canciones, creamos una carpeta en /etc llamada ices2

```console
mkdir /etc/ices2
```
Copiamos el xml ubucado en /usr/share/doc/ices2/examples/ a la carpeta que acabamos de crear:

```console
cp /usr/share/doc/ices2/examples/ices-playlist.xml /etc/ices2/
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/08716eed-d833-4393-a1c6-8d6578e82e2a)

Editamos dicho archivo:

```console
gedit ices-playlist.xml
```
En la línea 35 indicamos la ruta de la playlist:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/adc34ffb-56be-4d2e-bb84-1e3094dcd71f)

En la línea 59 ponemos el hostname. En la 61 ponemos la contraseña y en la línea 62 ponemos dónde se va a montar la lista:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/82b8218c-328c-41da-bdbe-a3feaf916269)

Creamos en este directorio la carpeta de música:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f20cc8b9-5f62-4036-b3e2-3a061129b977)

Y movemos la música a esta carpeta:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d579bb2a-e10b-4eed-99b4-6ea2ea406eef)

Creamos el fichero playlist.txt con la lista de reproducción:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d0133ad0-54ef-4525-8d2f-b9e79400368e)

Reiniciamos el servicio:

```console
systemctl reload icecast2
```
Activamos la lista de reproducción:

```console
ices2 /etc/ices2/ices-playlist.xml
```
En otra máquina podemos acceder a la playlist:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4eeffe0e-14da-41b4-bb24-8b63cf2a4fdf)

## PRÁCTICA 7.2

Realiza la instalación y configuración de un servidor multimedia Plex en Windows (Server 2022 o 10) y la aplicación cliente en un equipo distinto. Comparte documentos de audio y vídeo y demuestra que se pueden reproducir en el equipo cliente sin necesidad de tener almacenados dichos documentos en local.

Descargamos e instalamos el servidor Plex en un equipo.

https://www.plex.tv/media-server-downloads/?cat=computer&plat=windows#plex-media-server

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/160e2734-e4a4-4b43-a3d5-5b51fb728700)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/38b803e3-d328-46d4-a9a5-f5a4efd8de30)

En otra máquina instalamos el cliente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e98d20f1-8cae-4a30-a36c-58cb1d335b61)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2238f1c8-aa52-48c3-98d6-26f5dac7b905)

Vamos a configurar el servidor de plex:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/19c08e5b-c2c9-46e1-93f3-77f02a1e97c7)

Añadimos un par de bibliotecas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e587f902-c82f-41a8-854a-c3e421c7de4e)

Ahora podemos revisar que dichas bibliotecas aparecen:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e22f8aa2-90d7-4db3-bc2d-49be61cbe6b1)

Y comprobamos que hay archivos en ambas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/19047bff-f172-4abf-8bc8-11439cfca701)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9b52f8ec-6e16-462f-8372-da27d9dd71b1)

Vamos a compartir el acceso a la carpeta de imágenes a otro usuario, mediante su email:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a4a7abd2-7b5a-47a3-827b-e2465836b94c)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b41f095b-f572-43ba-ae6d-06d250d54db1)

Se genera un enlace:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/68d98f9e-17c2-4811-a83b-8cb090b3063a)


Le pasamos este enlace al usuario que queremos que tenga acceso, este acepta y en la app de plex se puede ver lo siguiente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/075f1116-a5b7-4549-95c2-dd548de50bff)


Tenemos acceso a la biblioteca de fotos

## PRÁCTICA 7.3

Configuración de la herramienta OBS para realizar streaming en youtube o twitch. Para ello sigue los siguientes pasos:
Instalamos y configuramos el OBS para poder emitir en directo.
Descargamos OBS de la página web y lo instalamos.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2bd5ac0e-b812-4015-b114-bd5f112101a0)

Una vez instalado añadimos las siguientes fuentes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b6c71054-099c-4e68-8c2a-3fdc382db523)


En Ajustes -> Salida->Modo Avanzado podemos configurar la tasa de bits con la que vamos a emitir

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/edf9dc28-2049-474d-87a5-369544767e07)

Configura youtube o twitch para poder emitir en directo.
Nos registramos en Twitch si no tenemos ya cuenta, en mi caso tengo ya una cuenta.

Nos vamos al perfil y seleccionamos panel de control del creador:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ba4b852b-33c2-48fb-a5de-d3007c68941e)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9878e0e8-8a69-4c87-87d5-f827221a3c41)

En el apartado configuración --> stream, seleccionamos que se guarden las emisiones anteriores:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0fd81c8a-6522-4b0a-8898-f7c73bcd0ef4)

En este mismo apartado copiamos la clave de la transmisión y vamos al obs, en emisiones --> ajustes seleccionamos twitch y pegamos la clave:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9e59b3c3-8461-481a-897f-4ba916079e5b)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/5f47919d-4246-4153-819b-342456bfc524)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/539404e2-4d91-4ef9-99f7-d1c21a8dc7d0)



## PRÁCTICA 7.5

Instalación de la central telefónica FreePBX. Para ello sigue los siguientes pasos:
Instalamos y configuramos FreePBX en Linux.

Descargamos freePBX:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/baa86d18-8563-46b3-a0ad-df7c95618f4c)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b5658e9a-db28-4048-8da2-c9b61772b010)

Creamos una nueva máquina, configuramos la red en modo “Adaptador puente” y cargamos la ISO de freeBPX y procedemos a instalar:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a8abc0f0-ab87-49e1-a0c3-695b54d3f150)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8ae063d6-7603-4b55-8582-7d311f5aefdc)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/34140e62-ab28-45f8-bb54-3fa15ca6e6fc)

Hay que crear la contraseña del root:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8a9f27dd-d083-4ec8-9779-2f6fe5992f63)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b1497892-6915-41c1-bde7-16987d9acf6b)

*Contraseña: alumno

La instalación lleva un tiempo en realizarse, una vez finalizada cerramos la máquina y quitamos la iso:



La instalación lleva un tiempo en realizarse:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bd380262-3dfe-4512-b251-5783e6b81c4a)

Debemos tener la máquina en adaptador puente, y eliminamos la iso. Volvemos a encender la máquina.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bebd65ee-ac4d-4d7a-ad5f-2ee74684520c)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9004aae1-b539-443d-bfe6-fab8ed4b5f9d)

Accedemos desde el navegador a la ip que nos aparece en la captura anterior:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/76ceeedd-3be6-4cfa-8506-7303cd94e044)

Creamos el usuario administrador:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b8e6cae1-e1f8-4495-9d9f-c1262a496472)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c0c092a4-0003-4dd2-858b-3fa5a7166e67)

Accedemos a FreePBX Administration:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f3b64250-f583-43e6-b007-9dd54a10b01a)

Ahora seguimos todos los pasos y en las siguientes ventamos damos a todas skip:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/31fb969b-fe67-40fb-ba03-b87174db8fba)


![image](https://github.com/KibaStark89/ServiceA/assets/158571166/089bdcfc-3bde-4caf-b81e-33b196ff1491)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dd1389f9-73fb-403a-93b6-4cd1cba81089)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c8e5653b-620a-4c47-9ca1-b3a7030e1e0f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/64032451-7472-4afc-a7ee-417a0bba2759)

En esta última pantalla, nos da un error, debemos dar a apply config.

Volvemos a la máquina y hacemos un reinicio.

En el navegador, refrescamos la web, aceptamos de nuevo todo y nos sale la siguiente web:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f0c6ddb8-d366-441e-adce-958cffc498dc)


*Nota: puede que tarde y haya que insistir hasta que salga.

Vamos a conectividad --> outbound routes:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dad42bed-8876-4c49-9a22-208d7f0942e5)

Debemos crear 4 extensiones telefónicas.

Agregamos la extensión “New Sip [chan-pjsip]” y creamos la extensión del usuario:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6ec400f4-66df-4dd9-a86f-dbc5fd3c6b6e)

Damos a submit y creamos así las 4 extensiones:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/09b892f8-7691-4c1d-aae3-0b49300020d1)

Damos a apply config.

Sincroniza dos extensiones en dos softphones de dos máquinas distintas.
Instalamos “linphone” en dos máquinas Linux y configuramos los usuarios.

```console
apt install linphone
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/01fd28aa-b5b4-494b-a0b3-9bbf9e2fcc25)

Abrimos linphone:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b89b4352-7841-4411-8550-d8fac9f1a54d)

Añadimos las cuentas sid:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d577e347-ca99-4238-94b1-b85e21cfec15)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/af8d9940-5ee8-4e91-a74b-fac48fd06a7c)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cc25347c-4470-4845-b802-3558f3c024be)

En una máquina Windows descargamos “ZoiPer” y lo instalamos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1684017b-f870-46cd-bf43-2ab99d12ce28)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7fecba37-ec9c-4066-9abf-e6f1ee4f9869)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/aa902137-ebf4-4955-9ccd-b65ac4368058)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0726d5e5-9f1c-4d07-bef2-b362decdbd0b)

Y ya estamos conectados:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d1575ae2-ab39-4f55-9bd8-ec02b9fbf317)

Comprueba el funcionamiento estableciendo comunicación entre ellas.
Llamamos desde una máquina de Linux:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/84a8245d-1ac4-43b0-b5e1-014b5d010a33)

En windows aceptamos la llamada:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/69643bec-9359-4563-afa7-491093cb5f95)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6a0029ca-b07c-4172-aea9-b6f1686830e4)

Desde windows llamamos a linphone:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c8de6b11-90f7-4ecb-9f88-1c54973900ec)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/7555c8e3-14c0-4439-926c-23845787b8b4)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f5c53dda-5a00-4444-b43f-a581d8949b11)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cf58f4c9-deb3-4a30-adcb-cc95e84482f9)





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

```console

```
