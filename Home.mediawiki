{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/registro/{name}/{email}/{password}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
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
! Paràmetre
! Valor
! Comentari
|-
| Nothing
| Nothing
| Simplemente inserta los datos en la base de datos no devuelve nada
|-
|}

{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/login/{email}/{password}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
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
! Paràmetre
! Valor
! Comentari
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

{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/partidas
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
|-
| nothing
| nothing
| Solo llamamos a partidas para cojer informacion
|-
!colspan="3"| RESPONSE (JSON)
|-
! Paràmetre
! Valor
! Comentari
|-
| Lista
| json
| Devuelve todas las partidas que hay en la base de datos.
|-
|}

{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/addPartida/{token}/{email}/{idPartida}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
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
! Paràmetre
! Valor
! Comentari
|-
| Texto
| string
| Devuelve un mensaje de estado de la sala
|-
|}

{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://ajedrezapi.tk/api/movRey/{idPartida}/{fila}/{col}
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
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
! Paràmetre
! Valor
! Comentari
|-
| texto
| string
| Devuelve un mensaje sobre la validez del movimiento
|-
|}