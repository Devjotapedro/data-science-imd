# Ambiente unico para todas as aulas (Python + Jupyter)
FROM python:3.12-slim
WORKDIR /work
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt
# Bibliotecas que entraram depois (camada separada para aproveitar o cache)
# Aula 08: statsmodels
RUN pip install --no-cache-dir statsmodels
# Aula 11: Parquet e UMAP
RUN pip install --no-cache-dir pyarrow umap-learn
EXPOSE 8888
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root", "--ServerApp.token="]
