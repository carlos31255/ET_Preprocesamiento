# ET Preprocesamiento de Datos - Bank Marketing

Este repositorio contiene el análisis exploratorio (EDA) y preprocesamiento de datos para las campañas de marketing de un banco portugués.

## Estructura del Repositorio

- `data/raw/`: Contiene el dataset original `bank-additional-full.csv`.
- `data/processed/`: Contiene los conjuntos de datos exportados tras realizar la partición (Train/Test).
- `graficos/`: Contiene todas las visualizaciones generadas por el cuaderno.
- `preprocesamiento_bank.ipynb`: El cuaderno Jupyter principal con todo el análisis y pipeline.
- `requirements.txt`: Dependencias del proyecto.

## Requisitos y Configuración del Entorno

Para ejecutar este cuaderno localmente de forma segura, se recomienda crear un entorno virtual e instalar las dependencias.

### 1. Clonar el repositorio

```bash
git clone https://github.com/carlos31255/ET_Preprocesamiento.git
cd ET_Preprocesamiento
```

### 2. Crear un entorno virtual

En Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

En macOS / Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 4. Ejecutar Jupyter Notebook

Una vez activado el entorno e instaladas las librerías, levanta Jupyter:

```bash
jupyter notebook
```

Esto abrirá el navegador. Simplemente haz clic en `preprocesamiento_bank.ipynb` y ejecuta todas las celdas secuencialmente. El código cargará los datos desde `data/raw/`, generará los gráficos en la carpeta `graficos/` y finalmente guardará los CSV procesados en `data/processed/`.
