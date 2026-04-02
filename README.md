# 📱 Churn Prediction — Detección de Cancelaciones con XGBoost

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![XGBoost](https://img.shields.io/badge/XGBoost-1.7-orange)
![F1-Score](https://img.shields.io/badge/F1--Score-0.622-brightgreen)
![Recall](https://img.shields.io/badge/Recall-76.2%25-yellow)
![Status](https://img.shields.io/badge/Status-Completado-success)

> Predicción de cancelación de clientes en una empresa de telecomunicaciones.
> Proyecto de portafolio — Data Science con enfoque en impacto de negocio.

---

## 🎯 Objetivo

Predecir qué clientes cancelarán su suscripción antes de que lo hagan,
permitiendo al equipo de retención contactarlos a tiempo con ofertas personalizadas.

**Impacto estimado:** detectando el 76.2% de los clientes en riesgo y
reteniendo el 30% de ellos → **ingreso protegido de ~$66,300 por ciclo de evaluación.**

---

## 📊 Dataset

| Detalle | Valor |
|---------|-------|
| Fuente | [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| Clientes | 7,043 |
| Churn real | 26.5% |
| Variables originales | 21 |
| Variables tras Feature Engineering | 33 |

---

## 🔎 Hallazgos Clave del EDA

| Variable | Hallazgo |
|----------|----------|
| 📋 Contrato mensual | 42.7% de churn vs 2.8% en contratos de 2 años |
| 📅 Antigüedad | Clientes que cancelan llevan 18 meses vs 37.6 los que se quedan |
| 💰 Precio mensual | Los que cancelan pagan $74.44 vs $61.27 los que se quedan |
| 🌐 Fibra óptica | Mayor tasa de churn que DSL |

---

## ⚖️ Manejo del Desbalance con SMOTE

| | No Canceló | Canceló |
|--|------------|---------|
| Antes de SMOTE | 4,139 | 1,495 |
| Después de SMOTE | 4,139 | 4,139 |

---

## 🤖 Comparación de Modelos

| Modelo | Precision | Recall | F1-Score | Avg Precision |
|--------|-----------|--------|----------|---------------|
| Logistic Regression | 0.518 | 0.730 | 0.606 | 0.626 |
| Random Forest | 0.534 | 0.634 | 0.579 | 0.596 |
| **XGBoost** ⭐ | **0.526** | **0.762** | **0.622** | **0.646** |

---

## 🏆 Resultados Finales — XGBoost

| Métrica | Valor |
|---------|-------|
| Clientes en riesgo detectados | 285 de 374 (76.2%) |
| Clientes no detectados | 89 de 374 (23.8%) |
| Falsas alarmas | 257 clientes |
| F1-Score | 0.622 |
| Mejora sobre azar | 2.4x |

---

## 🔑 Variables más Importantes
```
Contract_Two year           0.336  ████████████████████████████████
Contract_One year           0.215  █████████████████████
InternetService_Fiber optic 0.102  ██████████
InternetService_No          0.085  ████████
OnlineSecurity_Yes          0.025  ██
```

---

## 💡 Conclusiones

1. **El tipo de contrato es el predictor más poderoso** — migrar clientes
   de mensual a anual reduciría drásticamente el churn.

2. **Los primeros meses son críticos** — clientes con menos de 12 meses
   tienen el mayor riesgo y deben recibir atención prioritaria.

3. **Los clientes de fibra óptica cancelan más** — posiblemente por
   expectativas altas vs precio elevado.

4. **XGBoost superó a Random Forest** porque detecta combinaciones
   sutiles de factores de riesgo mejor que el voto mayoritario.

---

## 🔮 Posibles Mejoras

- [ ] Optimizar el umbral de decisión (default=0.5) para maximizar Recall
- [ ] Agregar variables de comportamiento (llamadas al soporte, quejas)
- [ ] Implementar predicción mensual automatizada con Airflow
- [ ] Dashboard de riesgo por cliente con Streamlit

---

## 👨‍💻 Autor

**Ale Martinez** · [GitHub](https://github.com/Ale-Martinez-P)
Proyecto desarrollado como parte de un portafolio profesional de Data Science.
