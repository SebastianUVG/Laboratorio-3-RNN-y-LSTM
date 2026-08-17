# Laboratorio 3 — MLP, RNN y LSTM

La entrega principal es `Laboratorio_3_MLP_RNN_ejecutado.ipynb`. Contiene exploración y preparación de IMDB (20 000 train, 5 000 validación y 25 000 test), MLP baseline, RNN simple y LSTM, 15 iteraciones de entrenamiento, selección por validación, evaluación final única en test, matrices de confusión, análisis de errores y experimento de longitudes 50/160/320.

Para reproducir desde cero en una copia ejecutable:

```powershell
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute "Laboratorio_3_MLP_RNN_ejecutado.ipynb" --output "Laboratorio_3_MLP_RNN_resultados.ipynb" --ExecutePreprocessor.timeout=7200
```

La descarga inicial de `stanfordnlp/imdb` requiere Internet. El tiempo depende del hardware porque se entrenan 17 corridas en total.

La ejecución puede tardar varios minutos en CPU porque incluye 15 corridas y seis corridas adicionales para comparar longitud de secuencia. El notebook conserva el protocolo de no consultar test durante la selección.
