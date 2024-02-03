## Práctica 5.2

Instalamos el servicio evolution:

`apt-get install evolution`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/580c32be-3204-4b6e-9890-7fe57a8c897f)

Instalamos el servicio Postfix:

`apt install postfix`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/62d3452e-38fc-44d5-8fb4-fde4eb928856)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/48461e78-a87a-44d3-9692-28e4f7434a7b)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/417fec26-9056-4d81-b02d-8dcce827f448)

Instalamos el paquete Mailutils:

`apt install maiutils`
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/75c43308-84bd-4956-9cac-e42b86337b2d)

Creamos los usuarios mortadelo, filemon, diego y david:
`adduser mortadelo`

Comprobamos que funciona el servicio dns:

`nslookup linux.tema5.abel.org`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6fb21a3f-f55c-4876-844b-765489463841)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a9067679-2d9f-4df5-a27f-d976f9b68748)

Mandamos un mensaje de mortadelo a filemon:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/64761594-f46f-40b5-964a-fa6b15cffdeb)

su filemon

`cd /var/mail`

`cat filemon`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ff7ad943-334f-4fc1-87fd-db16410dd3e4)

Sincronizamos las cuentas de diego y david en evolution:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0ef6297a-61fb-4659-afe1-efd95ae2d863)

En receptor de correo ponemos ninguno:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2cee844c-17c8-475a-b515-192c8478a90e)

En “Envío de correo” se selecciona “El servidor requiere autenticación” y “STARTTLS”. Poner puerto “25” y clicar en “Comprobar tipos soportados”.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ae0bbe74-64c6-41fb-9ab8-b37205ebd141)

Enviamos mail de david a diego:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/56df71f8-829b-49a3-909e-b041ee6f1477)

Desde terminal entramos en diego:

`cd /var/mail`
`cat diego`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d8780b2f-d330-4723-b303-7e8ff67eca75)

## Práctica 5.3

`telnet localhost 25`

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3b1a8317-d728-4120-b55c-8a5a5c231b1a)

EHLO:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1b816857-7da4-4da6-b8d9-ed8f8b1e0549)

MAIL FROM:<mortadelo@tema5.abel.org>

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ed25b735-3c38-4f1c-b928-d68ba1288e25)

RCPT TO:<david@tema5.abel.org>

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f73634bd-b518-480e-bfd0-55855a139a5c)

DATA:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e382c449-0a59-4c28-bb70-314cd2dff529)

SUBJECT:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0ca81b8e-14ee-4a56-9347-ab581d215d13)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/81297b04-1195-4e0c-9557-923150ad81fe)







