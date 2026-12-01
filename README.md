# Pipeline ETL y Monitoreo de Riesgo Cambiario (API BCRP + SQL)

Flujo automatizado en **Python** y **SQL** que extrae series macrofinancieras diarias desde la API oficial del Banco Central de Reserva del Perú (BCRP), limpia y transforma los datos, los almacena en una base de datos relacional (`SQLite`) y ejecuta consultas analíticas para detectar alertas tempranas de volatilidad.

![Monitoreo de Riesgo Cambiario y Oro](monitoreo_tc_oro.png)

## Arquitectura del Proyecto (ETL)

1. **Extracción (`requests`):** Conexión automatizada a la API pública del BCRP (`PD04640PD` - Tipo de Cambio Venta SBS y `PD04704XD` - Cotización Internacional del Oro en Londres) con validación de códigos de estado HTTP y lectura dinámica de metadatos.
2. **Transformación (`pandas` / `numpy`):**
   - Estandarización de fechas y manejo de días sin operación (`n.d.`) sin distorsión de retornos (`fill_method=None`).
   - Cálculo de variaciones porcentuales diarias, media móvil de 20 días hábiles, volatilidad móvil ($\sigma_{20d}$) y **Z-score** para detección de anomalías estadísticas.
3. **Carga y Analítica (`sqlite3` + SQL):**
   - Almacenamiento estructurado en base de datos relacional (`mercado_peru.db`).
   - Consultas SQL mediante agregaciones mensuales (`GROUP BY`) y clasificación condicional (`CASE WHEN`) para identificar eventos de volatilidad moderada ($\vert{}Z\vert{} > 1.5$) y alta ($\vert{}Z\vert{} \ge 2.0$).

## Ejemplo de Consulta Analítica (SQL)

```sql
SELECT 
    fecha,
    ROUND(tc_venta, 3) AS tc_venta,
    ROUND(tc_var_pct, 2) AS var_diaria_pct,
    ROUND(tc_zscore, 2) AS z_score,
    CASE 
        WHEN ABS(tc_zscore) >= 2.0 THEN 'ALTA VOLATILIDAD'
        ELSE 'MODERADA'
    END AS nivel_alerta
FROM indicadores_diarios
WHERE ABS(tc_zscore) > 1.5
ORDER BY fecha DESC
LIMIT 10;
```

## Estructura del Repositorio

- `pipeline_bcrp.py`: Script completo del flujo ETL y generación de reportes.
- `analisis_exploratorio.ipynb`: Notebook interactivo con inspección de datos, tablas SQL y visualizaciones.
- `monitoreo_tc_oro.png`: Panel visual de monitoreo cambiario y cotización del oro (2025–2026).

## Tecnologías Utilizadas

`Python` · `Pandas` · `SQL (SQLite)` · `Requests (REST API)` · `Matplotlib`
