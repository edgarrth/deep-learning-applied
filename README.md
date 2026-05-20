Proyecto DeepLearning - Workbooks Fintech
=======================================

Checklist
---------
- [x] Documentar cada workbook (notebook) presente en `src/`.
- [x] Indicar tecnologías y librerías principales usadas.
- [x] Instrucciones mínimas para preparar el entorno y ejecutar los notebooks.

Resumen del proyecto
---------------------
Este repositorio contiene una colección de notebooks (workbooks) con ejemplos didácticos de modelos de deep learning aplicados a casos fintech (riesgo crediticio, detección de fraude, forecasting, visión, NLP, etc.). Los datasets son sintéticos y generados dentro de cada notebook para facilitar la experimentación sin datos externos.

Cómo usar
---------
1. Abrir los notebooks con Jupyter Notebook / JupyterLab o ejecutar desde VS Code / PyCharm (soporte integrado para notebooks).
2. Instalar dependencias (ver sección "Instalación").

Instalación (recomendado)
-------------------------
Se recomienda crear un entorno virtual y luego instalar las dependencias. Ejemplo en PowerShell (Windows):

```powershell
python -m venv .venv; \
.\.venv\Scripts\Activate.ps1; \
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Si no tienes `requirements.txt`, puedes instalar las dependencias principales con:

```powershell
python -m pip install numpy pandas matplotlib scikit-learn torch notebook
```

Notas:
- `torch` puede requerir una versión específica para tu GPU/CPU; visita https://pytorch.org para escoger la variante correcta.
- Algunos notebooks recomiendan (pero no requieren) librerías de grafos como `torch-geometric` o `dgl` para implementaciones GNN más avanzadas.

Estructura y descripción de los notebooks
----------------------------------------
Todos los notebooks están en la carpeta `src/`. A continuación se describe cada uno (título, objetivo y tecnologías observadas):

- `01_mlp_credit_risk_pytorch.ipynb`
  - Objetivo: MLP para predicción de default (riesgo crediticio) con features tabulares sintéticos.
  - Técnicas: Multi-Layer Perceptron, BatchNorm, Dropout, clasificación binaria.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `02_autoencoder_fraud_anomaly_detection.ipynb`
  - Objetivo: Autoencoder para detección de transacciones fraudulentas mediante error de reconstrucción.
  - Técnicas: Autoencoder (fully connected), umbral de anomalía, reconstrucción MSE.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `03_lstm_transaction_forecasting.ipynb`
  - Objetivo: Forecasting univariado del volumen diario de transacciones con LSTM.
  - Técnicas: LSTM, ventanas temporales, escalado de series temporales.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `04_cnn_document_fraud_classification.ipynb`
  - Objetivo: Clasificación binaria de imágenes sintéticas de documentos (válido vs sospechoso) con CNN.
  - Técnicas: CNN simple (Conv2d → Pool → FC), clasificación, softmax / cross-entropy.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `05_nlp_ticket_classification_lstm.ipynb`
  - Objetivo: Clasificación multiclase de tickets/reclamos financieros usando tokenización básica y LSTM.
  - Técnicas: Tokenización simple, embeddings, LSTM bidireccional, clasificación multiclase.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `06_transformer_time_series_forecasting.ipynb`
  - Objetivo: Forecast avanzado usando un Transformer Encoder sobre series temporales.
  - Técnicas: Transformer Encoder, positional encoding (implementada con parámetros), proyección y predicción.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `07_gnn_fraud_graph_simplified.ipynb`
  - Objetivo: Aproximación simplificada de GNN para detección de fraude en grafos cliente-dispositivo-comercio.
  - Técnicas: Construcción de vecinos por dispositivo compartido, agregación simple de features de vecinos, modelo final sobre features propias + agregadas.
  - Nota: Implementación sin frameworks GNN dedicados; para producción se recomienda `torch-geometric` o `dgl`.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `08_behavioral_biometrics_siamese_like.ipynb` (el notebook incluye una red para biometría conductual)
  - Objetivo: Clasificación de sesiones mobile como legítimas o sospechosas usando features de interacción (typing speed, pressure, etc.).
  - Técnicas: Redes fully connected, normalización, clasificación binaria.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

- `09_ai_observability_lstm_autoencoder.ipynb`
  - Objetivo: Detección de anomalías en métricas de observabilidad (APIs) mediante un LSTM autoencoder.
  - Técnicas: LSTM Autoencoder, reconstrucción y thresholding por percentil para detectar incidentes.
  - Librerías: PyTorch, scikit-learn, pandas, numpy, matplotlib.

Recomendaciones y buenas prácticas
---------------------------------
- Reproducibilidad: la semilla aleatoria (`np.random.seed`, `torch.manual_seed`) está fijada en cada notebook para reproducir resultados.
- GPU: si quieres acelerar entrenamiento, instala la versión de `torch` compatible con tu CUDA. Ajusta `device` (CPU/GPU) en los notebooks si los adaptas para producción.
- Producción: separar data generation / preprocessing / model training en scripts o módulos reutilizables. Para GNNs, usar `PyTorch Geometric` ó `DGL` si trabajas con grafos reales.

Archivo de dependencias sugerido
--------------------------------
Puedes crear un `requirements.txt` con las dependencias mínimas (ejemplo):

```
numpy>=1.19
pandas>=1.1
matplotlib>=3.0
scikit-learn>=0.24
torch>=1.8
notebook
```

Si deseas que genere automáticamente un `requirements.txt` o incluya instrucciones para configurar `pyproject.toml` / `poetry`, dímelo y lo añado.

Contacto
--------
Si necesitas que documente más a fondo un notebook en particular, que añada ejemplos de ejecución, o que genere tests o scripts reproducibles (por ejemplo `train.py`), indícalo y lo implemento.

Fin del README


