# Documento
puede consultarlo en el repositorio o a traves del siguiente [ENLACE](https://github.com/BI20251/Proyecto1-NLP/blob/main/ETAPA%201/Documentacion/PROYECTO%201%20ETAPA%201.pdf)


# CANVAS
![38961db78208251151513c9f0cada561-0](https://github.com/user-attachments/assets/a768cf8f-c3cb-42a6-9e98-92e73008642c)
![38961db78208251151513c9f0cada561-1](https://github.com/user-attachments/assets/b9a470ae-f637-43fe-8c6b-bb2dc25a4e80)

Una mejor version se encuentra duisponible en el siguiente [enlace](https://github.com/BI20251/Proyecto1-NLP/blob/main/ETAPA%201/Documentacion/CanvasML%20v1.2.1.pdf)
# Prediccion 
disponible en el repositorio y en este [enlace](https://github.com/BI20251/Proyecto1-NLP/blob/main/ETAPA%201/Prediccion/Prediccion_Test.csv)

# notebook 
consulte en el repositorio o en este [enlace](https://github.com/BI20251/Proyecto1-NLP/blob/main/ETAPA%201/Notebooks/Proyecto_1_Etapa_1_Grupo_7%20(1).ipynb)

# Preprocesamiento
El conjunto de datos analizado contiene 57,063 registros y está compuesto por las columnas ID, Label, Titulo, descripción y Fecha. La columna Label indica si la noticia es real o falsa, mientras que Titulo y descripción contienen el contenido de la noticia. Al explorar los datos, se identificaron 16 noticias que no tenían títulos o sus valores eran nulos, por lo que se realiza la eliminación de estos datos. Además, se encontraron 5,458 noticias duplicadas por el Titulo y 7,425 noticias duplicadas al tener la misma descripción. los registros que tenían título o descripción duplicada se eliminaron. Para extraer información relevante del texto, se calcularon varias características, como el conteo de palabras en los títulos y descripciones, la palabra más frecuente (moda) y la longitud mínima y máxima de palabras. Los histogramas generados muestran que la mayoría de los títulos tienen entre 50 y 150 caracteres, con palabras que varían entre 1 y 40 caracteres de longitud según lo mostrado en la Fig. 1. 

<img width="468" alt="image" src="https://github.com/user-attachments/assets/d0f01096-2cb0-4a5a-b589-a74d8de8e407" />


Figura 1. Estadística descriptiva para Titulo 

En el caso de las descripciones, la distribución es mucho más dispersa, con algunas noticias alcanzando hasta 10,000 caracteres, lo que podría un desbalance en el tamaño de palabras por descripción. Sin embargo, la gran mayoría de descripciones se agrupan por debajo de 5000, como se observa en la Fig. 2.  

<img width="510" alt="image" src="https://github.com/user-attachments/assets/e0d87dbb-8146-483b-a759-00577ee22886" />


Figura 2. Estadística descriptiva para Descripcion 

 

1. Se realiza un preprocesamiento, compuesto de eliminar datos nulos, duplicados y vacíos posteriormente se aplicaron los siguientes pasos: 

2. se aplicó to_lowercase, que convierte todas las palabras a minúsculas para mantener la consistencia. 

3. se implementó remove_non_ascii, que elimina caracteres especiales y no ASCII, asegurando que el texto contenga solo caracteres estándar 

4. se aplico remove_punctuation, que elimina signos de puntuación y caracteres innecesarios que podrían interferir con el análisis. 

5. Se aplico replace_numbers, que convierte los números en su forma textual usando la librería num2words. 

6. Finalmente, se aplicó remove_stopwords, que eliminó palabras irrelevantes como "el", "de", "y", que no aportan significado relevante al modelo. 

Primero se tokenizaron los títulos y descripciones usando word_tokenize(), separando el texto en palabras individuales. Posteriormente se aplicaron las 5 fases descriptas anteriormente. Luego se reconstruyeron las frases para título y descripción. Sin embargo, tras probar el modelo con los datos preprocesados, se observó que las métricas de clasificación se vieron afectadas negativamente. La eliminación de stopwords y la normalización del texto redujeron la capacidad del modelo para identificar patrones importantes en los datos. Debido a esto, se decidió no aplicar el preprocesamiento y, en su lugar, concatenar el título y la descripción en una sola columna. 


# Modelos Propuestos

Modelo 1 – NAIVE BAYES – Juan Jose 

El modelo de Naive Bayes es un clasificador probabilístico basado en el Teorema de Bayes, que asume independencia condicional entre las variables. En nuestro caso, este modelo fue utilizado para predecir la categoría de una determinada instancia a partir de las características seleccionadas. Sus métricas de desempeño muestran una precisión del 82.46 %, una recuperación del 97.75 % y una exactitud general del 86.61 %. Aunque tuvo un buen desempeño en la clasificación de la clase mayoritaria, presentó dificultades en la clase minoritaria, resultados que se pueden observar en la matriz de confusión generada por este modelo. 

 

Modelo 2 – Super Vector Machine – Nicolas 

El modelo Support Vector Machine (SVM) fue elegido para la tarea de clasificación de noticias debido a su eficacia en problemas de clasificación binaria y su capacidad para manejar datos textuales de alta dimensión, como los presentes en la detección de noticias falsas. Utilizando un kernel lineal y transformando los textos mediante la técnica TF-IDF, el modelo logró separar de manera óptima las noticias reales de las falsas. Los resultados obtenidos muestran un rendimiento sólido con una precisión (accuracy) del 91.13%, una precisión específica para noticias falsas del 89.10%, una sensibilidad (recall) del 96.49% y un F1-Score de 92.64%, evidenciando un buen equilibrio entre la detección de noticias falsas y la minimización de falsos positivos. La matriz de confusión revela que 6,373 noticias falsas fueron correctamente identificadas, mientras que solo 232 pasaron desapercibidas y 780 noticias reales fueron clasificadas erróneamente como falsas. Estos resultados destacan la capacidad del modelo para cumplir con los objetivos de la organización al reducir la propagación de desinformación, mejorar la confianza de los usuarios y automatizar el proceso de moderación de contenido con un alto nivel de precisión y fiabilidad. 


Modelo 3 – Ramdom Forest Classifier – Anderson Arevalo 

Se desarrolla un modelo Random Forest Classifier, configurado con 50 árboles y una profundidad máxima de 2500. Antes de entrenarlo, se aplicó TF-IDF (Term Frequency - Inverse Document Frequency) para transformar los textos en representaciones numéricas. Este enfoque ayuda a identificar la importancia de las palabras en los títulos y descripciones de las noticias, permitiendo clasificar si son reales (0) o falsas (1).  En cuanto a su rendimiento, el modelo obtuvo una exactitud (accuracy) del 94.09%, lo que indica un alto nivel de aciertos en la clasificación. La precisión para detectar noticias falsas (FAKE) fue del 92.62%, lo que significa que, de todas las noticias clasificadas como falsas, el 92.62% realmente lo eran. La sensibilidad (recall) para FAKE fue del 98.01%, lo que sugiere que el modelo identifica casi todas las noticias falsas correctamente. El F1-Score, que equilibra precisión y sensibilidad, fue de 95.24%, confirmando un buen desempeño general. Analizando la matriz de confusión, se observa que el modelo clasificó correctamente 3117 noticias reales y 5283 noticias falsas. Sin embargo, hubo 421 falsos positivos, es decir, noticias reales que fueron erróneamente clasificadas como falsas. También se encontraron 107 falsos negativos, lo que significa que algunas noticias falsas fueron clasificadas incorrectamente como reales. En términos de comportamiento, el modelo tiende a ser más riguroso al detectar noticias falsas, lo que se refleja en su alta sensibilidad. Sin embargo, su precisión es ligeramente menor, lo que indica que algunas noticias reales están siendo etiquetadas erróneamente como falsas.  

# Modelo seleccionado

Modelo 3 – Ramdom Forest Classifier – Anderson Arevalo 

Se desarrolla un modelo Random Forest Classifier, configurado con 50 árboles y una profundidad máxima de 2500. Antes de entrenarlo, se aplicó TF-IDF (Term Frequency - Inverse Document Frequency) para transformar los textos en representaciones numéricas. Este enfoque ayuda a identificar la importancia de las palabras en los títulos y descripciones de las noticias, permitiendo clasificar si son reales (0) o falsas (1).  En cuanto a su rendimiento, el modelo obtuvo una exactitud (accuracy) del 94.09%, lo que indica un alto nivel de aciertos en la clasificación. La precisión para detectar noticias falsas (FAKE) fue del 92.62%, lo que significa que, de todas las noticias clasificadas como falsas, el 92.62% realmente lo eran. La sensibilidad (recall) para FAKE fue del 98.01%, lo que sugiere que el modelo identifica casi todas las noticias falsas correctamente. El F1-Score, que equilibra precisión y sensibilidad, fue de 95.24%, confirmando un buen desempeño general. Analizando la matriz de confusión, se observa que el modelo clasificó correctamente 3117 noticias reales y 5283 noticias falsas. Sin embargo, hubo 421 falsos positivos, es decir, noticias reales que fueron erróneamente clasificadas como falsas. También se encontraron 107 falsos negativos, lo que significa que algunas noticias falsas fueron clasificadas incorrectamente como reales. En términos de comportamiento, el modelo tiende a ser más riguroso al detectar noticias falsas, lo que se refleja en su alta sensibilidad. Sin embargo, su precisión es ligeramente menor, lo que indica que algunas noticias reales están siendo etiquetadas erróneamente como falsas.  

# Conclusiones

El modelo Random Forest Classifier demostró un excelente desempeño en la detección de noticias falsas, alcanzando una precisión del 94.07%, un recall del 98.20% y un F1-Score de 95.24%, lo que refleja un equilibrio sólido entre identificar correctamente las noticias falsas y minimizar los errores al clasificar contenido legítimo. Con solo 97 falsos negativos y una baja tasa de 432 falsos positivos, el modelo asegura que la mayoría de las noticias falsas sean detectadas, alineándose con los objetivos de la organización de reducir la desinformación y fortalecer la confianza en la plataforma. Este alto rendimiento permite automatizar la moderación de contenido, mejorando la eficiencia operativa y reduciendo la carga manual, al tiempo que mantiene la libertad de expresión al evitar una censura excesiva. Se recomienda un monitoreo continuo y reentrenamiento periódico para mantener el rendimiento frente a nuevas tácticas de desinformación, junto con estrategias de educación al usuario para aumentar la transparencia y confianza en el sistema. 

El análisis de las palabras clave extraídas por el modelo Random Forest Classifier revela patrones distintivos entre noticias falsas y reales, donde términos sensacionalistas como “conspiración”, “urgente”, y “revelado” son indicadores frecuentes de noticias FAKE, mientras que palabras como “oficial”, “reporte”, y “evidencia” se asocian a contenido REAL. Esta información es crucial para la organización, ya que permite optimizar la detección de noticias falsas, implementar filtros preventivos basados en estas señales léxicas y educar a los usuarios sobre patrones comunes de desinformación. Además, este enfoque fortalece la confianza del usuario al asegurar que el contenido publicado sea veraz y fiable, contribuyendo directamente a los objetivos estratégicos de la organización. 

# Video
Para acceder al video puede consultarlo en el repositorio o a traves del siguiente [ENLACE](https://youtu.be/BssRFAFSgGQ)
# Trabajo en equipo 
Juan José: Realizó el Canvas y su modelo correspondiente de aprendizaje automático, el cual fue Naive Bayes. Usó ChatGPT para encontrar algunos ejemplos de modelo para realizar y corregir algunos errores en el código.
Anderson: Realizó el entendimiento y preparación de datos y su modelo correspondiente de aprendizaje automático. Usó ChatGPT para mejorar la redacción en la explicación del Notebook y resultados.
Nicolás: Realizó el análisis de resultados y su modelo correspondiente de aprendizaje automático. Usó chatGPT para encontrar la utilidad del modelo para los objetivos del negocio y corregir algunos errores en el código.

Todos realizamos el trabajo que se nos asignó, por lo cual el porcentaje de contribución de cada uno es de 33.3%


