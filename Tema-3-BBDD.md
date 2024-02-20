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

En este trigger vamos a insertar datos en la tabla "compras", al hacerlo se resta 1 en la tabla de "stock" en el registro asociado al Id del videojuego adquirido. Además suma 1 a la CantidadVentas de la tabla "Vendedores" y si CantidadVentas es igual o mayor que 10 inserta el valor de 200 en PlusVentas. También revisa el stock del videojuego, si es inferior a 10, entonces se baja el precio de la tabla "videojuegos" un 10%.

```sql
DELIMITER //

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

Creamos un trigger que, cuando se actualice el campo EstadoR en la tabla reservas y el valor pase a ser "Entregado": 

1-Revisa el stock, si la cantidad actual es inferior a 5, se actualiza el precio en la tabla IdVideojuego con un 20% de descuento.
2-Se reste del campo "saldo" de la tabla "Usuarios" el valor del campo Precio de la tabla "videojuegos" donde el IdVideojuego sea igual al IdVideojuego de la tabla "reservas". 
3-Además en la tabla "Stock" se resta 1 en el campo cantidad del IdVideojuego que sea igual al de la tabla "reservas" que se ha actualizado. 
4-Si el campo cantidad de la tabla "stock" pasa a tener un valor inferior a 5, se actualiza la tabla ReservaVirtual, sumando en el campo "cantidadvirtual" el valor de "cantidad" de la tabla stock más 20.

```sql
DELIMITER //

CREATE TRIGGER actualizar_stock_saldo
AFTER UPDATE ON reservas
FOR EACH ROW
BEGIN

-- Declaración de variables
DECLARE v_Precio DECIMAL(10,2);
DECLARE v_Cantidad INT;
DECLARE v_CantidadVirtual INT;

-- Obtener el Precio del videojuego reservado
SELECT Precio INTO v_Precio
FROM videojuegos
WHERE IdVideojuego = NEW.IdVideojuego;

-- Actualizar el saldo en la tabla "Usuarios"
UPDATE usuarios
SET Saldo = Saldo - v_Precio
WHERE IdUsuario = NEW.IdUsuario;

-- Obtener la cantidad actual del videojuego
SELECT Cantidad INTO v_Cantidad
FROM stock
WHERE IdVideojuego = NEW.IdVideojuego;

-- Actualizar el stock en la tabla "Stock"
UPDATE stock
SET Cantidad = Cantidad - 1
WHERE IdVideojuego = NEW.IdVideojuego;

-- Si la cantidad es inferior a 5, actualizar el stock virtual
IF v_Cantidad < 5 THEN
  SELECT v_Cantidad INTO v_CantidadVirtual
  FROM stockvirtual
  WHERE IdVideojuego = NEW.IdVideojuego;

  UPDATE stockvirtual
  SET CantidadVirtual = v_CantidadVirtual + 20
  WHERE IdVideojuego = NEW.IdVideojuego;
  
  UPDATE videojuegos
  SET Precio = Precio * 0.8 -- Reducir el precio en un 20%
  WHERE IdVideojuego = NEW.IdVideojuego;
END IF;

END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a7e5b89b-c1b8-4a1f-8631-53feb1bca386)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f2130f20-23ae-4551-aa13-5fb7676372e9)


Estas son las tablas antes de actualizar la tabla reservas que es la que dispara el trigger:

Videojuegos:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1fc7c0c5-a2ca-45e0-bf2a-5f0dc9fef929)
El videojuego resaltado es el que vamos a usar en esta trigger.

Reservas:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/3e7729ae-022d-4e23-897b-877f9af8d4ad)


Usuarios:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/66a99712-987c-4d8a-9e93-8eb41d9b902b)

Stock:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4ce22f7f-ab08-4f53-b453-1f4254ca441b)

Stockvirtual:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/811a17ef-82dc-47d3-af88-9106a373b115)


```sql
UPDATE reservas
SET EstadoR = 'Entregado'
WHERE IdReserva = 3;
```

Videojuegos:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8c6929fa-39d0-4205-a0e7-441a10196fb4)

Reservas:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/266022c3-f86a-4427-bb9e-43074c9991ef)

Usuarios:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/816a2aa6-144e-42e0-af7e-52867b7b3b00)

Stock:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/eb69751d-6201-4a38-8924-f404e8f90ef2)

Stockvirtual:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/bd102acf-f306-453e-9b70-ab07b255c994)

### Trigger 5

Creo un trigger que revise antes de cambiar el correo electrónico del cliente si es el mismo que ya existe:

```sql
DELIMITER //

CREATE TRIGGER verificar_correo_usuario BEFORE UPDATE ON usuarios FOR EACH ROW
BEGIN
    -- Verificar si el correo electrónico ha sido modificado
    IF NEW.CorreoUsuario = OLD.CorreoUsuario THEN
        -- Si el correo electrónico es el mismo, cancelar la actualización
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'El nuevo correo electrónico es el mismo que el actual';
    END IF;
END;
//

DELIMITER ;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/27ebfdea-0263-4684-baa4-00818f45ba63)

Vamos a comprobar que funcione, la tabla usuarios es esta:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/dad8ffa5-0b97-4a14-aa55-975e67648509)

Probamos poniendo el mismo email al Id 1:

```sql
UPDATE usuarios
SET CorreoElectronico = 'maria@gmail.com'
WHERE IdUsuario = 1;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/720262a5-585e-4035-9274-8e98a132b90c)

Probamos a ponerle otro email:

```sql
UPDATE usuarios
SET CorreoElectronico = 'mariasegundo@gmail.com'
WHERE IdUsuario = 1;
```
Comprobamos que se ha ejecutado correctamente y que se ha cambiado en la tabla:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a0a53b3e-d6d4-434b-a844-5a3c57639293)

### Trigger 6:

Creo un trigger que en la tabla Valoraciones, cuando se actualiza una puntuación, revise si es la misma puntuación que ya existe, si no lo es, entonces se cambia. Además cambia el comentario por defecto:

```sql
DELIMITER //

CREATE TRIGGER actualizar_puntuacion_comentario
BEFORE UPDATE ON Valoraciones
FOR EACH ROW
BEGIN
    -- Verifica si la nueva puntuación es igual a la antigua
    IF NEW.Puntuacion = OLD.Puntuacion THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'La nueva puntuación es igual a la anterior';
    ELSE
        -- Actualiza el campo Comentario basado en la puntuación
        IF NEW.Puntuacion < 5 THEN
            SET NEW.Comentario = 'Es un juego nefasto';
        ELSEIF NEW.Puntuacion >= 5 AND NEW.Puntuacion <= 8 THEN
            SET NEW.Comentario = 'Es un gran juego';
        ELSE
            SET NEW.Comentario = 'Un juego excelente';
        END IF;

        -- Actualiza el campo Puntuacion en la tabla Valoraciones
        SET NEW.Puntuacion = NEW.Puntuacion;
    END IF;
END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/166546a2-7aa9-4f9d-82df-f89a721cf49a)

Esta es la tabla Valoraciones actualmente:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/9d0f1426-aa3d-40b8-b1d8-9ecfc86c1294)


```sql
UPDATE valoraciones
SET Puntuacion = 8
Where IdValoracion = 5;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a03b24cd-14d0-4481-b620-7e4ae3661e83)

```sql
UPDATE valoraciones
SET Puntuacion = 9
Where IdValoracion = 5;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/ae41124f-0955-4450-89d9-885c14f467f8)

### Trigger 7:


### Trigger 8:


### Trigger 9:


## PRACTICA 2


### EJERCICIO A 

Cuando se ingrese un jugador en la plantilla de un equipo se actualizará el número de jugadores totales que tiene el propio equipo sumándole 1.

```sql
Delimiter //
Create trigger a
After Insert On campeonato.jugadores
For each row
Begin
	Update campeonato.equipos set n_jugadores = n_jugadores + 1
Where idEquipo = new.idEquipo;
End;
//
Delimiter ;```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a23686b2-ca3c-4ed9-8abc-2f79e33d79c1)

Insertamos un nuevo jugador:

```sql
INSERT INTO jugadores (IdJugador, NombreJugador, Posicion, IdEquipo, Goles_total)
VALUES (null,'Jugador 11', 'Portero', 1, 1);
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d08211db-0847-44ad-bdfc-3595de12ac8c)

Esta es la tabla equipos antes de insertar el nuevo jugador en el equipo 1:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/507f422e-8f2e-4870-8d0a-4abac8a970ca)

Tras insertar el jugador, vemos que se ha sumado 1 al número total de jugadores del equipo 1:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b0551369-7369-47ce-a916-29f874bae6b4)

### EJERCICIO B

Cuando se inserte un nuevo partido, se actualizará la tabla equipos sumándole un 1 a partido ganado, perdido o empatado según el resultado del partido.

```sql
DELIMITER //

CREATE TRIGGER actualizar_partidos_equipos AFTER INSERT ON partidos
FOR EACH ROW
BEGIN
    IF NEW.Resultado_local > NEW.Resultado_visitante THEN
        UPDATE Equipos
        SET P_ganados = P_ganados + 1
        WHERE IdEquipo = NEW.IdEquipoL;
    ELSEIF NEW.Resultado_local < NEW.Resultado_visitante THEN
        UPDATE Equipos
        SET P_perdidos = P_perdidos + 1
        WHERE IdEquipo = NEW.IdEquipoL;
    ELSE
        UPDATE Equipos
        SET P_empatados = P_empatados + 1
        WHERE IdEquipo = NEW.IdEquipoL;
    END IF;

    IF NEW.Resultado_local < NEW.Resultado_visitante THEN
        UPDATE Equipos
        SET P_ganados = P_ganados + 1
        WHERE IdEquipo = NEW.IdEquipoV;
    ELSEIF NEW.Resultado_local > NEW.Resultado_visitante THEN
        UPDATE Equipos
        SET P_perdidos = P_perdidos + 1
        WHERE IdEquipo = NEW.IdEquipoV;
    ELSE
        UPDATE Equipos
        SET P_empatados = P_empatados + 1
        WHERE IdEquipo = NEW.IdEquipoV;
    END IF;
END;
//

DELIMITER ;
```

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/676c20d1-4b47-4517-a0c3-8d8c37ce54ba)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e7bb8b93-d500-4e65-8a7a-c5fda1239d21)

Ahora vamos a insertar un nuevo partido y vemos como se modifica la tabla equipo:

```sql
INSERT INTO Partidos (IdPartido, IdEquipoL, IdEquipoV, Fecha, Resultado_local, Resultado_Visitante)
VALUES (null,1, 2, '2024-02-19', 2, 1);
```
Esta es la tabla equipos antes de ejecutar la inserción de datos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f8533556-ceb9-44b9-902a-b2cb7e867180)

Y aquí vemos que se han modificado los datos en la tabla:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4a430b36-9db2-4be3-9ccc-16f899f641aa)


### EJERCICIO C

Cuando se borre un jugador de la tabla jugadores, se deben borrar sus datos de la tabla partidosdisputados y restarle 1 al total de jugadores del equipo al que pertenecía.

```sql
DELIMITER //

CREATE TRIGGER borrar_jugador
AFTER DELETE ON jugadores
FOR EACH ROW
BEGIN
    -- Eliminar los datos del jugador de la tabla partidosdisputados
    DELETE FROM partidosdisputados WHERE IdJugador = OLD.IdJugador;

    -- Restar 1 al total de jugadores del equipo al que pertenecía el jugador
    UPDATE Equipos
    SET N_jugadores = N_jugadores - 1
    WHERE IdEquipo = OLD.IdEquipo;
END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/54227103-4f25-4eac-a9dc-1df74cb2cb87)

Vamos a borrar al jugador con id 11:

```sql
DELETE FROM Jugadores
WHERE IdJugador = 11;
```
Estas son las tablas antes de borrar al jugador con IdJugador 11:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/043f82f4-23c9-42cc-adca-bfa9c4752348)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1216335a-d1bd-4f17-a762-91eddd8bc7cf)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b2768f1f-5e6a-40fa-995a-4da8ac44c68d)

Y tras la eliminación del jugador 11:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/c0e4782f-d4c6-4507-80ed-dde5e04e70e6)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/236d3b35-ddaa-4e93-a655-6961bfbc8aef)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/2ff29708-bf3b-4022-8fa4-ced9e82b470c)


### EJERCICIO D

Cuando se borre un partido, se debe restar un partido ganado, perdido o empatado a los equipos según proceda.

```sql
DELIMITER //

CREATE TRIGGER borrar_partido
AFTER DELETE ON partidos
FOR EACH ROW
BEGIN
    UPDATE equipos
    SET P_ganados = P_ganados - (OLD.Resultado_local > OLD.Resultado_Visitante),
        P_perdidos = P_perdidos - (OLD.Resultado_local < OLD.Resultado_Visitante),
        P_empatados = P_empatados - (OLD.Resultado_local = OLD.Resultado_Visitante)
    WHERE IdEquipo = OLD.IdEquipoL;

    UPDATE equipos
    SET P_ganados = P_ganados - (OLD.Resultado_Visitante > OLD.Resultado_local),
        P_perdidos = P_perdidos - (OLD.Resultado_Visitante < OLD.Resultado_local),
        P_empatados = P_empatados - (OLD.Resultado_Visitante = OLD.Resultado_local)
    WHERE IdEquipo = OLD.IdEquipoV;
END;
//
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/13c9423c-a5b2-4e51-89b8-46c088d0724e)


Eliminamos el partido con IdPartido 111:

```sql
DELETE FROM partidos
WHERE IdPartido = 111;
```

Estas son las tablas partidos y equipos antes del borrado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/fa4e65d2-a011-40b6-a2fa-48f0a3ebe407)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/1b838445-1820-401f-923f-5fb04af03ad1)

Y quedan así después del borrado:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b2616c33-9e11-4306-abc5-16257a4543b9)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/189f5a55-f69f-4c30-8546-9fcbb176f56e)

### EJERCICIO E

Cuando un jugador meta un gol, se debe actualizar el resultado del partido en el que esté jugando, el número de goles a favor, en contra y los puntos en la clasificación del equipo local y del visitante, y sumar 1 al número de goles totales de ese jugador. (Nota: Hay que comparar el resultado actual con el que había antes de anotarse el gol.)

```sql
DELIMITER //

CREATE TRIGGER actualizar_resultado_antes_de_gol
BEFORE INSERT ON Goles
FOR EACH ROW
BEGIN
    -- Obtener el resultado actual del partido antes de anotar el gol
    DECLARE resultado_local_actual INT;
    DECLARE resultado_visitante_actual INT;
    
    SELECT Resultado_local, Resultado_Visitante
    INTO resultado_local_actual, resultado_visitante_actual
    FROM Partidos
    WHERE IdPartido = NEW.IdPartido;

    -- Actualizar el número total de goles del jugador
    UPDATE Jugadores
    SET Goles_total = Goles_total + 1
    WHERE IdJugador = NEW.IdJugador;

    -- Actualizar el resultado del partido para el equipo local
    UPDATE Partidos
    SET Resultado_local = resultado_local_actual + 1
    WHERE IdPartido = NEW.IdPartido
    AND IdEquipoL = (SELECT IdEquipo FROM Jugadores WHERE IdJugador = NEW.IdJugador);

    -- Actualizar el resultado del partido para el equipo visitante
    UPDATE Partidos
    SET Resultado_Visitante = resultado_visitante_actual + 1
    WHERE IdPartido = NEW.IdPartido
    AND IdEquipoV = (SELECT IdEquipo FROM Jugadores WHERE IdJugador = NEW.IdJugador);
END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a81f264e-dd0f-4b78-ab4e-6b639572ad15)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/0013f580-15f8-491d-ad47-5501d400a2b0)

Insertamos un gol:

```sql
INSERT INTO Goles (IdGol, idJugador, IdPartido)
VALUES (null, 1, 110);
```
Estas son las tablas antes de insertar el gol:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/adaa26a7-ad5c-45a3-bf02-3dc591bec580)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f15ed956-bfad-4971-ad1a-e18ecd79bbfe)

Y esta son las tablas después de insertar el gol:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6d50703d-7e00-4b60-a824-cea127c7470f)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/e9cdec32-665f-4594-a255-9e56c50b2c80)


### EJERCICIO F

Cuando se borre un equipo, se deben borrar los partidos que haya disputado ese equipo como local o como visitante.

```sql
DELIMITER //

CREATE TRIGGER borrar_partidos_por_equipo
AFTER DELETE ON Equipos
FOR EACH ROW
BEGIN
    -- Borrar los partidos disputados por el equipo como local
    DELETE FROM PartidosDisputados WHERE IdPartido IN (SELECT IdPartido FROM Partidos WHERE IdEquipoL = OLD.IdEquipo);
    
    -- Borrar los partidos disputados por el equipo como visitante
    DELETE FROM PartidosDisputados WHERE IdPartido IN (SELECT IdPartido FROM Partidos WHERE IdEquipoV = OLD.IdEquipo);
END;
//

DELIMITER ;
```
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/520f3172-dc8b-439e-bec5-59b9c472ede2)

Borramos un equipo:

```sql
DELETE FROM Equipos WHERE IdEquipo = 10;
```

Estas son las tablas antes del borrado del equipo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b4ac01b8-4077-480f-b6a0-f48a998163ae)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/a6f64710-7a55-4459-af07-610af701b3e9)

Y así quedan tras el borrado del equipo:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/944abdb5-1f0b-4fac-8460-cc914d789471)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b75995e2-e7a2-410f-a35d-9422e695132e)

### EJERCICIO G

Cuando se borre un partido, se deben borrar los goles de los jugadores en ese partido y actualizar la tabla jugadores restándole al número total de goles del jugador los goles borrados anteriormente.


```sql
DELIMITER //

DROP TRIGGER IF EXISTS borrar_goles_por_partido //

CREATE TRIGGER borrar_goles_por_partido
AFTER DELETE ON partidos
FOR EACH ROW
BEGIN
    DECLARE total_goles INT;

    -- Calcular la cantidad total de goles de los jugadores que participan en el partido que se está eliminando
    SELECT COUNT(*) INTO total_goles
    FROM goles
    WHERE IdPartido = OLD.IdPartido;

    -- Restar la cantidad total de goles de los jugadores al campo Goles_total en la tabla jugadores
    UPDATE jugadores
    SET Goles_total = Goles_total - total_goles
    WHERE IdJugador IN (SELECT IdJugador FROM goles WHERE IdPartido = OLD.IdPartido);

    -- Eliminar los registros de goles asociados al partido que se está borrando
    DELETE FROM goles WHERE IdPartido = OLD.IdPartido;
END;
//
```

## PRACTICA 3

Crear una base de datos distribuida utilizando MySQL Workbench

En primer lugar en dos máquinas virtuales instalamos workbench:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/f436eb0c-27b1-4dfa-9b15-d52d02fa94d5)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4dd3424e-43d1-4d78-9c66-7a2e856353c1)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/19cff580-17b2-4bcd-8d56-5ca3d8cb9bc5)

Una vez que finaliza la instalación vamos a esta ruta:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/444e8a93-8503-4ec7-a61e-afa8aef0e655)

Y editamos el archivo my:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d93e38e7-fcc8-4742-a931-289085a983aa)
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/4e36079c-ccb7-4645-9b5f-b52fe6ad67e5)

Comentamos la línea 147 y la línea 140, en ambas máquinas:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/8b89e835-6c27-4b48-a792-ba4e2d66d211)

Guardamos y damos a reiniciar el server mysql:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/890d82af-298b-412b-8937-b7a9b41b4a7f)

Accedemos a workbench y modificamos los privilegios del usuario root:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/911755d1-a0a4-4697-ada7-7ffedfcb1303)

Importamos una base de datos.

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/d879b754-5572-42b8-bd5f-76d50f4feee6)

Cambiamos el usuario master:
![image](https://github.com/KibaStark89/ServiceA/assets/158571166/6749812f-c671-407b-9131-dfe1723b4b33)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/def91d3e-722c-46c0-b924-2d1d8b203fa3)

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/b98f8827-7402-42ff-a4c5-8586be426c31)

La tabla usuarios tiene estos datos:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/43a84d60-d19f-4643-a1ea-cd04ef8efd20)

Cambiamos en la máquina 2 el nombre del primer usuario:

![image](https://github.com/KibaStark89/ServiceA/assets/158571166/cace8689-70bf-4bf3-9ece-1e5a2bd0bfb3)

Ahora en la máquina 1, aunque actualicemos sigue el nombre anterior.




