# NovaRetail+ — Análisis correlacional del comportamiento de clientes (2024)

Análisis exploratorio de correlación sobre 15,000 registros de clientes de NovaRetail+, una plataforma de e-commerce en Latinoamérica. El objetivo es identificar **qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado**, sin caer en interpretaciones causales.

## Pregunta de negocio

> ¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?

Métrica foco: `ingreso_anual` (valor que cada cliente genera para la empresa en 2024).

## Dataset

Archivo: `novaretail_comportamiento_clientes_2024.csv` — 15,000 filas, 12 columnas.

| Columna | Tipo | Descripción |
|---|---|---|
| `id_cliente` | string | Identificador único |
| `edad` | numérica | Edad del cliente |
| `nivel_ingreso` | numérica | Ingreso anual estimado del cliente |
| `visitas_mes` | numérica | Visitas a la app/web en el mes |
| `compras_mes` | numérica | Compras realizadas en el mes |
| `gasto_publicidad_dirigida` | numérica | Gasto en anuncios asignado al usuario |
| `satisfaccion` | numérica (1–5) | Calificación de satisfacción |
| `miembro_premium` | binaria (0/1) | Suscripción premium |
| `abandono` | binaria (0/1) | Si el cliente abandonó la plataforma |
| `tipo_dispositivo` | categórica | móvil / escritorio / tablet |
| `region` | categórica | norte / sur / oeste / este |
| `ingreso_anual` | numérica | **Ingreso anual generado por el cliente (variable foco)** |

## Herramientas

- Python 3 · pandas · numpy
- scipy.stats (`pearsonr`, `spearmanr`, `pointbiserialr`, `chi2_contingency`)
- matplotlib · seaborn
- Jupyter Notebook / Google Colab

## Metodología

1. **Carga y exploración**: estructura, tipos, nulos, duplicados de `id_cliente` y valores fuera de rango.
2. **Preparación y supuestos**: tratamiento de sentinels (`-999`), imputación por mediana en numéricas, normalización de texto en categóricas.
3. **Visualización inicial**: heatmap de correlación (Pearson y Spearman) y scatterplots con línea de tendencia.
4. **Coeficientes según tipo de variable**:
   - **Pearson** y **Spearman** para numéricas vs. `ingreso_anual`.
   - **Punto-biserial** para `miembro_premium` y `abandono` vs. numéricas.
   - **V de Cramér** con `chi2_contingency` para pares categóricos y categóricas vs. binarias.
5. **Chequeo de correlaciones engañosas**: recorte del 1% superior de `ingreso_anual`, revisión de colinealidad y comparación Pearson vs. Spearman.
6. **Interpretación y reporte ejecutivo** dentro del notebook.

## Hallazgos principales

| Hallazgo | Evidencia | Magnitud |
|---|---|---|
| `compras_mes` es el factor más asociado al ingreso | Pearson y Spearman coinciden en signo y ranking | Moderada (~0.4–0.6) |
| `gasto_publicidad_dirigida` se asocia al ingreso, con señal frágil | Pearson > Spearman → outliers inflan el lineal | Débil-moderada (~0.3–0.4) |
| `visitas_mes` acompaña al ingreso pero se satura | Spearman > Pearson; colinealidad con `compras_mes` | Débil |
| `miembro_premium` suma y `abandono` resta | Punto-biserial positivo / negativo | Baja (~0.15–0.30 / ~-0.10 a -0.20) |
| Edad, nivel de ingreso, satisfacción, dispositivo y región no explican el ingreso | \|r\| < 0.1; V de Cramér < 0.1 | Despreciable |

**Mensaje central:** el ingreso se asocia sobre todo con la **intensidad de compra** y, en segundo lugar, con la **exposición a publicidad dirigida**. Ninguna relación es fuerte, por lo que las conclusiones son de asociación, no de causa.

## Limitaciones

- Correlación ≠ causalidad: no se puede afirmar que comprar más o invertir más en publicidad *genere* ingreso.
- Datos de un solo año (2024), sin serie temporal ni cohortes de antigüedad.
- `ingreso_anual` es asimétrica: Pearson puede estar dominado por pocos clientes de ingreso muy alto.
- Colinealidad entre `visitas_mes` y `compras_mes`: no son drivers independientes.
- Posible sesgo de selección en `gasto_publicidad_dirigida` (la publicidad ya se dirige a clientes con mayor propensión).
- Imputación por mediana y tratamiento de sentinels introducen distorsión pequeña pero no nula.
- `satisfaccion` concentrada en 4–5: baja variabilidad limita cualquier correlación.
- Análisis bivariado: no controla por terceras variables ausentes en el dataset.

## Próximos pasos

- **Segmentación adicional**: cuartiles de `compras_mes` y cruce `miembro_premium` × nivel de actividad.
- **Modelado multivariado**: regresión múltiple con revisión de VIF y contraste con un modelo de árboles.
- **Validación causal**: A/B test de asignación aleatoria de publicidad dirigida.
- **Perspectiva temporal**: incorporar años anteriores y medir retención a 6 y 12 meses.

## Cómo ejecutar

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook NovaRetail_correlacion.ipynb
```

En Google Colab, sube el CSV a la sesión o móntalo en `/datasets/` y ajusta la ruta en la celda de carga:

```python
df = pd.read_csv("/datasets/novaretail_comportamiento_clientes_2024.csv")
```

## Estructura del repositorio

```
.
├── README.md
├── NovaRetail_correlacion.ipynb
├── novaretail_comportamiento_clientes_2024.csv
└── img/
    ├── heatmap_pearson_spearman.png
    ├── scatterplots_drivers.png
    └── boxplots_grupos.png
```

## Autor

Sara Baquero — análisis de datos · [GitHub](https://github.com/sarabaquero22-prog)
