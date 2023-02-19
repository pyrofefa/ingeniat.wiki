[Welcome to the ingeniat wiki!]

# api/v1/auth/users | POST 
Para registrar un nuevo usuario: 

`{`
    `"name" : "Esteban",`
    `"lastName" : "Flores",`
    `"email" : "tes@test.com",`
    `"password" : "unaprueba",`
    `"role" : "alto"`
`}`

Los roles pueden ser: 
*  "basico" - permiso de acceso
*  "medio" - permiso de acceso y consulta
*  "medio alto" - Permiso de acceso y agregar
*  "alto medio" - permiso de acceso, consulta, agregar y actualizar
*  "alto" - Permiso de acceso, consulta, agregar, actualizar y eliminar

# api/v1/auth/login | POST 
Para entrar y generar el token 

`{`
    `"email" : "",`
    `"password" : ""`
`}`

# api/v1/publications | POST   
Crear publicación:

`{`
    `"title" : "",`
    `"description" : "",`
    `"userId" : `
`}`

# api/v1/publications | PATCH  
Actualizar publicación: 

`{`
    `"title" : "",`
    `"description" : "",`
    `"userId" : `
`}`

# api/v1/publications | GET   
Vista de publicaciones

# api/v1/publications/:id | DELETE  
Eliminar publicación


### Enviar el token generado por medio de bearer token