# PLNTesis

Guiones de procesamiento de lenguaje natural que convierten 260 resoluciones de la Universidad del Valle en texto, palabras clave y modelos de similitud entre palabras.

| | |
|---|---|
| Trabajo de grado | Desarrollo de un prototipo para el acceso a la información contenida en las resoluciones expedidas por la Universidad del Valle |
| Autores | Camilo Rebellón Girón y Mateo Echeverry Correa |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C27-AplicativoTesis](https://github.com/cardel-trabajos-de-grado/C27-AplicativoTesis) (aplicación web), [C27-PLNTesis](https://github.com/cardel-trabajos-de-grado/C27-PLNTesis) (procesamiento de los textos y modelos), [C27-Sistema-de-recomendacion-resoluciones-univalle](https://github.com/cardel-trabajos-de-grado/C27-Sistema-de-recomendacion-resoluciones-univalle) (experimentos iniciales) |
| Repositorio original | [mateo9516/PLNTesis](https://github.com/mateo9516/PLNTesis) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C27-resoluciones-web/ |

## De qué trata

El objetivo del trabajo fue desarrollar un prototipo de sistema de recomendación que facilitara el acceso a las resoluciones de la universidad con búsqueda contextual. Este repositorio contiene el procesamiento previo al buscador: lee los PDF, limpia el texto, obtiene palabras clave y entrena los modelos.

Unas resoluciones son digitales y otras están escaneadas, con sellos o escritas a máquina. Por eso los autores pasaron todas por OCR. La aplicación web usa el mismo archivo `Categorias.txt` y tres modelos Word2Vec.

## Cómo funciona

| Etapa | Guion | Resultado |
|---|---|---|
| Lectura de los PDF con OCR | `ExtraccionTexto.py` | `corpus/`, un texto por resolución |
| Palabras clave con IBM Watson, hasta 50 por documento | `AsignacionC.py` | `jsons/` y `Categorias.txt` |
| Entrenamiento de Word2Vec | `GeneradorDeModelos.py` | `modelosAutogenerados/` |
| Entrenamiento de FastText | `FastText.py` | Modelo y gráfico t-SNE |
| Comparación de modelos | `PruebasDeModelos.py` | Hojas de cálculo |
| Gráficos de palabras cercanas | `kVecinos.py`, `mapaCalor.py` | `kvecinos/` y `mapas de calor/` |
| Consulta de prueba | `consultasDummie.py` | Resoluciones relacionadas con una consulta |

`GeneradorDeModelos.py` entrena un modelo por cada combinación de tamaño del vector (150 a 390), ventana (3 a 10) y frecuencia mínima (3 a 29), es decir, 2800 modelos. El repositorio conserva 16: ocho CBOW y ocho skip-gram.

Para compararlos, los autores escribieron diez listas de palabras esperadas, una por cada consulta, como *homologación*, *matrícula* o *reingreso*. El puntaje cuenta cuántas aparecen entre las 30 más similares según el modelo.

## Tecnologías

Python, gensim 3.8.3, NLTK 3.5, pytesseract, pdf2image, scikit-learn, Plotly y el servicio Natural Language Understanding de IBM Watson.

## Estructura del repositorio

```
*.py                        guiones de cada etapa
Resoluciones PDF/           documentos originales
resoluciones/               copia que lee el OCR
corpus/  jsons/             texto extraído y respuesta de Watson
Categorias.txt              palabras clave por resolución
modelosAutogenerados/       modelos conservados y hojas de comparación
kvecinos/  mapas de calor/  gráficos por modelo
InstruccionesEjecucion.txt  instalación del OCR
```

## Cómo ejecutarlo

Los pasos salen de las instrucciones de los autores y del código, y no se volvieron a probar.

1. Instalar [Tesseract](https://tesseract-ocr.github.io/tessdoc/Home.html) y agregarlo al PATH. La variable `tesseract_cmd` debe apuntar al ejecutable.
2. Instalar Poppler, necesario para leer los PDF, y comprobar que la orden `pdfinfo` responde.
3. Instalar las dependencias con `pip install -r requirements.txt`. La lista incluye `pywin32`, propio de Windows.
4. Cambiar en los guiones las rutas absolutas del equipo de los autores.
5. Configurar una cuenta de IBM Watson para `AsignacionC.py`.

Los comentarios del código indican parte del orden: `GeneradorDeModelos.py` va segundo, `AsignacionC.py` cuarto y `FastText.py` quinto. El texto, los JSON y los modelos ya están en el repositorio, de modo que se pueden consultar sin repetir esas etapas.

## Resultados

La precisión del buscador, medida con las calificaciones de los usuarios, está en el README de [AplicativoTesis](https://github.com/cardel-trabajos-de-grado/C27-AplicativoTesis). Aquí se compara cada modelo con las listas de palabras esperadas. Las hojas `CbowW2v.xlsx` y `w2vsg.xlsx` registran el promedio de palabras acertadas en las diez consultas, sobre 30 posibles. La tabla muestra los modelos conservados con mayor promedio y el skip-gram 16, configuración que da nombre a uno de los modelos del buscador.

| Modelo | Tamaño | Ventana | Frecuencia mínima | Promedio |
|---|---|---|---|---|
| Skip-gram 897 | 230 | 3 | 5 | 6,9 |
| Skip-gram 16 | 150 | 4 | 7 | 6,7 |
| CBOW 255 | 170 | 5 | 9 | 6,2 |

## Limitaciones

El documento del trabajo habla de 3000 modelos por variante; las hojas de cálculo y los ciclos del código dan 2800. El texto conserva errores del OCR, sobre todo en palabras con tilde. Las listas de prueba incluyen a propósito variantes como *inscripcien*, y el puntaje depende de esas listas, que son de los autores.

## Licencia

El repositorio no declara licencia.
