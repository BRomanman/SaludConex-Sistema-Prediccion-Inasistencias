# Gestión del proyecto SaludConex: alcance, requerimientos, costos, riesgos y ética

Documento de apoyo a la Evaluación Final Transversal (EFT) de SCY1102. Desarrolla en detalle lo que el informe ejecutivo (`docs/informe/Informe_Ejecutivo_SaludConex_EFT.pdf`) presenta en forma resumida. Las cifras son las mismas del informe; cuando este documento agrega algo nuevo, lo indica.

SaludConex es un caso académico ficticio y todos los datos del proyecto son sintéticos. Nada de lo que sigue describe una implementación en una institución real: hablamos de un prototipo validado experimentalmente y de una propuesta de implementación.

Contenido:

1. [Alcance y objetivos](#1-alcance-y-objetivos)
2. [Metodología CRISP-DM aplicada](#2-metodología-crisp-dm-aplicada)
3. [Requerimientos del cliente](#3-requerimientos-del-cliente)
4. [Evaluación financiera](#4-evaluación-financiera)
5. [Matriz de riesgos](#5-matriz-de-riesgos)
6. [Sesgos e impactos éticos](#6-sesgos-e-impactos-éticos)

---

## 1. Alcance y objetivos

### Objetivo general

Desarrollar, en un máximo de 18 semanas y con un presupuesto de hasta CLP 22.000.000, una solución de ciencia de datos que estime el riesgo de inasistencia de cada reserva médica y lo muestre en un dashboard, para que el personal administrativo priorice acciones preventivas. La solución apoya la gestión y no decide por el personal.

### Objetivos específicos

| N.º | Objetivo | Cómo se verifica | Estado |
|---|---|---|---|
| OE1 | Diagnosticar la calidad y el comportamiento de los datos de reservas | EDA con nulos, duplicados, coherencia de fechas y tasas por segmento | Cumplido con datos sintéticos |
| OE2 | Construir un pipeline reproducible y sin fuga de información | Partición temporal, transformadores ajustados solo con entrenamiento, puntajes idénticos al re-ejecutar | Cumplido |
| OE3 | Entrenar y comparar modelos priorizando la detección de inasistencias | Comparación contra baseline, Random Forest, Gradient Boosting y regla simple | Cumplido |
| OE4 | Evaluar el desempeño por grupos para detectar sesgos | Recall, alertas y falsas alarmas por previsión, comuna, edad, centro y especialidad | Cumplido |
| OE5 | Entregar los resultados en un dashboard de apoyo a la gestión | Dashboard de tres páginas alimentado por los CSV del notebook | Cumplido como prototipo |
| OE6 | Validar la solución con usuarios en un piloto y capacitar al personal | Piloto en uno o dos centros con datos reales | Pendiente (desviación D6) |

### Alcance funcional

Incluye el procesamiento de reservas, el cálculo de un puntaje de riesgo por reserva, la clasificación en riesgo alto o no alto con un umbral, la exportación de alertas a CSV y la consulta de resultados en un dashboard con filtros por centro, especialidad y comuna. La acción que se toma con cada alerta (llamar, pedir confirmación, reforzar el recordatorio) la decide el personal.

### Alcance técnico

Python en Google Colab (pandas, NumPy, Matplotlib, Seaborn y scikit-learn), dos archivos CSV como interfaz entre el modelo y el dashboard, Looker Studio para la visualización, GitHub para el código y las evidencias, y Trello para el control del proyecto. En una implementación institucional el dashboard pasaría al Power BI que SaludConex ya tiene y los datos vendrían de su base SQL.

### Entregables

| N.º | Entregable | Fase CRISP-DM | Estado | Evidencia |
|---|---|---|---|---|
| E1 | Requerimientos y alcance | Comprensión del negocio | Completo | Informe EP3; sección 3 de este documento |
| E2 | Diagnóstico de calidad de datos | Comprensión de los datos | Completo | `notebooks/SaludConex.ipynb`, Parte 1 |
| E3 | Dataset analítico y pipeline | Preparación | Completo | `notebooks/SaludConex.ipynb`, Parte 2 |
| E4 | Modelo y script de scoring | Modelado | Completo | `notebooks/SaludConex.ipynb`, Partes 3 y 5; `outputs/predicciones/` |
| E5 | Evaluación con desempeño por grupos | Evaluación | Completo | `notebooks/SaludConex.ipynb`, Parte 4; `notebooks/SaludConex_Mejoras_EFT.ipynb` |
| E6 | Dashboard validado en piloto | Despliegue | Parcial: dashboard listo, sin piloto | `dashboard/` |
| E7 | Documentación, capacitación y evidencias | Despliegue | Parcial: documentación lista, sin capacitación | `docs/`, README |

Avance ponderado (completo = 1, parcial = 0,5): (5 × 1 + 2 × 0,5) / 7 = 85,7 %.

### Exclusiones

- Cancelar, negar o bloquear horas de forma automática (restricción del caso).
- Usar fichas clínicas o diagnósticos (restricción del caso).
- Reemplazar el criterio del personal administrativo.
- Soporte y mantenimiento después de la semana 18, y licencias recurrentes.
- Integración en tiempo real con el sistema de reservas.

### Limitaciones

- Los 50.000 registros son sintéticos (desviación D1). Las métricas muestran que el método funciona, no cómo se comportarían los pacientes reales.
- El modelo tiene una capacidad de discriminación moderada (AUC-ROC 0,630) y una Precision de 22,9 %.
- El puntaje no está calibrado como probabilidad: sirve para ordenar reservas.
- No hubo piloto con usuarios, así que no se midió si las alertas reducen inasistencias.
- El dashboard usa CSV estáticos y se comparte por enlace.

### Supuestos (EP3)

| Supuesto | Qué pasó |
|---|---|
| TI entrega los datos históricos en las dos primeras semanas | No se cumplió; se usó un dataset sintético (D1) |
| La infraestructura existente queda disponible | No se probó; el prototipo usó herramientas gratuitas en la nube |
| Los usuarios participan en un piloto | No se cumplió dentro del curso (D6) |
| Las predicciones se usan solo como apoyo | Se respetó en el diseño: el dashboard solo dice "Priorizar revisión" |

### Restricciones (del caso)

Presupuesto máximo CLP 22.000.000, plazo máximo de 18 semanas, sin datos clínicos salvo justificación estricta, sin negar ni cancelar atenciones de forma automática, uso de la clasificación solo como apoyo, trazabilidad de las variables y protección de la privacidad de los pacientes.

### Prototipo académico versus implementación institucional

| Aspecto | Prototipo académico (lo que hicimos) | Implementación institucional (propuesta) |
|---|---|---|
| Datos | 50.000 reservas sintéticas en CSV | Tres años de reservas reales desde la base SQL |
| Procesamiento | Notebook en Google Colab | Proceso diario por lotes en la infraestructura de SaludConex o Azure |
| Modelo | Regresión Logística entrenada una vez | Reentrenamiento con datos reales, monitoreo mensual y reentrenamiento periódico |
| Visualización | Looker Studio con CSV estáticos | Power BI existente con perfiles de acceso |
| Validación | Métricas en un conjunto de prueba temporal | Piloto en uno o dos centros con grupo de comparación |
| Acceso | Enlace compartido | Usuarios autorizados por TI |

---

## 2. Metodología CRISP-DM aplicada

Elegimos CRISP-DM porque el proyecto depende tanto de entender el problema operativo como de construir el modelo, y porque permite volver a una fase anterior cuando la evaluación lo pide. Eso pasó en la EFT: la evaluación por comuna (fase 5) nos llevó de vuelta a la preparación (fase 3) para probar el modelo sin comuna ni previsión.

| Fase | Qué se hizo realmente | Entregable | Estado | Evidencia |
|---|---|---|---|---|
| 1. Comprensión del negocio | Necesidad del cliente, restricciones, requerimientos con MoSCoW, Recall como métrica prioritaria | E1 | Realizada | Informe EP3; sección 3 |
| 2. Comprensión de los datos | EDA de 50.000 reservas: nulos, duplicados, distribución del resultado, inasistencia por especialidad, centro, edad y anticipación | E2 | Realizada con datos sintéticos | `SaludConex.ipynb`, Parte 1 |
| 3. Preparación de los datos | Exclusión de 2.988 canceladas, 14 predictoras, variables de mes y día, partición temporal 80/20, pipeline de imputación, escalado y one-hot | E3 | Realizada | `SaludConex.ipynb`, Parte 2; versión sin comuna ni previsión en `SaludConex_Mejoras_EFT.ipynb` |
| 4. Modelado | Baseline, Regresión Logística y Random Forest; en la EFT, Gradient Boosting y validación cruzada temporal de 4 cortes | E4 | Realizada | `SaludConex.ipynb`, Parte 3; `SaludConex_Mejoras_EFT.ipynb`, sección 4 |
| 5. Evaluación | Métricas en prueba, umbral 0,453, análisis de errores, segmentos, regla simple y equidad | E5 | Realizada | `SaludConex.ipynb`, Parte 4; `SaludConex_Mejoras_EFT.ipynb`, secciones 2, 3 y 5 |
| 6. Despliegue | Exportación de CSV y dashboard en Looker Studio | E6, E7 | Parcial: sin piloto, sin capacitación, sin proceso automático | `outputs/`, `dashboard/` |

La fase 6 está incompleta: hay un dashboard funcionando con datos sintéticos, pero no un despliegue en operación.

---

## 3. Requerimientos del cliente

Los requerimientos salen del enunciado del Caso 2 de la asignatura (no se publica en el repositorio) y de la planificación de EP3. **Ninguno fue validado con un cliente real**, porque SaludConex es ficticio. La validación posible fue contra las restricciones del enunciado y en las presentaciones con la docente. Con un cliente real correspondería un acta de validación en el hito H1.

La columna Origen indica de dónde viene cada uno: "Caso" si lo pide o restringe el enunciado, "EP3" si lo definió el equipo al planificar.

Criterio MoSCoW: Must si su ausencia impide cumplir el objetivo o viola una restricción del caso; Should si convierte el puntaje en gestión diaria; Could si depende de procesos de SaludConex fuera del proyecto; Won't si está excluido en esta etapa.

Este documento amplía la Tabla 4 del informe ejecutivo con RF06 a RF08 y RNF06 a RNF08, y separa W02.

### Requerimientos funcionales

| ID | Requerimiento | Prioridad | Origen | Justificación | Criterio de aceptación | Evidencia o validación pendiente |
|---|---|---|---|---|---|---|
| RF01 | Estimar la probabilidad de inasistencia de cada reserva | Must | Caso | Es la necesidad que plantea la Gerencia de Operaciones | Cada reserva evaluada recibe un puntaje entre 0 y 1 | Cumplido: 9.443 puntajes en `outputs/predicciones/` |
| RF02 | Identificar y priorizar las reservas de mayor riesgo | Should | Caso | El caso pide usar la predicción para priorizar acciones preventivas | Las reservas se ordenan por puntaje y se clasifican en riesgo alto o no alto | Cumplido: tabla ordenada en la página 2 del dashboard |
| RF03 | Visualizar el puntaje y la confirmación del recordatorio | Should | EP3 | El personal necesita saber si el paciente ya confirmó antes de llamar | El dashboard muestra ambos datos por reserva | Parcial: la confirmación está en el CSV pero no en la tabla del dashboard |
| RF04 | Registrar las acciones preventivas realizadas | Should | EP3 | Sin registro no se puede medir si las acciones funcionan | Cada reserva priorizada muestra la acción tomada | Pendiente: requiere piloto |
| RF05 | Apoyar la gestión de listas de espera | Could | Caso | El caso la menciona como acción posible | El puntaje queda disponible como insumo para reasignar horas | No abordado |
| RF06 | Procesar las reservas: carga, limpieza, exclusión de canceladas y variables derivadas | Must | EP3 | Sin este paso no hay predicción confiable | El pipeline procesa las 50.000 reservas, excluye 2.988 canceladas y deja 47.012 | Cumplido: `SaludConex.ipynb`, Partes 1 y 2 |
| RF07 | Generar y exportar alertas preventivas | Should | Caso | Las alertas son el insumo de las acciones preventivas | Un CSV con nivel de riesgo y la indicación "Priorizar revision" para cada reserva sobre el umbral | Cumplido: 5.241 alertas en `SaludConex_Predicciones_Looker.csv` |
| RF08 | Consultar información para apoyar decisiones | Should | EP3 | La jefatura necesita ver dónde se concentra el riesgo | Filtros por centro, especialidad y comuna; métricas del modelo visibles | Cumplido en el dashboard; falta validar con usuarios |

### Requerimientos no funcionales

| ID | Requerimiento | Tipo | Prioridad | Origen | Justificación | Criterio de aceptación | Evidencia o validación pendiente |
|---|---|---|---|---|---|---|---|
| RNF01 | IDs anonimizados y sin datos clínicos | Privacidad | Must | Caso | Restricción explícita del caso y Ley 19.628 | Sin nombres, RUT ni diagnósticos en datos ni salidas | Cumplido: `data/raw/README.md` |
| RNF02 | Acceso restringido a usuarios autorizados | Seguridad | Must | EP3 | Los puntajes son información de pacientes | Perfiles de acceso aprobados por TI | Parcial: el prototipo se comparte por enlace y el repositorio es público |
| RNF03 | Trazabilidad de variables y resultados | Trazabilidad | Must | Caso | Restricción explícita del caso | Diccionario de datos, código versionado y CSV con el umbral usado | Cumplido: `data/raw/README.md`, GitHub, columna `Umbral_Utilizado` |
| RNF04 | Resultados comprensibles para administrativos | Usabilidad | Should | EP3 | Si el personal no entiende el puntaje, no lo usa | Niveles alto y no alto con una acción sugerida | Cumplido en el diseño; falta validar con usuarios |
| RNF05 | Pipeline reproducible | Mantenibilidad | Should | EP3 | Permite reentrenar y auditar | Re-ejecutar entrega los mismos puntajes | Cumplido: diferencia máxima de 5,6 × 10⁻¹⁷ con el CSV publicado |
| RNF06 | Puntuar las reservas del día en un proceso por lotes breve | Rendimiento | Should | EP3 | El modelo usa la confirmación del recordatorio de 24 horas, así que puntúa después de ese recordatorio y queda poco tiempo para contactar | Puntuar el volumen de un día en menos de 5 minutos | Cumplido en el prototipo: 9.443 reservas en 0,02 segundos (`SaludConex_Mejoras_EFT.ipynb`, sección 6) |
| RNF07 | Puntajes disponibles el día anterior a la cita, después de registrar la confirmación del recordatorio | Disponibilidad | Should | Caso | El caso describe recordatorios 24 horas antes de cada cita, y el contacto preventivo debe ocurrir antes de la hora | Proceso diario con registro de ejecución; si falla, se mantiene el recordatorio estándar | Pendiente: el prototipo usa CSV estáticos |
| RNF08 | Soportar el volumen de SaludConex (unas 32.000 atenciones al mes) | Escalabilidad | Should | Caso | Volumen informado en el caso | Procesar un mes de reservas sin cambios en el código | Parcial: el pipeline procesó 50.000 registros; no se probó sobre la base SQL |
| W01 | Cancelar, negar o bloquear horas; usar datos clínicos | Restricción | Won't | Caso | Prohibido por el caso | No existe ninguna función que actúe sobre la reserva | Respetado |
| W02 | Soporte posterior a la semana 18 y licencias recurrentes | Alcance | Won't | EP3 | Fuera del presupuesto y plazo del proyecto | Sin contratos de soporte ni licencias nuevas | Respetado |

---

## 4. Evaluación financiera

### Qué tipo de cifra es cada una

| Tipo | Qué significa | Dónde aparece |
|---|---|---|
| Costo efectivo | Gasto que realmente ocurrió en el prototipo | Etapa 1 |
| Estimación EP1 | Cálculo del equipo en EP1 con precios referenciales públicos de Azure, Power BI y mensajería a la fecha de ese informe. **No son cotizaciones formales** | Etapa 2 |
| Supuesto EFT | Valor derivado en esta etapa a partir de las cifras de EP1, con el cálculo a la vista | Etapa 3 y costo-beneficio |

No tenemos cotizaciones formales de proveedores. Para una decisión de inversión real habría que pedirlas (ver "Información necesaria" al final de esta sección).

### Una sola solución, tres momentos

La docente pidió desarrollar una sola solución. Las tres etapas que siguen no son alternativas entre las que elegir: son los costos de la misma solución (infraestructura existente de SaludConex más herramientas open source) en tres momentos. En EP1 también se evaluó una versión con servicios cloud comerciales que costaba CLP 17.800.000 (81 % del presupuesto) y dejaba licencias recurrentes; se descartó y no se desarrolla aquí.

### Etapa 1: prototipo académico (costo efectivo)

| Componente | Herramienta | Costo |
|---|---|---|
| Procesamiento y almacenamiento | Google Colab, gratuito | CLP 0 |
| Visualización | Looker Studio, gratuito | CLP 0 |
| Repositorio y control de versiones | GitHub, gratuito | CLP 0 |
| Gestión del proyecto | Trello, plan gratuito | CLP 0 |
| Licencias | Python y scikit-learn, open source | CLP 0 |
| Horas del equipo | Tres estudiantes | No valorizadas: el equipo no registró horas por tarea |

El prototipo confirmó que el flujo completo (datos, modelo, CSV y dashboard) funciona sin comprar licencias. Si se quisiera valorizar el trabajo del equipo, la referencia sería la tarifa de EP1 (CLP 15.000 a 18.000 por hora), pero no podemos dar un total sin inventar las horas.

### Etapa 2: implementación institucional, 18 semanas (estimación EP1)

| Componente | Costo (CLP) | Qué incluye | Tipo de cifra |
|---|---:|---|---|
| Horas profesionales y desarrollo | 8.800.000 | Científico de datos y jefe de proyecto part-time, a CLP 15.000 a 18.000 por hora | Estimación EP1 |
| Infraestructura, almacenamiento y procesamiento | 900.000 | Capacidad adicional sobre los servicios Azure ya contratados | Estimación EP1 |
| Licencias y servicios | 0 | Python, scikit-learn y el Power BI que SaludConex ya tiene | Estimación EP1 |
| Servicios automáticos | 1.300.000 | Recordatorios y mensajería a pacientes | Estimación EP1 |
| Capacitación | Incluida en horas profesionales | El plan EP3 la incluye en el entregable E7; EP1 no la separa | Estimación EP1 |
| **Total EP1** | **11.000.000** | **50 % del presupuesto máximo** | |
| Contingencia sugerida (10 %) | 1.100.000 | Reserva de la matriz de riesgos (R07); no estaba en EP1 | Supuesto EFT |
| **Total con contingencia** | **12.100.000** | **55 % del presupuesto máximo** | |

### Etapa 3: operación y mantenimiento mensual (supuesto EFT)

EP1 no estimó la operación posterior a la semana 18. Para tener un orden de magnitud, la derivamos de las propias cifras de EP1. Las 18 semanas equivalen a 4,15 meses.

| Componente | Costo mensual (CLP) | Cálculo |
|---|---:|---|
| Infraestructura Azure | 220.000 | 900.000 de EP1 / 4,15 meses, redondeado. Es un techo: el entrenamiento consume más que el cálculo diario de puntajes |
| Mensajería a pacientes | 310.000 | 1.300.000 de EP1 / 4,15 meses, redondeado |
| Mantenimiento del modelo | 240.000 a 288.000 | 16 horas al mes de científico de datos (monitoreo mensual y reentrenamiento trimestral) a la tarifa de EP1 |
| Licencias | 0 | Power BI ya licenciado |
| **Total mensual** | **770.000 a 818.000** | |
| **Total anual** | **9.240.000 a 9.816.000** | |

Esta tabla deja fuera un costo que puede ser el más grande: el tiempo del personal administrativo para contactar a los pacientes alertados. Depende de la acción elegida (un SMS automático cuesta casi nada en tiempo; una llamada de 3 minutos a cada alerta no) y del costo hora administrativo, que el caso no informa.

### Costo-beneficio

La situación actual sale del caso: 32.000 atenciones mensuales con 17 % de inasistencia, es decir, unas 5.440 horas perdidas al mes. El caso no informa el valor de una hora médica, así que usamos un supuesto que Finanzas tendría que validar y mostramos cómo cambia el resultado si el valor es otro.

| Valor supuesto de una hora médica | Horas a recuperar para pagar la implementación (CLP 11.000.000) | Horas al mes para pagar la operación (CLP 770.000 a 818.000) |
|---:|---:|---:|
| CLP 10.000 | 1.100 (20 % de las inasistencias de un mes) | 77 a 82 |
| CLP 20.000 (supuesto del informe) | 550 (10 %) | 38 a 41 |
| CLP 30.000 | 367 (7 %) | 26 a 27 |

Con el supuesto central, la implementación se paga si se recuperan 550 horas, alrededor del 10 % de las inasistencias de un solo mes, y la operación requiere recuperar unas 40 horas al mes.

Lo que esta tabla **no** dice: que esas horas se vayan a recuperar. El prototipo no midió ninguna reducción de inasistencias, porque no hubo piloto y los datos son sintéticos. Una hora se recupera solo si la acción preventiva hace que el paciente asista o si la hora liberada se reasigna. Lo que sí muestra el prototipo es que el umbral de rentabilidad es bajo en relación con la pérdida actual, y que por eso vale la pena hacer un piloto que lo mida.

### Información necesaria para una evaluación definitiva

- Valor real de una hora médica por especialidad y tipo de previsión.
- Tasa real de inasistencia por centro y especialidad.
- Efecto de las acciones preventivas, medido en un piloto con grupo de comparación.
- Costo por contacto (SMS o llamada) y tiempo del personal por alerta.
- Tarifas de Azure del contrato vigente y cotizaciones formales de mensajería.
- Costo hora real del equipo que implementaría la solución.
- Capacidad de reasignar las horas liberadas a pacientes en lista de espera.

---

## 5. Matriz de riesgos

Amplía la Tabla 3 del informe ejecutivo: mantiene sus once riesgos (R01 a R11), agrega siete (R12 a R18) y suma responsable e indicador de seguimiento.

### Escala

| Valor | Probabilidad | Impacto |
|---|---|---|
| 1, Baja | Poco probable durante el proyecto o el primer año de uso | Molestia menor, sin efecto en pacientes ni en costos |
| 2, Media | Puede ocurrir | Afecta el cronograma, el costo o la calidad de las alertas, pero se corrige |
| 3, Alta | Es probable o ya ocurrió | Afecta derechos de pacientes, el cumplimiento legal o la viabilidad del proyecto |

Criticidad = probabilidad × impacto. De 1 a 2 es baja, de 3 a 4 es media y de 6 a 9 es alta. Es la misma regla del informe: alta cuando el impacto es alto y la probabilidad media o alta, o cuando la probabilidad es alta y el impacto medio.

Responsables: BAS (Bastián Román, jefe de proyecto), IGN (Ignacio Gómez, modelo y datos), VIC (Vicente Contreras, dashboard). Para la etapa institucional se indican roles de SaludConex: TI, encargado de protección de datos y Jefatura de Operaciones.

| ID | Categoría | Riesgo | P | I | Criticidad | Mitigación | Responsable | Indicador de seguimiento | Estado |
|---|---|---|:-:|:-:|---|---|---|---|---|
| R01 | Técnico | No contar con datos reales a tiempo | 2 | 3 | 6, alta | Pedir accesos en la semana 1; dataset sintético como respaldo | BAS | Fecha de entrega de datos frente al hito H2 | Ocurrió (D1); se usó el respaldo |
| R02 | Calidad de datos | Registros incompletos por migración de sistemas | 3 | 2 | 6, alta | Diagnóstico de faltantes por centro; imputación documentada en el pipeline | IGN | % de nulos por centro y variable en cada carga | Pipeline listo; sin probar con datos reales |
| R03 | Sesgo algorítmico | Desempeño distinto entre centros, edades y especialidades | 2 | 2 | 4, media | Evaluar por segmento en cada reentrenamiento | IGN | Diferencia de Recall entre segmentos; alerta si supera 15 puntos | Recall de 63 % a 78 % por centro y 55 % en pediatría |
| R04 | Técnico | Capacidad moderada del modelo | 2 | 2 | 4, media | Usar el puntaje para ordenar; reentrenar con datos reales | IGN | AUC-ROC y Recall en datos reales del piloto | AUC-ROC 0,630 |
| R05 | Legal | Tratamiento de datos fuera de la Ley 19.628 y la futura Ley 21.719 | 2 | 3 | 6, alta | Anonimización, minimización y registro del tratamiento | Encargado de protección de datos | Revisión legal antes del piloto; registro de tratamiento actualizado | Aplicado en el diseño; Ley 21.719 rige desde el 15-10-2027 |
| R06 | Legal | Especialidad como indicio de un dato de salud | 2 | 3 | 6, alta | Excluir o agrupar especialidades sensibles | BAS | Lista de especialidades revisada en cada carga | Sin especialidades sensibles en los datos |
| R07 | Financiero | Sobrecosto por extensión del plazo | 2 | 2 | 4, media | Hitos de control y contingencia del 10 % | BAS | Costo acumulado frente al plan en cada hito | Prototipo a tiempo y sin licencias |
| R08 | Financiero | Baja adopción del personal reduce el retorno | 2 | 2 | 4, media | Piloto en uno o dos centros y capacitación | Jefatura de Operaciones | % de alertas con acción registrada | Pendiente (D6) |
| R09 | Operativo | Más alertas de las que el personal puede atender | 3 | 2 | 6, alta | Contactar solo el 20 % de mayor puntaje según la capacidad diaria | Jefatura de Operaciones | Alertas por día frente a contactos posibles por día | 55,5 % de reservas en riesgo alto con el umbral actual |
| R10 | Ético | Sesgo contra comunas vulnerables o beneficiarios de Fonasa | 2 | 3 | 6, alta | Auditoría de equidad; usar la versión sin comuna ni previsión | IGN | Rango de reservas alertadas por comuna y Recall por previsión | Auditado: rango de 50,9 % a 63,5 %, que baja a 52,0 % a 57,1 % sin esas variables |
| R11 | Uso | Uso del puntaje para limitar o postergar la atención | 1 | 3 | 3, media | Decisión humana, advertencia en el dashboard, capacitación, sin botones de acción | Jefatura de Operaciones | Auditoría de acciones registradas; cero acciones restrictivas | Controlado en el diseño |
| R12 | Modelo | Falsos positivos: contactos innecesarios a pacientes que sí iban a asistir | 3 | 2 | 6, alta | Acción de bajo costo (recordatorio o confirmación), priorizar por puntaje, mensaje neutro | Jefatura de Operaciones | Precision mensual; reclamos de pacientes por contactos | 77 % de las alertas actuales son falsos positivos |
| R13 | Modelo | Falsos negativos: inasistencias que el modelo no alerta | 3 | 2 | 6, alta | Mantener el recordatorio de 24 horas para todos; el modelo solo agrega contactos | IGN | Recall mensual; alerta si baja de 60 % | 30 % de las inasistencias no se alertan |
| R14 | Seguridad | Filtración de información personal desde CSV o dashboard | 2 | 3 | 6, alta | No sacar CSV con datos reales del entorno de SaludConex; repositorios privados; solo IDs anonimizados en las salidas | TI | Incidentes de seguridad; revisión de dónde se guardan las exportaciones | Sin riesgo hoy (datos sintéticos); aplica a la implementación |
| R15 | Seguridad | Acceso no autorizado al dashboard | 2 | 3 | 6, alta | Power BI con perfiles por rol e inicio de sesión institucional; revisión trimestral de permisos | TI | % de usuarios con permisos revisados; accesos fuera de rol | El prototipo se comparte por enlace (RNF02 parcial) |
| R16 | Operativo | Indisponibilidad del cálculo diario o del dashboard | 1 | 2 | 2, baja | Si falla, sigue el recordatorio estándar; registro de ejecución y aviso por correo | TI | % de días con puntajes generados a tiempo | No aplica al prototipo |
| R17 | Modelo | Degradación del rendimiento con el tiempo (cambios en los pacientes o en la agenda) | 2 | 2 | 4, media | Monitoreo mensual con resultados reales y reentrenamiento trimestral o si el Recall baja de 60 % | IGN | Recall y Precision mensuales; cambio en la distribución del puntaje | No medible sin datos reales |
| R18 | Datos | Dependencia de datos sintéticos: los resultados podrían no repetirse con datos reales | 3 | 3 | 9, alta | Reentrenar y validar con datos reales antes del piloto; no comunicar las métricas como resultado real | BAS | Métricas del piloto frente a las del prototipo | Vigente: es la principal limitación del proyecto |

---

## 6. Sesgos e impactos éticos

**Una predicción de inasistencia nunca puede usarse para negar, cancelar, postergar ni condicionar una atención médica.** El puntaje solo sirve para decidir a quién contactar primero con una acción preventiva. Esta regla es una restricción del caso y está en el diseño del dashboard, que dice "Priorizar revisión" y no tiene ningún botón que actúe sobre la reserva.

### Riesgos de discriminación algorítmica

En EP1 identificamos cuatro fuentes posibles de sesgo. Comuna y tipo de previsión pueden funcionar como indicadores indirectos del nivel socioeconómico, y el modelo podría convertir barreras estructurales (transporte, horarios de trabajo) en un riesgo individual. El historial de inasistencias puede crear un ciclo de refuerzo si a los pacientes marcados se les trata distinto. La calidad de los datos no es pareja entre centros. Y la especialidad podría revelar una condición de salud. Los grupos más expuestos son pacientes de comunas de menores ingresos, beneficiarios de Fonasa, adultos mayores con menos acceso a canales digitales y pacientes de especialidades sensibles.

Los riesgos vienen de dos lados. De los datos: sesgos históricos, centros con registros incompletos, variables indirectas. De las decisiones: cómo el personal usa el puntaje. Un modelo con métricas parejas igual puede producir decisiones injustas si el proceso de uso no tiene controles.

### Diferencias de rendimiento entre segmentos

Todos los resultados son del conjunto de prueba (9.443 reservas) con el modelo publicado y su umbral de 0,453. Fuente: `notebooks/SaludConex_Mejoras_EFT.ipynb`, secciones 3 y 5, y `notebooks/SaludConex.ipynb`, sección 4.6.

| Segmento | Reservas alertadas | Recall | Falsas alarmas | Lectura |
|---|---|---|---|---|
| Previsión (Fonasa, Isapre, Particular) | 54,9 % a 57,2 % | 69,1 % a 79,3 % | 51,5 % a 54,1 % | Sin diferencias relevantes entre Fonasa e Isapre; Particular tiene solo 348 reservas |
| Comuna (12 comunas) | 50,9 % a 63,5 % | Varía con las alertas | Varía con las alertas | La mayor diferencia: 12,6 puntos entre comunas |
| Edad (5 grupos) | 49,9 % (0 a 17 años) a 60,1 % (60 o más) | 65,2 % a 73,2 % | 46,2 % a 57,4 % | Los adultos mayores reciben más alertas y más falsas alarmas, aunque faltan algo menos |
| Centro médico (8) | 49,2 % (Puente Alto) a 64,8 % (Ñuñoa) | 63,1 % a 78,3 % | 46,2 % a 61,3 % | Sigue en parte la tasa real de cada centro (16,2 % a 20,8 %) |
| Especialidad (8) | 44,5 % (pediatría) a 60,6 % (traumatología) | 55,0 % (pediatría) a 78,0 % | 42,6 % a 56,7 % | Pediatría tiene el Recall más bajo y la menor tasa de inasistencia |

El análisis por edad, centro y especialidad con alertas y falsas alarmas es nuevo en la revisión final. Antes solo se había medido el Recall por edad y centro. También es nueva la prueba sin edad: la edad no aporta capacidad al modelo en estos datos y concentra alertas en los adultos mayores (`SaludConex_Mejoras_EFT.ipynb`, sección 5).

### Compromisos de cada decisión

No quitamos variables para que el modelo parezca más justo. Cada decisión tiene un costo y lo dejamos a la vista:

| Decisión | Qué se gana | Qué se pierde | Recomendación |
|---|---|---|---|
| Quitar comuna y tipo de previsión | El rango de alertas por comuna baja de 50,9–63,5 % a 52,0–57,1 % y se elimina el principal indicador indirecto socioeconómico | Recall de 70,0 % a 68,2 %; AUC-ROC igual (0,630) | Usar la versión sin esas variables en la implementación |
| Quitar edad (prueba nueva de la revisión final) | Las alertas por grupo de edad quedan entre 54,8 % y 57,7 % en vez de 49,9 % a 60,1 %; AUC-ROC 0,632 y Recall 70,8 % | Nada medible en estos datos; la diferencia es tan chica (0,002 de AUC-ROC) que no prueba una mejora | Candidata para el piloto, junto con quitar comuna y previsión (sin las tres: AUC-ROC 0,632, Recall 69,9 %). No reemplaza el modelo publicado |
| Mantener centro y especialidad | El modelo refleja diferencias operativas reales entre centros | Pediatría y Puente Alto quedan con menor Recall | Mantener y revisar esos segmentos en el piloto |

Importante para la defensa: **los CSV publicados y el dashboard usan el modelo con comuna y previsión**, el de EP5. La versión sin esas variables es la recomendación para implementar; no reemplazamos los resultados publicados.

### Falsas alertas y sus consecuencias

Con una Precision de 22,9 %, de cada 100 alertas unas 77 corresponden a pacientes que sí iban a asistir. Si la acción es un recordatorio adicional o una solicitud de confirmación, el costo para el paciente es una llamada o un mensaje de más. Si la acción fuera restrictiva, el daño sería grave y se concentraría en los grupos con más falsas alarmas (adultos mayores, ciertos centros). Por eso la acción debe ser siempre de bajo costo y neutra en el tono: "le recordamos su hora", nunca "usted suele faltar".

### Protección de datos personales

El dataset no tiene nombres, RUT ni datos clínicos, y los pacientes tienen IDs anonimizados. Rige la Ley 19.628, que trata los datos de salud como sensibles, y la Ley 20.584 protege la ficha clínica. La Ley 21.719 regula la elaboración de perfiles y, tras la Ley 21.855, rige desde el 15 de octubre de 2027. Un puntaje de riesgo por paciente es un perfilamiento, así que el diseño se ajusta desde ya: minimización de variables, trazabilidad y decisión humana.

### Transparencia de las predicciones

Elegimos Regresión Logística en parte porque se puede explicar: cada variable tiene un coeficiente y se puede mostrar qué factores subieron el puntaje de una reserva. En el prototipo no implementamos esa explicación en el dashboard; queda como mejora para el piloto. El paciente debería saber que SaludConex usa un sistema de priorización para los recordatorios.

### Supervisión humana y uso responsable

- El personal decide si contacta y cómo; el puntaje solo ordena la lista.
- El dashboard no tiene acciones sobre la reserva.
- La capacitación debe dejar claro qué significa un falso positivo y qué no se puede hacer con el puntaje.
- Cada acción debería registrarse (RF04) para auditar que no haya usos restrictivos.
- La auditoría de equidad debe repetirse con cada reentrenamiento.
