# VAE de texturas voxel

Dataset para un proyecto de Redes Neuronales Profundas con texturas de bloques y recortes frontales de mobs de Minecraft Java Edition 1.21.4. Las muestras son PNG RGBA de 16 × 16. Cada imagen única conserva las etiquetas de su bloque o mob de referencia.

| Muestras | Total |
| --- | ---: |
| Texturas de bloques | 556 |
| Caras de mobs | 64 |
| **Total de texturas únicas** | **620** |

El split tiene 501 muestras de entrenamiento, 58 de validación y 61 de prueba.

La [nota de esta iteración](ITERACION_DATASET.md) explica de dónde salen las muestras, cómo se prepararon y qué decisiones se tomaron para el VAE.

El [catálogo](catalogo/) incluye los ID, las etiquetas, las particiones y el hash SHA-256 de los píxeles. La columna `image` de `nodes.jsonl` apunta a una ruta relativa a la raíz del dataset generado. El cliente y los PNG se obtienen localmente, de acuerdo con las condiciones de distribución de Mojang. [EULA de Minecraft](https://www.minecraft.net/en-us/eula) · [Directrices de uso](https://www.minecraft.net/en-us/usage-guidelines)

## Color medio por textura

Cada registro de `nodes.jsonl` incluye `mean_rgb`, una lista de tres valores continuos entre 0 y 255 en orden rojo, verde y azul. Para cada canal se calcula `sum(canal × alfa) / sum(alfa)` sobre los píxeles del PNG. Así, un píxel con alfa cero aporta peso cero y uno semitransparente aporta en proporción a su opacidad. Las 620 texturas tienen un promedio definido. Si una imagen futura fuera completamente transparente, el valor sería `null`. Para usar el color como condición del VAE en escala de 0 a 1, dividí los tres valores por 255.

## Rostros

En `nodes.jsonl`, cada textura tiene `properties.is_head`. Vale `true` en los 64 recortes de cabezas de mobs y en 14 superficies de bloques con un rostro central visible, como la calabaza tallada y el observador. Para usar este control en el VAE se lee `is_head`. El campo `sample_type` indica de dónde salió la imagen. Los 78 positivos también figuran como `is_head=true` en `labels` y en `node_labels.csv`.

## Patrones de ladrillos y tablas

`is_brick` identifica 16 caras de ladrillos con juntas en hiladas, incluidas las variantes agrietadas y con musgo. Las cuatro variantes cinceladas y los ladrillos de prismarina tienen otros motivos en la cara elegida y quedan con valor `false`. `is_planks` identifica las 12 texturas de la familia de tablas, incluida la de bambú. Las puertas y trampillas de esas maderas quedan con valor `false`. Los casos positivos figuran también en `labels` y en `node_labels.csv` como `is_brick=true` o `is_planks=true`.

## Generar el dataset

Con Python 3.11 o posterior, ejecutar desde la raíz del repo:

```sh
python -m pip install -r requirements.txt
python obtener_dataset.py --download --expanded --reserve-demo --mob-heads --out dataset/1.21.4-con-mobs
python preparar_dataset_vae.py
```

Si ya tenés el JAR original de Java Edition 1.21.4, reemplazá `--download` por `--jar "ruta/al/1.21.4.jar"`.

La salida final queda en `dataset/1.21.4-vae/`. Contiene `textures/`, `nodes.jsonl`, `node_labels.csv` y `manifest.json`. Los scripts rechazan destinos que ya existen. El [plan del dataset](PLAN_DATASET.md) documenta las reglas de extracción y deduplicación.

Proyecto académico independiente. Minecraft es una marca de sus titulares. Proyecto no oficial, sin afiliación ni aprobación de Mojang o Microsoft.
