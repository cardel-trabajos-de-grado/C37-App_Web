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

Perfiles de los autores: [Roberto Carlos Mendoza Giraldo](https://linkedin.com/in/carlosmendozagiraldo) y [Edwin Burgos Piraquive](https://linkedin.com/in/edwin-burgos-piraquive-559ab7237).

## De qué trata

El trabajo aplica procesamiento de lenguaje natural y aprendizaje automático al análisis de textos. Este repositorio contiene la aplicación web con la que se prueban los modelos ya entrenados: el usuario escribe un texto y recibe la respuesta de cada modelo junto con la clase que más se repite.

Las guías en PDF presentan la detección temprana de estos mensajes en redes sociales como motivación del trabajo.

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

Las dos listas de dependencias fijan versiones distintas de scikit-learn: 1.2.2 en `install_libraries.py` y 1.5.2 en `requirements.txt`. No está confirmado con cuál se guardaron los modelos.

## Limitaciones

- Los autores advierten limitaciones de idioma, porque el prototipo se tradujo del inglés. Las guías piden escribir en español, con buena ortografía y sin abreviaturas, ambigüedades ni expresiones regionales.
- El repositorio no incluye los datos, el código de entrenamiento ni métricas de los modelos, de modo que su desempeño no se puede comprobar aquí.
- Con seis modelos puede haber empate. En ese caso la respuesta es la clase que dio el primer modelo, el SVM sigmoide.
- La página llama a `localhost:5000`, una dirección fija que hay que cambiar para publicarla en otro servidor.

## Licencia

El repositorio no declara licencia.
