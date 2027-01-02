# outer-joins-ministore

Tu README debe responder las siguientes preguntas con argumentos propios y ejemplos concretos del ejercicio:

1 - ¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?

La función de LEFT JOIN es conservar todas las filas de tabla que definamos "hacia la izquierda", este caso productos. Si la tabla con la cuál la estamos uniendo,
es decir, la "derecha", no devuelve valores, autocompletará con NULL según sea necesario, en este caso, que queríamos ver qué productos tenían ventas, si el producto
no encuentra ventas, devolverá NULL en la columna ventas. 
Si utilizáramos INNER JOIN, cuya función es devolver sólo filas que tengan coincidencia, nos estaríamos perdiendo datos que nos pueden servir.
Llevándolo a la realidad, por ejemplo, nos estaríamos perdiendo de identificar qué productos quedan en stock sin venderse. 

2 - ¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?

Como la pregunta apuntaba a visualizar las ventas que no tenían un producto registrado, la tabla que necesitábamos ver completa es Ventas.
Por tanto, dejamos productos a la izquierda para mantener la misma estructura que la Consulta 1 y que se vea que lo único que cambia es qué lado se conserva. El mismo resultado se obtiene con ventas LEFT JOIN productos, invirtiendo el orden de las tablas.

3 - ¿Qué representan los valores NULL en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que venta_id sea NULL en la Consulta 1 y que producto_id de productos sea NULL en la Consulta 2.

Los valores NULL no apuntan a datos vacíos o errores, sino a que no se encontró una coincidencia entre filas en las tablas que estamos tratando de unir para obtener datos que nos sirvan como información. 
Si el producto aparece en la Tabla Productos, pero arroja un resultado NULL en la Tabla Ventas, significa que si bien el producto está registrado en su correspondientr tabla, no condujo a transacciones representadas en la Tabla Ventas, por tanto, entendemos que no se vendió.
En el caso del NULL de Productos en la tabla Ventas, esto significa que el resultado arrojado demostró una venta sin posibilidad de identificación de qué producto se trata, lo que nos lleva a analizar el porqué: Al no haber una Foreing Key hacia Productos en la Tabla Ventas, se permitió cargar un código inexistente. 

4 - ¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?

FULL OUTER JOIN sirve cuando tengo dos fuentes que deberían coincidir y necesito encontrar las diferencias en las dos direcciones al mismo tiempo. Es la lógica de una conciliación.

Un caso que me interpela por mi trabajo en el sector Patrimonio del Área Contable de un Hospital: el control de inventario de bienes de uso. De un lado está el registro del sistema (los bienes dados de alta con su número de etiqueta) y del otro el relevamiento físico (los bienes que efectivamente se encontraron en cada sector). Con un FULL OUTER JOIN por número de etiqueta obtengo en una sola consulta:

Bienes que coinciden: están registrados y se encontraron físicamente.
Bienes registrados pero no encontrados (NULL del lado del relevamiento): posibles faltantes, traslados no informados o bajas no registradas.
Bienes encontrados pero no registrados (NULL del lado del sistema): bienes sin alta, con la etiqueta mal cargada o recibidos por donación sin registrar.

Otros ejemplos con la misma lógica:

Conciliación bancaria: movimientos del extracto del banco contra movimientos registrados en la contabilidad.
Migración de sistemas: comparar los clientes del sistema viejo con los del nuevo para verificar que no se perdió ni duplicó ninguno.
