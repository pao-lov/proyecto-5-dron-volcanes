# Proyecto 5 — Dron RPAS en la zona volcánica del Estado de México

Simulación animada de un dron RPAS que lleva cable y equipo eléctrico desde una subestación CFE (punto A) hasta una comunidad (punto B), cruzando la zona volcánica del Estado de México. El costo de cada ruta se calcula con una **integral de línea**: la ruta más larga por el valle resulta más barata que la ruta directa sobre los volcanes.

## Contenido de este repositorio

- **`index.html`** — La simulación interactiva completa (un solo archivo, sin dependencias externas). Se abre como página web con GitHub Pages.
- **`documento_proyecto5_dron.pdf`** — Documento científico del proyecto (7 páginas): la zona volcánica, el modelo de integral de línea, el mapa con curvas de nivel, los resultados, las conclusiones y las referencias.

## La zona

El modelo cubre 60 × 40 km con cuatro volcanes de altura real:

| Volcán | Altura |
|---|---:|
| Popocatépetl | 5,426 m |
| Iztaccíhuatl | 5,230 m |
| Nevado de Toluca | 4,680 m |
| Jocotitlán | 3,910 m |

## Resultados (valores iniciales: sin viento, sin carga, 120 m de altura de vuelo)

| Ruta | Distancia | Costo total | Ahorro vs. directa |
|---|---:|---:|---:|
| Valle norte | 69.5 km | $142,110 | $35,725 (20% menos) |
| Valle sur | 66.9 km | $151,763 | $26,072 (15% menos) |
| Directa (sobre los volcanes) | 54.0 km | $177,835 | — |

La ruta más corta no es la más barata: la directa cruza los volcanes, donde la altura y la pendiente hacen que cada kilómetro cueste más.

## La fórmula del costo

```
Costo total   C = ∫ c(x, y, z) ds        (integral de línea)

c = [ 900 + 0.25 × altura(m) + 3000 × pendiente ]
      × (1 + viento/100) × (1 + carga/50)
```

- $900/km: costo base del vuelo del dron.
- La altura y la pendiente del terreno encarecen cada tramo.
- El viento y la carga multiplican el costo y gastan más batería.

## Cómo usar la simulación

1. Abre el enlace de GitHub Pages de este repositorio (la simulación arranca sola al abrir).
2. Elige la ruta: valle norte, valle sur o directa, y mira cómo el dron vuela y el costo se suma en vivo.
3. Mueve el viento (0–60 km/h), la carga (0–20 kg) y la altura de vuelo (50–300 m): la tabla de costos se recalcula al instante.
4. Prueba extrema: viento 60 km/h y carga 20 kg — la batería se agota a mitad del vuelo y el dron aterriza. Recarga la batería y baja el viento o la carga para completar la ruta.
5. También puedes cambiar entre día y noche, y prender o apagar las curvas de nivel y los nombres.

## Nota sobre el modelo

Es un modelo científico **didáctico y simplificado**: las alturas de los volcanes son reales, pero el costo por kilómetro es un ejemplo para aprender la integral de línea, no un presupuesto real de instalación eléctrica.
