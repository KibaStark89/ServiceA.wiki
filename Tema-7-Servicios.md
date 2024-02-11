## Práctica 7.1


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

```console

```
