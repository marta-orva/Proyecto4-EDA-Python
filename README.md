# Proyecto4-EDA-Python
Análisis exploratorio de datos bancarios con Python para identificar patrones de contratación de depósitos según la composición familiar y otros productos financieros.
# Análisis exploratorio de datos bancarios con Python

Proyecto de limpieza, transformación, integración y análisis exploratorio de datos (EDA) sobre clientes bancarios, desarrollado con Python. El trabajo estudia dos preguntas de investigación: la relación entre la composición familiar y la contratación de depósitos a plazo, y la tenencia de productos bancarios adicionales entre los clientes con niños o adolescentes en el hogar. Incluye análisis estadístico descriptivo, correlación de Pearson y cinco visualizaciones realizadas con pandas y Matplotlib.

---

## Estructura del repositorio

```text
├── Proyecto-EDA-Python.ipynb       # Notebook con el análisis completo
├── bank-additional.csv            # Datos bancarios (43.000 registros)
├── customer-details.xlsx          # Información complementaria de clientes
├── Proyecto4-EDA-Python.docx     # Informe explicativo y resultados
└── README.md                      # Documentación del proyecto
```

---

## Flujo de trabajo en Python

El notebook `Proyecto-EDA-Python.ipynb` está organizado en ocho secciones que permiten seguir el proceso desde la exploración inicial de los datos hasta la interpretación de los resultados.

1. **Introducción:** Definición del objetivo del proyecto y de las dos preguntas de investigación sobre composición familiar, contratación de depósitos y productos bancarios adicionales.

2. **Descripción de los conjuntos de datos:** Lectura e inspección de `bank-additional.csv` (**43.000 registros y 24 columnas**) y `customer-details.xlsx`, organizado en tres hojas correspondientes a 2012, 2013 y 2014. Revisión de dimensiones, variables y tipos de datos.

3. **Limpieza, transformación e integración:** Identificación de valores ausentes y duplicados, conversión de indicadores económicos y fechas, eliminación de columnas auxiliares y unificación de las tres hojas de Excel. Integración mediante **`LEFT JOIN`**, conservando los 43.000 registros bancarios. Creación de las variables `Tiene_hijos` y `Total_menores`.

4. **Análisis EDA de Nivel 1:** Comparación de las tasas de contratación según la presencia y el número de niños y adolescentes en el hogar. Implementación de una función reutilizable para calcular porcentajes mediante `pd.crosstab()`. Análisis descriptivo de la edad y cálculo de la correlación de Pearson entre el número total de menores y la contratación.

5. **Análisis EDA de Nivel 2:** Estudio de los **38.246 clientes con niños o adolescentes registrados en el hogar**. Comparación de la tenencia de hipotecas (`housing`) y otros préstamos (`loan`) según la contratación del depósito. Creación de `Total_productos` y cálculo de frecuencias, porcentajes, medias, medianas y desviaciones estándar sobre **37.321 registros con información financiera completa**.

6. **Visualización de resultados:** Elaboración de cinco gráficos con Matplotlib para representar las tasas de contratación según composición familiar, número de menores, niños y adolescentes, así como la tenencia y distribución de productos bancarios adicionales.

7. **Resultados:** Presentación e interpretación de los resultados obtenidos en ambos niveles, incluyendo estadísticas descriptivas y correlación.

8. **Conclusiones y limitaciones:** Respuesta a las dos preguntas de investigación, identificación de diferencias descriptivas y explicación de las limitaciones relacionadas con valores ausentes, variables no controladas y ausencia de causalidad.

---

## Principales hallazgos

| Pregunta de investigación | Resultado | Evidencia clave en los datos |
| :--- | :---: | :--- |
| **1. ¿Los clientes con niños o adolescentes contratan más depósitos a plazo?** | **Contratación ligeramente inferior** | Los clientes con menores registrados presentan una tasa del **11,21 %** (4.286 de 38.246), frente al **11,74 %** (558 de 4.754) de quienes no tienen menores. La diferencia es de aproximadamente **0,53 puntos porcentuales**. |
| **2. ¿Influye el número de menores en la contratación?** | **Sin tendencia consistente** | Las tasas oscilan entre el **10,80 % y el 11,74 %** según el número total de menores. La correlación de Pearson es **r = −0,000411**, indicando una asociación lineal prácticamente nula. |
| **3. ¿Existen diferencias de edad según la contratación?** | **Diferencias descriptivas reducidas** | La edad media es de **39,86 años** entre quienes no contrataron y **40,89 años** entre quienes sí contrataron. Las medianas son **38 y 37 años**, respectivamente, con mayor dispersión en el grupo que contrató. |
| **4. ¿Los clientes con menores que contratan depósitos tienen más productos adicionales?** | **Promedio ligeramente superior** | Entre quienes contrataron, el **55,24 %** tiene hipoteca y el **15,42 %** otro préstamo, frente al **53,46 %** y **15,62 %** de quienes no contrataron. |
| **5. ¿Existen diferencias en el número total de productos adicionales?** | **Distribuciones muy similares** | El promedio es de **0,707 productos** entre quienes contrataron, frente a **0,691** entre quienes no. Ambos grupos presentan una **mediana de 1 producto** y desviaciones estándar similares (**0,626 y 0,630**). |

En conjunto, el análisis identifica diferencias descriptivas pequeñas entre los grupos estudiados, sin evidencias de patrones marcados en las comparaciones realizadas. Los resultados no permiten establecer relaciones causales.

---

## Herramientas utilizadas

* **Python:** Lenguaje de programación utilizado para desarrollar el análisis exploratorio.
* **pandas:** Lectura, limpieza, transformación e integración de datos mediante `read_csv()`, `read_excel()`, `concat()`, `merge()`, `dropna()`, `groupby()`, `agg()` y `crosstab()`.
* **Matplotlib:** Creación de cinco visualizaciones mediante gráficos de barras simples, agrupadas y apiladas.
* **openpyxl:** Motor utilizado por pandas para leer el archivo Excel.
* **Jupyter Notebook:** Organización y ejecución secuencial del código, los resultados y las conclusiones.
* **Visual Studio Code:** Entorno de desarrollo utilizado para implementar y ejecutar el proyecto.

---

## Ejecución del proyecto

Para reproducir el análisis:

1. Descargar los archivos del repositorio.
2. Instalar las dependencias necesarias:

   ```bash
   python3 -m pip install pandas matplotlib openpyxl
   ```

3. Abrir `Proyecto-EDA-Python.ipynb` en Visual Studio Code con soporte para Jupyter Notebook.
4. Seleccionar un entorno de Python con las librerías instaladas.
5. Mantener `bank-additional.csv` y `customer-details.xlsx` en el directorio de trabajo del notebook.
6. Ejecutar todas las celdas secuencialmente.

El notebook genera las tablas estadísticas, las variables derivadas y las cinco visualizaciones a partir de los archivos originales.

---

## Limitaciones del análisis

* El estudio es **descriptivo** y no incluye pruebas de significación estadística ni modelos causales.
* Las variables `Kidhome` y `Teenhome` indican la presencia de menores registrados en el hogar, pero no confirman relaciones de parentesco.
* Existen **5.120 registros sin información de edad** y **1.026 sin información sobre hipotecas y otros préstamos** en el conjunto completo.
* En el segundo nivel se excluyen **925 registros** sin información financiera, conservando 37.321 clientes para el análisis conjunto de productos.
* `Total_productos` contempla únicamente hipotecas y otros préstamos, sin incluir otros productos bancarios.
* No se conoce el momento de contratación de los productos adicionales.
* No se controlan simultáneamente otras variables sociodemográficas, como ocupación, estado civil o educación.
* Una correlación de Pearson cercana a cero no descarta posibles relaciones no lineales.

---

**Autora:** Marta Ortiz
