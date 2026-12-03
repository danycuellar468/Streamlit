# Sales Explorer · Actividad 2

`app.py` conecta los filtros, indicadores y gráficas. `data/loaders.py` carga y limpia el CSV, y `components/charts.py` devuelve las figuras de Plotly. El archivo `sales_daily.csv` se encuentra junto a `app.py`.

## Ejecutar la app

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Comparación con `session1/activity2_solution`

1. La solución del kit busca el CSV en la carpeta `data/` de la raíz del kit. En este repositorio, el CSV está junto a `app.py`, así que calculamos la ruta a partir de ese archivo. Esto permite que Streamlit Community Cloud encuentre los datos con los archivos del repositorio.
2. La solución de referencia recalcula los ingresos multiplicando las unidades por el precio unitario. Conservamos el campo `revenue` del CSV para reportar los importes registrados en el conjunto de datos. Adoptamos la eliminación de duplicados y de filas con unidades negativas. La limpieza también normaliza los campos y descarta las filas con datos esenciales inválidos.

Ambos filtros comienzan con todas las opciones marcadas para mostrar el total al abrir la app. Si se borran las opciones de un filtro o la combinación deja cero filas, aparece un aviso y se detiene la ejecución antes de calcular indicadores o gráficas.
