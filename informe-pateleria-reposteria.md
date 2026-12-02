# Informe Operación Go-Live — Pateleria/ Reposteria -> Tortas personalizadaz, pedidos, recetas, ingredientes y entregas

- Slug: `pateleria-reposteria`
- Inicio: 2026-12-02 14:50 · Informe: 2026-12-02 16:27
- XP: 1100 · Nivel: Guardián del Go-Live
- RTO del jefe: 1 min 35 s
- Huella de la base: 4952b3ad04aa8816
- Volumen de datos creado: 2026-12-02T19:50:37Z

| # | Misión | Semana | Superada | Pistas |
|---|---|---|---|---|
| 1 | Reconocimiento | S1 | 2026-12-02 15:00 | 0 |
| 2 | Datos del dominio | S2 | 2026-12-02 15:28 | 0 |
| 3 | Liberación | S4 | 2026-12-02 15:42 | 0 |
| 4 | Dominio y proxy | S3 | 2026-12-02 15:50 | 0 |
| 5 | Configuración y pruebas | S5 | 2026-12-02 15:53 | 0 |
| 6 | Seguridad y respaldo | S6 | 2026-12-02 15:59 | 0 |
| 7 | Despliegue con rollback | S7 | 2026-12-02 16:13 | 0 |
| 8 | Mantenimiento | S8 | 2026-12-02 16:20 | 0 |
| 9 | Jefe final | S1-S8 | 2026-12-02 16:26 | 0 |

## Insignias

- 🛰️ Explorador
- 🧬 Arquitecto de datos
- 📦 Liberador
- 🌐 Domador de DNS
- 🩺 Médico de guardia
- 🔐 Guardián de secretos
- ⏪ Viajero en el tiempo
- 🧰 Mecánico
- 👾 Matajefes
- 🎯 Francotirador (3 misiones sin pistas)
- ⚡ Relámpago (jefe en menos de 10 min)
- 🔎 Auditor (auditoría de dependencias)
- 📓 Cronista (bitácora completa)

## Bitácora — Pateleria/ Reposteria -> Tortas personalizadaz, pedidos, recetas, ingredientes y entregas

Escribe en cada sección al menos 15 palabras **tuyas** sobre lo que hiciste, con datos de tu
dominio. Las líneas que empiezan con `>` son la guía y no cuentan. `./reto verificar` no da
por superada una misión con su sección vacía.

### Misión 1 — Reconocimiento

> ¿Tu máquina cumple los requisitos? ¿Qué recurso es el más justo y qué pasaría con el sistema de tu dominio en temporada alta?

Con esta revisión puedo saber si mi equipo tiene los recursos necesarios para el sistema. Cuando haya muchos pedidos de tortas, vigilaría la RAM para evitar que la aplicación se ponga lenta al consultar recetas e ingredientes.

### Misión 2 — Datos del dominio

> ¿Qué tabla creaste y por qué es la entidad central de tu dominio? ¿Cómo comprobarías que una migración real no perdió filas?

Creé la tabla pedidos porque me permite organizar cada torta, su fecha de entrega, porciones, estado y precio. También agregué restricciones para evitar códigos repetidos y datos inválidos. Para comprobar que la migración conservó los registros, revisaría que aparezcan los cinco pedidos y compararía el conteo de filas antes y después en una migración real.

### Misión 3 — Liberación

> ¿Qué trampa encontraste al construir o arrancar la versión 1.0.0? ¿Cómo la diagnosticaste?

La trampa era que localhost apuntaba al contenedor de la app, no a la base de datos. Cambiamos el host a db y comprobamos con docker compose ps y /api/version que la versión 1.0.0 arrancó correctamente.

### Misión 4 — Dominio y proxy

> ¿Qué estaba mal en el proxy? ¿Qué nombre de dominio real usarías para tu sistema y qué registro DNS crearías?

El error 502 ocurría porque Caddy enviaba las solicitudes al puerto equivocado y la aplicación no respondía allí. Para producción usaría pedidos.pasteleria.com y crearía un registro A que apuntara a la IP pública del servidor.

### Misión 5 — Configuración y pruebas

> ¿Por qué el contenedor no estaba sano? ¿Qué prueba de humo agregarías para tu dominio?

El healthcheck estaba mal configurado y no confirmaba correctamente que la aplicación estuviera funcionando. Agregaría una prueba de humo que registre un pedido sintético de torta y compruebe que aparece con el estado “recibido”.

### Misión 6 — Seguridad y respaldo

> ¿Dónde quedó la contraseña y por qué ahí? ¿Por qué el rol de respaldo no puede escribir? ¿Cada cuánto respaldarías los datos de tu dominio?

Guardé la contraseña en .env, que no se sube al repositorio, para evitar exponerla en compose.yaml. El rol de respaldo solo puede leer para prevenir cambios accidentales; respaldaría los pedidos diariamente y antes de cada actualización.

### Misión 7 — Despliegue con rollback

> ¿Qué falló en la 1.0.1? ¿Cuánto tardaste en volver a la 1.0.0 y cómo lo harías más rápido la próxima vez?

La versión 1.0.1 falló al aplicar la migración 003 y la aplicación dejó de arrancar. El rollback a la versión 1.0.0 tardó 8,3 segundos; la próxima vez tendría los comandos preparados para volver aún más rápido.

### Misión 8 — Mantenimiento

> ¿Por qué esos límites de logs? ¿Qué tarea de mantenimiento programarías cada semana para tu sistema?

Elegí guardar un máximo de cinco archivos de 5 MB para revisar errores recientes sin llenar el disco. Cada semana comprobaría que los respaldos de pedidos se puedan restaurar y que la aplicación responda correctamente.

### Misión 9 — Jefe final

> ¿Cuánto fue tu RTO? ¿Cuántos datos habrías perdido si el respaldo fuera de ayer? ¿Qué cambiarías del plan de respaldo?

Restauré la base desde el respaldo cifrado y confirmé que su huella coincidiera con la previa. El RTO fue de 1 minuto y 35 segundos. Si el respaldo fuera de ayer, perdería los pedidos y cambios posteriores; aumentaría la frecuencia de las copias para reducir esa pérdida.

Sello: baa792c9d011ed4691ab86ebd4571903
