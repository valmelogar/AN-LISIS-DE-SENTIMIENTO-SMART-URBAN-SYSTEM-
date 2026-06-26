# Análisis de sentimiento en un Smart Urban System

Este proyecto aplica técnicas de Procesamiento del Lenguaje Natural, NLP, para analizar comentarios ciudadanos dentro de un entorno de Smart Urban System.

El objetivo principal es clasificar textos relacionados con incidencias urbanas, quejas ciudadanas y mensajes de foros vecinales, identificando tanto su categoría temática como su sentimiento asociado.

## Contexto del proyecto

En una ciudad inteligente, los ciudadanos pueden generar información útil a través de distintos canales, como formularios de incidencias, quejas formales o foros vecinales.

Este proyecto simula un sistema capaz de procesar automáticamente ese tipo de textos para ayudar a priorizar, clasificar y entender mejor las necesidades urbanas.

El análisis se centra en dos tareas principales:

1. Clasificación del tipo de mensaje:
   - Ticket de incidencia
   - Foro vecinal
   - Queja ciudadana

2. Clasificación del sentimiento:
   - Negativo
   - Neutro

## Dataset utilizado

El proyecto trabaja con un conjunto de reseñas o comentarios ciudadanos almacenados en formato CSV.

Cada registro contiene un texto relacionado con una situación urbana y sus etiquetas correspondientes, como la fuente del mensaje y el sentimiento.

Durante el proyecto se realiza una limpieza y preparación del dataset para poder entrenar modelos de Machine Learning sobre texto.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- spaCy
- PySpellChecker
- Gensim
- Word2Vec
- Matplotlib
- KMeans
- t-SNE
- Google Colab

## Estructura del proyecto

```text
analisis-sentimiento-smart-urban-system/
│
├── analisis_sentimiento_smart_urban_system.ipynb
├── analisis_sentimiento_smart_urban_system.pdf
├── README.md
└── requirements.txt
```

## Flujo de trabajo

El proyecto se divide en varias fases:

1. Carga del dataset.
2. Análisis inicial de los datos.
3. Eliminación de duplicados.
4. Limpieza y normalización del texto.
5. Tokenización y lematización.
6. Extracción de entidades mediante NLP.
7. Vectorización con TF-IDF.
8. Entrenamiento de modelos de clasificación.
9. Análisis semántico con Word2Vec.
10. Visualización de agrupaciones de palabras.
11. Comparación con respuestas de modelos generativos como ChatGPT, Gemini y Claude.

## Limpieza y preprocesamiento del texto

En la primera parte del proyecto se realiza una limpieza de los textos originales.

Las principales transformaciones aplicadas son:

- Conversión a minúsculas.
- Eliminación de tildes.
- Eliminación de caracteres especiales.
- Eliminación de etiquetas HTML.
- Eliminación de espacios innecesarios.
- Eliminación de duplicados.
- Creación de una columna de texto limpio.

Posteriormente, se aplica procesamiento lingüístico con spaCy para obtener lemas y entidades nombradas.

## Tokenización, lematización y entidades

El proyecto utiliza spaCy para procesar los textos en español.

Durante esta fase se realiza:

- Tokenización de palabras.
- Eliminación de stopwords.
- Lematización.
- Extracción de entidades nombradas.
- Normalización final del texto procesado.

El objetivo es transformar los textos originales en una versión más útil para entrenar modelos de clasificación.

## Modelado con Machine Learning

Para la clasificación se utiliza una representación TF-IDF del texto.

Se entrenan modelos de Naive Bayes para resolver dos tareas:

### Clasificación temática

El modelo clasifica el texto según su fuente o tipo de mensaje:

- Ticket de incidencia
- Foro vecinal
- Queja ciudadana

### Clasificación de sentimiento

El modelo clasifica el sentimiento del texto como:

- Negativo
- Neutro

Se utilizan modelos como:

- Multinomial Naive Bayes
- Complement Naive Bayes

La evaluación se realiza mediante métricas de clasificación de Scikit-learn.

## Análisis semántico con Word2Vec

Además de la clasificación supervisada, el proyecto incluye una fase de análisis semántico usando Word2Vec.

Con Word2Vec se buscan relaciones entre palabras del dataset y se exploran similitudes semánticas entre términos relacionados con incidencias urbanas.

Algunas pruebas realizadas incluyen palabras como:

- farola
- socavón
- luz

También se realiza una reducción de dimensionalidad con t-SNE para visualizar los vectores de palabras en dos dimensiones.

## Agrupación de palabras con KMeans

Los vectores generados por Word2Vec se agrupan mediante KMeans para identificar posibles grupos temáticos dentro del vocabulario.

Después, se utiliza t-SNE para representar gráficamente las palabras y observar relaciones semánticas de forma visual.

## Comparación con modelos generativos

El proyecto incluye una parte experimental en la que se comparan respuestas de distintos modelos generativos:

- ChatGPT
- Gemini
- Claude

Se prueban tareas como:

- Tokenización.
- Eliminación de stopwords.
- Análisis morfológico.
- Lematización.
- Clasificación temática.
- Clasificación de sentimiento.

Esta comparación permite analizar cómo distintos modelos de lenguaje interpretan comentarios ciudadanos y justifican sus respuestas.

## Ejemplo de clasificación

Algunos ejemplos de clasificación utilizados en el proyecto son:

| Texto | Categoría | Sentimiento |
|---|---|---|
| desperfectos pavimento peatonal | Ticket de incidencia | Neutro |
| Otra noche más con gritos y música hasta tarde imposible dormir | Foro vecinal | Negativo |
| La zona se encuentra en estado de abandono total | Queja ciudadana | Negativo |

## Conclusiones

Este proyecto muestra cómo las técnicas de NLP pueden utilizarse para analizar información ciudadana en un contexto de ciudad inteligente.

Los modelos de clasificación permiten automatizar la identificación del tipo de mensaje y del sentimiento asociado, lo que podría ayudar a priorizar incidencias urbanas o detectar problemas recurrentes.

Además, el uso de Word2Vec permite explorar relaciones semánticas entre palabras del dominio urbano, mientras que la comparación con modelos generativos aporta una visión complementaria sobre el análisis lingüístico automático.

## Aprendizajes del proyecto

Durante este proyecto se han trabajado conceptos clave de NLP y Machine Learning:

- Limpieza y normalización de texto.
- Tokenización.
- Eliminación de stopwords.
- Lematización.
- Extracción de entidades.
- Vectorización TF-IDF.
- Clasificación supervisada.
- Naive Bayes aplicado a texto.
- Word2Vec.
- KMeans.
- t-SNE.
- Comparación entre modelos tradicionales y modelos generativos.

## Posibles mejoras futuras

- Ampliar el dataset con más comentarios ciudadanos.
- Añadir más clases de sentimiento, como positivo, urgente o crítico.
- Entrenar modelos más avanzados, como SVM, Random Forest o Transformers.
- Crear una aplicación web con Streamlit o Gradio.
- Guardar los modelos entrenados para reutilizarlos.
- Añadir visualizaciones al repositorio.
- Automatizar el pipeline completo de limpieza, entrenamiento y predicción.

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/valmelogar/analisis-sentimiento-smart-urban-system.git
```

2. Entrar en la carpeta del proyecto:

```bash
cd analisis-sentimiento-smart-urban-system
```

3. Instalar dependencias:

```bash
pip install -r requirements.txt
```

4. Descargar el modelo de spaCy en español:

```bash
python -m spacy download es_core_news_lg
```

5. Abrir el notebook:

```bash
jupyter notebook analisis_sentimiento_smart_urban_system.ipynb
```

También puede ejecutarse directamente en Google Colab.
