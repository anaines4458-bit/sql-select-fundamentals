¿Por qué es mala práctica usar SELECT * en producción? Mencioná al menos dos razones concretas (rendimiento, mantenibilidad, seguridad).
Pensando  en términos de rendimiento y buenas prácticas en reportes o entornos de producción: si una tabla tiene millones de filas o 50 columnas y solo necesitás 2, traer todo consume memoria innecesaria, vuelve la consulta más lenta y puede romper reportes si la estructura de la tabla cambia.
Sobre la seguridad :Cuando ejecutás SELECT *, la base de datos devuelve todas las columnas de la tabla, incluidas aquellas que no necesitás para tu análisis o reporte.
El riesgo de seguridad principal es la exposición involuntaria de datos sensibles 
Si la tabla tiene o llega a tener columnas con datos personales o críticos (por ejemplo: contraseñas cifradas, números de tarjeta, tokens, DNI o sueldos), un SELECT * expone esa información a la capa de la aplicación, logs o usuarios que no deberían tener acceso.
Buena práctica: Especificar únicamente las columnas necesarias (por ejemplo: SELECT order_id, customer_id, total_amount) garantiza que solo viajen los datos autorizados para esa consulta.

¿Por qué son importantes los alias para un stakeholder no técnico?
 El alias permite que el nombre tecnico en ingles de una columna sea entendible y por ende su contenido para el usuario de la tabla
  ej. si una columna de la tabla esta nominada como tx-xx ,  no se sabe que es , pero si le coloco el alias nro_de_ticket si 
  El uso de un alias (AS) permite renombrar la columna en el resultado final para que sea representativa del negocio.













 
