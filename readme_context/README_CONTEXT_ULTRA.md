# PROJECT EVIDENCE CONTEXT
PROJECT=target
FILES=1049
GENERATED=2026-08-31T01:15:54.707300

## EVIDENCE_POLICY

This context contains repository evidence.
Signals are not guaranteed business features.
Do not infer unsupported functionality.
Prefer explicit files, dependencies and source evidence.
If evidence is insufficient, omit the claim.

## STACK
LANG=YAML,Markdown,Text,Python
TECH=Pandas[high]

## PYTHON_DEPENDENCIES
pandas==1.0.3,selenium,requests,xlrd==1.2.0,openpyxl==3.0.3,wget,bs4,datetime,lxml

## STRUCTURE
ROOTS=Legacy(696),data(345),.github(2),referenciaSEIA.xlsx(1),.gitattributes(1),README.md(1),requirements.txt(1),automatizacion.py(1),Consolidado(1)

## KEY_FILES
requirements.txt,README.md,.github/workflows/main.yml,.github/workflows/readme.yml

## CAPABILITY_SIGNALS
Autenticación [confidence=low]
  auth [.github/workflows/main.yml:45]
Exportación [confidence=low]
  xlsx [automatizacion.py:45]
  excel [automatizacion.py:45]
Carga de archivos [confidence=low]
  file [automatizacion.py:62]
  file [.github/workflows/main.yml:39]
Reportes / analítica [confidence=low]
  report [automatizacion.py:12]
  reporte [automatizacion.py:12]
Procesamiento de datos [confidence=low]
  pandas [requirements.txt:1]
  pandas [automatizacion.py:3]
  dataframe [automatizacion.py:39]

## PYTHON
automatizacion.py|F=getURL,proceso|I=requests,json,pandas,sys,bs4,shutil,datetime,os

## EXISTING_README
# data_seia

## DEPLOYMENT_FILES
.github/workflows/main.yml,.github/workflows/readme.yml

## README_RULES

Generate README.md only from repository evidence.
Do not invent features.
Do not invent technologies.
Do not invent endpoints.
Do not invent database tables.
Do not invent environment variables.
Do not invent commands.
Do not infer production architecture from filenames alone.
Treat capability signals as signals, not confirmed features.
Prefer explicit source evidence.
Omit unsupported sections.