# Análisis Exploratorio de Datos (EDA) de Ventas y Productos 📈

Este repositorio contiene un análisis exploratorio de datos (EDA) detallado sobre un conjunto de datos de **ventas y productos**.  
El objetivo principal es comprender la estructura de los datos, identificar patrones, detectar anomalías y preparar la información para futuros análisis o la creación de modelos.

---

## 1. Calidad y Estructura de los Datos 🛠️
Se realizó una inspección inicial para asegurar la integridad de los datos.

- **Valores Faltantes**: Se confirmó que el conjunto de datos está completo, sin valores nulos o faltantes en ninguna de las columnas.  
- **Variables**:  
  - **Numéricas**: `units_sold`, `price`, `revenue`, `discount`, `units_returned`  
  - **Categóricas**: `date`, `product_name`, `category`, `location`, `platform`

---

## 2. Hallazgos del Análisis Univariante 📊

### Asimetría (Skewness)
Se calculó la asimetría para entender la distribución de las variables numéricas.  
Los valores son cercanos a cero, lo que sugiere que la mayoría de las distribuciones son relativamente simétricas.

| Variable        | Asimetría |
|-----------------|-----------|
| units_returned  | 0.27      |
| revenue         | 0.12      |
| units_sold      | 0.07      |
| discount        | 0.02      |
| price           | 0.01      |

### Manejo de Outliers
- Se identificaron valores atípicos en las columnas **`units_sold`** y **`units_returned`** utilizando el método del **Rango Intercuartílico (IQR)**.  
- Se aplicó la técnica de **capping** para ajustar estos valores a los límites del IQR.  
- Como resultado, el conjunto de datos ya no contiene outliers en estas variables.

---

## 3. Relaciones entre Variables (Análisis Bivariado) 🔍

- **Correlaciones**: Se encontró una fuerte correlación positiva entre **`revenue`** (ingresos) y **`units_sold`** (unidades vendidas), lo cual valida la coherencia de los datos.  
- **Relaciones Categóricas**: El análisis de **boxplots** y **gráficos de barras** reveló que la **ubicación** y la **categoría de producto** influyen directamente en las métricas de venta.

---

## 4. Conclusión Final ✨

Este análisis exploratorio de datos ha proporcionado una **comprensión robusta** del conjunto de datos de ventas.  

- La **limpieza de outliers** y la **identificación de correlaciones clave** dejan los datos en un estado óptimo para la siguiente fase del proyecto.  
- Esto permitirá realizar un análisis más profundo o avanzar hacia la **construcción de modelos predictivos** con mayor confiabilidad.  

---
