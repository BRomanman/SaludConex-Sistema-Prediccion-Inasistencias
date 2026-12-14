# Registro de cambios de la revisión final (EFT)

Revisión del repositorio hecha el 11 de diciembre de 2026 para la Evaluación Final Transversal. Se revisó cada archivo, se corrigió lo que estaba desactualizado o inconsistente y se documentó lo que no se puede resolver sin el equipo o sin datos reales. No se eliminaron evidencias, no se cambiaron los resultados publicados ni el modelo seleccionado.

## 1. Auditoría

| Archivo revisado | Estado encontrado | Deficiencia | Cambio | Indicador |
|---|---|---|---|---|
| `README.md` | Resultados correctos y coincidentes con los CSV | Mencionaba un notebook con otro nombre, daba como pendiente el análisis por comuna y previsión, usaba cifras de Trello antiguas, no tenía enlace al dashboard ni explicaba las 5.241 y 5.659 alertas | Actualizado: mejoras EFT, explicación de alertas, enlaces a la documentación nueva, estructura real, limitaciones | Defensa integral |
| `notebooks/SaludConex.ipynb` | Código y resultados guardados completos | Encabezados fuera de orden (Parte 5 antes de la Parte 4, Parte 2 después de su primer punto), explicaciones antes de su código, un encabezado duplicado, dos vacíos, numeración 5.4 repetida, frase que daba el dashboard como "completamente operativo" | Reordenadas solo celdas de texto; código, orden de ejecución y resultados intactos (verificado) | Defensa técnica |
| `notebooks/SaludConex_Mejoras_EFT.ipynb` | Ejecuta sin errores y reproduce el CSV publicado | No explicaba la diferencia entre 5.241 y 5.659 alertas; equidad solo por previsión y comuna | Agregadas la procedencia de las alertas, equidad por edad, centro y especialidad, prueba sin edad y tiempo de cálculo; re-ejecutado completo | Ética; defensa técnica |
| `notebooks/README.md` | Correcto | No describía las secciones nuevas ni la reorganización | Actualizado | Defensa integral |
| `data/README.md`, `data/raw/README.md` | Correctos; reconocen que los datos son sintéticos | Ninguna | Sin cambios | Requerimientos (RNF01, RNF03) |
| `data/raw/SaludConex_Datos_Sinteticos_50000.csv` | 50.000 filas, 18 columnas, sin nulos | Ninguna | Sin cambios | Defensa técnica |
| `outputs/` (CSV y README) | 9.443 filas en ambos CSV, mismos IDs, métricas coinciden con el README | Ninguna | Sin cambios | Defensa técnica |
| `dashboard/README.md` | Describe bien las tres páginas | Decía que el enlace estaba pendiente; no aclaraba qué versión del modelo usa | Agregado el enlace y la aclaración de que usa el modelo de EP5 | Defensa integral |
| `dashboard/capturas/`, `dashboard/evidencia/` | Cifras verificadas contra los CSV | Detalles visuales menores (ver pendientes) | Sin cambios | Defensa integral |
| `docs/README.md` | Desactualizado | Mencionaba un archivo `Trello_Resumen.md` que no existe y no listaba informe ni presentación | Reescrito con las carpetas reales | Defensa integral |
| `docs/caso/` | Enunciado y README correctos | El README advierte que el enunciado no debería publicarse sin autorización, y el repositorio es público | Eliminado a pedido del equipo (ver sección 6) | Defensa integral |
| `docs/informe/` | Informe EP5, informe técnico e informe ejecutivo EFT | Los informes de EP1 a EP4 no están; no se encontraron afirmaciones de implementación real ni RUT | Agregado el informe ejecutivo EFT (versión sin RUT); informe EP5 e informe técnico eliminados a pedido del equipo | Todos |
| `docs/presentacion/` | Presentación EP6 | Falta la presentación EFT | Presentación EP6 eliminada y reemplazada por la EFT | Defensa integral |
| `docs/seguimiento/` | No existía | Faltaba evidencia de planificado versus ejecutado | Agregada la carta Gantt actualizada | Alcance y metodología |
| Gestión del proyecto | No había un documento con requerimientos, costos y riesgos en el repositorio | Brechas en financiera, riesgos, requerimientos, alcance y ética | Creado `docs/gestion/Gestion_del_Proyecto_EFT.md` | Financiera, riesgos, requerimientos, alcance, ética |
| Evidencias y defensa | No existía | Faltaba relacionar evidencias con la pauta | Creado `docs/defensa/Evidencias_y_Defensa_EFT.md` | Defensa técnica e integral |
| `.gitattributes` | Correcto | No marcaba `.xlsx` ni `.pptx` como binarios | Agregados | Calidad del repositorio |
| `requirements.txt`, `.gitignore` | Correctos | Ninguna | Sin cambios | Calidad del repositorio |

## 2. Revisión de inconsistencias señaladas

**5.241 frente a 5.659 alertas.** Verificado en `SaludConex_Mejoras_EFT.ipynb` (sección 2) y en los CSV. 5.241 son las reservas con puntaje mayor o igual al umbral 0,453325 del modelo publicado; coincide con la matriz de confusión (4.042 + 1.199) y con el dashboard. 5.659 son las reservas con al menos una inasistencia previa (regla simple). En la comparación, el mismo modelo alerta sus 5.659 reservas de mayor puntaje, lo que equivale a un umbral de 0,442. No hay contradicción ni dos modelos distintos; se agregó la explicación al README, al notebook y al documento de defensa.

**Afirmaciones sobre implementación real.** Se revisaron el README, los README de cada carpeta, los notebooks, el informe EP5, el informe técnico, la presentación EP6, el PDF del dashboard y el informe ejecutivo. Solo se encontró una frase en el notebook principal ("completamente operativo"), que se corrigió. Los demás documentos hablan de prototipo y datos sintéticos.

## 3. Archivos creados y modificados

Creados:

- `docs/gestion/Gestion_del_Proyecto_EFT.md`
- `docs/defensa/Evidencias_y_Defensa_EFT.md`
- `docs/seguimiento/Registro_de_Cambios_EFT.md`
- `docs/seguimiento/SaludConex_Carta_Gantt.xlsx`
- `docs/informe/Informe_Ejecutivo_SaludConex_EFT.pdf`
- `notebooks/SaludConex_Mejoras_EFT.ipynb`

Modificados:

- `README.md`
- `notebooks/README.md`
- `notebooks/SaludConex.ipynb` (solo celdas de texto)
- `dashboard/README.md`
- `docs/README.md`
- `.gitattributes`

No se eliminó ni movió ningún archivo de evidencia durante la auditoría. La limpieza posterior, pedida por el equipo, está en la sección 6.

## 4. Validación

| Comprobación | Resultado |
|---|---|
| Puntajes reproducidos frente al CSV publicado | Diferencia máxima 5,6 × 10⁻¹⁷ |
| Métricas del README frente a los CSV | Recall 0,700, Precision 0,229, F1 0,345, AUC-ROC 0,630, 5.241 alertas: coinciden |
| Cifras del dashboard frente a los CSV | Totales por centro, especialidad, edad y anticipación, Recall por centro y edad: coinciden |
| Integridad de los CSV | 9.443 filas, mismos IDs, sin nulos ni duplicados |
| `SaludConex_Mejoras_EFT.ipynb` | Ejecutado completo sin errores con las rutas relativas del repositorio |
| `SaludConex.ipynb` | Las 68 celdas de código y sus resultados son idénticos a la versión anterior; solo cambió el orden de celdas de texto |
| Rutas citadas en la documentación | Todas existen en el repositorio |
| Datos personales | Sin RUT en el repositorio; el informe ejecutivo publicado no los incluye |

## 5. Pendientes

Del equipo:

- Confirmar que el enlace de Looker Studio se puede abrir sin permisos especiales.
- Actualizar el tablero de Trello (tareas de EP6, cierre de D3 y D5, tarjetas de la EFT, fechas).

Que requieren datos reales o al cliente:

- Piloto con usuarios y capacitación (D6, E6 y E7).
- Validación de requerimientos con un cliente real.
- Cotizaciones formales y valor real de la hora médica para cerrar la evaluación financiera.
- Repetir con datos reales la comparación con la regla simple y la auditoría de equidad, incluida la versión sin edad, comuna ni previsión.

## 6. Limpieza de archivos

A pedido del equipo, el 11 de diciembre de 2026 se eliminaron de la versión actual del repositorio los archivos que ya no corresponden a la entrega final. Siguen disponibles en el historial de git.

| Archivo eliminado | Motivo |
|---|---|
| `docs/presentacion/SaludConex — Presentación EP6.pptx` | Reemplazada por la presentación EFT |
| `docs/informe/Informe_SaludConex-short.pdf` | Informe de EP5; su contenido se retoma en el informe ejecutivo EFT |
| `docs/informe/informe tecnico extra/INFORME TÉCNICO DE IMPLEMENTACIÓN.docx.pdf` | Versión extendida del informe EP5 |
| `docs/caso/` (enunciado y README) | Material de la asignatura que no corresponde publicar en un repositorio público |

Se agregó `docs/presentacion/SaludConex_Presentacion_EFT.pdf` y se actualizaron las referencias en el README, `docs/README.md` y los documentos de gestión y defensa.

## 7. Ajustes al dashboard

El 11 de diciembre de 2026 se corrigieron detalles de presentación del dashboard en Looker Studio. Los datos y las cifras no cambiaron.

| Página | Cambio |
|---|---|
| Resumen General | Título "Umbral de clasificación" en el mismo formato que los demás; en la torta, riesgo alto en rojo y no alto en gris |
| Análisis de Reservas de Riesgo | El indicador 0,48 pasó a llamarse "Puntaje promedio (todas las reservas)", porque es el promedio de las 9.443 reservas y no solo de las de riesgo alto |
| Evaluación del Modelo | La página tenía el nombre "Página sin título" en el menú; la matriz de confusión mostraba nombres técnicos de columnas; el gráfico por grupo de edad mezclaba Recall con cantidad de reservas en dos ejes y ahora muestra solo el Recall |

Se reemplazaron las tres capturas de `dashboard/capturas/` y el PDF de `dashboard/evidencia/` por la versión nueva.
