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


-No tenemos conexión a Internet.
-Para poder conectarnos a Internet hay que editar la conexión VPN. En “Ajustes de IPv4” accedemos a “Rutas” y marcamos las dos casillas.

-Ya tenemos acceso a Internet.
-En cliente Windows:

-En el servidor VPN podemos ver las dos conexiones