# Prueba Técnica – Ingeniero de Datos

## Objetivo

Implementar un flujo de ingeniería de datos utilizando Microsoft Fabric para realizar la ingesta, transformación, modelado dimensional y visualización de datos.

---

## Arquitectura

CSV
↓
Lakehouse
↓
Bronze
↓
Silver
↓
Gold
↓
Power BI

---

## Tecnologías utilizadas

- Microsoft Fabric
- Lakehouse
- PySpark
- Spark SQL
- Power BI
- DAX
- Git

---

## Flujo ETL

### Bronze

Carga de los archivos CSV sin modificaciones.

### Silver

- Eliminación de duplicados
- Tratamiento de valores nulos
- Conversión de tipos de datos
- Limpieza de texto
- Validación de integridad

### Gold

Implementación del modelo dimensional mediante un esquema estrella compuesto por:

- Fact_Visitas
- Dim_Paciente
- Dim_Personal
- Dim_Fecha
- Dim_Diagnostico

---

## Consultas SQL

Se desarrollaron consultas para:

- JOIN
- GROUP BY
- HAVING
- Vistas
- Agregaciones

---

## Dashboard

El reporte en Power BI contiene:

- Total de visitas
- Pacientes atendidos
- Tiempo promedio
- Visitas por diagnóstico
- Visitas por ciudad
- Evolución mensual

---

## Cómo ejecutar

1. Crear un Workspace en Microsoft Fabric.
2. Crear un Lakehouse.
3. Cargar los archivos CSV.
4. Ejecutar el Notebook_ETL.
5. Verificar la creación de las tablas Gold.
6. Abrir el archivo Power BI y actualizar la conexión.


## Prueba Git

Este cambio es para practicar Git.