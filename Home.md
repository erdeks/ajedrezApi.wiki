# 1.-Registro
{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/registro/{name}/{email}/{password}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Parametro
! Valor
! Comentario
|-
| name
| string
| Nombre para poder realizar registro
|-
| email
| string
| Correo electronico el cual usaras mas adelante cuando quieras acceder y por el cual se te reconocera
|-
| password
| String
| Contraseña para poder iniciar sesion solo tu la debes conocer
|-
!colspan="3"| RESPONSE (JSON)
|-
! Parametro
! Valor
! Comentario
|-
| Nothing
| Nothing
| Simplemente inserta los datos en la base de datos no devuelve nada
|-
|}

# 2.-Login
{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/login/{email}/{password}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Parametro
! Valor
! Comentario
|-
| email
| string
| Correo electronico con el que nos registramos
|-
| password
| string
| Contraseña que pusimos al registrarnos
|-
!colspan="3"| RESPONSE (JSON)
|-
! Parametro
! Valor
! Comentario
|-
| email
| string
| Devuelve el email que usamos al registrarnos.
|-
| token
| string
| devuelve el token que nos identifica de cara a la aplicacion cambia en cada login
|-
|}

# 3.-Ver Partidas
{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/partidas
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Parametro
! Valor
! Comentario
|-
| nothing
| nothing
| Solo llamamos a partidas para cojer informacion
|-
!colspan="3"| RESPONSE (JSON)
|-
! Parametro
! Valor
! Comentario
|-
| Lista
| json
| Devuelve todas las partidas que hay en la base de datos.
|-
|}

# 4.-Entrar a partida
{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/addPartida/{token}/{email}/{idPartida}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Parametro
! Valor
! Comentario
|-
| token
| string
| Token que recibimos al iniciar sesion para comprobar que de verdad somos nostros
|-
| email
| string
| Correo electronico con el que te registraste.
|-
| idPartida
| int
| El identificador de la partida a la que quieres acceder
|-
!colspan="3"| RESPONSE (JSON)
|-
! Parametro
! Valor
! Comentario
|-
| Texto
| string
| Devuelve un mensaje de estado de la sala
|-
|}

# 5.-Movimiento del rey
{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/movRey/{idPartida}/{fila}/{col}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Parametro
! Valor
! Comentari
|-
| idPartida
| int
| Identificador de la partida a la cual pertenece el movimiento.
|-
| fila
| int
| Numero de fila al cual quieres mover
|-
| col
| int
| Numero de columna al cual quieres mover
|-
!colspan="3"| RESPONSE (JSON)
|-
! Parametro
! Valor
! Comentario
|-
| texto
| string
| Devuelve un mensaje sobre la validez del movimiento partiendo de la posicion 1-5.
|-
|}