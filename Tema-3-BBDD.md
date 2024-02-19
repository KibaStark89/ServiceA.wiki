## PRACTICA 1

### Trigger 1:

Creamos un trigger que al insertar un nuevo registro en la tabla videojuegos, se actualice el stock con un mínimo de 50 unidades:

```sql
DELIMITER // 
CREATE TRIGGER insert_stock
AFTER INSERT ON videojuegos
FOR EACH ROW
BEGIN
    DECLARE v_cantidad INT;

    -- Obtener la cantidad existente en stock del nuevo videojuego
    SELECT cantidad INTO v_cantidad
    FROM stock
    WHERE IdVideojuego = NEW.IdVideojuego;

    -- Si el videojuego no está en stock, se inserta con la cantidad mínima
    IF v_cantidad IS NULL THEN
        INSERT INTO stock (IdVideojuego, cantidad)
        VALUES (NEW.IdVideojuego, 50);
    END IF;
END;
//
DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/38fa0251-03fc-4449-b0eb-2e4f7f369743)

Esta es la tabla Stock antes de insertar el videojuego con IdVideojuego 7:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/adedf65d-916d-49be-add2-228210b1f683)

Insertamos datos en la tabla videojuegos:

```sql
INSERT INTO videojuegos.videojuegos (IdVideojuego, Nombre, Desarrollador, Plataforma, Género, FechaLanzamiento, Precio, Descripción)
VALUES (7, 'Horizon Zero Dawn', 'Guerrilla Games', 'PlayStation 4, PlayStation 5, PC', 'Acción-aventura, RPG', '2017-02-28', 39.99, 'Horizon Zero Dawn es un juego de acción-aventura que se desarrolla en un mundo post-apocalíptico donde las máquinas dominan la Tierra y la humanidad vive en tribus primitivas. Controla a Aloy, una joven cazadora, y explora un vasto mundo abierto lleno de misterios y peligros.');
```

Vemos que se han insertado los datos en la tabla videojuegos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f577df26-623d-46af-8be8-d2c027732211)

Y comprobamos que en la tabla stock, se han introducido los datos que se indicaban en el trigger:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/81380890-552f-4da8-9842-138cdcda224a)
