# Especificación del dashboard de rendimiento

## Objetivo y alcance

Crear un dashboard estático para consultar el rendimiento de una influencer que promociona tres productos en Instagram, TikTok y YouTube. Los datos de este documento son ficticios y constituyen la referencia única para todos los componentes.

La primera versión mostrará un único período ficticio, noviembre de 2026, sin comparaciones con períodos anteriores. No se conectará a servicios externos de datos ni incluirá filtros, gráficos interactivos o acciones que aparenten funcionar sin hacerlo.

## Restricciones técnicas

- Utilizar exclusivamente HTML5 y Tailwind CSS v4.
- Incorporar Tailwind mediante su CDN oficial: `https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4`. El script de ese CDN es necesario para Tailwind; no se escribirá JavaScript propio. Se requiere conexión a internet para cargarlo.
- No utilizar `cdn.tailwindcss.com`, configuración ni fragmentos específicos de Tailwind v3.
- No utilizar React, Vue, Bootstrap ni otros frameworks.
- No utilizar CSS personalizado, etiquetas `style` ni estilos inline; aplicar todos los estilos con utilidades de Tailwind v4.
- Utilizar HTML semántico y un enfoque mobile-first con `sm`, `md`, `lg` y breakpoints superiores cuando sean necesarios.
- Evitar dimensiones fijas en píxeles y utilizar las utilidades de tamaño y espaciado de Tailwind.
- Mantener código sencillo, legible y organizado, reutilizando patrones visuales.
- El punto de entrada previsto para la implementación es `index.html` en la raíz del proyecto.

## Estructura visual y contenido

Estética SaaS profesional y minimalista: navegación oscura, fondo general gris claro, superficies blancas y acentos de color discretos. Priorizar legibilidad, alineación y densidad de información adecuada para consultar resultados.

1. **Navegación:** nombre del dashboard y enlaces internos a Resumen, Productos, Plataformas y Campañas. En móvil y tablet se sitúa arriba, con la marca y los enlaces en filas separadas; en escritorio, a la izquierda.
2. **Cabecera:** título «Resumen de rendimiento» y referencia al período ficticio.
3. **KPIs:** ventas generadas, ingresos por comisiones, conversiones, tasa de conversión sobre alcance y engagement rate.
4. **Drivers:** rendimiento por plataforma, rendimiento por producto y embudo de conversión.
5. **Detalles operacionales:** tablas de productos, plataformas y campañas, además de alertas de rendimiento.

La navegación debe enlazar a secciones existentes. Las alertas deben basarse en los datos disponibles, por ejemplo, identificar el ROI más bajo entre plataformas o campañas, sin afirmar que se ha incumplido un objetivo no definido.

## Semántica y accesibilidad

- Usar `nav` para la navegación y `main` para el contenido principal.
- Utilizar `header` para la cabecera y un único `h1` para el título principal.
- Agrupar los tres bloques de contenido en elementos `section` con encabezados `h2`; usar `article` y `h3` para tarjetas y paneles cuando corresponda.
- Presentar los datos tabulares mediante `table`, `caption`, `thead`, `tbody` y encabezados `th` con su ámbito adecuado.
- Utilizar `aside` para las alertas relacionadas con el rendimiento.
- Asegurar contraste suficiente, nombres descriptivos para los enlaces y navegación mediante teclado. No transmitir estados únicamente mediante color.
- Permitir desplazamiento horizontal dentro del contenedor de cada tabla en pantallas estrechas, sin provocar desbordamiento de toda la página.

## Componentes reutilizables

| Componente | Contenido y función |
|---|---|
| Tarjeta KPI | Etiqueta y valor principal; sin variaciones históricas no definidas. |
| Panel de rendimiento | Título y representación legible de datos por plataforma, producto o etapa del embudo. |
| Tabla | Título o leyenda, encabezados, filas y contenedor con desplazamiento horizontal cuando sea necesario. |
| Alerta | Estado, mensaje y elemento afectado; basada en datos existentes. |

Los paneles pueden emplear barras estáticas construidas con utilidades de Tailwind, acompañadas siempre de valores textuales. No utilizar elementos interactivos que no tengan una función real en esta versión estática.

## Distribución responsive

| Zona | Móvil | Tablet (`md`) | Escritorio (`lg` y superior) |
|---|---|---|---|
| Navegación | Superior, con marca y enlaces en filas separadas; enlaces en una sola línea y desplazables si es necesario | Igual que en móvil | Lateral y vertical |
| KPIs | Una columna; dos desde `sm` | Dos columnas | Tres; cinco desde `2xl` |
| Drivers | Una columna | Dos columnas | Tres columnas |
| Tablas y alertas | Apiladas | Apiladas | Productos y plataformas en dos columnas; campañas y alertas debajo |

Utilidades de layout propuestas:

- Estructura: `grid`, `lg:grid-cols-12`, `lg:col-span-2` y `lg:col-span-10`.
- Navegación: `flex`, `flex-col`, `flex-nowrap`, `gap-1`, `overflow-x-auto`, `lg:flex-col` y `lg:overflow-visible`. Los enlaces usan `whitespace-nowrap`, `px-2` y `text-sm` en móvil y tablet; en escritorio recuperan `lg:px-3` y `lg:text-base`.
- KPIs: `grid`, `grid-cols-1`, `sm:grid-cols-2`, `lg:grid-cols-3` y `2xl:grid-cols-5`.
- Drivers: `grid`, `grid-cols-1`, `md:grid-cols-2` y `lg:grid-cols-3`.
- Tablas: `grid`, `grid-cols-1`, `lg:grid-cols-2` y `overflow-x-auto`.
- Espaciado: `gap-4`, `p-4`, `sm:p-6` y `lg:p-8`.

## Definiciones y fórmulas

- Una venta equivale a una conversión y a una unidad vendida.
- Ventas generadas = unidades vendidas × precio del producto.
- Comisiones = ventas generadas × 15 %.
- Tasa de conversión sobre alcance = conversiones / alcance × 100.
- Engagement rate = interacciones / alcance × 100.
- CTR = clics / impresiones × 100.
- Ratio de retorno = comisiones / costes promocionales.
- ROI de la influencer = (comisiones − costes promocionales) / costes promocionales × 100.

Para poder sumar los alcances de las tablas, se supone que las audiencias no se solapan entre plataformas ni entre campañas. Este es un supuesto de los datos ficticios, no una regla general de analítica. Las tasas globales se calculan a partir de los totales, no de la media simple de porcentajes. Los valores se redondean únicamente al mostrarlos.

El embudo global presenta **alcance → clics → visitas → conversiones**; las impresiones se muestran como dato complementario para el CTR. Los clics pueden ser eventos repetidos, por lo que su cociente con el alcance no representa necesariamente una tasa de personas únicas.

## Datos de referencia

### Productos

| Producto | Precio | Unidades | Ventas generadas | Comisión por unidad | Comisión total |
|---|---:|---:|---:|---:|---:|
| A | 50 € | 250 | 12.500 € | 7,50 € | 1.875 € |
| B | 120 € | 170 | 20.400 € | 18 € | 3.060 € |
| C | 80 € | 90 | 7.200 € | 12 € | 1.080 € |
| **Total** | — | **510** | **40.100 €** | — | **6.015 €** |

### Distribución de ventas

Cada campaña promociona un producto en las tres plataformas. Las cifras de esta tabla son unidades vendidas.

| Plataforma | Campaña A | Campaña B | Campaña C | Total |
|---|---:|---:|---:|---:|
| Instagram | 120 | 70 | 40 | 230 |
| TikTok | 90 | 60 | 30 | 180 |
| YouTube | 40 | 40 | 20 | 100 |
| **Total** | **250** | **170** | **90** | **510** |

Los estados de las campañas son ilustrativos: A activa, B finalizada y C pausada. El período de actividad mostrado es noviembre de 2026; no se han definido fechas concretas de inicio ni de fin.

### Rendimiento por plataforma

| Plataforma | Alcance | Impresiones | Clics | Visitas | Interacciones | Conversiones | Ventas | Comisiones | Costes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Instagram | 100.000 | 160.000 | 4.800 | 4.000 | 6.000 | 230 | 17.600 € | 2.640 € | 1.200 € |
| TikTok | 120.000 | 180.000 | 6.300 | 5.000 | 9.600 | 180 | 14.100 € | 2.115 € | 1.000 € |
| YouTube | 80.000 | 120.000 | 2.400 | 2.000 | 4.000 | 100 | 8.400 € | 1.260 € | 800 € |
| **Total** | **300.000** | **460.000** | **13.500** | **11.000** | **19.600** | **510** | **40.100 €** | **6.015 €** | **3.000 €** |

| Plataforma | Conversión sobre alcance | Engagement rate | CTR | Ratio de retorno | ROI |
|---|---:|---:|---:|---:|---:|
| Instagram | 0,230 % | 6,00 % | 3,00 % | 2,200 | 120,00 % |
| TikTok | 0,150 % | 8,00 % | 3,50 % | 2,115 | 111,50 % |
| YouTube | 0,125 % | 5,00 % | 2,00 % | 1,575 | 57,50 % |
| **Global** | **0,170 %** | **6,53 %** | **2,93 %** | **2,005** | **100,50 %** |

### Rendimiento por campaña

| Campaña | Alcance | Impresiones | Clics | Visitas | Interacciones | Conversiones | Ventas | Comisiones | Costes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 140.000 | 210.000 | 6.300 | 5.000 | 9.200 | 250 | 12.500 € | 1.875 € | 1.200 € |
| B | 100.000 | 160.000 | 4.800 | 4.000 | 6.500 | 170 | 20.400 € | 3.060 € | 1.100 € |
| C | 60.000 | 90.000 | 2.400 | 2.000 | 3.900 | 90 | 7.200 € | 1.080 € | 700 € |
| **Total** | **300.000** | **460.000** | **13.500** | **11.000** | **19.600** | **510** | **40.100 €** | **6.015 €** | **3.000 €** |

| Campaña | Conversión sobre alcance | Engagement rate | CTR | Ratio de retorno | ROI |
|---|---:|---:|---:|---:|---:|
| A | 0,179 % | 6,57 % | 3,00 % | 1,563 | 56,25 % |
| B | 0,170 % | 6,50 % | 3,00 % | 2,782 | 178,18 % |
| C | 0,150 % | 6,50 % | 2,67 % | 1,543 | 54,29 % |
| **Global** | **0,170 %** | **6,53 %** | **2,93 %** | **2,005** | **100,50 %** |

No se han definido los alcances, clics, costes u otras métricas para cada cruce de campaña y plataforma. No deben inventarse esos desgloses durante la implementación.

### Indicadores generales

| Indicador | Valor |
|---|---:|
| Ventas generadas | 40.100 € |
| Ingresos por comisiones | 6.015 € |
| Conversiones | 510 |
| Tasa de conversión sobre alcance | 0,170 % |
| Engagement rate | 6,53 % |
| CTR | 2,93 % |
| Ratio de retorno | 2,005 |
| ROI de la influencer | 100,50 % |

## Criterios de aceptación

- Los cinco KPIs, los tres drivers, las tres tablas y las alertas son visibles y usan los datos de referencia.
- Las cifras por producto, plataforma y campaña concuerdan con los totales generales; las tasas globales se calculan sobre esos totales.
- El embudo muestra alcance, clics, visitas y conversiones sin presentar los clics repetidos como personas únicas.
- La navegación funciona mediante enlaces internos existentes y no se muestran controles dinámicos sin funcionalidad.
- El diseño se adapta a móvil, tablet y escritorio; las tablas pueden desplazarse horizontalmente sin desbordar la página.
- Se utiliza HTML semántico, contraste legible y navegación por teclado.
- Se utiliza el CDN especificado de Tailwind v4, sin CSS propio, estilos inline, JavaScript propio ni frameworks adicionales.
- La implementación se puede revisar abriendo el HTML en el navegador; necesita acceso a internet para cargar Tailwind.