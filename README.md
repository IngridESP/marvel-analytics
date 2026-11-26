# Marvel Analytics

**Análisis de personajes y superpoderes con Python y Power BI**.
  **Ingrid Espinel**

Soy fan de las películas y series de Marvel y quería explorar con datos algunas preguntas que me surgían al verlas y además a partir de ahora las veré con una perspectiva más amplia. 
¿Quien es realmente el personaje más poderoso?, 
¿Cuántos poderes tiene cada personaje?, 
¿Qué poderes aparecen con más frecuencia?, 
¿Son más poderosos los personajes masculinos o femeninos?, 
¿cual es la distribución entre héroes, villanos y personajes neutrales?, 
¿Son los villanos tan fuertes como parece?, 
¿Qué raza destaca más?...

También me gustan los personajes de DC Comics, así que quise situar a ambas editoriales al comienzo del informe para poner un contexto, ya que he notado que personas de mi entorno no tienen muy claro los personajes y sus editoriales.
Este proyecto me dio otra forma de mirar el universo Marvel y la próxima vez que vea una película, sé que me fijare en detalles que quizás antes me habrían pasado desapercibidos.

![Vista general de Marvel Analytics en Power BI](images/marvel-general.png)

## ⚡ Evolución del proyecto

| Etapa | Trabajo realizado |
|---|---|
| Python y Jupyter | Exploración y limpieza inicial de los CSV de personajes y poderes: Filtrado Marvel Comics, tratamiento de los marcadores de datos faltantes, unión de los archivos por nombre y primer recuento de poderes. Preparación también de gráficos exploratorios, exportaciones CSV y un prototipo de buscador. |
| Power BI Desktop | Optimización del análisis y del diseño durante la construcción del informe: Incorporación de medidas y columnas, agrupación del número de poderes en tres niveles y en intervalos de cinco, y comparativas por bando, género y personaje. |

El notebook conserva los resultados exploratorios. Su salida guardada muestra 388 filas de Marvel, de las cuales 341 encontraron una coincidencia por nombre en la tabla de poderes. En esa etapa, la suma inicial es igual a cero para las filas sin coincidencia, por lo que ese valor requiere distinguir entre ausencia de registro y ausencia de poderes. En el informe final la muestra es de 151 personajes en la vista general. Los hallazgos de esta página se refieren al informe de Power BI.

## 🎯 Selección de la muestra

Selección de 151 personajes priorizando los más reconocibles por quienes conocen Marvel a través de sus películas y series, ya que el catálogo de los cómics es mucho más amplio. Muestra acotada para que el informe fuera fácil de explorar para ese público y además para que resultara más atractivo y divertido. Los resultados describen esta selección.

## 🗂️ Los cuatro CSV del modelo

Durante el EDA, 18 CSV generados para probar distintos análisis y visualizaciones. En Power BI el modelo quedó consolidado en torno a cuatro CSV principales, conectados mediante relaciones, medidas y tablas creadas dentro del informe, con menos repetición de datos entre las exportaciones.

| CSV principal | Uso en el informe |
|---|---|
| `marvel_buscador` | Datos de personajes y poderes que sirven de base al buscador y a cálculos del informe. |
| `marvel_heroes_clean` | Atributos de los personajes, como género, raza y bando, y base para el recuento de poderes por personaje. |
| `marvel_powers_long` | Poderes en formato largo para analizar su frecuencia y compararlos entre grupos. |
| `marvel_dc_jerarquia` | Jerarquía de editorial, universo y personaje para el árbol de contexto. |

Tablas auxiliares preparadas en Power BI: `base_heatmap`, `correlacion_poderes`, `matriz_correlaciones` y `top_12_poderes`.

## 📊 Páginas del informe

| Página | Qué puedes explorar |
|---|---|
| Contexto editoriales | Árbol de recorrido editorial, universo y personaje. Incluye Marvel y DC como contexto. |
| Marvel general | Composición de la muestra por bando, género y raza. |
| Mapa de poderes | Frecuencia de poderes, ranking de personajes y promedios por raza. |
| Comparativa de poderes | Matriz de correlaciones, comparación entre héroes y villanos, niveles por bando e histograma. |
| Mujeres vs. hombres | Distribución por género y exploración de poderes frecuentes y poco frecuentes. |
| Mujeres poderosas | Rankings femeninos general y por bando, y composición por raza. |
| Buscador interactivo | Selección y comparación de personajes mediante el recuento de poderes y sus atributos. |
| Conclusiones | Síntesis de los principales resultados del informe. |

![Comparativa de poderes en Marvel Analytics](images/comparativa-poderes.png)

![Buscador de personajes de Marvel Analytics](images/buscador-interactivo.png)

[Ver todas las capturas del informe](images/)

## 🔎 Hallazgos generales

- En la vista general, 102 personajes (68%) están clasificados como héroes, 39 (26%) como villanos y 10 (7%) como neutrales.
- La razas más comunes son humanos y mutantes, con un 51% del total de personajes.
- El personaje Living Tribunal encabeza el ranking general con 35 poderes registrados. Captain Marvel es el segundo personaje más poderoso de todos, además de liderar el ranking femenino con 33 poderes.
- El poder de Super fuerza es el mas frecuente y lo tienen 107 personajes, resistencia 98 y durabilidad 86 en segunda posición. La inteligencia destaca en el ranking femenino y está ausente en el top 10 masculino.
- Los poderes relacionados con fuerza, resistencia y velocidad tienen una mayor relación positiva, tienden a combinarse más.
- El intervalo más frecuente de poderes es de 6 a 10 poderes, con 50 de 151 personajes,(33% del total). En segundo lugar el intervalo de 11 a 15 con 38 personajes, (25% de la muestra).
- Solo un 10% de heroes y un 10% de villanos, se encuentran en el nivel más alto de poder (21 a 35 poderes). Del grupo neutral el 40 % está en el nivel Alto.

Los rankings se basan en el número de poderes registrados en la muestra. Las categorías y los nombres proceden del dataset utilizado.

## 🛠️ Tecnologías utilizadas

- Python y Jupyter Notebook para la exploración y limpieza de datos.
- Pandas, NumPy y Matplotlib para la preparación de los archivos CSV y las primeras visualizaciones.
- ipywidgets para el prototipo inicial del buscador de personajes.
- Power BI Desktop con Power Query para la preparación de los datos y la construcción del modelo.
- DAX para el cálculo de indicadores, porcentajes y rankings.
- Informe final con filtros, comparativas y buscador interactivo.

## 🧩 Retos superados

- Uno de los retos fue pasar de 18 csv exploratorios a 4 archivos principales para hacer el modelado final. Con relaciones entre tablas en Power BI y traslado de la mayoría de los calculos al modelo. 
- Otro reto fue hacer que el buscador fuera válido tanto para consultar la ficha de un personaje como para comparar varios a la vez. Con DAX, la ficha consigue ser visible solo con un único personaje seleccionado, sin solapar información y para evitar confusiones, mientras el gráfico permite comparar los poderes de todos los personajes seleccionados. 

## 📦 Archivos y ejecución

- `Marvel_Analytics.pbix` contiene el informe final, para abrir con Power BI Desktop. Para actualizar los datos, revisa las conexiones de origen en Power Query y volver a enlazarlas con los archivos locales.
- `marvel_eda_ylimpieza.ipynb` contiene el análisis exploratorio original, EDA con Python, pandas, NumPy, Matplotlib e ipywidgets. Requisitos: `heroes_information.csv` y `super_hero_powers.csv` en el directorio de trabajo del notebook e ipywidgets instalado en el entorno de Jupyter. En caso de ejecución completa como Python, omitir la celda de instalación escrita como comando de terminal.

## Fuentes y créditos

- Fuente de los datos originales: [Super Heroes Dataset, ClaudioDavi (Kaggle)](https://www.kaggle.com/datasets/claudiodavi/superhero-set). Archivos de entrada: `heroes_information.csv` (734 filas, 11 columnas) y `super_hero_powers.csv` (667 filas, 168 columnas).

**Autora: Ingrid Espinel.**
