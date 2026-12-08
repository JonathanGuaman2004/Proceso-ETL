<div align="center" style="font-family: Arial, Helvetica, sans-serif; color: #0C233F; max-width: 900px; margin: 0 auto;">

  <!-- Encabezado institucional -->
  <div style="background-color: #0C233F; padding: 32px 20px; border-radius: 8px 8px 0 0;">
  <img src="../../img/logos/EPN-blanco.png"
         alt="Logo de la Escuela Politécnica Nacional"
         width="200">
<h1 style="color: #FFFFFF; font-size: 25px; margin: 20px 0 8px;">
      ESCUELA POLITÉCNICA NACIONAL
    </h1>
<p style="color: #DBD49A; font-size: 17px; margin: 0;">
      Facultad de Ingeniería en Sistemas
    </p>

  </div>

  <!-- Línea institucional -->
  <div style="height: 5px; background-color: #E22726;"></div>

  <!-- Información académica -->
  <div style="padding: 38px 24px 28px; border: 1px solid #E2E8F0; border-top: none;">

<p style="color: #E22726; font-size: 13px; font-weight: bold; letter-spacing: 2px;">
      INFORME ACADÉMICO - PRÁCTICA OLAP
    </p>

<div style="width: 65px; height: 3px; background-color: #F4BC47; margin: 18px auto;"></div>

<h2 style="color: #0C233F; font-size: 28px; margin: 20px 0;">
      ANÁLISIS OLAP DE ATENCIONES DE SALUD: MODELO ESTRELLA Y SIMULACIÓN MOLAP
    </h2>

<p style="font-size: 16px; color: #475569;">
      <strong>Materia:</strong> Business Intelligence<br>
      <strong>Paralelo:</strong> GR2SW_2026-B<br>
      <strong>Fecha:</strong> 8 de diciembre de 2026
    </p>

<br>

<!-- Integrantes -->
<div style="background-color: #F7F5E9; border-left: 4px solid #F4BC47; padding: 20px; margin: 10px auto; max-width: 520px;">

<h3 style="color: #0C233F; font-size: 17px; margin-top: 0;">
        INTEGRANTES
      </h3>

<p style="color: #334155; line-height: 1.9; margin-bottom: 0;">
        Guamán Maza Jonathan Steven<br>
        Jarrin Román Helen Scarleth<br>
        Maldonado Simbaña Shirley Estefani<br>
        Sigcha Diaz Christian David
      </p>

</div>

  </div>

  <!-- Pie decorativo -->
  <div style="height: 4px; background-color: #F4BC47;"></div>

</div>

---

**[Enlace al repositorio de GitHub][1]**

---

## Índice

### Contenido

1. [Objetivos](#objetivos)
   - [Objetivo general](#objetivo-general)
   - [Objetivos específicos](#objetivos-específicos)
2. [Entregables](#entregables)
3. [Fuente de datos](#fuente-de-datos)
4. [Diseño del modelo estrella](#diseño-del-modelo-estrella)
5. [Problemas encontrados](#problemas-encontrados)
6. [Implementación en PostgreSQL](#implementación-en-postgresql)
7. [Vista materializada (simulación MOLAP)](#vista-materializada-simulación-molap)
8. [Consultas MOLAP y respuestas a las preguntas](#consultas-molap-y-respuestas-a-las-preguntas)
   - [Pregunta 1](#pregunta-1)
   - [Pregunta 2](#pregunta-2)
   - [Pregunta 3](#pregunta-3)
9. [ROLAP frente a la simulación MOLAP](#rolap-frente-a-la-simulación-molap)
10. [Conclusiones](#conclusiones)
11. [Referencias bibliográficas](#referencias-bibliográficas)
12. [Declaración de uso de IA](#declaración-de-uso-de-ia)

### Índice de figuras

- [Figura 1. Creación de la base de datos salud_olap](#figura-1)
- [Figura 2. Archivo fuente salud.csv](#figura-2)
- [Figura 3. Carga y comprobación de la tabla stg_salud](#figura-3)
- [Figura 4. Creación de las dimensiones](#figura-4)
- [Figura 5. Tablas creadas en el esquema public](#figura-5)
- [Figura 6. Comprobación de la tabla de hechos](#figura-6)
- [Figura 7. Número de filas de cada dimensión](#figura-7)
- [Figura 8. Modelo estrella en pgAdmin (ERD)](#figura-8)
- [Figura 9. Creación de la vista materializada](#figura-9)
- [Figura 10. Comprobación de la vista materializada](#figura-10)
- [Figura 11. Pregunta 1: costo por especialidad, ciudad y mes](#figura-11)
- [Figura 12. Pregunta 1: pivot por mes](#figura-12)
- [Figura 13. Pregunta 1: roll-up por especialidad (inicio)](#figura-13)
- [Figura 14. Pregunta 1: roll-up con subtotales y total general](#figura-14)
- [Figura 15. Pregunta 2: ciudades con más emergencias por mes y género](#figura-15)
- [Figura 16. Pregunta 2: emergencias por mes, género y ciudad](#figura-16)
- [Figura 17. Pregunta 3: costo promedio por diagnóstico y seguro](#figura-17)
- [Figura 18. Pregunta 3: costo promedio por diagnóstico, seguro y ciudad](#figura-18)

### Índice de tablas

- [Tabla 1. Estructura del archivo salud.csv](#tabla-1)
- [Tabla 2. Tablas del modelo estrella](#tabla-2)
- [Tabla 3. Comprobación de la vista materializada](#tabla-3)
- [Tabla 4. Combinaciones de mayor costo (Pregunta 1)](#tabla-4)
- [Tabla 5. Costo total por especialidad (Pregunta 1)](#tabla-5)
- [Tabla 6. Ciudades con más emergencias por mes y género (Pregunta 2)](#tabla-6)
- [Tabla 7. Costo promedio por diagnóstico y tipo de seguro (Pregunta 3)](#tabla-7)
- [Tabla 8. ROLAP frente a la simulación MOLAP](#tabla-8)

---

## Objetivos

### Objetivo general

- Implementar un modelo estrella en PostgreSQL a partir del archivo `salud.csv`, crear una vista materializada con datos agregados que simule el almacenamiento MOLAP y responder, mediante consultas sobre esa vista, las preguntas de negocio sobre costos y emergencias de las atenciones de salud.

### Objetivos específicos

- Diseñar un modelo estrella con una tabla de hechos de visitas médicas y sus dimensiones de tiempo, paciente, ciudad, especialidad, diagnóstico, seguro y otras.
- Crear la vista materializada `mv_atenciones`, que guarda los totales ya calculados por mes, ciudad, especialidad, género, diagnóstico y tipo de seguro.
- Responder las tres preguntas planteadas usando únicamente la vista materializada, aplicando operaciones OLAP como roll-up, pivot y ranking.

---

## Entregables

| Entregable | Ubicación en el repositorio |
|---|---|
| Archivo fuente | [`fuentes/salud.csv`](fuentes/salud.csv) |
| Script SQL (modelo, vista materializada y consultas) | [`consultas/consultas.sql`](consultas/consultas.sql) |
| Diagrama del modelo estrella (pgAdmin) | [`consultas/diagrama estrella.pgerd`](consultas/diagrama%20estrella.pgerd) ([Figura 8](#figura-8)) |
| Capturas de pantalla | [`capturas/`](capturas/) |
| Respuestas a las preguntas | [Consultas MOLAP y respuestas](#consultas-molap-y-respuestas-a-las-preguntas) |

---

## Fuente de datos

Se utilizó el archivo [`salud.csv`](fuentes/salud.csv), proporcionado en el Aula Virtual. Contiene **100 visitas médicas** entre el 5 de enero y el 3 de marzo de 2023, en cinco ciudades del Ecuador: Quito, Guayaquil, Cuenca, Loja y Ambato.

<a id="tabla-1"></a>

**Tabla 1:** Estructura del archivo salud.csv.

| Grupo | Columnas |
|---|---|
| Visita | `visit_id`, `visit_date`, `is_emergency`, `length_of_stay_days`, `outcome` |
| Paciente | `patient_id`, `patient_age`, `patient_gender` |
| Lugar y atención | `city`, `hospital_department`, `doctor_id`, `specialty` |
| Clínica | `diagnosis_group`, `procedure_type` |
| Seguro | `insurance_type` |
| Costos | `cost_medicine`, `cost_procedure`, `total_cost` |

_Nota: 100 registros y 18 columnas. Elaboración propia._

<a id="figura-2"></a>

> **Figura 2:** Archivo fuente salud.csv.
>
> ![Archivo fuente](capturas/02_csv_origen.png)
>
> _Descripción: Primeros registros del archivo `salud.csv` abierto en Excel, con las 18 columnas separadas por comas._

---

## Diseño del modelo estrella

El **proceso de negocio** es la atención médica y el **grano** es **una visita**: cada fila del CSV es una fila de la tabla de hechos. Las medidas son los costos, los días de estancia y si la visita fue de emergencia. Alrededor de ellas están las dimensiones que responden cuándo, quién, dónde y qué.

<a id="tabla-2"></a>

**Tabla 2:** Tablas del modelo estrella.

| Tabla | Tipo | Campos | Filas | Responde |
|---|---|---|---|---|
| `fact_atencion` | Hechos | `visit_id`, 9 claves foráneas, `doctor_id`, `es_emergencia`, `dias_estancia`, `costo_medicina`, `costo_procedimiento`, `costo_total` | 100 | ¿Cuánto costó la visita? ¿Fue emergencia? |
| `dim_tiempo` | Dimensión | `id_tiempo`, `fecha`, `anio`, `trimestre`, `mes`, `nombre_mes`, `dia` | 55 | ¿Cuándo? |
| `dim_paciente` | Dimensión | `id_paciente`, `patient_id`, `edad`, `genero`, `grupo_edad` | 100 | ¿Quién? |
| `dim_ciudad` | Dimensión | `id_ciudad`, `ciudad` | 5 | ¿Dónde? |
| `dim_departamento` | Dimensión | `id_departamento`, `departamento` | 5 | ¿En qué área del hospital? |
| `dim_especialidad` | Dimensión | `id_especialidad`, `especialidad` | 6 | ¿Qué especialidad atendió? |
| `dim_diagnostico` | Dimensión | `id_diagnostico`, `diagnostico` | 7 | ¿Por qué enfermedad? |
| `dim_procedimiento` | Dimensión | `id_procedimiento`, `procedimiento` | 5 | ¿Qué se le hizo? |
| `dim_seguro` | Dimensión | `id_seguro`, `tipo_seguro` | 4 | ¿Quién paga? |
| `dim_resultado` | Dimensión | `id_resultado`, `resultado` | 4 | ¿Cómo terminó? |

_Nota: `visit_id` y `doctor_id` se mantienen en la tabla de hechos como dimensiones degeneradas. Elaboración propia._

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
```

---

## Problemas encontrados

### En los datos

- **Pacientes inconsistentes:** el mismo `patient_id` aparece con distinta edad o género. Por ejemplo, el 210 aparece con 70 y con 25 años, y el 142 aparece como F y como M. Por eso `dim_paciente` usa una **clave sustituta** (`id_paciente`) para cada combinación de paciente, edad y género, en lugar de usar `patient_id` como clave.
- **Médicos con varias especialidades:** el mismo `doctor_id` aparece con especialidades distintas (por ejemplo, el 12 en Cardiología y en Medicina General). Por eso la especialidad es una dimensión propia y el médico queda como dimensión degenerada.
- **Periodo corto:** marzo solo tiene datos hasta el día 3, por lo que sus totales son bajos y no se pueden comparar directamente con enero y febrero.

### Durante la implementación

- Los INSERT no se deben ejecutar dos veces, porque duplican los datos. Para empezar de nuevo se ejecuta el bloque `PASO 0`, que borra la vista y las tablas.
- En la vista materializada el promedio no se puede calcular con `AVG`, porque los datos ya están agrupados. Sacar el promedio de promedios daría un resultado incorrecto. Se usó `SUM(costo_total) / SUM(num_visitas)`.

---

## Implementación en PostgreSQL

Todo el código está en [`consultas.sql`](consultas/consultas.sql) y se ejecutó por bloques en pgAdmin 4 sobre PostgreSQL 17. Primero se creó la base de datos `salud_olap`.

<a id="figura-1"></a>

> **Figura 1:** Creación de la base de datos salud_olap.
>
> ![Base de datos salud_olap](capturas/01_base_salud_olap.png)
>
> _Descripción: Base `salud_olap` creada en pgAdmin y Query Tool abierta._

Los 100 registros del CSV se cargaron en la tabla de origen `stg_salud` (staging), con las mismas columnas del archivo.

<a id="figura-3"></a>

> **Figura 3:** Carga y comprobación de la tabla stg_salud.
>
> ![Comprobación staging](capturas/03_staging_comprobacion.png)
>
> _Descripción: La tabla `stg_salud` tiene 100 filas y un costo total de $99.128,05._

Después se crearon las nueve dimensiones y se llenaron con `SELECT DISTINCT` desde `stg_salud`, de modo que cada valor se guarda una sola vez.

<a id="figura-4"></a>

> **Figura 4:** Creación de las dimensiones.
>
> ![Creación de dimensiones](capturas/04_create_dimensiones.png)
>
> _Descripción: Ejecución del bloque `CREATE TABLE` de las dimensiones._

<a id="figura-5"></a>

> **Figura 5:** Tablas creadas en el esquema public.
>
> ![Tablas creadas](capturas/05_tablas_creadas.png)
>
> _Descripción: Las nueve dimensiones y la tabla `stg_salud` en el panel de pgAdmin._

Finalmente se creó `fact_atencion` y se cargó uniendo `stg_salud` con cada dimensión para obtener sus claves.

<a id="figura-6"></a>

> **Figura 6:** Comprobación de la tabla de hechos.
>
> ![Comprobación de hechos](capturas/06_fact_comprobacion.png)
>
> _Descripción: `fact_atencion` tiene 100 filas y el mismo costo total que el origen ($99.128,05), por lo que no se perdió ni se duplicó ninguna visita._

<a id="figura-7"></a>

> **Figura 7:** Número de filas de cada dimensión.
>
> ![Conteo de dimensiones](capturas/07_conteo_dimensiones.png)
>
> _Descripción: dim_tiempo 55, dim_paciente 100, dim_ciudad 5, dim_departamento 5, dim_especialidad 6, dim_diagnostico 7, dim_procedimiento 5, dim_seguro 4 y dim_resultado 4._

<a id="figura-8"></a>

> **Figura 8:** Modelo estrella en pgAdmin (ERD).
>
> ![Modelo estrella](capturas/08_modelo_estrella.png)
>
> _Descripción: Diagrama generado con *ERD For Database*. La tabla `fact_atencion` está en el centro, unida a las nueve dimensiones por relaciones uno a muchos (1:\*). El archivo del diagrama es [`diagrama estrella.pgerd`](consultas/diagrama%20estrella.pgerd)._

---

## Vista materializada (simulación MOLAP)

PostgreSQL es un motor relacional y no tiene un motor MOLAP real. Para **simular MOLAP** se creó la vista materializada `mv_atenciones`, que guarda físicamente los datos **ya sumados**, como un cubo precalculado. Las consultas leen esos totales en lugar de recorrer `fact_atencion` cada vez.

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

<a id="figura-9"></a>

> **Figura 9:** Creación de la vista materializada.
>
> ![Vista materializada](capturas/09_vista_materializada.png)
>
> _Descripción: PostgreSQL responde `SELECT 89`: la vista guardó 89 filas resumidas a partir de las 100 visitas._

<a id="tabla-3"></a>

**Tabla 3:** Comprobación de la vista materializada.

| Indicador | Valor |
|---|---|
| Filas guardadas en `mv_atenciones` | 89 |
| Visitas (`SUM(num_visitas)`) | 100 |
| Emergencias (`SUM(num_emergencias)`) | 39 |
| Costo total (`SUM(costo_total)`) | $99.128,05 |

_Nota: Los totales coinciden con `fact_atencion`, aunque la vista tiene menos filas. Elaboración propia._

<a id="figura-10"></a>

> **Figura 10:** Comprobación de la vista materializada.
>
> ![Comprobación de la vista](capturas/10_vista_comprobacion.png)
>
> _Descripción: Resultado de la consulta de comprobación sobre `mv_atenciones` y la vista en el panel *Materialized Views*._

Si se agregan o cambian visitas, la vista se actualiza con:

```sql
REFRESH MATERIALIZED VIEW mv_atenciones;
```

---

## Consultas MOLAP y respuestas a las preguntas

Las consultas están en [`consultas.sql`](consultas/consultas.sql) (PASO 5) y leen **únicamente** de `mv_atenciones`. En total se registraron **100 visitas**, **39 emergencias** y un costo de **$99.128,05**.

### Pregunta 1

**¿Cuál es el costo total de atención por especialidad, ciudad y mes?**

```sql
SELECT especialidad, ciudad, mes, nombre_mes,
       SUM(costo_total) AS costo_total
FROM mv_atenciones
GROUP BY especialidad, ciudad, mes, nombre_mes
ORDER BY especialidad, ciudad, mes;
```

<a id="figura-11"></a>

> **Figura 11:** Pregunta 1: costo por especialidad, ciudad y mes.
>
> ![Pregunta 1](capturas/11_pregunta1.png)
>
> _Descripción: El resultado tiene 48 filas, una por cada combinación de especialidad, ciudad y mes que tiene visitas._

<a id="tabla-4"></a>

**Tabla 4:** Combinaciones de mayor costo (Pregunta 1).

| Especialidad | Ciudad | Mes | Costo total (USD) |
|---|---|---|---|
| Traumatología | Ambato | Febrero | 16.001,00 |
| Traumatología | Quito | Febrero | 11.140,00 |
| Traumatología | Cuenca | Febrero | 9.820,00 |
| Oncología | Loja | Enero | 8.920,00 |
| Traumatología | Quito | Enero | 4.910,00 |

_Nota: Se muestran las 5 combinaciones más altas de 48. Elaboración propia._

Para comparar los meses se hizo un **pivot**, con una columna por mes:

<a id="figura-12"></a>

> **Figura 12:** Pregunta 1: pivot por mes.
>
> ![Pivot por mes](capturas/12_pregunta1_pivot.png)
>
> _Descripción: `SUM(CASE WHEN mes = n …)` gira los meses a columnas (enero, febrero, marzo) y agrega el total por especialidad y ciudad (26 filas)._

Y un **roll-up** con `GROUP BY ROLLUP (especialidad, ciudad)` para obtener los subtotales por especialidad y el total general:

<a id="figura-13"></a>

> **Figura 13:** Pregunta 1: roll-up por especialidad (inicio).
>
> ![Roll-up inicio](capturas/13_pregunta1_rollup_a.png)
>
> _Descripción: Costo por ciudad dentro de cada especialidad, con su fila "Subtotal". Por ejemplo, Cardiología suma $3.069,20._

<a id="figura-14"></a>

> **Figura 14:** Pregunta 1: roll-up con subtotales y total general.
>
> ![Roll-up final](capturas/14_pregunta1_rollup_b.png)
>
> _Descripción: Traumatología suma $58.263,75 y el total general es $99.128,05 (33 filas)._

<a id="tabla-5"></a>

**Tabla 5:** Costo total por especialidad (Pregunta 1).

| Especialidad | Costo total (USD) | % del total |
|---|---|---|
| Traumatología | 58.263,75 | 58,8 |
| Medicina General | 14.952,70 | 15,1 |
| Oncología | 14.766,00 | 14,9 |
| Neumología | 4.711,40 | 4,8 |
| Ginecología | 3.365,00 | 3,4 |
| Cardiología | 3.069,20 | 3,1 |
| **Total** | **99.128,05** | **100** |

_Nota: Subtotales obtenidos con el roll-up de la Figura 14. Elaboración propia._

**Respuesta:** Traumatología es la especialidad más costosa, con $58.263,75 (58,8 % del total), porque incluye cirugías mayores de fracturas. La combinación más alta es **Traumatología en Ambato en febrero ($16.001)**. Febrero es el mes con mayor costo ($54.431). Marzo es bajo ($5.430) porque los datos llegan solo hasta el día 3.

### Pregunta 2

**¿Qué ciudad o ciudades tuvieron el mayor número de emergencias por mes y género?**

`RANK()` numera las ciudades de mayor a menor número de emergencias dentro de cada mes y género. Con `puesto = 1` quedan **todas** las ciudades empatadas en el primer lugar, y `STRING_AGG` las junta en una sola celda.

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

<a id="figura-15"></a>

> **Figura 15:** Pregunta 2: ciudades con más emergencias por mes y género.
>
> ![Pregunta 2](capturas/15_pregunta2.png)
>
> _Descripción: Una fila por cada mes y género (6 filas) con la ciudad o ciudades en primer lugar._

<a id="tabla-6"></a>

**Tabla 6:** Ciudades con más emergencias por mes y género (Pregunta 2).

| Mes | Género | Ciudad o ciudades | Emergencias |
|---|---|---|---|
| Enero | F | Guayaquil | 3 |
| Enero | M | Loja | 3 |
| Febrero | F | Ambato, Quito (empate) | 3 |
| Febrero | M | Quito | 5 |
| Marzo | F | Quito | 1 |
| Marzo | M | Ambato | 1 |

_Nota: F = femenino, M = masculino. Elaboración propia._

<a id="figura-16"></a>

> **Figura 16:** Pregunta 2: emergencias por mes, género y ciudad.
>
> ![Detalle pregunta 2](capturas/16_pregunta2_detalle.png)
>
> _Descripción: Tabla completa (26 filas) que sirve para comprobar los resultados y los empates de la Tabla 6._

**Respuesta:** **Quito** es la ciudad que más veces ocupa el primer lugar. En febrero lidera en hombres, con 5 emergencias, el valor más alto del periodo, y comparte el primer lugar en mujeres con **Ambato** (3 cada una). En marzo lidera en mujeres. En enero, las primeras son Guayaquil (mujeres) y Loja (hombres).

### Pregunta 3

**Por diagnóstico y tipo de seguro, ¿cuál es el costo promedio por visita y en qué ciudad o ciudades es más alto?**

El promedio se calcula como `SUM(costo_total) / SUM(num_visitas)`. `RANK()` busca la ciudad con el promedio más alto dentro de cada diagnóstico y seguro.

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

<a id="figura-17"></a>

> **Figura 17:** Pregunta 3: costo promedio por diagnóstico y seguro.
>
> ![Pregunta 3](capturas/17_pregunta3.png)
>
> _Descripción: 23 combinaciones de diagnóstico y seguro con su costo promedio por visita y la ciudad donde es más alto._

<a id="tabla-7"></a>

**Tabla 7:** Costo promedio por diagnóstico y tipo de seguro (Pregunta 3).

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

_Nota: Las combinaciones con una sola visita no son representativas. Elaboración propia._

<a id="figura-18"></a>

> **Figura 18:** Pregunta 3: costo promedio por diagnóstico, seguro y ciudad.
>
> ![Detalle pregunta 3](capturas/18_pregunta3_detalle.png)
>
> _Descripción: Tabla completa (58 filas) con el promedio en cada ciudad, ordenada de mayor a menor, para comprobar la ciudad más alta de la Tabla 7._

**Respuesta:**

- Los diagnósticos más caros por visita son **Cáncer** (alrededor de $2.300 con seguro privado o mixto) y **Fractura** (entre $1.500 y $2.300 con seguro), porque incluyen cirugías mayores y hospitalización.
- El promedio más alto por ciudad es **Cáncer con seguro Mixto en Ambato ($4.350)**, seguido de **Fractura con seguro Privado en Quito ($3.610)**.
- Las visitas **sin seguro** cuestan mucho menos (Fractura sin seguro $461,63), porque casi todas son consultas de emergencia y no cirugías.
- **Quito** encabeza las fracturas con seguro mixto o privado, y **Guayaquil** varios casos de seguro público y sin seguro. En Embarazo con seguro privado hay **empate entre Ambato y Loja**.

---

## ROLAP frente a la simulación MOLAP

<a id="tabla-8"></a>

**Tabla 8:** ROLAP frente a la simulación MOLAP.

| Aspecto | ROLAP | Simulación MOLAP |
|---|---|---|
| Fuente | Tablas del modelo estrella (`fact_atencion` + dimensiones) | Vista materializada `mv_atenciones` |
| Agregación | Se calcula al ejecutar cada consulta | Ya quedó calculada y almacenada (89 filas) |
| Ventaja | Datos siempre al día | Consultas más rápidas, porque leen datos ya resumidos |
| Desventaja | Más lento con muchos datos | Hay que ejecutar `REFRESH MATERIALIZED VIEW` si cambian los datos |
| Motor | PostgreSQL relacional | PostgreSQL relacional (no es un MOLAP real) |

_Nota: Elaboración propia con base en la guía de la práctica [1]._

---

## Conclusiones

- El modelo estrella separó las medidas (costos, emergencias y días de estancia) de sus contextos (tiempo, paciente, ciudad, especialidad, diagnóstico y seguro), lo que permitió analizar las 100 visitas desde distintas perspectivas sin repetir datos.
- La vista materializada `mv_atenciones` resumió las 100 visitas en 89 filas con los mismos totales, de modo que las tres preguntas se respondieron sin volver a la tabla de hechos. Así se simula el comportamiento de MOLAP dentro de un motor relacional.
- Traumatología concentra casi el 59 % del costo total, y febrero fue el mes más costoso. Quito es la ciudad con más emergencias, sobre todo en febrero.
- Cáncer y Fractura son los diagnósticos con mayor costo promedio por visita cuando hay seguro, mientras que las visitas sin seguro tienen costos mucho menores.

---

## Referencias bibliográficas

\[1\] Escuela Politécnica Nacional, "Guía para análisis OLAP en PostgreSQL: ROLAP y simulación MOLAP", Facultad de Ingeniería en Sistemas, 2026.

\[2\] R. Kimball y M. Ross, *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling*, 3.ª ed. Indianapolis, IN, EE. UU.: Wiley, 2013.

\[3\] The PostgreSQL Global Development Group, "CREATE MATERIALIZED VIEW", *PostgreSQL 17 Documentation*, 2024. [En línea]. Disponible en: https://www.postgresql.org/docs/17/sql-creatematerializedview.html

\[4\] The PostgreSQL Global Development Group, "Window Functions", *PostgreSQL 17 Documentation*, 2024. [En línea]. Disponible en: https://www.postgresql.org/docs/17/tutorial-window.html

---

## Declaración de uso de IA

Se declara formalmente que el porcentaje de uso de herramientas de inteligencia artificial generativa para la estructuración y redacción de este informe ha sido del **20 %**. La IA se utilizó como apoyo para la redacción y el formato Markdown, mientras que la implementación del modelo estrella en PostgreSQL, la vista materializada, la ejecución de las consultas y las capturas de pantalla son producto del trabajo de los integrantes del grupo.

---

## Enlaces

- Repositorio: [Análisis OLAP de atenciones de salud][1]

[1]: https://github.com/JonathanGuaman2004/Proceso-ETL/tree/main/OLAP-Salud/olap-salud-molap

---
