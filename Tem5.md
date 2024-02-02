Comprobamos que funciona el servicio dns:

`nslookup linux.tema5.abel.org`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6fb21a3f-f55c-4876-844b-765489463841)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a9067679-2d9f-4df5-a27f-d976f9b68748)

Instalamos el servicio Postfix:

`apt install postfix`

Instalamos el paquete Mailutils:

`apt install maiutils`

Mandamos un mensaje de mortadelo a filemon:

``su mortadelo``

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/167b2bb3-c862-447d-8068-8b86bed8090b)

su filemon

`cd /var/mail`
