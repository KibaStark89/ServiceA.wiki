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

### Trigger 2:

Creo un trigger para que cuando se realiza la inserción de la compra de un videojuego, se busque en la tabla "videojuegos" el precio de dicho videojuego y se insert en la tabla "compras":

```sql
DELIMITER //

CREATE TRIGGER insertar_precio_compra
BEFORE INSERT ON compras
FOR EACH ROW
BEGIN
    -- Obtener el precio del videojuego
    DECLARE v_precio DECIMAL(10,2);
    SELECT Precio INTO v_precio
    FROM videojuegos
    WHERE IdVideojuego = NEW.IdVideojuego;

    -- Insertar el precio en el campo PrecioCompra de la tabla compras
    SET NEW.PrecioCompra = v_precio;
END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cae22665-3841-42cf-9073-672ca47eb087)

Estas son las tablas Videojuegos y Compras antes de insertar nuevos datos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4ecf1af4-c623-4c99-8e3e-d8265ff1dfc8)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6852a6c3-045d-404c-ba46-82e658e8cc26)

Insertamos datos en la tabla compras para revisar que el precio se actualiza:

```sql
INSERT INTO compras (IdCompra, IdUsuario, IdVendedor, IdVideojuego, FechaCompra, EstadoCompra)
VALUES (4, 2, 3, 4, '2024-01-12', 'Recibida');
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d0140042-c409-4f2e-9b66-c2d3a53c5f14)

Como vemos, en el código no hemos puesto el precio del artículo, este ha salido de la tabla videojuegos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0e54a55c-c002-497a-8814-70ae503c9ef8)
 
### Trigger 3:

En este trigger vamos a insertar datos en la tabla "compras", al hacerlo se resta 1 en la tabla de "stock" en el registro asociado al Id del videojuego adquirido. Además suma 1 a la CantidadVentas de la tabla "Vendedores". Y además revisa el stock del videojuego, si es inferior a 10, entonces se baja el precio de la tabla "videojuegos" un 10%.

```sql
DELIMITER //

DROP TRIGGER IF EXISTS realizar_compra //

CREATE TRIGGER realizar_compra
BEFORE INSERT ON compras
FOR EACH ROW
BEGIN
    DECLARE last_id INT;
    
    -- Obtener el último IdCompra y sumarle 1
    SELECT COALESCE(MAX(IdCompra), 0) + 1 INTO last_id FROM compras;
    
    -- Asignar el nuevo valor de IdCompra al nuevo registro
    SET NEW.IdCompra = last_id;
    
    -- Restar 1 al campo cantidad en la tabla stock
    UPDATE stock
    SET cantidad = cantidad - 1
    WHERE IdVideojuego = NEW.IdVideojuego;

    -- Sumar 1 a la CantidadVentas de la tabla Vendedores
    UPDATE vendedores
    SET CantidadVentas = CantidadVentas + 1
    WHERE IdVendedor = NEW.IdVendedor;

    -- Verificar si el vendedor tiene 10 o más ventas y actualizar PlusVentas en consecuencia
    IF (SELECT CantidadVentas FROM vendedores WHERE IdVendedor = NEW.IdVendedor) >= 10 THEN
        UPDATE vendedores
        SET PlusVentas = PlusVentas + 200
        WHERE IdVendedor = NEW.IdVendedor;
    END IF;

    -- Verificar si el stock del IdVideojuego es inferior a 10 y actualizar el precio en la tabla videojuegos
    IF (SELECT cantidad FROM stock WHERE IdVideojuego = NEW.IdVideojuego) < 10 THEN
        UPDATE videojuegos
        SET Precio = Precio * 0.9 -- Reducir el precio en un 10%
        WHERE IdVideojuego = NEW.IdVideojuego;
    END IF;
END;
//

DELIMITER ;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c9d6f16b-ac51-4ff7-a56b-72769f0d226a)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c08e987a-fb99-4b84-b462-3ac4c907d6cf)

Estas son las tablas actualmente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a4b5e715-cce4-4699-bd0e-7eabccc2c7d9)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ed2084b3-f524-4ae4-9ef8-d6013e3eeb7d)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/63e6242e-6382-408f-b163-64d928fc27a3)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/01c0f7fb-58ca-4448-a298-198c94721f3b)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f0b1f04f-b206-45a7-91ea-eeab4375d7b3)

Vamos a insetar datos en la tabla "compras":

```sql
INSERT INTO compras (IdCompra, IdUsuario, IdVendedor, IdVideojuego, FechaCompra, EstadoCompra)
VALUES (null, 2, 3, 4, '2024-01-2', 'Recibida');
```

*En el valor de IdCompra pongo null, ya que es autoincremental.
**No pongo precio, porque el trigger anterior localiza el precio del artículo.

Ahora comprobamos si se ha ejecutado correctamente. Miramos tabla por tabla.

Compras:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/da497473-021f-4e07-8632-518c6cfb2254)

Stock:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/41d5dca3-01b4-4e1e-897b-24bb21a3b693)

Vendedores:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bc2ed6f8-014d-4f89-93d5-c731d29f70fc)

Ventas:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e8965e90-1a05-4d4d-8dcb-32e30c6f0c66)

Videojuegos:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a11c9aa7-2b1b-4bf6-a121-623ac51b12b4)





### Trigger 4:

Es un trigger que actualiza la tabla de stock, cuando se actualiza la tabla videojuegos, revisa si el stock es inferior al mínimo (50) y si es así lo actualiza al mínimo (por ejemplo cuando se realiza un pedido).
```sql
DELIMITER // 
CREATE TRIGGER actualiza_stock_update
AFTER UPDATE ON videojuegos
FOR EACH ROW
BEGIN
    DECLARE v_cantidad INT;

    -- Obtener la cantidad existente en stock del videojuego actualizado
    SELECT cantidad INTO v_cantidad
    FROM stock
    WHERE IdVideojuego = NEW.IdVideojuego;

    -- Si la cantidad es menor a 50, se actualiza a la mínima requerida
    IF v_cantidad < 50 THEN
        -- Se actualiza la cantidad a la mínima requerida
        UPDATE stock
        SET cantidad = 50
        WHERE IdVideojuego = NEW.IdVideojuego;
    END IF;
END;
//
DELIMITER ;

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cfdd54d5-de36-4d32-9858-5678ccd4d6b3)

Para comprobarlo, vamos a hacer un update que no va a generar realmente ningún cambio sobre la tabla videojuegos, pero nos sirve para comprobar si el trigger funciona y actualiza la tabla de stock.

```