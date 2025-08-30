## APIRest utilizando Express + MYSQL
no olvide construir la tabla;
```
  sql
  
  CREATE TABLE vehiculos
(
	id INT AUTO_INCREMENT PRIMARY KEY,
	marca VARCHAR(30) NOT NULL,
	modelo VARCHAR(30) NOT NULL,
	color VARCHAR(20) NOT NULL,
	precio DECIMAL(9,2) NOT NULL,
	placa CHAR(7) NOT NULL,
	CONSTRAINT uk_placa_vuh UNIQUE (placa)
	)ENGINE = INNODB;
  ```
  Modulos requeridos:
  ```
  npm install express mysql2 dotenv nodemon
  ```

### Buscar vehículo por placa

**GET** `/vehiculos/placa/:placa`

Este endpoint permite buscar un vehículo en la base de datos por su número de placa.
Para probarlo puedes usar **Postman** o la extensión **Thunder Client** en Visual Studio Code.

**Ejemplo de uso:**

```http
GET http://localhost:3000/vehiculos/placa/ABC-123
```

**Respuesta exitosa**

```
{
  "success": true,
  "data": {
    "id": 1,
    "placa": "ABC123",
    "marca": "Toyota",
    "modelo": "Corolla",
    "año": 2020
  }
}
```

**Respuesta si no encuentra la placa**
```
{
  "success": false,
  "message": "Vehiculo no encontrado"
}
```