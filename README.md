# Análisis del Mercado de Alojamientos Turísticos en Málaga (EDA + Power BI)

## Objetivo de negocio
Analizar la oferta, precios, disponibilidad y concentración geográfica de alojamientos turísticos en Málaga para identificar las zonas más rentables y detectar oportunidades de gestión hotelera/revenue management.


## Principales hallazgos 

1. **Concentración de la oferta**
Se ve que los 117 anfitriones con más de 10 alojamientos concentran el 38,8 % de la oferta (frente al 22,5 % de quienes tienen 1 alojamiento, 17,3 % en 2–3 y 8,6 % en 4–5; el resto corresponde al tramo 6–10 excluido).

2. **Distribución geográfica y presión de precios**
   - El barrio **Centro** lidera el volumen con **N anuncios 6347**, seguido de **Este** y **Carretera de Cadiz**.
   - La **mediana de precio** en viviendas completas es de ** €/noche**, frente a **Y €/noche** en habitaciones privadas (se prioriza la mediana porque los valores extremos distorsionan la media).

3. **Situación de licencias turísticas**
   - Un **X %** de los alojamientos analizados **no registra licencia** en el campo `license`.
   - Esta tasa es mayor/menor en los anfitriones `multi-anuncio (3+)` (**A %**) frente a los de un solo anuncio (**B %**).
   - *Matiz:* La ausencia de dato no equivale necesariamente a ilegalidad (puede haber exenciones o errores de carga en la plataforma), pero sí señala un punto clave para auditoría.

4. **Actividad y frescura de la demanda**
   - El **X %** de los alojamientos no ha recibido reseñas en los últimos 12 meses (`number_of_reviews_ltm == 0`), mientras que la disponibilidad mediana se sitúa en **D días/año**.
