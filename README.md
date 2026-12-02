¿Por qué es mala práctica usar SELECT * en producción? Mencioná al menos dos razones concretas (rendimiento, mantenibilidad, seguridad).
Pensando  en términos de rendimiento y buenas prácticas en reportes o entornos de producción: si una tabla tiene millones de filas o 50 columnas y solo necesitás 2, traer todo consume memoria innecesaria, vuelve la consulta más lenta y puede romper reportes si la estructura de la tabla cambia.
¿Por qué son importantes los alias para un stakeholder no técnico?
 El alias permite que el nombre tecnico de una columna sea entendible y por ende su contenido para el usuario de la tabla
  ej. si una columna de la tabla esta nominada como tx-xx ,  no se sabe que es , pero si le coloco el alias nro_de_ticket si 













 
