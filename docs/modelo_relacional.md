# Modelo Relacional - SmartBooking

Tablas de dominio de la aplicación (las 13 tablas del script incluyen además las propias de Django: auth, sesiones, migraciones, etc.).

## usuario

| Campo | Tipo | Restricciones |
|---|---|---|
| id_usuario | INT | PK, AUTO_INCREMENT |
| nombre | VARCHAR(100) | NOT NULL |
| apellido | VARCHAR(100) | NOT NULL |
| email | VARCHAR(254) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL (hash, nunca texto plano) |
| rol | VARCHAR(20) | NOT NULL (usuario / administrador) |
| activo | TINYINT(1) | NOT NULL (1 = activo, 0 = desactivado) |

## reserva

| Campo | Tipo | Restricciones |
|---|---|---|
| id_reserva | INT | PK, AUTO_INCREMENT |
| fecha | DATE | NOT NULL |
| hora_inicio | TIME(6) | NOT NULL |
| hora_fin | TIME(6) | NOT NULL |
| motivo | VARCHAR(255) | NOT NULL |
| creada | DATETIME(6) | NOT NULL |
| id_usuario | INT | NOT NULL, FK -> usuario(id_usuario) |

## token_bloqueado

| Campo | Tipo | Restricciones |
|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT |
| jti | VARCHAR(255) | NOT NULL, UNIQUE |
| bloqueado_en | DATETIME(6) | NOT NULL |

## Relaciones

- **usuario 1 - N reserva**: un usuario puede tener muchas reservas; cada reserva pertenece a exactamente un usuario (FK `reserva.id_usuario` -> `usuario.id_usuario`). Django crea la FK con ON DELETE CASCADE a nivel de aplicación: si se borra un usuario, se borran sus reservas.
- **token_bloqueado**: no tiene FK. Guarda solo el identificador del token (`jti`) para invalidarlo al hacer logout. Es una lista de bloqueo independiente: el `jti` no referencia a un usuario y la tabla se consulta únicamente por `jti` (UNIQUE).