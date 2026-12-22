<div align="center">
  <h1>Trabajo ML</h1>
  <p>Construcción, uso y validación de diferentes modelos con diferentes mecánicas de funcionamiento para traducir frases del francés al inglés.</p>
</div>

> [!NOTE]
> **Uso de inteligencia artificial**
>
> En algunos momentos del proyecto hemos usado IA para tareas que van más allá del temario de clase y que son lo bastante complejas como para que la documentación de las librerías no fuera suficiente. Cada notebook indica en qué partes y de qué forma se ha utilizado. Por ejemplo, este readme se ha redactado a mano pero se ha utilizado la inteligencia artificial para mejorar la estética del mismo.

<details>
<summary><strong>Modelo Seq2Seq (Carme)</strong></summary>

<br>

Este modelo de traducción lo ha elaborado Carme. Usa dos redes neuronales recurrentes (encoder y decoder): el encoder transforma la frase en francés en vectores y el decoder los convierte de nuevo en una frase en inglés.

#### ¿Qué hace el notebook?

El notebook está basado en un tutorial oficial de PyTorch. Primero se preparan los datos de la base de datos que hemos utilizado. Una vez preparados los datos se hace un train/test split con un 80% de los datos destinados al entrenamiento. Luego se entrena el modelo y se validan sus resultados con el conjunto test.

#### Requisitos y librerías

- **Librerías**:
  - `torch`
  - `numpy`
  - `scikit-learn`
  - `matplotlib`
  - `pandas`
  - `sacrebleu`
  - `unbabel-comet`

- **Datos:** el archivo `eng-fra.txt`, que contiene las traducciones francés-inglés utilizadas para entrenar y validar el modelo.

Solo se hizo uso de la IA para un problema de nombre de variables con la métrica COMET.

</details>
<details>
<summary><strong>Modelo preentrenado opus-mt-fr-en (Fernando) </strong></summary>

<br>

Este modelo de traducción lo ha elaborado Fernando. En lugar de construir la red desde cero, parte de `Helsinki-NLP/opus-mt-fr-en`, un modelo Transformer ya entrenado para traducir del francés al inglés, y lo ajusta (*fine-tuning*) con nuestros datos.

#### ¿Qué hace el notebook?

Primero se hace un split train/test del 80% para el entrenamiento. Después se evalúa el modelo original sobre el conjunto de test y se obtienen las métricas. Luego se entrena con el conjunto de train vigilando la pérdida en validación y se vuelve a evaluar sobre el mismo test. Por último, se comparan los resultados antes y después del entrenamiento.

#### Requisitos y librerías

- **Librerías**:
  - `torch`
  - `transformers`
  - `sacrebleu`
  - `sacremoses`
  - `unbabel-comet`
  - `matplotlib`

- **Datos:** el archivo `eng-fra.txt`, que contiene las traducciones francés-inglés utilizadas para entrenar y validar el modelo.

</details>

<details>
<summary><strong>Modelo estadístico de n-gramas (Pau)</strong></summary>

<br>

Este modelo de traducción lo ha elaborado Pau. No usa redes neuronales, sino métodos estadísticos clásicos: una tabla de frases propone traducciones de fragmentos del francés, un modelo de lenguaje de 4-gramas valora si suenan naturales en inglés y un decodificador (*beam search*) elige la mejor combinación.

#### ¿Qué hace el notebook?

Primero se limpian los datos y se dividen en 90% para entrenamiento, 5% para validación y 5% para test, sin que ninguna frase francesa se repita entre conjuntos. Luego se entrena el modelo de lenguaje y se alinean las palabras de ambos idiomas con IBM Modelo 1 para construir la tabla de frases. Por último, se mide en validación cuánto aporta el modelo de lenguaje y se evalúa el traductor sobre el conjunto de test con BLEU, chrF, TER y COMET.

#### Requisitos y librerías

- **Librerías**:
  - `torch` (solo para calcular COMET)
  - `sacrebleu`
  - `unbabel-comet`
  - `matplotlib`

- **Datos:** el archivo `eng-fra.txt`, que contiene las traducciones francés-inglés utilizadas para entrenar y evaluar el modelo.

</details>

<details>
<summary><strong>Documentos</strong></summary>
En cuanto a la redaccion del informe Pau Bisquert se encargó de escribir la Introducción y Motivación, y los puntos 1,2,3,4,6,7 de la Revisión Bibliográfica, y el 3.1 del Desarrollo. Carme Merli ha escrito la parte 2.5 de la Revisión Bibliográfica, el 3.2 del Desarrollo, las conclusiones, juntar el documento y creación del poster (el texto correspondiente a cada parte del Desarrollo se ha escrito por las personas que han escrito su parte del Desarrollo). Fernando Rubio ha redactado la parte 3.3 del Desarrollo, creado el repositorio y ha escrito las instrucciones de funcionamiento del código en el mismo.


</details>
