# data_seia

## Descripción
Proyecto para la automatización de descarga y procesamiento de datos del SEIA (Sistema de Evaluación de Impacto Ambiental).

## Stack técnico
- Lenguajes: Python, YAML, Markdown
- Librerías: pandas==1.0.3, selenium, requests, xlrd==1.2.0, openpyxl==3.0.3, wget, bs4, datetime, lxml

## Estructura del proyecto
```
data_seia/
├── Legacy/          # Archivos heredados (696 elementos)
├── data/            # Datos del proyecto (345 elementos)
├── .github/         # Configuración de GitHub
│   └── workflows/   # Workflows de CI/CD
├── Consolidado/     # Directorio para consolidados
├── referenciaSEIA.xlsx  # Referencia de datos SEIA
├── .gitattributes   # Atributos de Git
├── requirements.txt # Dependencias del proyecto
├── automatizacion.py # Script principal de automatización
└── README.md        # Documentación del proyecto
```

## Requisitos
- Python 3.x
- Dependencias listadas en requirements.txt

## Instalación
```bash
pip install -r requirements.txt
```

## Ejecución
El script principal `automatizacion.py` contiene las funciones:
- `getURL`: Para obtener URLs
- `proceso`: Para procesar datos

Ejecutar el script:
```bash
python automatizacion.py
```

## Despliegue
El proyecto utiliza GitHub Actions con workflows definidos en:
- `.github/workflows/main.yml`
- `.github/workflows/readme.yml`

## Flujo de funcionamiento
1. Descarga de datos mediante requests y selenium
2. Procesamiento de datos con pandas
3. Generación de reportes en formato Excel
4. Exportación de resultados a archivos xlsx

## Limitaciones conocidas
- El procesamiento depende de la estructura actual del sitio SEIA
- Requiere autenticación para ciertas operaciones (configuración en workflow)
