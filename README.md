# Monitor FP&A: Estado de Resultados, Análisis PVM (INEGI) y Control de OPEX

Dashboard ejecutivo desarrollado en **Power BI Desktop** orientado a la gestión financiera corporativa (**FP&A**). El proyecto modela un horizonte multianual (**2024–2026**) integrando control presupuestal acumulado (**YTD**), proyecciones de cierre anual (**9+3**), descomposición **Precio–Volumen–Mezcla y Costo (PVM)**, deflación de resultados con el **INPC (INEGI)** y auditoría de gastos operativos (**OPEX**) por centro de costo y cuenta contable.

---

## Resumen Ejecutivo y Conciliación Financiera (2026 YTD)

Al cierre de septiembre de 2026 (9 meses reales + 3 meses de *forecast*), el tablero concilia de extremo a extremo una desviación de **-$13.27M MXN (-26.6%) en EBITDA** frente al presupuesto acumulado:

| Dimensión Analítica | Presupuesto YTD | Real YTD | Variación $ / pp | Variación % |
| :--- | :---: | :---: | :---: | :---: |
| **Ingresos Netos** | $229.73M | $219.42M | -$10.31M | -4.5% |
| **Utilidad Bruta** | $97.52M | $87.17M | **-$10.35M** | -10.6% |
| **Margen Bruto %** | 42.45% | 39.73% | -2.72 pp | — |
| **OPEX Total (incl. D&A)** | $51.67M | $54.59M | **+$2.92M** | +5.6% |
| **EBITDA** | $49.97M | $36.70M | **-$13.27M** | -26.6% |
| **Margen EBITDA %** | 21.75% | 16.72% | -5.03 pp | — |

**Lectura de causa raíz:**
1. **Compresión de Utilidad Bruta (`-$10.35M`):** Aunque los ingresos nominales crecieron `+3.71%` YoY, al descontar la inflación oficial del INEGI (`3.78%`), el crecimiento real fue de **`-0.06%`**; en contraste, el costo de ventas creció **`+4.03%` en términos reales** (`+7.96%` nominal). El incremento en precio neto (`+$5.95M`) no compensó el alza en costo unitario (`-$8.27M`) ni la caída en volumen (`-$6.26M`) y mezcla (`-$1.78M`).
2. **Desviación en OPEX (`+$2.92M`):** El gasto fijo permaneció bajo control (`+0.02%`), mientras que el **gasto variable (`+12.67%`)** concentró prácticamente todo el sobrecosto, impulsado por *Fletes y Reparto Nacional* (`+$1.43M`), *Promociones Punto de Venta* (`+$0.67M`) y *Almacenaje y Maniobras* (`+$0.50M`).
3. **Proyección de Cierre (`9+3`):** El EBITDA proyecta cerrar el ejercicio fiscal en **$51.75M MXN** frente a un presupuesto anual (**FY**) de **$69.20M MXN**.

---

## Arquitectura del Reporte

### 1. Resumen Ejecutivo y Estado de Resultados (`P&L` + Cierre `9+3`)
![Resumen P&L](imagenes/01_resumen_pl.png)
* **KPIs de portada:** Ventas Netas, Utilidad Bruta, EBITDA y Margen EBITDA acumulado Real.
* **Estado de Resultados dinámico:** Comparativo *Presupuesto YTD vs. Real YTD*, variaciones en pesos y puntos porcentuales (`pp`) con semáforo financiero invertido automáticamente para costos y gastos, además del comparativo *Cierre 9+3 vs. Presupuesto FY*.
* **Seguimiento mensual:** Comparativo de EBITDA Real vs. Presupuesto mes a mes para distinguir desviaciones estructurales de efectos estacionales.

### 2. Análisis PVM y Crecimiento Real (INEGI)
![Análisis PVM e Inflación](imagenes/02_pvm_inflacion.png)
* **Deflación real (Ecuación de Fisher):** Comparativo de crecimiento nominal frente a crecimiento real ajustado por el INPC anual (INEGI) para ventas netas y costo de ventas.
* **Puente PVM (Cascada):** Reconciliación desde la Utilidad Bruta Presupuestada (`$97.52M`) hasta la Real (`$87.17M`) aislando *Volumen*, *Mezcla*, *Precio Neto* y *Costo Unitario*.
* **Desglose por Línea de Negocio y Canal:** Matriz expandible (*Cuidado Personal*, *Alimentos Saludables*, *Cuidado del Hogar* × *Tradicional*, *Autoservicio*, *E-commerce*) que ubica a *Cuidado Personal* (`-$4.99M`) como foco principal por volumen y a *Alimentos Saludables* (`-$3.75M`) por costo unitario.

### 3. Control de OPEX y Cierre `9+3`
![Control de OPEX](imagenes/03_control_opex.png)
* **KPIs de control presupuestal:** Presupuesto YTD, Real YTD, Desviación en monto y porcentaje, y Cierre Estimado `9+3` (`$73.97M`). * **Desviación por cuenta contable:** Barras horizontales ordenadas con formato condicional rojo/verde para identificar de inmediato cuentas con sobrecosto frente a ahorros. * **Matriz jerárquica:** Desglose desplegable por *Centro de Costo → Cuenta Contable*, filtrable por **Tipo de Gasto** (*Fijo* / *Variable*) y **Rubro P&L**.  ---  ## Modelado de Datos (Esquema en Estrella)  ![Modelo de Datos](img/04_modelo_datos.png)  El modelo se diseñó bajo una arquitectura de **esquema en estrella** con tablas de hechos separadas por proceso de negocio, relaciones uno a muchos (`1:*`) y filtrado unidireccional para evitar ambigüedad y optimizar el motor VertiPaq:  \vert{} Tabla \vert{} Tipo \vert{} Granularidad / Rol en el Modelo \vert{} Relaciones Clave \vert{} \vert{} :--- \vert{} :--- \vert{} :--- \vert{} :--- \vert{} \vert{} **`Fact_Ventas_Costos`** \vert{} Hechos \vert{} Mes × Escenario (*Real, Presupuesto, Forecast*) × SKU × Canal/Región \vert{} `Fecha`, `SKU_ID`, `Canal_Region_ID` (`*:1`) \vert{} \vert{} **`Fact_OPEX`** \vert{} Hechos \vert{} Mes × Escenario × Cuenta Contable OPEX \vert{} `Fecha`, `Cuenta_OPEX_ID` (`*:1`) \vert{} \vert{} **`Fact_INPC_INEGI`** \vert{} Hechos \vert{} Mes × Índice de Precios al Consumidor (INPC) e inflación anual \vert{} `Fecha` (`*:1`) \vert{} \vert{} **`Dim_Calendario`** \vert{} Dimensión \vert{} Calendario maestro (`2024–2026`) con bandera `Es_Cierre_Real` para cortes YTD y `9+3` \vert{} Filtra a las 3 tablas de hechos (`1:*`) \vert{} \vert{} **`Dim_Productos`** \vert{} Dimensión \vert{} Catálogo de SKUs agrupados por `Linea_Negocio` \vert{} Filtra a `Fact_Ventas_Costos` (`1:*`) \vert{} \vert{} **`Dim_Canales_Regiones`** \vert{} Dimensión \vert{} Catálogo comercial por `Canal` y región \vert{} Filtra a `Fact_Ventas_Costos` (`1:*`) \vert{} \vert{} **`Dim_Centros_Costo`** \vert{} Dimensión \vert{} Jerarquía `Centro_Costo → Cuenta_Contable`, `Tipo_Gasto` (*Fijo/Variable*) y `Rubro_PL` \vert{} Filtra a `Fact_OPEX` (`1:*`) \vert{} \vert{} **`Dim_Estructura_PL`** \vert{} Auxiliar (desconectada) \vert{} Plantilla ordenada (`Orden_PL`) de las 13 líneas del Estado de Resultados \vert{} Evaluada vía `SWITCH()` en DAX \vert{} \vert{} **`Dim_Puente_PVM`** \vert{} Auxiliar (desconectada) \vert{} Secuencia ordenada de pasos para el gráfico de cascada PVM \vert{} Evaluada vía `SWITCH()` en DAX \vert{} \vert{} **`_Medidas`** \vert{} Contenedor DAX \vert{} Tabla dedicada con medidas organizadas en carpetas funcionales (`P&L`, `PVM`, `INEGI`, `OPEX`) \vert{} Sin relaciones \vert{}  ### Decisiones Técnicas de DAX * **Estado de Resultados unificado:** Medidas centrales con `SWITCH()` sobre `Dim_Estructura_PL` combinadas con **cadenas de formato dinámico** para mostrar moneda (`$#,##0`), porcentajes (`0.00%`) y puntos porcentuales (`pp`) dentro de la misma tabla.
* **Descomposición PVM dinámica:** Iteración a nivel `SKU × Canal` (`SUMX` / `KEEPFILTERS`) para que los efectos de *Volumen*, *Mezcla*, *Precio Neto* y *Costo Unitario* se recalculen y concilien al peso bajo cualquier combinación de filtros.
* **Deflación real (Ecuación de Fisher):** Cálculo de tasas reales descontando la inflación anual del INPC: `((1 + Crecimiento_Nominal) / (1 + Inflacion_INEGI)) - 1`.
* **Lógica de cierre `9+3` y corte YTD:** Uso del atributo `Es_Cierre_Real` en `Dim_Calendario` para comparar automáticamente meses cerrados (*Real vs. Presupuesto YTD*) y sumar *Real + Forecast* para la proyección anual sin modificar fórmulas al avanzar de mes.
* **Semáforos contables automatizados:** Inversión automática del color favorable/desfavorable según la naturaleza del rubro (ingresos/márgenes vs. costos/gastos).

---

## Herramientas Utilizadas

* **Power BI Desktop** (Modelado dimensional, DAX avanzado, formato dinámico y visualización ejecutiva)
* **Power Query** (Transformación, tipado y normalización de catálogos)
* **Microsoft Excel** (Estructuración de la base financiera y auditoría de conciliación)

---

## Nota sobre Propiedad y Demostración

Este repositorio documenta la arquitectura del modelo de datos, la lógica financiera y las vistas ejecutivas del proyecto. Por resguardo de propiedad intelectual, el archivo fuente `.pbix` y la base de datos no son públicos; sin embargo, puedo realizar una **demostración interactiva en vivo** del tablero y su código DAX durante entrevistas técnicas.

> *Las cifras financieras corporativas corresponden a un caso práctico simulado con fines demostrativos de portafolio, estructurado bajo criterios contables y de FP&A reales e integrado con la metodología de deflación del INPC (INEGI).*
