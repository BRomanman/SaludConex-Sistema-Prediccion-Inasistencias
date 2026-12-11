# SaludConex — Sistema de predicción de inasistencias médicas

Proyecto académico de **Ciencia de Datos** desarrollado para la asignatura **Gestión de Proyectos de Datos (SCY1102), Duoc UC**. El caso de trabajo representa una red ficticia de centros médicos y el conjunto de datos usado para el prototipo es sintético.

El proyecto desarrolla un flujo reproducible de análisis y clasificación para **priorizar reservas que podrían requerir acciones preventivas**. El puntaje del modelo es un apoyo a la revisión administrativa: no corresponde a una probabilidad calibrada, no sustituye decisiones humanas y nunca debe utilizarse para cancelar o negar una atención.


## Resumen del proyecto

| Elemento | Resultado |
|---|---|
| Registros sintéticos originales | 50.000 |
| Variables originales | 18 |
| Reservas canceladas excluidas del modelamiento | 2.988 |
| Registros considerados para modelamiento | 47.012 |
| Entrenamiento | 37.569 |
| Prueba | 9.443 |
| Modelo seleccionado | Regresión Logística |
| Umbral de clasificación | 0,453325 |
| Dashboard | Looker Studio, 3 páginas |

### Distribución del resultado en el dataset original

| Resultado | Registros | Porcentaje |
|---|---:|---:|
| Asistió | 38.562 | 77,12 % |
| Inasistencia | 8.450 | 16,90 % |
| Cancelada | 2.988 | 5,98 % |

Las reservas canceladas se excluyeron porque el objetivo del prototipo es identificar inasistencias sin aviso, no predecir cancelaciones.

## Resultados del modelo

Evaluación sobre el conjunto de prueba de **9.443 reservas**:

| Métrica | Resultado |
|---|---:|
| Accuracy | 0,518 |
| Precision | 0,229 |
| Recall | 0,700 |
| F1-Score | 0,345 |
| AUC-ROC | 0,630 |
| PR-AUC | 0,272 |

Matriz de confusión (filas = resultado real, columnas = predicción):

| | Predijo asistencia | Predijo inasistencia |
|---|---:|---:|
| Asistió | 3.689 | 4.042 |
| Inasistencia | 513 | 1.199 |

El modelo identifica alrededor del 70 % de las inasistencias del conjunto de prueba, pero su Precision de 22,9 % implica una cantidad importante de falsas alertas. Por ello, se plantea como prototipo de priorización, no como sistema de decisión automática.

## Mejoras de la etapa final (EFT)

El notebook `notebooks/SaludConex_Mejoras_EFT.ipynb` reproduce el mismo pipeline (los puntajes coinciden con el CSV de evaluación) y cierra los pendientes registrados como desviaciones D3 y D5:

| Análisis | Resultado |
|---|---|
| Comparación con una regla simple (alertar si hay al menos una inasistencia previa) | Con las mismas 5.659 alertas, el modelo detecta 73,5 % de las inasistencias y la regla 71,6 %. AUC-ROC 0,630 contra 0,598. |
| Equidad por tipo de previsión | Recall 69,9 % en Fonasa y 69,1 % en Isapre; sin diferencias relevantes. |
| Equidad por comuna | Reservas alertadas entre 50,9 % y 63,5 % según comuna. |
| Modelo sin comuna ni previsión | AUC-ROC 0,630, Recall 68,2 % y alertas por comuna entre 52,0 % y 57,1 %. Es la versión recomendada. |
| Gradient Boosting y validación cruzada temporal (4 cortes) | AUC-ROC promedio 0,619 contra 0,617 de la Regresión Logística. En prueba, Recall 60,9 % y Precision 24,5 %. No mejora; se mantiene la Regresión Logística. |
| Equidad por edad, centro y especialidad | Reservas alertadas de 49,9 % (0 a 17 años) a 60,1 % (60 o más); Recall de 55,0 % en pediatría a 78,3 % en el centro Ñuñoa. Sin edad, el AUC-ROC queda en 0,632 y las alertas por edad se emparejan; se documenta como candidata para un piloto. |

Las 5.241 alertas del modelo (umbral 0,453) y las 5.659 de la comparación no se contradicen: 5.659 son las reservas que alerta la regla simple, y para comparar con el mismo volumen se toman las 5.659 de mayor puntaje del mismo modelo (umbral equivalente 0,442). La cifra oficial del prototipo es 5.241.

Los CSV de `outputs/` y el dashboard corresponden al modelo publicado en EP5, con comuna y previsión. Las versiones alternativas del notebook EFT documentan compromisos y no reemplazan esos resultados.

**Interpretación del campo `Puntaje_Inasistencia`:** es un puntaje numérico de riesgo no calibrado, utilizado para ordenar reservas. Aunque está expresado entre 0 y 1, no debe leerse como una probabilidad real exacta de inasistencia.

## Estructura del repositorio

```text
SaludConex-Sistema-Prediccion-Inasistencias/
│
├── dashboard/
│   ├── capturas/
│   │   ├── 01_Resumen_General.png
│   │   ├── 02_Analisis_Reservas_Riesgo.png
│   │   └── 03_Evaluacion_Modelo.png
│   │
│   ├── evidencia/
│   │   └── SaludConex_Dashboard_LookerStudio.pdf
│   │
│   └── README.md
│
├── data/
│   ├── raw/
│   │   ├── README.md
│   │   └── SaludConex_Datos_Sinteticos_50000.csv
│   │
│   └── README.md
│
├── docs/
│   ├── caso/
│   │
│   ├── informe/
│   │   ├── informe tecnico extra/
│   │   ├── Informe_SaludConex-short.pdf
│   │   └── Informe_Ejecutivo_SaludConex_EFT.pdf
│   │
│   ├── defensa/
│   │   └── Evidencias_y_Defensa_EFT.md
│   │
│   ├── gestion/
│   │   └── Gestion_del_Proyecto_EFT.md
│   │
│   ├── presentacion/
│   │   └── SaludConex — Presentación EP6.pptx
│   │
│   ├── seguimiento/
│   │   ├── Registro_de_Cambios_EFT.md
│   │   └── SaludConex_Carta_Gantt.xlsx
│   │
│   └── README.md
│
├── notebooks/
│   ├── README.md
│   ├── SaludConex.ipynb
│   └── SaludConex_Mejoras_EFT.ipynb
│
├── outputs/
│   ├── evaluacion/
│   │   ├── README.md
│   │   └── SaludConex_Evaluacion_Modelo.csv
│   │
│   └── predicciones/
│       ├── README.md
│       └── SaludConex_Predicciones_Looker.csv
│
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

## Cómo revisar o ejecutar

### Revisar el notebook

1. Abrir `notebooks/SaludConex.ipynb` directamente en GitHub para consultar las celdas y resultados guardados.
2. Para ejecutarlo, abrirlo en **Google Colab**.
3. Cargar el archivo `SaludConex_Datos_Sinteticos_50000.csv` cuando el notebook lo solicite, o ponerlo en el entorno de ejecución con ese nombre.
4. Ejecutar las celdas en orden desde el inicio.
5. Las celdas finales generan `SaludConex_Predicciones_Looker.csv` y `SaludConex_Evaluacion_Modelo.csv`.

El notebook usa `google.colab.files` para la carga/descarga interactiva; por eso la ruta de ejecución recomendada es Google Colab. Las bibliotecas principales están listadas en `requirements.txt`.

`notebooks/SaludConex_Mejoras_EFT.ipynb` lee el dataset desde `data/raw/` y el CSV de evaluación desde `outputs/evaluacion/` con rutas relativas. En Colab, clonar el repositorio o ajustar la variable `RUTA` de la primera celda.

### Archivos CSV

- `outputs/predicciones/SaludConex_Predicciones_Looker.csv`: 9.443 filas y 13 columnas. No incluye el resultado real de la reserva; contiene los puntajes, umbral, nivel de riesgo y alerta preventiva.
- `outputs/evaluacion/SaludConex_Evaluacion_Modelo.csv`: 9.443 filas y 8 columnas. Incluye el resultado real para evaluación retrospectiva; no debe usarse como fuente para decisiones operativas previas a la cita.

Los dos archivos contienen los mismos 9.443 identificadores de reserva, sin IDs repetidos ni celdas vacías detectadas en la revisión de los archivos adjuntos.

### Dashboard

El dashboard se documenta en tres páginas:

1. **Resumen General**
2. **Análisis de Reservas de Riesgo**
3. **Evaluación del Modelo**

Las capturas PNG y el PDF de evidencia se encuentran en `dashboard/`. Enlace al dashboard: [Looker Studio](https://datastudio.google.com/reporting/ede2ed46-e9da-4252-95a9-da02b138c71c).

#### Vista previa

**Resumen General**

![Resumen General](dashboard/capturas/01_Resumen_General.png)

**Análisis de Reservas de Riesgo**

![Análisis de Reservas de Riesgo](dashboard/capturas/02_Analisis_Reservas_Riesgo.png)

**Evaluación del Modelo**

![Evaluación del Modelo](dashboard/capturas/03_Evaluacion_Modelo.png)

## Gestión del proyecto

El seguimiento se realizó en Trello: [SCY1102 — SaludConex | EP5 Ejecución y EP6 Presentación](https://trello.com/b/pEkdzrJa/scy1102-saludconex-ep5-ejecuci%C3%B3n-y-ep6-presentaci%C3%B3n).

Según la exportación del tablero del **8 de noviembre de 2026**, había 69 tareas con responsable, de las cuales 58 estaban completadas (84,1 %): las 56 tareas de EP5 cerradas y 11 de las 13 tareas de EP6 pendientes, correspondientes a la presentación. Las seis desviaciones (D1 a D6) se registran en una lista aparte. La carta Gantt con lo planificado y lo ejecutado en EP5, EP6 y el examen final está en `docs/seguimiento/SaludConex_Carta_Gantt.xlsx`.

El avance ponderado sobre los siete entregables del plan EP3 (completo = 1, parcial = 0,5) es **85,7 %** después de la etapa final: E1 a E5 completos y E6 y E7 parciales, porque el piloto y la capacitación requieren usuarios reales.

## Documentación de gestión y defensa

| Documento | Contenido |
|---|---|
| `docs/informe/Informe_Ejecutivo_SaludConex_EFT.pdf` | Informe ejecutivo de la EFT |
| `docs/gestion/Gestion_del_Proyecto_EFT.md` | Alcance, objetivos, CRISP-DM, requerimientos con MoSCoW, evaluación financiera, matriz de riesgos y análisis ético |
| `docs/defensa/Evidencias_y_Defensa_EFT.md` | Evidencia que respalda cada indicador de la pauta, decisiones técnicas y preguntas para la defensa |
| `docs/seguimiento/SaludConex_Carta_Gantt.xlsx` | Carta Gantt planificado versus ejecutado (EP5, EP6 y EFT) |
| `docs/seguimiento/Registro_de_Cambios_EFT.md` | Auditoría del repositorio y cambios de la revisión final |

## Limitaciones y uso responsable

- El caso de SaludConex es ficticio y los 50.000 registros del dataset son sintéticos; no representan pacientes reales ni el funcionamiento real de una institución. El proyecto es un prototipo con validación experimental, no un sistema implementado.
- No se midió ninguna reducción real de inasistencias: eso requiere un piloto con datos reales.
- Los resultados no deben extrapolarse a datos reales sin validación con datos autorizados y controles adicionales.
- `Puntaje_Inasistencia` no está calibrado como probabilidad exacta.
- La Precision es limitada; un número importante de alertas corresponde a reservas que finalmente sí asistieron.
- El prototipo solo prioriza una revisión preventiva. No cancela, bloquea ni niega consultas.
- El análisis por comuna y previsión y la comparación con una regla simple se realizaron en la etapa final (`SaludConex_Mejoras_EFT.ipynb`). El piloto con usuarios y la capacitación siguen pendientes.

## Herramientas

Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Looker Studio y Trello.

## Integrantes

- Bastián Román
- Ignacio Gómez
- Vicente Contreras

