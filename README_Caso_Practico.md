# Predicción de Agotamiento de Stock en Retail

## Descripción del proyecto

Este proyecto tiene como objetivo desarrollar una solución basada en Machine Learning que permita predecir el agotamiento de stock de productos en una empresa de retail.

La problemática surge debido a quiebres de stock recurrentes, los cuales generan pérdidas económicas y afectan la satisfacción del cliente. Actualmente, la empresa utiliza reglas manuales que no consideran la complejidad del comportamiento de la demanda.

La solución propuesta busca anticipar estos escenarios mediante el análisis de datos históricos y la generación de predicciones confiables.

---

## Objetivo

Desarrollar un modelo predictivo capaz de estimar la probabilidad de que un producto se quede sin stock en un período determinado.

---

## Alcance del proyecto

### Incluye:

* Ingesta de datos
* Limpieza y procesamiento de datos
* Construcción de dataset analítico
* Entrenamiento de modelo de Machine Learning
* Evaluación de resultados
* Visualización de datos (dashboard o reportes)

### No incluye:

* Integración con sistemas reales de inventario
* Automatización de decisiones logísticas

---

## Datos utilizados

El dataset contiene información histórica relevante para el análisis:

* Ventas diarias por producto
* Niveles de inventario
* Fechas de reposición
* Promociones activas
* Variables temporales (día, semana, mes)

---

## Tecnologías utilizadas

* Python 3
* Pandas
* Scikit-learn
* PostgreSQL
* Docker
* Git / GitHub

---

## Arquitectura del sistema

El sistema sigue un pipeline de procesamiento de datos estructurado en etapas:

| Etapa             | Descripción                                         |
| ----------------- | --------------------------------------------------- |
| 1. Ingesta        | Lectura de datos desde archivos CSV                 |
| 2. Limpieza       | Eliminación de datos nulos, duplicados y errores    |
| 3. Transformación | Creación de variables relevantes para el modelo     |
| 4. Validación     | Verificación de calidad y consistencia de los datos |
| 5. Almacenamiento | Carga en base de datos PostgreSQL                   |
| 6. Modelado       | Entrenamiento de modelo predictivo                  |
| 7. Evaluación     | Medición de desempeño del modelo                    |
| 8. Visualización  | Presentación de resultados en dashboards            |

---

## Modelo de Machine Learning

Se implementa un modelo de clasificación binaria que predice si un producto se agotará o no.

### Variable objetivo:

* `SeAgotara` (Sí / No)

### Posibles algoritmos:

* Regresión logística
* Árboles de decisión
* Random Forest

### Métricas de evaluación:

* Accuracy
* Recall
* Precision

---

## Estructura del repositorio

```
retail-stock-prediccion/
├── README.md
├── data/
│   └── dataset.csv
├── scripts/
│   ├── ingesta.py
│   ├── limpieza.py
│   ├── transformacion.py
│   └── entrenamiento.py
├── docs/
│   └── diseno_tecnico.pdf
├── dashboards/
│   └── resultados.png
└── docker-compose.yml
```

---

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

```
git clone https://github.com/usuario/retail-stock-prediccion.git
```

2. Acceder al directorio:

```
cd retail-stock-prediccion
```

3. Ejecutar los scripts en orden:

```
python scripts/ingesta.py
python scripts/limpieza.py
python scripts/transformacion.py
python scripts/entrenamiento.py
```

4. Revisar resultados en consola o dashboard

---

## Desafíos del proyecto

* Datos incompletos o inconsistentes
* Alta variabilidad en la demanda
* Selección de variables relevantes
* Definición del tipo de problema (clasificación)
* Interpretación de resultados del modelo

---

## Impacto esperado

La implementación de este sistema permitirá:

* Reducir quiebres de stock
* Mejorar la planificación de inventario
* Aumentar las ventas
* Mejorar la satisfacción del cliente
* Tomar decisiones basadas en datos

---

## Equipo

* Integrante 1 – Procesamiento de datos
* Integrante 2 – Modelado
* Integrante 3 – Visualización y documentación
