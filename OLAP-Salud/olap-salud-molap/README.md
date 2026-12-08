# Práctica OLAP: Atenciones de salud (modelo estrella + simulación MOLAP)

**Fuente:** `salud.csv`, con 100 visitas médicas entre el 5 de enero y el 3 de marzo de 2023, en 5 ciudades del Ecuador.
**Herramienta:** PostgreSQL (pgAdmin).
**Script completo:** [`olap_salud_molap.sql`](olap_salud_molap.sql)

---

## 1. Modelo estrella

El **proceso de negocio** es la atención médica. El **grano** es **una visita** (una fila del CSV = una fila de la tabla de hechos).

| Tabla | Tipo | Contenido | Filas |
|---|---|---|---|
| `fact_atencion` | Hechos | Medidas: `costo_total`, `costo_medicina`, `costo_procedimiento`, `dias_estancia`, `es_emergencia` | 100 |
| `dim_tiempo` | Dimensión | fecha, año, trimestre, mes, nombre_mes, día | 55 |
| `dim_paciente` | Dimensión | patient_id, edad, género, grupo de edad | 100 |
| `dim_ciudad` | Dimensión | ciudad | 5 |
| `dim_departamento` | Dimensión | departamento del hospital | 5 |
| `dim_especialidad` | Dimensión | especialidad médica | 6 |
| `dim_diagnostico` | Dimensión | grupo de diagnóstico | 7 |
| `dim_procedimiento` | Dimensión | tipo de procedimiento | 5 |
| `dim_seguro` | Dimensión | tipo de seguro | 4 |
| `dim_resultado` | Dimensión | resultado de la atención | 4 |

`visit_id` y `doctor_id` se quedan en la tabla de hechos como **dimensiones degeneradas**. Son códigos que no tienen más atributos.

```mermaid
erDiagram
    dim_tiempo        ||--o{ fact_atencion : id_tiempo
    dim_paciente      ||--o{ fact_atencion : id_paciente
    dim_ciudad        ||--o{ fact_atencion : id_ciudad
    dim_departamento  ||--o{ fact_atencion : id_departamento
    dim_especialidad  ||--o{ fact_atencion : id_especialidad
    dim_diagnostico   ||--o{ fact_atencion : id_diagnostico
    dim_procedimiento ||--o{ fact_atencion : id_procedimiento
    dim_seguro        ||--o{ fact_atencion : id_seguro
    dim_resultado     ||--o{ fact_atencion : id_resultado
    fact_atencion {
        int visit_id PK
        int doctor_id
        int es_emergencia
        int dias_estancia
        numeric costo_medicina
        numeric costo_procedimiento
        numeric costo_total
    }
```

**Observaciones de los datos:**
- El mismo `patient_id` aparece con distinta edad o género. Por ejemplo, el 210 aparece con 70 años y con 25 años, y el 142 aparece como F y como M. Por eso `dim_paciente` usa una **clave sustituta** (`id_paciente`) para cada combinación de paciente, edad y género.
- El mismo `doctor_id` aparece con especialidades distintas. Por eso la especialidad es su propia dimensión y el médico queda como dimensión degenerada.

### Creación en PostgreSQL

Se creó la base `salud_olap` en pgAdmin y se cargó el CSV en una tabla de origen (`stg_salud`).

![Base de datos salud_olap](capturas/01_base_salud_olap.png)

![Archivo salud.csv de origen](capturas/02_csv_origen.png)

![Tabla stg_salud: 100 filas y costo total 99128.05](capturas/03_staging_comprobacion.png)

Luego se crearon las dimensiones y la tabla de hechos:

![Creación de las dimensiones](capturas/04_create_dimensiones.png)

![Tablas creadas](capturas/05_tablas_creadas.png)

![fact_atencion: 100 filas y mismo costo total](capturas/06_fact_comprobacion.png)

![Filas de cada dimensión](capturas/07_conteo_dimensiones.png)

### Diagrama del modelo estrella (ERD en pgAdmin)

![Modelo estrella en pgAdmin](capturas/08_modelo_estrella.png)

---

## 2. Vista materializada (simulación de MOLAP)

PostgreSQL no tiene un motor MOLAP real. Para **simular MOLAP** se crea una **vista materializada**, que guarda los datos **ya sumados**. Así las consultas no vuelven a recorrer `fact_atencion`.

```sql
CREATE MATERIALIZED VIEW mv_atenciones AS
SELECT
  t.anio, t.mes, t.nombre_mes,
  c.ciudad, e.especialidad, p.genero, g.diagnostico, sg.tipo_seguro,
  COUNT(*)             AS num_visitas,
  SUM(f.es_emergencia) AS num_emergencias,
  SUM(f.costo_total)   AS costo_total
FROM fact_atencion f
JOIN dim_tiempo t       ON f.id_tiempo = t.id_tiempo
JOIN dim_ciudad c       ON f.id_ciudad = c.id_ciudad
JOIN dim_especialidad e ON f.id_especialidad = e.id_especialidad
JOIN dim_paciente p     ON f.id_paciente = p.id_paciente
JOIN dim_diagnostico g  ON f.id_diagnostico = g.id_diagnostico
JOIN dim_seguro sg      ON f.id_seguro = sg.id_seguro
GROUP BY t.anio, t.mes, t.nombre_mes, c.ciudad, e.especialidad, p.genero, g.diagnostico, sg.tipo_seguro;
```

| Comprobación | Valor |
|---|---|
| Filas guardadas en la vista | 89 (en lugar de 100 visitas, porque juntó las que coinciden) |
| Visitas | 100 |
| Emergencias | 39 |
| Costo total | $99.128,05 (igual que en `fact_atencion`) |

Si cambian los datos, la vista se actualiza con `REFRESH MATERIALIZED VIEW mv_atenciones;`.

![Creación de la vista materializada: SELECT 89](capturas/09_vista_materializada.png)

![Comprobación de la vista materializada](capturas/10_vista_comprobacion.png)

---

## 3. Consultas MOLAP y respuestas

Todas las consultas leen **solo** de `mv_atenciones`.

### Pregunta 1. ¿Cuál es el costo total de atención por especialidad, ciudad y mes?

```sql
SELECT especialidad, ciudad, mes, nombre_mes,
       SUM(costo_total) AS costo_total
FROM mv_atenciones
GROUP BY especialidad, ciudad, mes, nombre_mes
ORDER BY especialidad, ciudad, mes;
```

El resultado tiene 48 filas. Las combinaciones más costosas son:

| Especialidad | Ciudad | Mes | Costo total (USD) |
|---|---|---|---|
| Traumatología | Ambato | Febrero | 16.001,00 |
| Traumatología | Quito | Febrero | 11.140,00 |
| Traumatología | Cuenca | Febrero | 9.820,00 |
| Oncología | Loja | Enero | 8.920,00 |
| Traumatología | Quito | Enero | 4.910,00 |

Totales por especialidad:

| Especialidad | Costo total (USD) |
|---|---|
| Traumatología | 58.263,75 |
| Medicina General | 14.952,70 |
| Oncología | 14.766,00 |
| Neumología | 4.711,40 |
| Ginecología | 3.365,00 |
| Cardiología | 3.069,20 |

**Respuesta:** Traumatología es la especialidad que más cuesta ($58.263,75, el 59 % del total). Le siguen Medicina General y Oncología. La combinación más alta es **Traumatología en Ambato en febrero ($16.001)**. Febrero es el mes más costoso ($54.431), porque concentra muchas cirugías mayores de fracturas. Marzo es bajo porque los datos llegan solo hasta el 3 de marzo.

![Pregunta 1: costo por especialidad, ciudad y mes](capturas/11_pregunta1.png)

**Pivot por mes** (una columna por mes):

![Pregunta 1: pivot por mes](capturas/12_pregunta1_pivot.png)

**Roll-up** con subtotales por especialidad y total general ($99.128,05):

![Pregunta 1: roll-up, inicio](capturas/13_pregunta1_rollup_a.png)

![Pregunta 1: roll-up, subtotales y total general](capturas/14_pregunta1_rollup_b.png)

### Pregunta 2. ¿Qué ciudad o ciudades tuvieron el mayor número de emergencias por mes y género?

`RANK()` numera las ciudades de mayor a menor dentro de cada mes y género. Con `puesto = 1` se quedan todas las ciudades empatadas en el primer lugar, por eso la pregunta dice "ciudad **o ciudades**".

```sql
WITH emerg AS (
  SELECT mes, nombre_mes, genero, ciudad,
         SUM(num_emergencias) AS emergencias
  FROM mv_atenciones
  GROUP BY mes, nombre_mes, genero, ciudad
),
ranking AS (
  SELECT *, RANK() OVER (PARTITION BY mes, genero ORDER BY emergencias DESC) AS puesto
  FROM emerg
)
SELECT nombre_mes AS mes, genero,
       STRING_AGG(ciudad, ', ' ORDER BY ciudad) AS ciudad_o_ciudades,
       MAX(emergencias) AS max_emergencias
FROM ranking
WHERE puesto = 1
GROUP BY mes, nombre_mes, genero
ORDER BY mes, genero;
```

| Mes | Género | Ciudad o ciudades | Emergencias |
|---|---|---|---|
| Enero | F | Guayaquil | 3 |
| Enero | M | Loja | 3 |
| Febrero | F | Ambato, Quito (empate) | 3 |
| Febrero | M | Quito | 5 |
| Marzo | F | Quito | 1 |
| Marzo | M | Ambato | 1 |

**Respuesta:** **Quito** es la ciudad que más se repite: es la primera en febrero para ambos géneros (5 emergencias de hombres, el valor más alto) y en marzo para mujeres. En enero las primeras son Guayaquil (mujeres) y Loja (hombres). En febrero, para mujeres, hay **empate entre Ambato y Quito**.

![Pregunta 2: ciudad con más emergencias por mes y género](capturas/15_pregunta2.png)

Tabla completa para comprobar los empates:

![Pregunta 2: emergencias por mes, género y ciudad](capturas/16_pregunta2_detalle.png)

### Pregunta 3. Por diagnóstico y tipo de seguro, ¿cuál es el costo promedio por visita y en qué ciudad o ciudades es más alto?

El promedio se calcula como `SUM(costo_total) / SUM(num_visitas)`. No se usa `AVG`, porque la vista ya tiene filas agrupadas y sacar el promedio de promedios daría un resultado incorrecto.

```sql
WITH por_ciudad AS (
  SELECT diagnostico, tipo_seguro, ciudad,
         SUM(costo_total) / SUM(num_visitas) AS promedio_ciudad
  FROM mv_atenciones
  GROUP BY diagnostico, tipo_seguro, ciudad
),
general AS (
  SELECT diagnostico, tipo_seguro,
         SUM(num_visitas) AS visitas,
         ROUND(SUM(costo_total) / SUM(num_visitas), 2) AS costo_promedio_visita
  FROM mv_atenciones
  GROUP BY diagnostico, tipo_seguro
),
ranking AS (
  SELECT *, RANK() OVER (PARTITION BY diagnostico, tipo_seguro ORDER BY promedio_ciudad DESC) AS puesto
  FROM por_ciudad
)
SELECT g.diagnostico, g.tipo_seguro, g.visitas, g.costo_promedio_visita,
       STRING_AGG(r.ciudad, ', ' ORDER BY r.ciudad) AS ciudad_mas_alta,
       ROUND(MAX(r.promedio_ciudad), 2) AS promedio_en_esa_ciudad
FROM general g
JOIN ranking r ON r.diagnostico = g.diagnostico AND r.tipo_seguro = g.tipo_seguro AND r.puesto = 1
GROUP BY g.diagnostico, g.tipo_seguro, g.visitas, g.costo_promedio_visita
ORDER BY g.diagnostico, g.tipo_seguro;
```

| Diagnóstico | Seguro | Visitas | Costo promedio por visita (USD) | Ciudad más alta | Promedio en esa ciudad (USD) |
|---|---|---|---|---|---|
| Cáncer | Mixto | 2 | 2.315,00 | Ambato | 4.350,00 |
| Cáncer | Privado | 4 | 2.393,75 | Loja | 2.393,75 |
| Cáncer | Público | 1 | 235,00 | Loja | 235,00 |
| Cáncer | Sin seguro | 1 | 326,00 | Loja | 326,00 |
| Covid-19 | Mixto | 1 | 280,00 | Quito | 280,00 |
| Covid-19 | Público | 6 | 500,25 | Cuenca | 1.580,50 |
| Covid-19 | Sin seguro | 1 | 282,00 | Guayaquil | 282,00 |
| Diabetes | Privado | 4 | 216,08 | Guayaquil | 228,30 |
| Diabetes | Público | 5 | 194,80 | Cuenca | 200,50 |
| Embarazo | Privado | 2 | 218,00 | Ambato, Loja (empate) | 218,00 |
| Embarazo | Público | 5 | 585,80 | Guayaquil | 1.170,00 |
| Fractura | Mixto | 10 | 1.536,80 | Quito | 2.526,67 |
| Fractura | Privado | 10 | 2.216,68 | Quito | 3.610,00 |
| Fractura | Público | 9 | 2.329,44 | Ambato | 2.680,33 |
| Fractura | Sin seguro | 3 | 461,63 | Guayaquil | 568,00 |
| Hipertensión | Mixto | 1 | 222,00 | Guayaquil | 222,00 |
| Hipertensión | Privado | 3 | 208,00 | Ambato | 232,00 |
| Hipertensión | Público | 10 | 215,12 | Guayaquil | 328,00 |
| Hipertensión | Sin seguro | 1 | 218,00 | Loja | 218,00 |
| Neumonía | Mixto | 4 | 836,25 | Quito | 1.385,00 |
| Neumonía | Privado | 4 | 231,00 | Ambato | 244,00 |
| Neumonía | Público | 10 | 726,04 | Loja | 1.124,00 |
| Neumonía | Sin seguro | 3 | 322,00 | Guayaquil | 341,00 |

**Respuesta:**
- Los diagnósticos más caros por visita son **Cáncer** (unos $2.300 con seguro privado o mixto) y **Fractura** (de $1.500 a $2.300 con seguro), porque incluyen cirugías mayores y hospitalización.
- El promedio más alto por ciudad es **Cáncer con seguro Mixto en Ambato ($4.350)**, seguido de **Fractura con seguro Privado en Quito ($3.610)**.
- Las visitas **sin seguro** cuestan mucho menos (Fractura sin seguro $461,63), porque casi todas son consultas en emergencias y no cirugías.
- **Quito** encabeza las fracturas con seguro mixto o privado. **Guayaquil** encabeza varios casos de público y sin seguro. En Embarazo privado hay **empate entre Ambato y Loja**.

*Nota.* Varias combinaciones tienen solo 1 visita, así que su promedio no es representativo.

![Pregunta 3: costo promedio por diagnóstico y seguro](capturas/17_pregunta3.png)

Tabla completa por ciudad para comprobar:

![Pregunta 3: costo promedio por diagnóstico, seguro y ciudad](capturas/18_pregunta3_detalle.png)

---

## 4. Conclusión

El modelo estrella separa las medidas (costos, emergencias, días de estancia) de sus contextos: tiempo, paciente, ciudad, especialidad, diagnóstico y seguro. La vista materializada `mv_atenciones` guarda los totales ya calculados, de modo que las tres preguntas se responden sin volver a la tabla de hechos. Esa es la idea de MOLAP, simulada en un motor relacional. Si llegan visitas nuevas, basta con ejecutar `REFRESH MATERIALIZED VIEW`.
