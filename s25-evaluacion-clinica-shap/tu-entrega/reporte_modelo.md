# Reporte del modelo: mortalidad a 90 días con LightGBM (Lab 25)

Autor: Alejandro Eliu Cedillo Rivero. Datos sintéticos, sin información identificable.

## 1. Uso previsto
- **Caso de uso:** tamizaje. Identificar, al egreso, a pacientes con alto riesgo de muerte a 90 días para ofrecerles una intervención.
- **Usuarios:** equipo clínico hospitalario.
- **No es para:** negar atención ni  decidir altas.

## 2. Datos
- **Fuente:** [COMPLETAR: base Synthea → OMOP del curso].
- **Población:** [COMPLETAR: criterios de la cohorte del lab 24].
- **Desenlace:** muerte a 90 días.
- **Predictores:** 34 variables (demografía, diagnósticos, medicamentos, laboratorios y uso de servicios), más 10 indicadoras de dato faltante.
- **Partición temporal (TRIPOD+AI tipo 2b):** corte en 2023-01-27. Entrenamiento: 4,296 pacientes, 306 muertes (7.12 %). Prueba: 1,076 pacientes, 63 muertes (5.86 %).

## 3. Modelo
- Pipeline `SimpleImputer` (con indicadores de faltante) → `LGBMClassifier`, entrenado en el lab 24 (`modelo_final_lgbm.joblib`).
- **Umbral fijado a priori:** 0.061, el percentil 20 de las predicciones fuera de pliegue (validación cruzada estratificada de 5 pliegues, semilla 42) en los pacientes de entrenamiento que murieron, para lograr ~80 % de sensibilidad. No se ajustó con los datos de prueba.

## 4. Desempeño en prueba temporal (IC 95 % bootstrap, 1,000 réplicas)
| Métrica | Valor |
|---|---|
| AUROC | 0.881 (0.840–0.918) |
| AUPRC | 0.305 (0.213–0.416); referencia = prevalencia 0.059 |
| Brier | 0.047 (0.038–0.058); referencia 0.055 |
| Pendiente de calibración | 1.62 (Platt 1.19; isotónica 1.27) |
| Intercepto de calibración | 0.089 |

**En el umbral 0.061:** VP 53, FP 146, FN 10, VN 867. Sensibilidad 0.841, especificidad 0.856, VPP 0.266, VPN 0.989.

**VPP/VPN según la prevalencia:** la mitad 0.150/0.994, la observada 0.266/0.989, el doble 0.436/0.976.

## 5. Utilidad clínica
- **Beneficio neto en el umbral:** 0.041, mayor que intervenir a todos o a nadie entre umbrales de ~0.03 y ~0.35.
- **Carga:** 18.5 marcados por cada 100 egresos.
- **NNE:** 3.8 evaluados por cada muerte detectada.
- **Tabla de umbrales:** con 0.05 se marcan 21.7/100 (sensibilidad 0.857); con 0.10 se marcan 15.1/100, pero se pierden 15 muertes. El umbral 0.061 equilibra la carga y la sensibilidad para una intervención barata.

## 6. Equidad (subgrupos, umbral 0.061)
| Grupo | n | Muertes | AUROC | Sensibilidad | VPP | Marcados/100 |
|---|---|---|---|---|---|---|
| Mujeres | 523 | 38 | 0.868 | 0.816 | 0.330 | 18.0 |
| Hombres | 553 | 25 | 0.900 | 0.880 | 0.210 | 19.0 |
| 65–74 | 473 | 11 | 0.795 | 0.455 | 0.161 | 6.6 |
| 75–84 | 433 | 37 | 0.879 | 0.946 | 0.289 | 27.9 |
| ≥85 | 142 | 14 | 0.819 | 0.857 | 0.279 | 30.3 |

- El riesgo medio predicho es igual en mujeres y hombres (0.054), pero la mortalidad observada es mayor en mujeres (7.3 % frente a 4.5 %). El modelo subestima el riesgo de las mujeres.
- En el grupo de 65–74 años, el modelo detecta menos de la mitad de las muertes (sensibilidad 0.455). Se comporta casi como una regla de edad y deja sin seguimiento a los más jóvenes que sí mueren.
- Los subgrupos pequeños (≥85, 65–74 con 11 muertes) tienen estimaciones imprecisas.

## 7. Explicabilidad
SHAP (TreeExplainer), con valor basal de −3.044 log-odds. Las variables principales son `ic_dx`, `n_ingredientes_30`, `albumina_n`, `n_ambulatorias_365` y `estancia_indice_dias`. No hay señal de fuga por `obs_previa_dias`. El escalón en ~7 medicamentos probablemente es un artefacto de Synthea. Varias variables importantes miden uso de servicios, no estado de salud. SHAP explica el modelo, no causas clínicas.

## 8. Limitaciones
- Los datos son sintéticos (Synthea) y los patrones pueden no existir en pacientes reales.
- La validación es temporal pero interna (mismo origen de datos). 
- Hay deriva de calibración (pendiente 1.62). Habría que recalibrar antes de usar los riesgos como probabilidades.
- Hay brechas de equidad por sexo y edad. No se pudieron evaluar raza/etnia ni nivel socioeconómico.
- Solo hay 63 eventos en prueba, así que los IC son amplios.

## 9. Checklist TRIPOD+AI
| Ítem | Estado | Dónde |
|---|---|---|
| Título y resumen: desarrollo/validación, desenlace, población | Cumplido | Secciones 1–2 |
| Fuente de datos, fechas y partición | Cumplido | Sección 2 |
| Participantes y criterios de elegibilidad | Cumplido | Sección 2 |
| Desenlace: definición y horizonte | Cumplido | Sección 2 |
| Predictores y manejo de faltantes | Cumplido | Secciones 2–3 |
| Tamaño de muestra y número de eventos | Cumplido | Sección 2 |
| Modelo, hiperparámetros y umbral | Cumplido | Sección 3 y lab 24 |
| Discriminación, calibración e IC | Cumplido | Sección 4 |
| Utilidad clínica | Cumplido | Sección 5 |
| Equidad y subgrupos | Cumplido (parcial: sin raza/etnia) | Sección 6 |
| Explicabilidad | Cumplido | Sección 7 |
| Limitaciones y uso previsto | Cumplido | Secciones 1 y 8 |
| Validación externa | Pendiente: requiere datos reales de otro origen | Sección 8 |
| Participación de pacientes y público | No aplica (ejercicio con datos sintéticos) | — |
| Código y reproducibilidad | Cumplido | `evaluacion.ipynb`, semilla 42 |
| Datos abiertos y privacidad | Cumplido | Datos sintéticos; sin `person_id` en figuras ni documentos |
