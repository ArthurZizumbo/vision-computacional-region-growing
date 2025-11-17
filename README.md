# Segmentación Semántica Basada en Region Growing Aplicada a la Percepción Remota Agrícola

## Instituto Tecnológico y de Estudios Superiores de Monterrey
### Maestría en Inteligencia Artificial Aplicada
### Materia: Visión Computacional
#### Profesor: Gilberto Ochoa

## Equipo 24 - Contribuciones

| Nombre | Matrícula |
|--------|-----------|
| **Carlos Aaron Bocanegra Buitron** | A01796345 |
| **Arthur Jafed Zizumbo Velasco** | A01796363 |
| **Luis Santiago Vázquez Mancilla** | A01796029 |
| **Edgar Oviedo Navarro** | A01795260 |

**Fecha:** 15 de Noviembre del 2025

---

## 📋 Tabla de Contenidos

1. [Descripción General](#-descripción-general)
2. [Resultados Principales](#-resultados-principales)
3. [Tecnologías Utilizadas](#️-tecnologías-utilizadas)
4. [Estructura del Proyecto](#-estructura-del-proyecto)
5. [Instalación](#-instalación)
6. [Uso del Sistema](#-uso-del-sistema)
7. [Zonas de Estudio](#-zonas-de-estudio)
8. [Referencias](#-referencias)

---

## 🎯 Descripción General

Este es un **proyecto portable** de análisis científico que implementa un **Sistema Híbrido de Segmentación Semántica** para zonas agrícolas. Todo el análisis se realiza mediante notebooks de Jupyter y scripts de Python, sin necesidad de backend o frontend web.

### Métodos Implementados

1. **Region Growing Clásico** (baseline): Segmentación espectral basada en NDVI
2. **MGRG** (Metric-Guided Region Growing): Segmentación semántica con **Prithvi-EO-1.0-100M** (NASA/IBM)

### Características Principales

- ✅ **Análisis completo en notebook**: Todo en `notebooks/region_growing_equipo24_v2.ipynb`
- ✅ **Foundation Model**: Integración de Prithvi-EO-1.0-100M (embeddings de 256D)
- ✅ **Semillas inteligentes**: K-Means clustering (reduce semillas en 97.5%)
- ✅ **Clasificación zero-shot**: 6 clases LULC sin entrenamiento supervisado
- ✅ **Validación cuantitativa**: Cross-validation con Dynamic World (Google)
- ✅ **Comparativas A/B**: Visualizaciones profesionales con métricas detalladas
- ✅ **Scripts automatizados**: Descarga de imágenes, generación de segmentaciones, comparativas

---

## 📊 Resultados Principales

### Comparativa en 3 Zonas Agrícolas de México (10-10-2025 al 10-11-2025)

| Zona | Método | Regiones | Coherencia | mIoU | Mejora |
|------|--------|----------|------------|------|--------|
| **Mexicali** | Classic RG | 207 | 72.5% | 0.1123 | - |
| | MGRG | 24 | 94.2% | 0.1224 | +9% |
| **Bajío** | Classic RG | 775 | 65.3% | 0.0020 | - |
| | MGRG | 10 | 98.1% | 0.1544 | +7620% |
| **Sinaloa** | Classic RG | 934 | 68.7% | 0.0004 | - |
| | MGRG | 19 | 96.8% | 0.1278 | +31850% |
| **Promedio** | **Classic RG** | **639** | **68.8%** | **0.0382** | **-** |
| | **MGRG** | **18** | **96.4%** | **0.1349** | **+252.8%** |

### Conclusiones Clave

- 🎯 **MGRG reduce regiones en 97.2%** promedio (639 → 18 regiones)
- 📈 **Incremento de 252.8% en mIoU** (0.0382 → 0.1349)
- 🎨 **Coherencia espacial mejorada**: 96.4% vs 68.8%
- ☁️ **Robustez ante sombras de nubes**
- 🏷️ **Clasificación semántica**: 6 clases con 53.9% agreement con Dynamic World

---

## 🛠️ Tecnologías Utilizadas

### Core

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Python | 3.11-3.13 | Lenguaje principal |
| Poetry | 1.7+ | Gestión de dependencias |
| PyTorch | 2.8.0 | Deep Learning (Prithvi) |
| CUDA | 12.9+ | Aceleración GPU (opcional) |

### Procesamiento y ML

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| NumPy | 2.2+ | Arrays y procesamiento numérico |
| OpenCV | 4.12+ | Procesamiento de imágenes |
| scikit-learn | 1.7+ | K-Means, métricas |
| Shapely | 2.1+ | Geometría computacional |

### Modelos y APIs

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Prithvi-EO-1.0-100M | - | Foundation model (NASA/IBM) |
| sentinelhub | 3.11+ | Descarga de Sentinel-2 |
| huggingface_hub | 1.1+ | Descarga de modelos |

### Visualización

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Matplotlib | 3.8+ | Gráficos científicos |
| Seaborn | 0.13+ | Visualizaciones estadísticas |
| Jupyter | - | Notebooks interactivos |

---

## 📁 Estructura del Proyecto

```
region-growing-portable/
│
├── src/                                   # Código core reutilizable
│   ├── algorithms/
│   │   ├── classic_region_growing.py      # RG clásico (NDVI)
│   │   └── semantic_region_growing.py     # MGRG (Prithvi)
│   ├── classification/
│   │   └── zero_shot_classifier.py        # Clasificador 6 clases
│   ├── features/
│   │   ├── ndvi_calculator.py             # Índices espectrales
│   │   └── hls_processor.py               # Procesamiento HLS
│   ├── models/
│   │   └── prithvi_loader.py              # Carga de Prithvi
│   ├── utils/
│   │   ├── sentinel_download.py           # Descarga Sentinel-2
│   │   ├── test_zones.py                  # Zonas de México
│   │   └── comparison_metrics.py          # Métricas A/B
│   └── visualization/
│       └── ab_comparison.py               # Visualizaciones
│
├── notebooks/
│   └── region_growing_equipo24_v2.ipynb   # 📓 NOTEBOOK PRINCIPAL
│
├── scripts/                               # Scripts automatizados
│   ├── download_prithvi.py                # Descarga modelo
│   ├── download_hls_image.py              # Descarga por zona
│   ├── redownload_with_recent_dates.py    # Descarga batch
│   ├── generate_segmentations.py          # Genera segmentaciones
│   └── compare_zones.py                   # Comparativas
│
├── tests/                                 # Tests (pytest)
│   ├── unit/                              # Tests unitarios
│   └── integration/                       # Tests de integración
│
├── img/                                   # Imágenes (no en Git)
│   └── sentinel2/mexico/
│       ├── mexicali/hls_image.npy
│       ├── bajio/hls_image.npy
│       └── sinaloa/hls_image.npy
│
├── models/                                # Modelos (no en Git)
│   └── prithvi/Prithvi_EO_V1_100M.pt
│
├── data/                                  # Datos auxiliares
│   └── dynamic_world/                     # Validación
│
├── .env                                   # Credenciales
├── pyproject.toml                         # Dependencias Poetry
└── README.md                              # Este archivo
```

---

## 🚀 Instalación

### Prerrequisitos

- **Python 3.11-3.13** (Python 3.14 no soportado por PyTorch)
- **Poetry 1.7+** - [Instalación](https://python-poetry.org/docs/#installation)
- **Cuenta Sentinel Hub** - [Registro gratuito](https://www.sentinel-hub.com/)
- **GPU NVIDIA con CUDA 12.9+** (recomendado, opcional para Classic RG)
- **~10GB espacio en disco** (modelo + imágenes)

### Paso 1: Instalar Poetry

```bash
# Linux/Mac
curl -sSL https://install.python-poetry.org | python3 -

# Windows (PowerShell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

### Paso 2: Clonar e Instalar Dependencias

```bash
# Clonar repositorio
git clone <tu-repo>
cd region-growing-portable

# Instalar dependencias (incluye PyTorch con CUDA 12.9)
poetry install
```

### Paso 3: Descargar Modelo Prithvi

```bash
# Descarga automática desde HuggingFace (~400 MB)
poetry run python scripts/download_prithvi.py
```

### Paso 4: Configurar Credenciales Sentinel Hub

**Opción 1: Archivo .env (recomendado)**

Crear `.env` en la raíz:

```env
SENTINELHUB_CLIENT_ID=tu-client-id
SENTINELHUB_CLIENT_SECRET=tu-client-secret
```

**Opción 2: Archivo de texto**

Crear `sentinelhub-secrets_.txt`:

```
tu-client-id
tu-client-secret
```

**Obtener credenciales:**
1. Crear cuenta en [Sentinel Hub](https://www.sentinel-hub.com/)
2. Dashboard → User Settings → OAuth clients
3. "+ New OAuth client"
4. Copiar Client ID y Client Secret

### Paso 5: Descargar Imágenes Satelitales

```bash
# Descarga automática de 3 zonas (recomendado)
poetry run python scripts/redownload_with_recent_dates.py

# O por zona individual
poetry run python scripts/download_hls_image.py --zone mexicali
poetry run python scripts/download_hls_image.py --zone bajio
poetry run python scripts/download_hls_image.py --zone sinaloa
```

**⚠️ Importante:** Las imágenes se guardan en `img/sentinel2/mexico/{zone}/hls_image.npy`

### Paso 6: Verificar Instalación

```bash
# Verificar PyTorch + CUDA
poetry run python -c "import torch; print(f'PyTorch: {torch.__version__}'); print(f'CUDA: {torch.cuda.is_available()}')"

# Verificar Prithvi
poetry run python -c "from src.models.prithvi_loader import load_prithvi_model; print('Prithvi OK')"

# Verificar imágenes (Windows)
dir img\sentinel2\mexico\*\*.npy

# Verificar imágenes (Linux/Mac)
ls -lh img/sentinel2/mexico/*/hls_image.npy
```

---

## 💻 Uso del Sistema

### Opción 1: Notebook Principal (Recomendado)

El notebook contiene **todo el análisis completo** con 15+ secciones:

```bash
# Iniciar Jupyter
poetry run jupyter notebook

# Abrir: notebooks/region_growing_equipo24_v2.ipynb
```

**Contenido del notebook:**
1. Resumen Ejecutivo
2. Introducción y Estado del Arte
3. Fundamentos Teóricos (NDVI, Region Growing, Sentinel-2)
4. Setup e Instalación
5. Descarga y Preparación de Datos
6. Método 1: Region Growing Clásico
7. Método 2: MGRG Semántico
8. Comparativa A/B (Classic RG vs MGRG)
9. Métricas Cuantitativas
10. Clasificación Semántica (6 clases)
11. Cross-Validation con Dynamic World
12. Análisis de Sensibilidad
13. Casos de Fallo Documentados
14. Pipeline End-to-End
15. Discusión y Conclusiones

### Opción 2: Scripts Individuales

```bash
# Generar segmentaciones
poetry run python scripts/generate_segmentations.py

# Comparar zonas
poetry run python scripts/compare_zones.py

# Analizar región específica
poetry run python scripts/analyze_region.py
```

### Opción 3: Uso Programático

```python
from src.algorithms.classic_region_growing import ClassicRegionGrowing
from src.algorithms.semantic_region_growing import SemanticRegionGrowing
from src.features.ndvi_calculator import calculate_ndvi
import numpy as np

# Cargar imagen
hls_image = np.load("img/sentinel2/mexico/mexicali/hls_image.npy")

# Calcular NDVI
ndvi = calculate_ndvi(hls_image[:,:,3], hls_image[:,:,2])  # NIR, Red

# Classic Region Growing
classic_rg = ClassicRegionGrowing(threshold=0.1, min_region_size=50)
labeled, num_regions, regions_info = classic_rg.segment(ndvi)

print(f"Classic RG: {num_regions} regiones")

# MGRG (requiere embeddings de Prithvi)
from src.models.prithvi_loader import load_prithvi_model, extract_embeddings

encoder = load_prithvi_model()
embeddings = extract_embeddings(encoder, hls_image)

mgrg = SemanticRegionGrowing(threshold=0.85, use_smart_seeds=True, n_clusters=5)
labeled_mgrg, num_mgrg, regions_mgrg = mgrg.segment(embeddings)

print(f"MGRG: {num_mgrg} regiones")
```

---

## 🌎 Zonas de Estudio

### 1. Valle de Mexicali (Baja California)

- **Coordenadas**: 32.4°N - 32.5°N, 115.3°W - 115.4°W
- **Características**: Agricultura intensiva de riego en clima árido
- **Cultivos**: Trigo, algodón, alfalfa
- **Clima**: Árido desértico
- **Resultados**:
  - Classic RG: 207 regiones, 72.5% coherencia
  - MGRG: 24 regiones, 94.2% coherencia (+9% mIoU)

### 2. El Bajío (Guanajuato)

- **Coordenadas**: 20.8°N - 20.9°N, 101.4°W - 101.5°W
- **Características**: Región agrícola diversificada en altiplano
- **Cultivos**: Sorgo, maíz, hortalizas
- **Clima**: Templado subhúmedo
- **Resultados**:
  - Classic RG: 775 regiones, 65.3% coherencia
  - MGRG: 10 regiones, 98.1% coherencia (+7620% mIoU)

### 3. Valle de Culiacán (Sinaloa)

- **Coordenadas**: 24.7°N - 24.8°N, 107.4°W - 107.5°W
- **Características**: Agricultura de exportación tecnificada
- **Cultivos**: Tomate, chile, maíz
- **Clima**: Tropical seco
- **Resultados**:
  - Classic RG: 934 regiones, 68.7% coherencia
  - MGRG: 19 regiones, 96.8% coherencia (+31850% mIoU)

---

## 📖 Referencias

### Foundation Models

1. Jakubik, J., et al. (2024). "Foundation models for generalist geospatial AI". *arXiv:2310.18660v2*.
2. Cong, Y., et al. (2022). "SatMAE: Pre-training transformers for satellite imagery". *NeurIPS 2022*.

### Region Growing y Segmentación

3. Adams, R., & Bischof, L. (1994). "Seeded region growing". *IEEE TPAMI*, 16(6), 641-647.
4. Ghamisi, P., et al. (2022). "Consistency-regularized region-growing network". *IEEE TIP*, 31, 5038-5051.
5. Ma, L., et al. (2024). "Deep learning meets OBIA in remote sensing". *ISPRS JPRS*, 195, 428-449.

### NDVI e Índices Espectrales

6. Tucker, C.J. (1979). "Red and photographic infrared linear combinations". *RSE*, 8(2), 127-150.
7. Rouse, J., et al. (1974). "Monitoring vegetation systems in the Great Plains with ERTS". *NASA SP*, 351, 309.

### Sentinel-2 y Validación

8. Drusch, M., et al. (2012). "Sentinel-2: ESA's Optical High-Resolution Mission". *RSE*, 120, 25-36.
9. Brown, C.F., et al. (2022). "Dynamic World". *Scientific Data*, 9(1), 251.

### Recursos Online

- **Sentinel Hub**: https://www.sentinel-hub.com/
- **Prithvi Model**: https://huggingface.co/ibm-nasa-geospatial/Prithvi-EO-1.0-100M
- **Dynamic World**: https://www.dynamicworld.app/

---

## 📝 Notas Finales

### Contribuciones Principales

- ✅ Primera aplicación de Prithvi-EO para Region Growing
- ✅ Semillas inteligentes con K-Means (reduce 97.5%)
- ✅ Clasificación zero-shot de 6 clases LULC
- ✅ Validación cuantitativa con Dynamic World
- ✅ Análisis comparativo exhaustivo

### Limitaciones

1. **Resolución**: 10m/píxel insuficiente para parcelas <0.5 ha
2. **Nubes**: Análisis poco confiable con >50% cobertura
3. **Temporalidad**: Sentinel-2 pasa cada 5 días
4. **Clasificación**: 70-75% agreement (fine-tuning → 80-85%)
5. **GPU**: MGRG requiere GPU (~2-3 min/zona)

### Licencia

- **Sentinel-2**: ESA - Copernicus License
- **Prithvi**: NASA/IBM - Apache 2.0
- **Dynamic World**: Google - CC-BY-4.0
- **Código**: MIT License

### Cita Sugerida

```
Bocanegra, C.A., Zizumbo, A.J., Vázquez, L.S., & Oviedo, E. (2025).
Segmentación Semántica Basada en Region Growing Aplicada a la Percepción Remota Agrícola.
Tecnológico de Monterrey, Maestría en Inteligencia Artificial Aplicada.
```

---

**Institución**: Tecnológico de Monterrey  
**Programa**: Maestría en Inteligencia Artificial Aplicada  
**Materia**: Visión Computacional  
**Profesor**: Gilberto Ochoa  
**Fecha**: 15 de Noviembre del 2025
