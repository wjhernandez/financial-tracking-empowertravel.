# Seguimiento Financiero — EmpowerTravel Store
## Análisis de Ventas 2023 por Tienda y Producto en Brasil

Autora: Wendy J. Hernández
Herramienta: Power BI Desktop
Dataset: Base de datos de ventas 2023 con 4,761 registros
GitHub: github.com/wjhernandez

---

## Contexto

Este proyecto analiza el desempeño comercial de las tiendas de
EmpowerTravel Store ubicadas en Brasil durante el año 2023. El objetivo
es identificar cuáles tiendas y productos concentran la mayor parte de
los ingresos, detectar patrones de estacionalidad en las ventas
mensuales y proponer acciones comerciales basadas en evidencia de datos.

El dataset contiene 4,761 registros con las variables ID de pedido,
fecha de pedido, código de tienda, ID de producto, cantidad vendida
y precio unitario. La métrica principal de facturación se calculó
como Revenue igual a cantidad multiplicada por precio unitario.

---

## KPIs del Dashboard

| Indicador | Valor |
|---|---|
| Facturación total 2023 | 72.86 millones de dólares |
| Total de pedidos | 4,761 |
| Unidades vendidas | 194,271 |
| Ticket promedio por pedido | 15,303 dólares |
| Precio unitario promedio | 386 dólares |
| Comisión total | 3.64 millones de dólares |
| Tiendas analizadas | 8 |
| Productos analizados | 8 |

---

## Análisis General

El negocio facturó 72.86 millones de dólares durante 2023 con 4,761
pedidos y 194,271 unidades vendidas. El ticket promedio por pedido de
15,303 dólares indica que cada transacción involucra volúmenes altos
de unidades. El precio unitario promedio de 386 dólares resulta de una
mezcla de productos que van desde 119 dólares hasta 999 dólares.

---

## Análisis por Tienda

| Tienda | Facturación | Participación | Pedidos | Unidades |
|---|---|---|---|---|
| A1500111 | 16,149,706 | 22.17% | 1,008 | 47,528 |
| A1500107 | 15,990,617 | 21.95% | 489 | 41,142 |
| A1500108 | 14,063,358 | 19.30% | 721 | 37,195 |
| A3100104 | 10,060,370 | 13.81% | 745 | 25,447 |
| A1500109 | 8,225,703 | 11.29% | 1,136 | 20,563 |
| A5200100 | 6,249,207 | 8.58% | 482 | 16,302 |
| A5200050 | 1,837,147 | 2.52% | 158 | 5,290 |
| A1500110 | 285,162 | 0.39% | 22 | 804 |

Las tres tiendas líderes A1500111, A1500107 y A1500108 concentran el
63.42% de la facturación total. Esta concentración representa un riesgo
operacional porque cualquier problema en una de esas tres tiendas
afecta de forma significativa los ingresos globales del negocio.

La tienda A1500109 tiene el mayor número de pedidos del portafolio con
1,136 transacciones pero solo representa el 11.29% de la facturación,
lo que indica un ticket promedio significativamente menor que las
tiendas líderes. Es una tienda con alto volumen de transacciones pero
bajo valor promedio por pedido.

La tienda A1500110 con 285,162 dólares, 22 pedidos y 804 unidades en
todo el año plantea una pregunta directa sobre su viabilidad
operacional. Su participación del 0.39% es insuficiente para justificar
los costos fijos de operación de un punto de venta.

---

## Análisis por Producto

| Producto | Precio Unitario | Facturación | Participación | Unidades |
|---|---|---|---|---|
| 1005 | 999 dólares | 22,311,666 | 30.62% | 22,334 |
| 1007 | 630.99 dólares | 14,987,274 | 20.57% | 23,752 |
| 1003 | 499.19 dólares | 12,074,907 | 16.57% | 24,189 |
| 1002 | 320.19 dólares | 7,198,832 | 9.88% | 22,483 |
| 1004 | 210 dólares | 5,323,710 | 7.31% | 25,351 |
| 1006 | 159 dólares | 3,841,122 | 5.27% | 24,158 |
| 1008 | 119.30 dólares | 3,572,319 | 4.90% | 29,944 |
| 1001 | 160.99 dólares | 3,551,439 | 4.87% | 22,060 |

El producto 1005 con precio de 999 dólares es el líder absoluto con
22.31 millones de dólares y 30.62% de participación, a pesar de tener
solo 574 pedidos. Es el producto de mayor precio y mayor contribución
al negocio.

Entre el producto 1005 y el producto 1007 se concentra el 51.19% de
toda la facturación anual. Este comportamiento tipo Pareto confirma que
dos de los ocho productos generan más de la mitad de los ingresos
totales del negocio.

Los productos de menor precio como 1001, 1006 y 1008 tienen volúmenes
de unidades similares o superiores a los productos líderes pero su
contribución en facturación no supera el 5.27% cada uno, lo que indica
que el negocio depende del precio unitario alto para generar ingresos,
no del volumen de unidades.

---

## Análisis Mensual

| Mes | Facturación | Crecimiento MoM |
|---|---|---|
| Enero | 7,052,940 | — |
| Febrero | 6,339,704 | -10.11% |
| Marzo | 7,877,338 | +24.25% |
| Abril | 7,166,507 | -9.02% |
| Mayo | 7,240,702 | +1.04% |
| Junio | 5,949,407 | -17.83% |
| Julio | 5,045,747 | -15.19% |
| Agosto | 5,740,660 | +13.77% |
| Septiembre | 5,259,929 | -8.37% |
| Octubre | 5,453,610 | +3.68% |
| Noviembre | 4,488,934 | -17.69% |
| Diciembre | 5,245,792 | +16.86% |

Marzo con 7.88 millones es el mes de mayor facturación del año,
con un crecimiento del 24.25% respecto a febrero. Desde marzo hasta
noviembre el comportamiento fue de descenso sostenido con recuperaciones
parciales en agosto y octubre, llegando al mínimo anual en noviembre
con 4.49 millones.

La brecha entre el máximo de marzo y el mínimo de noviembre es del 75%,
lo que indica una estacionalidad pronunciada que el negocio debe
anticipar con estrategias comerciales diferenciadas por temporada.
Diciembre muestra una recuperación del 16.86% respecto a noviembre,
consistente con el comportamiento típico de fin de año en comercio.

---

## Hallazgos Clave

El negocio tiene una dependencia alta en tres tiendas que concentran
el 63% de los ingresos y en dos productos que concentran el 51% de
la facturación. Esa doble concentración representa el principal riesgo
operacional y comercial del negocio.

La tienda de mayor volumen de pedidos A1500109 no es la de mayor
facturación, lo que indica una oportunidad de aumentar el valor
promedio por pedido en ese punto de venta mediante estrategias de
upselling con productos de mayor precio como el 1005 y el 1007.

La estacionalidad del 75% entre el mes más alto y el más bajo exige
una planificación comercial diferenciada por temporada para suavizar
la caída de ingresos en el segundo semestre.

---

## Recomendaciones

La primera recomendación es diversificar la contribución entre tiendas
implementando estrategias de activación comercial en A5200050 y
A1500110, que juntas representan menos del 3% de la facturación total.
Evaluar la viabilidad de mantener A1500110 con apenas 22 pedidos en
todo el año.

La segunda recomendación es potenciar el producto 1005 de 999 dólares
en las tiendas de menor desempeño. Es el producto de mayor margen y
mayor contribución, y su penetración en tiendas como A1500109 podría
aumentar significativamente el ticket promedio de esa tienda.

La tercera recomendación es implementar estrategias comerciales
específicas en los meses de junio, julio y noviembre donde la
facturación cae consistentemente, incluyendo promociones, campañas
de activación y eventos de venta para reducir la estacionalidad.

La cuarta recomendación es incorporar datos adicionales en futuros
análisis: costos por producto para calcular rentabilidad real por
tienda y por producto, información de clientes para análisis de
comportamiento de compra y recompra, y ubicación geográfica por
tienda para activar el mapa interactivo del dashboard.

---

## Limitaciones Técnicas

Azure Maps requiere cuenta organizacional para funcionar correctamente.
El dataset no incluye datos geográficos como ciudad o coordenadas, lo
que limitó el uso del mapa interactivo. El dataset tampoco incluye
costos, lo que impide calcular rentabilidad y margen por tienda o
producto.

---

## Estructura del Repositorio

```
financial-tracking-empowertravel/
├── dashboard/
│   └── financial_tracking.pbix
├── data/
│   └── bd_ventas_ESP.xlsx
├── figures/
│   └── dashboard_preview.png
└── README.md
```

---

## Cómo Usar el Dashboard

Descargar el archivo .pbix desde este repositorio. Abrirlo con Power BI
Desktop disponible de forma gratuita en https://powerbi.microsoft.com/desktop.
Conectar el archivo bd_ventas_ESP.xlsx como fuente de datos si el
sistema solicita actualizar la ruta del archivo.
