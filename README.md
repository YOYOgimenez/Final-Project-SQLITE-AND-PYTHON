# 🧠 SQL Crime Analysis – Chicago Dataset

Este proyecto forma parte de una práctica de análisis de datos usando **SQL** dentro de un entorno **Jupyter Notebook**.  
El objetivo es conectar una base de datos SQLite (`FinalDB.db`) y resolver una serie de problemas utilizando consultas SQL reales.

---

## 📘 Descripción General

El proyecto utiliza la extensión mágica de Jupyter `%%sql` (del módulo **ipython-sql**) para ejecutar consultas directamente sobre la base de datos.  
El conjunto de ejercicios tiene como objetivo practicar **consultas de selección, subconsultas, agrupamientos y joins**.

La base de datos contiene información sobre:
- **Crímenes registrados en Chicago** (`chicago_crime_data`)
- **Características socioeconómicas de las áreas comunitarias** (`chicago_census_data`)
- **Datos sobre escuelas** (`chicago_schools`)

---

## 🧩 Estructura de la Base de Datos

**Tablas principales:**

| Tabla | Descripción |
|-------|--------------|
| `chicago_crime_data` | Registra los delitos, tipo, ubicación y comunidad. |
| `chicago_census_data` | Contiene indicadores demográficos y económicos por área comunitaria. |
| `chicago_schools` | Registra características y puntuaciones de las escuelas. |

**Columnas relevantes:**

- `community_area` → código de área (clave común entre tablas)
- `community_area_name` → nombre del área
- `hardship_index`, `per_capita_income`, `percent_households_below_poverty` → datos socioeconómicos
- `primary_type`, `location_description` → datos de crimen
- `school_name`, `Safety_Score` → datos escolares

---

## 🧮 Problemas Resueltos

El notebook contiene 10 problemas SQL que abordan diferentes aspectos del análisis de datos:

| Nº | Descripción | Concepto Clave |
|----|--------------|----------------|
| 1 | Total de crímenes registrados | COUNT |
| 2 | Áreas con ingreso per cápita < 11000 | WHERE, SELECT |
| 3 | Casos de crímenes que involucren menores | LIKE, WHERE |
| 4 | Crímenes de secuestro que involucren niños | AND, LIKE |
| 5 | Tipos de crímenes en escuelas (sin repeticiones) | DISTINCT |
| 6 | Tipo de escuelas y promedio de “Safety Score” | AVG, GROUP BY |
| 7 | 5 áreas con mayor % de hogares bajo la línea de pobreza | ORDER BY, LIMIT |
| 8 | Área con mayor número de crímenes | GROUP BY, COUNT |
| 9 | Área con mayor índice de dificultad (“Hardship Index”) | SUBQUERY |
| 10 | Nombre del área con más crímenes (JOIN + SUBQUERY) | JOIN, ORDER BY, LIMIT |

---

## ⚙️ Configuración y Ejecución

### 🔹 Requisitos previos

Asegurate de tener instaladas las siguientes librerías:
```bash
pip install ipython-sql sqlalchemy
