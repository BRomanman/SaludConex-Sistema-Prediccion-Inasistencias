# Dashboard de Looker Studio

El dashboard es un prototipo académico construido con datos sintéticos y documenta tres páginas:

1. **Resumen General**: 9.443 reservas de prueba, distribución por centro, especialidad, grupo etario, días de anticipación y nivel de riesgo.
2. **Análisis de Reservas de Riesgo**: 5.241 reservas clasificadas como riesgo alto (55,5 %), distribución por centro/especialidad y tabla priorizada por puntaje.
3. **Evaluación del Modelo**: Recall, Precision, F1-score, AUC-ROC, PR-AUC, Accuracy, matriz de confusión y análisis de Recall por centro y grupo etario.

## Evidencias

- `evidencia/SaludConex_Dashboard_LookerStudio.pdf`: exportación de las tres páginas.
- `capturas/`: imágenes individuales para visualización directa desde GitHub.

Enlace a Looker Studio: https://datastudio.google.com/reporting/ede2ed46-e9da-4252-95a9-da02b138c71c (puede requerir permiso de acceso).

Las capturas y el PDF de evidencia corresponden a la versión del 11 de diciembre de 2026, con los ajustes de presentación descritos en `docs/seguimiento/Registro_de_Cambios_EFT.md` (sección 7).

El dashboard usa los CSV del modelo publicado en EP5, que incluye comuna y tipo de previsión entre sus variables. La versión sin esas variables que recomienda la EFT (`notebooks/SaludConex_Mejoras_EFT.ipynb`) no está cargada en el dashboard.

Los datos cargados al dashboard son archivos CSV estáticos. Las actualizaciones requieren una nueva exportación y recarga/actualización de la fuente, no una sincronización automática en tiempo real.
