<div align="center">

# Student Academic Performance — Tableau Dashboard

[![Tableau Public](https://img.shields.io/badge/Tableau_Public-View_Profile-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/juan.sandoval2731/)
[![EDA](https://img.shields.io/badge/Analytics-EDA_%26_Data_Storytelling-2563EB)](#principales-insights)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)

**Análisis visual interactivo en Tableau Public sobre desempeño académico estudiantil (~10.000 registros), factores determinantes y brechas de equidad educativa.**

**Autor:** Juan Sebastián Sandoval ([@Sebas0317](https://github.com/Sebas0317)) · Bogotá, Colombia · [LinkedIn](https://www.linkedin.com/in/juan-sebastian-sandoval-686264292) · [Tableau Public](https://public.tableau.com/app/profile/juan.sandoval2731/)

</div>

---

## 🖼️ Vista Previa de los Dashboards

### Dashboard 1 — Visión General
![Dashboard 1 — Visión General](screenshots/dashboard-page-1.png)

### Dashboard 2 — Factores Clave (Asistencia y Hábitos de Estudio)
![Dashboard 2 — Factores Clave](screenshots/dashboard-page-2.png)

### Dashboard 3 — Brechas y Contexto Socioeducativo
![Dashboard 3 — Brechas y Contexto](screenshots/dashboard-page-3.png)

> También puedes descargar la historia completa en formato PDF en [`screenshots/Story 1.pdf`](screenshots/Story%201.pdf).

---

## 📖 Descripción del Proyecto

Este proyecto combina **análisis exploratorio de datos (EDA)** y **data storytelling** en Tableau Public para evaluar el rendimiento académico de estudiantes y comprender cómo interactúan las variables individuales (asistencia, hábitos de estudio) con factores contextuales (acceso a internet, nivel educativo parental y tipo de institución).

---

## 📊 Dataset

**Fuente:** [Kaggle — Student Performance Dataset](https://www.kaggle.com/datasets/kundanbedmutha/student-performance-dataset) (~10.000 registros a nivel estudiante)

| Dimensión | Variables Principales |
| :--- | :--- |
| **Identificación & Demografía** | `student_id`, `age`, `gender`, `school_type` |
| **Contexto Familiar** | `parent_education`, `internet_access` |
| **Hábitos Académicos** | `study_hours`, `study_method`, `extra_activities` |
| **Logística & Asistencia** | `travel_time`, `attendance_percentage` |
| **Resultados Académicos** | `math_score`, `science_score`, `english_score`, `overall_score`, `final_grade` |

---

## ❓ Preguntas de Análisis

1. ¿Cuál es el nivel general de desempeño académico de los estudiantes?
2. ¿Qué factores se asocian con mejores resultados académicos?
3. ¿Qué tan relevante es la asistencia frente a otros hábitos de estudio?
4. ¿Existen brechas de desempeño según el contexto educativo y social?
5. ¿Cómo influyen el acceso a internet y la educación parental en los resultados finales?

---

## 💡 Principales Insights

- **Asistencia como predictor más consistente:** Los estudiantes con alta asistencia obtienen puntajes promedio superiores en todas las materias; su relación con el rendimiento es más estable que las horas de estudio aisladas.
- **Efecto multiplicador del acceso a internet:** El acceso a internet se asocia tanto con mayor asistencia como con mejores promedios; la combinación de *sin internet + baja asistencia* concentra el mayor riesgo académico.
- **Educación parental y mitigación:** Un mayor nivel educativo familiar se relaciona con mejores calificaciones, pero mantener alta asistencia mitiga parcialmente las brechas de origen.
- **Equidad y contexto:** Las brechas de desempeño responden a la acumulación de desventajas contextuales más que a una sola variable aislada.

---

## 🎯 Conclusiones y Recomendaciones

1. **Priorizar programas de retención y asistencia escolar**, al ser la palanca más consistente sobre el desempeño.
2. **Ampliar conectividad y acceso a recursos digitales** en poblaciones vulnerables.
3. **Focalizar intervenciones tempranas** en estudiantes que combinan baja asistencia y falta de conectividad.
4. *Nota metodológica:* el análisis identifica asociaciones observacionales y no implica causalidad directa.

---

## 📂 Estructura del Repositorio

```text
student-academic-performance-tableau/
├── data/                # Dataset procesado
├── screenshots/         # Capturas PNG de los 3 dashboards + Story 1.pdf
├── tableau/             # Libro de trabajo Tableau
├── LICENSE
└── README.md
```

---

## 📄 Licencia

Distribuido bajo la [Licencia MIT](LICENSE).
