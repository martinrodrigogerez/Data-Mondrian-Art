# Mondrian Art

¿Qué indicios de una posible falsificación aporta la complejidad visual de una obra atribuida a Mondrian?

La pieza fp26 tiene 54 elementos. En las 22 obras de 1925 a 1927 conté entre 9 y 17. La diferencia merece investigación, pero no permite identificar al autor.

![Resultado de Mondrian Art](graficos/3-es.png)

## Reproducir el análisis

Desde la carpeta del proyecto, con Python 3.11 o posterior y un entorno virtual activo, ejecutá

```sh
python -m pip install -r requirements.txt
python -m jupyter lab jupyter/mondrian-art.ipynb
```

Ejecutá las celdas en orden. El [cuaderno de Jupyter](jupyter/mondrian-art.ipynb) lee los archivos de la carpeta [csv](csv/) y genera los gráficos con Matplotlib.

## Créditos

Adaptación del ejercicio guiado de Cisco Networking Academy para el portafolio de análisis de datos. Consultá las [fuentes de los datos](csv/README.txt).
