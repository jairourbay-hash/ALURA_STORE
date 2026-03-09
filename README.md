# AluraStoreLatam - Análisis de Datos de Ventas

## 📊 Descripción del Proyecto

AluraStoreLatam es un proyecto de análisis de datos enfocado en examinar el desempeño de ventas de una cadena de tiendas en Latinoamérica. Mediante análisis estadístico y visualizaciones, se busca identificar tendencias, patrones de consumo y métricas clave de negocio.

El proyecto utiliza datos de cuatro tiendas diferentes y realiza análisis comparativos para ayudar en la toma de decisiones estratégicas.

## 🎯 Objetivos

- Calcular ingresos totales por tienda
- Analizar patrones de ventas por categoría de producto
- Evaluar satisfacción del cliente mediante calificaciones promedio
- Identificar productos más y menos vendidos
- Determinar costos de envío promedio
- Generar visualizaciones que faciliten la interpretación de datos

## 📁 Estructura del Proyecto

```
AluraStoreLatam/
├── AluraStoreLatam.ipynb    # Notebook principal con todos los análisis
└── README.md                 # Este archivo
```

## 📊 Análisis Incluidos

### 1. Análisis de Facturación
Calcula el ingreso total de cada tienda mediante la suma de valores de la columna "Precio". Incluye comparativa visual de ingresos entre tiendas.

**Métrica:** Suma de precios por tienda

### 2. Ventas por Categoría
Analiza la cantidad de productos vendidos por categoría de producto en cada tienda, ordenados de mayor a menor cantidad.

**Métrica:** Conteo de productos por categoría

### 3. Calificación Promedio
Evalúa la satisfacción del cliente calculando la calificación promedio en cada tienda.

**Métrica:** Promedio de calificaciones de clientes

### 4. Productos Más y Menos Vendidos
Identifica cuáles son los productos con mejor desempeño y cuáles tienen menor demanda.

**Métrica:** Conteo de ventas por producto

### 5. Costo de Envío Promedio
Determina el costo promedio de envío por tienda para análisis de logística.

**Métrica:** Promedio de costo de envío

## 🔧 Requisitos

- Python 3.7+
- Pandas
- Matplotlib
- Numpy

## 📦 Instalación

1. Clona o descarga el repositorio
2. Instala las dependencias:
```bash
pip install pandas matplotlib numpy
```

3. Abre el notebook en Jupyter:
```bash
jupyter notebook AluraStoreLatam.ipynb
```
## 🏗️ Estructura del Código

El notebook está organizado en secciones claras:

1. **Importación de Datos** - Carga de los 4 datasets
2. **Análisis de Facturación** - Cálculo de ingresos
3. **Ventas por Categoría** - Desglose por categoría
4. **Calificación Promedio** - Evaluación de satisfacción
5. **Productos Más/Menos Vendidos** - Análisis de desempeño
6. **Costo de Envío Promedio** - Análisis logístico
7. **Visualizaciones** - Gráficos comparativos
8. **Informe Final** - Conclusiones y recomendaciones

## 📋 Funciones Personalizadas

### `masVendidos(datos)`
Identifica los 5 productos más vendidos en un dataset.

**Parámetros:**
- `datos`: DataFrame con información de ventas

**Retorna:** Series con conteo de productos vendidos

### `menosVendidos(datos)`
Identifica los 5 productos menos vendidos en un dataset.

**Parámetros:**
- `datos`: DataFrame con información de ventas

**Retorna:** Series con conteo de productos vendidos

## 💡 Insights Clave

El análisis proporciona información valiosa sobre:

- Tienda con mayor desempeño de ventas
- Categorías de productos más demandadas
- Nivel de satisfacción del cliente por tienda
- Eficiencia en distribución (costos de envío)
- Productos con mayor potencial de venta

## 📝 Informe Final

El notebook incluye un informe final con:

- **Introducción:** Contexto y objetivos
- **Hallazgos:** Resultados principales del análisis
- **Recomendaciones:** Sugerencias basadas en los datos
- **Conclusiones:** Resumen ejecutivo

## 🔄 Actualizaciones

Para actualizar el análisis con nuevos datos:

1. Reemplaza las URLs en la sección "Importación de Datos" con nuevos CSVs
2. Ejecuta todas las celdas nuevamente
3. Las visualizaciones se generarán automáticamente

## 👨‍💻 Autor

jairo caicedo

## 📄 Licencia

Este proyecto utiliza datos públicos de Alura y está disponible para fines educativos.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes, abre un issue primero para discutir los cambios propuestos.




