![Untitled Workspace](https://user-images.githubusercontent.com/31372437/124400211-26bebf80-dcf7-11eb-8405-5a1560dabc94.png)

# 1. Un usuario lista reseñas creadas en su página de incio **(modificado)**
El usuario al ingresar a la app verá los post de las reseñas de los usuarios seguidos, las propias y las públicas, siempre y cuando no haya decidido ocultar el contenido o las reseñas de un usuario particular.

# 2. Un usuario crea un reseña **(modificado)**
Ingresando un título de pelicula/serie(autocomplete), una descripción y un puntaje para poder postear una reseña, guardándose además los géneros y la imagen de esa peli/serie obtenidas de una api externa. No se puede reseñar más de una vez el mismo contenido.

# 3. Buscar contenido por titulo de reseña 
Ahora es posible buscar el contenido que quieras reseñar, mediante el título.

# 4. Ver perfil
Se puede ver el perfil del propio usuario y ver el perfil de otros usuarios también. 

# 5. Registrarse con Facebook o Google 
Se puede realizar el registro a la app mediante ambas cuentas. 

# 6. Filtrar reseñas
Se puede filtrar reseñas por un filtro genérico y/o por los filtros avanzados que corresponden a cada uno de los campos de la reseña. La modificación corresponde al filtro del usuario, será por nombre, apellido o ambos.

# 7. Editar perfil
Se puede editar el nombre, el apellido, el avatar y la privacidad del propio usuario.

# 8. Reseñas en perfil
El usuario al ingresar a su perfil o al de otro usuario, podrá visualizar las reseñas del usuario de ese perfil.

# 9. Buscar usuario
Se puede buscar, a través de paginación, el usuario a seguir o ver su perfil.

# 10. Seguir usuario 
Se puede empezar a seguir usuarios ingresando al perfil de estos o a través del buscador de usuarios.

# 11. Comentar reseña 
Se puede comentar con emojis una reseña. 

# 12. Eliminar reseña
Se puede eliminar reseñas propias. 

# 13. Dejar de seguir usuario
Se puede dejar de seguir usuarios ingresando al perfil de estos o a través del buscador de usuarios.

# 14. Like
Se puede likear reseñas propias o ajenas. También se puede quitar el like. 

# 15. Editar reseña
Se puede editar reseñas propias.

# 16. Chat
Se puede mandar mensajes privados entre usuarios que se siguen mutuamente. 

# 17. Denunciar usuario
Se podrá denunciar a un usuario por tres diferentes tipos de situaciones:
1. Spoiler: Al denunciar a un usuario por spoiler se le suma un score 3 puntos para recibir una penalidad por esto (al llegar a 5 puntos, el usuario no puede publicar por un tiempo parametrizable), se deja de seguir al usuario y se agrega a una lista de usuarios bloqueados para que si el perfil fuese público, no aparezca en el inicio del usuario.
2. No me interesa: Este caso no suma ningún tipo de score, sólo se deja de seguir al usuario y se agrega a una lista de usuarios bloqueados para que si el perfil fuese público, no aparezca en el inicio del usuario.
3. Lenguaje inapropiado: Esta opción le dará 2 puntos al usuario que se suman al score que tiene, se deja de seguir al usuario y se agrega a una lista de usuarios bloqueados para que si el perfil fuese público, no aparezca en el inicio del usuario.

# 18. Denunciar reseña
Un usuario puede denunciar una reseña por los mismos 3 casos que lo haría para un usuario. 
1. Spoiler: Al denunciar una reseña por spoiler el usuario recibe 1 punto de penalidad y se deja la reseña en un listado de reseñas bloqueadas para no verla nuevamente.
2. No me interesa: Este caso no suma ningún tipo de score, sólo se deja la reseña en un listado de reseñas bloqueadas para no verla nuevamente en el inicio.
3. Lenguaje inapropiado: Esta opción le dará 1 punto de penalidad al usuario que publicó la reseña y se deja la reseña en un listado de reseñas bloqueadas para no verla nuevamente.
