# Laboratorio 3 — MLP y RNN simple

La entrega principal es `Laboratorio_3_MLP_RNN_ejecutado.ipynb`. Contiene las salidas de una ejecución completa sobre IMDB (20 000 train, 5 000 validación y 25 000 test), tres iteraciones MLP y tres RNN, selección por validación y evaluación final única en test.

`Laboratorio_3_MLP_RNN.ipynb` es la misma versión sin ejecutar. Para reproducir desde cero:

```powershell
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute "Laboratorio_3_MLP_RNN.ipynb" --output "Laboratorio_3_MLP_RNN_ejecutado.ipynb" --ExecutePreprocessor.timeout=7200
```

La descarga inicial de `stanfordnlp/imdb` requiere Internet. En CPU, la ejecución completa tardó aproximadamente 17 minutos en el equipo de desarrollo.

Por alcance solicitado, no se implementa ni entrena una LSTM. La reducción de 9 a 6 iteraciones corresponde a excluir la tercera arquitectura del enunciado original.
