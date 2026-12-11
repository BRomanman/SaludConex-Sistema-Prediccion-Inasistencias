# Notebooks

- `SaludConex.ipynb`: notebook principal con las etapas de CRISP-DM: exploración, preparación, entrenamiento, evaluación, selección del umbral y exportación de resultados.
- `SaludConex_Mejoras_EFT.ipynb`: análisis de la etapa final. Reproduce el mismo pipeline y agrega la comparación con una regla simple, la auditoría de equidad por comuna y tipo de previsión, un modelo sin esas dos variables, y Gradient Boosting con validación cruzada temporal. En la revisión final se agregaron la explicación de las cifras de alertas (5.241 y 5.659), la equidad por edad, centro y especialidad, una prueba sin la variable edad y el tiempo de cálculo de los puntajes.

Entorno recomendado: Google Colab. Dataset requerido: `data/raw/SaludConex_Datos_Sinteticos_50000.csv`.

Los CSV incluidos como resultados de referencia se archivan en `outputs/`. Al ejecutar el notebook principal en Colab, las exportaciones se crean en el directorio de trabajo de la sesión; se pueden descargar o copiar a `outputs/` para actualizar la versión del repositorio.

En la revisión final se reordenaron celdas de texto de `SaludConex.ipynb` que habían quedado fuera de lugar (encabezados de las Partes 2 y 5 y explicaciones que aparecían antes de su código), se eliminaron dos encabezados vacíos o duplicados y se corrigió la numeración 5.4 repetida. Las celdas de código, su orden y sus resultados guardados no cambiaron.
