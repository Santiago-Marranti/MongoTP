# Trabajo Practico de MongoDB

En este proyecto se ponen a prueba conceptos vistos en las clases de Base de Datos 3.

## Imágenes

<img width="1364" height="680" alt="image" src="https://github.com/user-attachments/assets/c8da8277-5a21-43ac-ac42-af1dcce08928" />

## Pipeline exportado desde compass (5 stages)
```
        const pipeline = [
            {
                '$match': {
                'precio': {
                    '$gt': 0
                }
                }
            }, {
                '$project': {
                'categoria': 1, 
                'cantidad': 1, 
                'recaudacionVenta': {
                    '$multiply': [
                    '$precio', '$cantidad'
                    ]
                }
                }
            }, {
                '$group': {
                '_id': '$categoria', 
                'totalRecaudado': {
                    '$sum': '$recaudacionVenta'
                }, 
                'cantidadItems': {
                    '$sum': '$cantidad'
                }, 
                'ventaPromedio': {
                    '$avg': '$recaudacionVenta'
                }
                }
            }, {
                '$match': {
                'totalRecaudado': {
                    '$gt': 315
                }
                }
            }, {
                '$sort': {
                'totalRecaudado': -1
                }
            }
        ];
```

## Para probar el proyecto

Ingresar los siguientes comandos:

### Backend

Pararse en la carpeta del backend:
``` cd backend ```

Ejecutar server.js
``` node server.js ```

### Frontend

Pararse en la carpeta del Frontend:
``` cd frontend ```

Ejecutar el siguiente comando:
``` pnpm start ```





