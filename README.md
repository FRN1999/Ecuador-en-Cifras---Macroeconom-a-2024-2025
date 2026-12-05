# Ecuador en Datos (2024–2025): Infografía y Análisis Macroeconómico 

Este repositorio contiene los conjuntos de datos, el código de procesamiento de datos y el motor gráfico en Python diseñados para generar la infografía **"Ecuador en Datos 2024-2025"**. El proyecto analiza, procesa y visualiza la evolución económica reciente de Ecuador utilizando datos oficiales del Banco Central del Ecuador (**BCE**) y del Instituto Nacional de Estadística y Censos (**INEC**).

El entregable final consta de una infografía de alta calidad en formato **PDF** vectorial y una previsualización en **PNG** que resumen de manera analítica la coyuntura del país tras los eventos críticos de 2024 y la posterior recuperación del 2025.

---

##  Estructura de los Datos

Los datos del proyecto se estructuran en dos archivos clave en formato CSV, los cuales se procesan y leen dinámicamente desde este repositorio:

1. **`dataset_macro_ecuador_2024_2025.csv`**:
   * Contiene variables estructurales anuales tabuladas en formato *Tidy* (Indicador, Año, Valor).
   * **Indicadores clave**: PIB Nominal, PIB Real (base 2018), PIB Real Per Cápita, Población, Tasas de Desempleo y Empleo Adecuado, Inflación promedio anual y Costo de la Canasta Familiar Básica.
2. **`dataset_crudo_indices_volumen_trimestral.csv`**:
   * Contiene los índices históricos de volumen de la oferta y demanda global (BCE) por trimestres (2000.I al 2025.IV).
   * Utilizado para graficar el pulso trimestral (Sparkline) de la actividad real del PIB.

---

##  Estructura del Código y Generación

La lógica principal del proyecto está escrita en Python y se divide en las siguientes etapas:

* **Extracción de Datos**: Las fuentes se importan directamente desde las URLs públicas del repositorio en formato `raw` para asegurar la portabilidad del notebook en cualquier entorno sin dependencias de almacenamiento local.
* **Procesamiento y Cálculos Derivados**: Automatiza las variaciones anuales (ej. crecimiento real per cápita, brechas en el mercado laboral y variación de remesas respecto al PIB).
* **Generación Gráfica (Motor Matplotlib)**:
  * Construye una arquitectura adaptativa en pulgadas midiendo el flujo vertical dinámicamente para lograr un lienzo con un corte de página perfecto (`11.5 × 32.4` pulgadas).
  * Utiliza un enfoque híbrido combinando parches (`patches.FancyBboxPatch`), sistemas de coordenadas independientes (`axes`) y un gráfico de tipo *Waffle* (mosaico 10×10) para representar visualmente la situación de la Población Económicamente Activa (PEA).

---

##  Archivos de Salida (Entregables)

Al ejecutar el código de generación en el entorno, se producen de manera automática los siguientes archivos en tu espacio de trabajo:

*  **`infografia_ecuador_2025.pdf`**: El entregable oficial vectorizado, ideal para impresión o lectura digital escalable sin pérdida de resolución.
* 🖼️*`preview_infografia.png`**: Imagen renderizada de la infografía a alta densidad (110 DPI) para vistas previas rápidas o para incluir en la documentación del repositorio.

---

##  Requisitos de Ejecución

Si deseas replicar o ejecutar el generador de la infografía de forma local, asegúrate de contar con los siguientes paquetes de Python instalados:

```bash
pip install numpy pandas matplotlib
