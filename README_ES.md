# Proyecto 5: Descubrir temas en texto — PLN básico con aprendizaje no supervisado

**BIA – Data Analytics and Artificial Intelligence Project** | Willis College
**Autora:** Meryulis Zambrano | Diciembre 2026

*English version: [README.md](README.md)*

## Pregunta

¿Puede el **clustering con K-Means** descubrir grupos de documentos sobre temas similares, **sin que se le diga el tema de ningún documento**?

## Dataset

**20 Newsgroups** (cargado con `fetch_20newsgroups()` de Scikit-learn): 18.846 mensajes de discusión de 20 grupos de noticias en línea sobre computadoras, deportes, ciencia, religión, política y más. Se eliminaron los encabezados de correo, las firmas y las respuestas citadas. Después de la limpieza se usaron **16.633 documentos**.

## Métodos

| Paso | Qué se hizo |
|---|---|
| 1. Explorar | Número de documentos y categorías, mensajes de ejemplo, longitud de los documentos |
| 2. Preprocesar | Minúsculas, eliminar puntuación y números, tokenización, eliminar stopwords y palabras cortas |
| 3. Representar | Ejemplo de Bag of Words vs. TF-IDF; `TfidfVectorizer` → matriz de 16.633 × 5.000 |
| 4. Agrupar | K-Means con K = 5 (las etiquetas nunca se le dan al modelo) |
| 5. Interpretar | 10 palabras principales por cluster, documentos de ejemplo, comparación con los grupos reales |
| 6. Visualizar | Gráfico de dispersión con PCA + vista de un cluster a la vez |
| 7. Extensión | Silhouette score e inercia para K = 2–10; asignación de 5 documentos nuevos con `predict()` |

## Resultados principales

| Cluster | Documentos | Palabras comunes | Tema |
|---|---|---|---|
| 0 | 10.208 (61%) | just, don, people, like, think | Discusión general (mixto) |
| 1 | 1.834 | windows, file, program, dos | Software de computadoras / Windows |
| 2 | 861 | god, jesus, bible, christ | Religión / cristianismo |
| 3 | 1.212 | game, team, hockey, players | Deportes (hockey y béisbol) |
| 4 | 2.518 | drive, card, scsi, monitor, sale | Hardware de computadoras y artículos en venta |

- **Religión** y **deportes** fueron los clusters más puros (96% de sus documentos de grupos relacionados) y los más separados en el gráfico de PCA.
- El **61%** de los documentos cayó en un cluster general con vocabulario cotidiano.
- Silhouette score ≈ **0,006** (cerca de 0 para todos los K de 2 a 10), y PCA conservó solo el **1,0%** de la varianza: los documentos de texto se superponen mucho.
- **3 de 5** documentos nuevos se asignaron al cluster esperado; los textos sobre el espacio y las leyes de armas fueron al cluster general, porque con K = 5 no hay un cluster de espacio ni de política.

## Lección principal

TF-IDF y K-Means pueden encontrar temas reales en texto sin etiquetas, pero los grupos siguen las **palabras compartidas, no el significado** (un mensaje sobre un auto con *windows* traseras terminó en el cluster de software), así que todavía se necesita una persona para interpretarlos.

## Archivos

| Archivo | Descripción |
|---|---|
| `Project5_MeryulisZambrano.ipynb` | Notebook en inglés (código, gráficos y respuestas) |
| `Proyecto5_MeryulisZambrano_ES.ipynb` | Notebook en español |
| `Project5_Report_MeryulisZambrano.pdf` | Informe en inglés |
| `Proyecto5_Informe_MeryulisZambrano_ES.pdf` | Informe en español |

## Cómo ejecutarlo

Abre el notebook en Google Colab o Jupyter y selecciona **Run all** (Ejecutar todo). Scikit-learn descarga el dataset automáticamente (no se necesitan archivos).
Librerías: `numpy`, `pandas`, `matplotlib`, `scikit-learn` (versión 1.4 o posterior, para PCA con datos dispersos).

---
*Se utilizaron herramientas de IA (Claude) para apoyar el desarrollo del código, la revisión del código, las visualizaciones y la redacción del informe.*
