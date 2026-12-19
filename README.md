# App Web de clasificación de textos

Prototipo académico de aplicación web que clasifica textos en español según presenten o no tendencias suicidas, con seis modelos entrenados.

**El clasificador es un prototipo académico y no es un instrumento de diagnóstico.** Su respuesta no reemplaza la valoración de un profesional de la salud.

| | |
|---|---|
| Trabajo de grado | Análisis de textos orientados a tendencias suicidas aplicando métodos de procesamiento de lenguaje natural y machine learning |
| Autores | Roberto Carlos Mendoza Giraldo y Edwin Burgos Piraquive |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2023 |
| Repositorios del trabajo | [C37-App_Web](https://github.com/cardel-trabajos-de-grado/C37-App_Web): aplicación web completa, cliente y servidor |
| Repositorio original | https://github.com/Edwinburgos99/App_Web |
| Página del trabajo | https://cardel.github.io/trabajos/c37.html |

Perfiles de los autores: [Roberto Carlos Mendoza Giraldo](https://linkedin.com/in/carlosmendozagiraldo) y [Edwin Burgos Piraquive](https://linkedin.com/in/edwin-burgos-piraquive-559ab7237).

## De qué trata

El documento del trabajo (noviembre de 2023, versión anterior a la sustentación) parte del aumento de los casos de suicidio y de que la mayoría de las herramientas para identificar indicios en textos está en inglés.

Su objetivo general es "desarrollar una herramienta usando métodos de PLN y ML para ayudar a la detección de tendencias suicidas en textos". PLN es procesamiento de lenguaje natural y ML, aprendizaje automático.

El trabajo siguió la metodología CRISP-DM, combinada con Scrumban:

1. Los autores tomaron de Kaggle un conjunto de publicaciones de Reddit en inglés, de dos comunidades sobre suicidio y depresión, y usaron una muestra balanceada de unos 80.000 textos.
2. Los tradujeron al español con la biblioteca googletrans, los limpiaron y los lematizaron.
3. Entrenaron tres familias de modelos sobre vectores TF-IDF y compararon sus métricas.
4. Construyeron la aplicación de este repositorio y la probaron con usuarios.

## Cómo funciona

1. La página envía el texto a `POST /predict` como JSON, en el campo `texto`.
2. `models/clean.py` lo pasa a minúsculas, retira direcciones web, puntuación y caracteres fuera del alfabeto latino, y lo lematiza con el modelo `es_core_news_lg` de spaCy.
3. `models/predict.py` lo convierte en vectores TF-IDF y ajusta a mano el peso de cuatro palabras, con factores distintos por modelo.
4. Cada modelo calcula una probabilidad. Si es de 0,5 o más, el texto queda en la clase `suicida`; si es menor, en `no_suicida`.
5. El servidor devuelve las seis predicciones (`predictions`) y la clase más frecuente (`moda`).

| Familia | Modelos |
|---|---|
| Máquinas de vectores de soporte | Núcleos sigmoide, RBF y polinomial |
| Regresión logística | Solucionadores SAGA y L-BFGS |
| Red neuronal | Archivo `cnn.h5`, cargado con Keras |

## Tecnologías

El servidor usa Python, Flask, scikit-learn, TensorFlow con Keras y spaCy. La página está hecha en HTML, JavaScript y Bootstrap 5.

## Estructura del repositorio

```text
API.py                   servidor Flask y rutas
models/                  limpieza del texto y predicción
predictive_models/       modelos entrenados y vectorizadores TF-IDF
templates/, static/      página web, estilos y JavaScript
install_libraries.py     instalación de bibliotecas en Windows
requirements.txt         versiones de las bibliotecas
*.pdf                    guías de uso en español y en inglés
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hacen falta Python y conexión a internet para descargar las bibliotecas y el modelo de spaCy.

En Windows, los autores indican ejecutar una sola vez el instalador y luego el servidor, desde la raíz del repositorio:

```bash
py install_libraries.py
py API.py
```

La aplicación queda en <http://127.0.0.1:5000/>. El instalador invoca `py`, el lanzador de Python para Windows; en otro sistema se instalan las mismas bibliotecas a mano. `requirements.txt` no incluye spaCy ni su modelo de español.

Los modelos se guardaron con scikit-learn 1.2.2, la versión que instala `install_libraries.py`. `requirements.txt` fija otra, la 1.5.2.

## Resultados

El documento (capítulo 6) evalúa los modelos con 25.235 textos de prueba: 12.219 de la clase `no_suicida` y 13.016 de la clase `suicida`.

| Modelo | Exactitud | `no_suicida` clasificados como `suicida` | `suicida` clasificados como `no_suicida` |
|---|---|---|---|
| SVM sigmoide | 0,92 | 816 | 1.127 |
| SVM RBF | 0,92 | 847 | 1.195 |
| SVM polinomial | 0,92 | 906 | 1.213 |
| Regresión logística L-BFGS | 0,92 | 865 | 1.185 |
| Regresión logística SAGA | 0,92 | 864 | 1.230 |
| Red convolucional | 0,91 | 1.098 | 1.171 |

Los autores prefirieron las máquinas de vectores de soporte; la aplicación conserva los seis modelos.

En la prueba con 25 participantes (capítulos 7 y 8), el 48 % calificó como "bueno" y el 44 % como "muy bueno" su nivel de satisfacción con los resultados. Algunos reportaron errores de clasificación en ambos sentidos.

## Limitaciones

- Los autores advierten limitaciones de idioma, porque el prototipo se tradujo del inglés. Las guías piden escribir en español, con buena ortografía y sin abreviaturas, ambigüedades ni expresiones regionales.
- Las métricas se midieron con textos traducidos del inglés. El repositorio no incluye los datos ni el código de entrenamiento para repetirlas.
- La aplicación ajusta a mano el peso de cuatro palabras. El documento no menciona ese ajuste, y no está confirmado si las métricas lo incluyen.
- Los modelos guardados difieren en parte de la descripción del documento. La segunda capa de la red tiene 32 filtros y el documento indica 64; el modelo SAGA tiene `l1_ratio` de 1 y el documento indica 0,5. Cada SVM usa un vectorizador distinto, mientras que el documento describe uno común.
- El documento elimina las palabras vacías antes de entrenar; `models/clean.py` no incluye ese paso.
- Con seis modelos puede haber empate. En ese caso la respuesta es la clase que dio el primer modelo, el SVM sigmoide.
- La página llama a `localhost:5000`, una dirección fija que hay que cambiar para publicarla en otro servidor.

## Licencia

El repositorio no declara licencia.
