# Evidencias por indicador y preparación de la defensa individual

Documento de apoyo para la EFT de SCY1102. La primera parte dice qué evidencia del repositorio respalda cada indicador de la pauta y qué evidencia falta. La segunda explica las decisiones técnicas y reúne preguntas probables con respuestas basadas en el proyecto.

Todas las cifras salen de los notebooks y CSV del repositorio. El detalle de alcance, requerimientos, costos, riesgos y ética está en `docs/gestion/Gestion_del_Proyecto_EFT.md`.

---

## 1. Evidencias por indicador de la pauta

| Indicador (peso) | Evidencia en el repositorio | Qué demuestra | Evidencia que falta |
|---|---|---|---|
| Sesgos e impactos éticos (10 %) | `docs/gestion/Gestion_del_Proyecto_EFT.md`, sección 6; `notebooks/SaludConex_Mejoras_EFT.ipynb`, secciones 3 y 5; `notebooks/SaludConex.ipynb`, sección 4.6 y consideraciones éticas finales; informe ejecutivo, sección 2.4 | Auditoría de equidad por previsión, comuna, edad, centro y especialidad; modelo sin variables indirectas; regla de no negar atención | Validación con usuarios reales; explicación del puntaje dentro del dashboard |
| Evaluación financiera (10 %) | `docs/gestion/Gestion_del_Proyecto_EFT.md`, sección 4; informe ejecutivo, sección 2.3 | Costo por etapas de una sola solución, supuestos explícitos, punto de equilibrio y sensibilidad | Cotizaciones formales; registro de horas del equipo; el informe EP1 no está en el repositorio |
| Clasificación y mitigación de riesgos (10 %) | `docs/gestion/Gestion_del_Proyecto_EFT.md`, sección 5; informe ejecutivo, sección 2.5; lista de desviaciones D1 a D6 en Trello | 18 riesgos con escala, criticidad, mitigación, responsable e indicador; seis desviaciones con causa y acción | Seguimiento de indicadores en operación real (no hubo piloto) |
| Requerimientos del cliente (15 %) | `docs/gestion/Gestion_del_Proyecto_EFT.md`, sección 3; informe ejecutivo, sección 3.1; enunciado del caso (entregado en la asignatura, no publicado en el repositorio) | 18 requerimientos con MoSCoW, origen, criterio de aceptación y evidencia | Validación con un cliente real (el caso es ficticio); el informe EP3 no está en el repositorio |
| Alcance y metodología (15 %) | `docs/gestion/Gestion_del_Proyecto_EFT.md`, secciones 1 y 2; informe ejecutivo, secciones 3.2 y 3.3; `docs/seguimiento/SaludConex_Carta_Gantt.xlsx`; estructura por partes de `notebooks/SaludConex.ipynb` | Objetivos, entregables con estado, exclusiones, supuestos, CRISP-DM fase por fase con evidencia | Piloto y capacitación (fase de despliegue incompleta) |
| Defensa técnica del plan (20 %) | `notebooks/SaludConex.ipynb`; `notebooks/SaludConex_Mejoras_EFT.ipynb`; `outputs/`; README; sección 2 de este documento | Pipeline reproducible, partición temporal, selección de modelo y umbral, comparación con Gradient Boosting y regla simple | Resultados con datos reales |
| Defensa integral y evidencias (20 %) | Repositorio GitHub; tablero Trello; carta Gantt; `dashboard/` (capturas, PDF y enlace a Looker Studio); informe ejecutivo; `docs/presentacion/SaludConex_Presentacion_EFT.pptx`; `docs/seguimiento/Registro_de_Cambios_EFT.md` | Trazabilidad entre plan, ejecución, resultados y documentación | Exportación del tablero Trello |

### Trazabilidad de los resultados

| Cifra | De dónde sale | Dónde se usa |
|---|---|---|
| 9.443 reservas de prueba | Partición temporal en `SaludConex.ipynb`, Parte 2 | CSV, dashboard, informe, presentación |
| Umbral 0,453325 | Máximo F1 en validación, `SaludConex.ipynb`, sección 4.4 | Columna `Umbral_Utilizado` del CSV de predicciones |
| Recall 70,0 %, Precision 22,9 %, AUC-ROC 0,630 | `SaludConex.ipynb`, sección 4.5; reproducido en `SaludConex_Mejoras_EFT.ipynb`, sección 1 | README, dashboard página 3, informe |
| 5.241 alertas | Reservas con puntaje mayor o igual al umbral | README, CSV, dashboard (5.241 de riesgo alto, 55,5 %) |
| 5.659 alertas | Reservas con al menos una inasistencia previa (regla simple) | Comparación con la regla, `SaludConex_Mejoras_EFT.ipynb`, sección 2 |
| Puntajes idénticos | Diferencia máxima de 5,6 × 10⁻¹⁷ entre la re-ejecución y el CSV publicado | `SaludConex_Mejoras_EFT.ipynb`, sección 1 |

---

## 2. Decisiones técnicas y su justificación

**Separación de datos.** Las reservas se ordenan por fecha de atención. El 80 % más antiguo es entrenamiento (37.569) y el 20 % más reciente es prueba (9.443), con corte el 6 de abril de 2026. Dentro del entrenamiento se separa otra vez por fecha para validación (30.012 y 7.557, corte el 22 de octubre de 2025). Así el modelo siempre se evalúa en fechas que no vio, como pasaría en la realidad.

**Cómo se evita la fuga de información.** El resultado de la reserva nunca entra como variable. Los transformadores (imputación, escalado y one-hot) se ajustan solo con entrenamiento. Los historiales (asistencias, cancelaciones e inasistencias previas) cuentan solo eventos anteriores a la reserva. Se excluyen los identificadores y el profesional. La confirmación del recordatorio sí se usa, con un supuesto explícito: el puntaje se calcula después del recordatorio de 24 horas, cuando ese dato ya se conoce.

**Por qué Regresión Logística.** En validación tuvo el mejor Recall frente a Random Forest y al baseline. En la EFT probamos Gradient Boosting con validación cruzada temporal de 4 cortes: AUC-ROC promedio 0,619 contra 0,617 de la Regresión Logística, una diferencia menor que la variación entre cortes. En prueba quedó así:

| Modelo | Recall | Precision | AUC-ROC | Alertas |
|---|---:|---:|---:|---:|
| Regresión Logística (umbral 0,453) | 70,0 % | 22,9 % | 0,630 | 5.241 |
| Gradient Boosting (umbral 0,486) | 60,9 % | 24,5 % | 0,629 | 4.252 |

Con el mismo poder de discriminación, preferimos el modelo que se puede explicar: cada variable tiene un coeficiente y se puede mostrar por qué una reserva quedó arriba.

**Por qué se prioriza Recall.** Un falso negativo es una hora perdida que nadie intentó recuperar. Un falso positivo es un recordatorio de más a alguien que iba a venir. Mientras la acción preventiva sea barata, conviene perder pocas inasistencias aunque se contacte a gente de más.

**Qué representa el umbral.** El modelo entrega un puntaje entre 0 y 1. El umbral es el punto desde el cual una reserva se marca como riesgo alto. Con 0,50 el Recall en validación era 54,4 %; con 0,453, elegido por maximizar F1 en validación, sube a 71,1 % y en prueba queda en 70,0 %. El umbral no se ajustó mirando el conjunto de prueba.

**Qué significa una Precision de 22,9 %.** De cada 100 reservas alertadas, unas 23 terminan en inasistencia y 77 no. Parece poco, pero la tasa base es 18 %: elegir reservas al azar daría unas 18 de cada 100. En el 20 % de mayor puntaje la Precision sube a 29,7 %. Por eso proponemos contactar primero ese 20 % y no todas las alertas.

**Consecuencias de los falsos positivos.** 4.042 de las 5.241 alertas son pacientes que sí iban a asistir. Para ellos el costo es un mensaje o una llamada extra. Para SaludConex el costo es tiempo del personal, y con 55,5 % de las reservas en riesgo alto supera lo que se puede atender (riesgo R09). Si alguien usara el puntaje para algo restrictivo, el daño recaería sobre esas 4.042 personas.

**Regla simple.** Alertar a todo paciente con al menos una inasistencia previa genera 5.659 alertas. Con ese mismo número de alertas, el modelo detecta 73,5 % de las inasistencias y la regla 71,6 %; Precision 22,2 % contra 21,6 %; AUC-ROC 0,630 contra 0,598. **La mejora es moderada.** La mayor parte de la señal está en el historial de inasistencias, y el modelo agrega algo encima. Con datos reales esta comparación hay que repetirla; si la ventaja desaparece, la regla simple sería más barata de mantener.

**Por qué 5.241 y 5.659 no se contradicen.** Son dos cortes del mismo modelo. 5.241 es lo que alerta el modelo con su umbral de 0,453 y es la cifra oficial (README, CSV y dashboard). 5.659 es lo que alerta la regla simple. Para comparar con el mismo volumen de trabajo se toman las 5.659 reservas de mayor puntaje, que equivale a un umbral de 0,442.

**Limitaciones de los datos sintéticos.** Los datos no tienen los problemas reales (centros con registros incompletos, errores de digitación, cambios de comportamiento en el tiempo) y las relaciones entre variables las definió quien generó el dataset. Las métricas muestran que el método funciona de punta a punta, no que el modelo vaya a rendir igual con pacientes reales. El paso siguiente obligatorio es reentrenar y validar con datos de SaludConex.

**Por qué se necesita supervisión humana.** El modelo se equivoca en 77 de cada 100 alertas y no ve lo que el personal sí sabe (un paciente que avisó por otro canal, una urgencia). Además, el caso prohíbe decisiones automáticas sobre la atención. El puntaje ordena la lista; la persona decide.

---

## 3. Preguntas probables y respuestas

### Ética y sesgos

**¿El modelo discrimina a los pacientes de Fonasa?**
No encontramos diferencias relevantes: Recall de 69,9 % en Fonasa y 69,1 % en Isapre, y falsas alarmas de 51,5 % y 54,1 %. Igual recomendamos quitar previsión, porque es un indicador indirecto del nivel socioeconómico y el modelo rinde casi igual sin ella.

**¿Por qué recomiendan quitar comuna y previsión si el dashboard todavía las usa?**
El dashboard y los CSV son los de EP5 y no los reemplazamos, para no alterar resultados ya presentados. La versión sin esas variables reduce el rango de alertas por comuna de 50,9–63,5 % a 52,0–57,1 % con el mismo AUC-ROC (0,630) y Recall de 68,2 %. Es la versión que proponemos para implementar.

**¿Encontraron algún grupo perjudicado?**
Los adultos mayores: se alerta al 60,1 % de sus reservas y tienen 57,4 % de falsas alarmas, aunque faltan algo menos que los jóvenes. Probamos el modelo sin edad y rinde igual (AUC-ROC 0,632) con alertas parejas entre edades, así que es una candidata para el piloto. No cambiamos el modelo publicado porque la diferencia es mínima y se midió en prueba. Pediatría tiene el Recall más bajo (55 %).

**¿Qué impide que alguien use el puntaje para negarle la hora a un paciente?**
El diseño: el dashboard solo dice "Priorizar revisión" y no tiene acciones sobre la reserva. Además, la regla de uso, la capacitación y el registro de acciones para auditar (RF04). Es una restricción del caso.

### Evaluación financiera

**¿Cuánto cuesta y de dónde sale la cifra?**
CLP 11.000.000 para las 18 semanas, el 50 % del presupuesto. Es la estimación de EP1 con precios referenciales públicos, no una cotización. Casi todo es trabajo profesional (8,8 millones); no hay licencias nuevas.

**¿Cuánto cuesta mantenerlo?**
Lo estimamos en esta etapa a partir de las cifras de EP1: entre CLP 770.000 y 818.000 al mes (Azure, mensajería y 16 horas de mantenimiento del modelo). No incluye el tiempo del personal para contactar pacientes, que depende de la acción elegida.

**¿Cuánto van a ahorrar?**
No lo sabemos, y no lo afirmamos. El prototipo no midió ninguna reducción. Lo que podemos decir es que, si una hora médica vale CLP 20.000, la implementación se paga con 550 horas recuperadas, alrededor del 10 % de las inasistencias de un mes. Para saber si se recuperan hay que hacer un piloto con grupo de comparación.

**¿Evaluaron otras opciones?**
Sí, en EP1 evaluamos una versión con servicios cloud comerciales: costaba CLP 17,8 millones y dejaba licencias recurrentes. La descartamos y desarrollamos solo la elegida.

### Riesgos

**¿Cuál es el riesgo más alto?**
Que los resultados no se repitan con datos reales (R18, criticidad 9). Se mitiga reentrenando y validando con datos de SaludConex antes del piloto, y no presentando las métricas como resultados reales.

**¿Qué pasa si el sistema falla un día?**
Se sigue enviando el recordatorio estándar de 24 horas a todos, como hoy. El modelo solo agrega contactos; no reemplaza nada (R16).

**¿Cómo saben si el modelo se degrada?**
Monitoreo mensual de Recall y Precision con los resultados reales de las citas, y reentrenamiento trimestral o cuando el Recall baje de 60 % (R17).

### Requerimientos y alcance

**¿Validaron los requerimientos con el cliente?**
No. SaludConex es un caso ficticio. Los requerimientos salen del enunciado y de nuestra planificación en EP3, y se validaron contra las restricciones del caso y en las presentaciones con la docente. Con un cliente real habría un acta de validación en el hito H1.

**¿Qué requerimientos no cumplieron?**
RF04 (registrar acciones) y RNF07 (proceso diario) quedan pendientes porque requieren piloto. RF03, RNF02 y RNF08 están parciales. RF05 (listas de espera) no se abordó porque era Could.

**¿Por qué el avance es 85,7 % y no 100 %?**
Porque E6 y E7 están parciales: hay dashboard y documentación, pero no piloto ni capacitación. Esas dos cosas necesitan usuarios reales de SaludConex.

### Metodología y control

**¿Por qué CRISP-DM y no TDSP?**
CRISP-DM no depende de una herramienta y permite volver atrás cuando la evaluación lo pide. TDSP está pensado para equipos que mantienen modelos en producción, con más roles de los que pide un prototipo de 18 semanas. La iteración se vio en la EFT: la evaluación por comuna nos devolvió a la preparación.

**¿Cómo controlaron el avance?**
Con Trello (tareas con responsable, estado y fechas, más una lista de desviaciones) y una carta Gantt de planificado contra ejecutado. En EP5 cada etapa se atrasó uno o dos días y se recuperó antes de la entrega.

### Técnicas

**¿Por qué no usaron un split aleatorio?**
Porque mezclaría citas futuras en el entrenamiento y el modelo vería información que en la realidad no tendría. Con el corte por fecha se simula predecir citas que todavía no ocurren.

**¿El puntaje es una probabilidad?**
No está calibrado. Sirve para ordenar: una reserva con 0,8 es más riesgosa que una con 0,5, pero 0,8 no significa 80 % de probabilidad.

**¿Por qué usan la confirmación del recordatorio si se conoce tan tarde?**
Aporta información: en prueba, las reservas no confirmadas terminan en inasistencia el 23,4 % de las veces y las confirmadas el 16,4 %. El supuesto es que el puntaje se calcula después del recordatorio de 24 horas. La variable que más aporta es el historial de inasistencias previas. El costo es que queda menos de un día para contactar. Si SaludConex quisiera actuar antes, habría que entrenar una versión sin esa variable.

**¿Qué harían distinto con datos reales?**
Reentrenar, repetir la comparación con la regla simple y la auditoría de equidad, revisar si el umbral sigue sirviendo y hacer un piloto en uno o dos centros con grupo de comparación para medir si las acciones reducen inasistencias.
