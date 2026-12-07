# TDS115 — Proyecto 9: Comparador de suavizado para sensores

## Descripción
Proyecto final de Tratamiento Digital de Señales (TDS115). Comparación reproducible de filtros **media móvil, IIR de primer orden y FIR con ventana Hamming** sobre una serie histórica real de temperatura de San Salvador, El Salvador.

**Estado del repositorio:** Fase 1 — propuesta (los resultados y el código de las siguientes fases están pendientes).

## Objetivo
Diseñar y comparar en Python tres métodos de suavizado sobre una serie histórica real de 336 valores 
horarios de temperatura de San Salvador, cuantificando la reducción del ruido añadido y el retardo de 
cada filtro mediante dos mediciones verificables

## Datos y procedencia
- Fuente: Open-Meteo, Historical Weather API: https://open-meteo.com/en/docs/historical-weather-api
- Variable: `temperature_2m` (temperatura del aire a 2 m, °C)
- Ubicación aproximada: San Salvador (13.6929, -89.2182)
- Período: 2026-10-01 al 2026-10-14, ambos inclusive (336 horas)
- Datos meteorológicos históricos de modelos/reanálisis; **no equivalen a lecturas directas del sensor**.
- Endpoint de consulta propuesto:

```text
https://archive-api.open-meteo.com/v1/archive?latitude=13.6929&longitude=-89.2182&start_date=2026-10-01&end_date=2026-10-14&hourly=temperature_2m&timezone=America%2FEl_Salvador&models=era5
```

## Parámetros preliminares
| Parámetro | Valor |
| --- | --- |
| Intervalo de muestras | 1 h |
| Frecuencia de muestreo | 1/3600 Hz |
| Representación virtual | 12 bits en 0–50 °C, solo simulación |
| Ruido agregado | N(0, 0.6²) °C, semilla 115 |
| Media móvil | 5 muestras |
| IIR de primer orden | alpha = 0.35 |
| FIR con ventana Hamming | 7 coeficientes, normalizados a suma 1 |

## Dos mediciones
1. **Ruido residual:** RMS de la diferencia entre las salidas con y sin ruido conocido; expresar la reducción en %.
2. **Retardo:** cruce al 50 % de un escalón conocido, en horas. Referencias previstas: 2 h (media móvil), 1 h (IIR) y 3 h (FIR).

## Archivos previstos
```text
tds115-proyecto9-suavizado/
├── README.md
├── documentos/
│   └── Fase_1_Proyecto_9_TDS115.docx
├── presentaciones/
│   └── Pitch_Fase_1_Proyecto_9_TDS115.pptx
├── datos/                 # CSV real (fase 2)
├── notebooks/             # Colab de diseño y validación (fases 2 y 3)
└── resultados/            # Tablas y gráficas (fase 3)
```

## Cronograma
- Semana 1: propuesta, fuente de datos, pitch de 3 minutos, README y repositorio.
- Semana 2: teoría, bibliografía IEEE, primer código funcional y gráficos.
- Semana 3: datos reales, dos validaciones, artículo IMRDB y defensa.

## Integrantes
- [RUENDY JOSUÉ GRANADOS LÓPEZ				 GL19016 ]
- [CARLOS ALEJANDRO JIMÉNEZ MARTÍNEZ 	     JM21009 ]
- [HERBERT ENRIQUE GOMEZ NUÑEZ 				 GN21001 ]

**Trabajo compartido:** los tres integrantes intervienen en diseño, código, mediciones y redacción; cualquiera debe poder explicar todo el proyecto.

## Licencia y atribución
Atribuir los datos a Open-Meteo y sus fuentes meteorológicas conforme a las condiciones de uso publicadas. Conservar la versión y fecha de descarga cuando se obtenga el archivo.
---

## FASE 2 — SIMULACIÓN Y COMPARACIÓN DE FILTROS DIGITALES

### Descripción

Se implementó en Python con SciPy un comparador de tres filtros
digitales para el suavizado de señales de temperatura:

- Media móvil de 5 muestras.
- Filtro IIR de primer orden (α = 0.35).
- Filtro FIR de 7 coeficientes con ventana Hamming.

La simulación utiliza 336 muestras de temperatura y ruido gaussiano
artificial de desviación estándar de 0.6 °C, con semilla 115.



### Gráficas de simulación

#### Figura 1. Temperatura de referencia y señal con ruido

![Temperatura con ruido](fig1_entrada.png)

#### Figura 2. Comparación de los filtros digitales

![Comparación de filtros](fig2_filtros.png)

#### Figura 3. Respuesta al escalón y retardo de detección

![Respuesta al escalón](fig3_escalon.png)

#### Figura 4. Reducción porcentual del ruido

![Reducción del ruido](fig4_reduccion.png)

### Resultados

Los filtros se evalúan mediante dos indicadores:

1. Reducción porcentual del ruido residual mediante RMS.
2. Retardo de detección frente a un escalón de temperatura.

[Consultar resultados numéricos](resultados/resultados_comparativos.csv)

## ARTÍCULO IEEE — FASE 2

### Comparador de suavizado para sensores de temperatura

El artículo técnico de la Fase 2 presenta los fundamentos
teóricos, el estado del arte, la metodología y la simulación
de tres filtros digitales: media móvil, IIR y FIR.

### Documento IEEE

📄 **[VER Y DESCARGAR ARTÍCULO IEEE — FASE 2](FASE_02_TDS.pdf)**

### Implementación en Python

💻 **[VER CÓDIGO DE SIMULACIÓN](comparador_fase2.py)**

El proyecto utiliza Python y SciPy para comparar la reducción
del ruido y el retardo de detección en señales de temperatura.

### Observaciones

Los registros históricos de Open-Meteo corresponden a estimaciones
meteorológicas y no a mediciones directas de un sensor físico.

El ruido se incorpora artificialmente para evaluar la capacidad
de los filtros digitales.

El proyecto no constituye una calibración física de sensores.

---
# FASE 3 — RESULTADOS FINALES
# PROYECTO FINAL TDS115 
## Comparador de suavizado para sensores de temperatura

**Universidad de El Salvador**  
Facultad de Ingeniería y Arquitectura  
Escuela de Ingeniería Eléctrica  
Tratamiento Digital de la Señal — TDS115  
Ciclo II — 2026

---

## 1. DESCRIPCIÓN DEL PROYECTO

El presente proyecto desarrolla una comparación de tres métodos
de suavizado digital aplicados a registros históricos de
temperatura ambiental de San Salvador, El Salvador.

Se implementaron filtros de media móvil, IIR de primer orden
y FIR con ventana Hamming mediante Python y SciPy.

El estudio evalúa la reducción del ruido, el retardo de
detección y el error total introducido por cada filtro.

La investigación utiliza 336 registros horarios de temperatura,
obtenidos del modelo de reanálisis ERA5 mediante Open-Meteo.

---

## 2. OBJETIVO GENERAL

Diseñar, implementar y comparar tres métodos de suavizado
digital aplicados a registros históricos de temperatura,
cuantificando la reducción del ruido añadido y el retardo
introducido por cada filtro.

---

## 3. DOCUMENTOS OFICIALES DE LA FASE 3

### Artículo científico IEEE

El artículo presenta los fundamentos matemáticos,
la metodología, las simulaciones, los resultados
experimentales y las conclusiones del proyecto.

📄 **[VER ARTÍCULO IEEE — FASE 3](../Articulo_Fase3_TDS115.pdf)**

### Presentación final actualizada — Fase 3

La presentación final del proyecto contiene 16 diapositivas
principales y 2 anexos técnicos.

Se desarrollan los fundamentos del procesamiento digital,
el diseño de los filtros de media móvil, IIR y FIR,
la implementación en Python, las simulaciones y los
resultados obtenidos.

📊 **[VER PRESENTACIÓN FINAL COMPLETA — FASE 3](../TDS115_Fase_3_PRESENTACIONES_completa.pptx)**

---

## 4. CÓDIGO Y SIMULACIÓN EN GOOGLE COLAB

La implementación computacional se desarrolló utilizando:

- Python
- NumPy
- SciPy
- pandas
- Matplotlib
- Google Colab

El código permite realizar la adquisición de datos,
generación de ruido, aplicación de filtros y evaluación
de las mediciones.

### Simulación en Google Colab

🔗 **[ABRIR SIMULACIÓN COMPLETA EN GOOGLE COLAB](https://colab.research.google.com/drive/1HYsn0eoPrWsG8u3jJvbnKcEurl2uMF9-?usp=sharing#scrollTo=b2a9175e)**

### Código fuente Python

El código fuente de la Fase 3 corresponde al archivo:

`fase3_comparador.py`

Este archivo debe incorporarse a la carpeta Fase_3
para permitir su consulta y ejecución independiente.

---

## 5. DATOS Y PARÁMETROS DE SIMULACIÓN

| Parámetro | Valor |
|---|---|
| Fuente | Open-Meteo, ERA5 |
| Ubicación | San Salvador, El Salvador |
| Variable | Temperatura del aire a 2 m |
| Período | 1–14 de octubre de 2026 |
| Número de muestras | 336 |
| Frecuencia de muestreo | 1 muestra/hora |
| Frecuencia de Nyquist | 0.5 ciclos/h |
| Ruido añadido | Gaussiano blanco |
| Desviación estándar | 0.6 °C |
| Semilla aleatoria | 115 |
| Cuantificación virtual | 12 bits |
| Rango de cuantificación | 0–50 °C |

---

## 6. FILTROS DIGITALES IMPLEMENTADOS

### Filtro de media móvil

- Número de muestras: M = 5.
- Orden del filtro: 4.
- Estructura causal.
- Promedio aritmético de cinco muestras consecutivas.

### Filtro IIR de primer orden

- Orden del filtro: 1.
- Coeficiente de suavizado: α = 0.35.
- Estructura recursiva.
- Utiliza la entrada actual y la salida anterior.

### Filtro FIR con ventana Hamming

- Número de coeficientes: 7.
- Orden del filtro: 6.
- Frecuencia de corte: 0.125 ciclos/h.
- Diseño mediante scipy.signal.firwin.
- Coeficientes normalizados.

---

## 7. METODOLOGÍA DE EVALUACIÓN

Se utilizaron dos mediciones principales.

### Medición 1. Reducción del ruido residual

Se compara la señal de temperatura contaminada
con ruido artificial y la señal de referencia,
después de aplicar cada filtro.

La reducción se expresa mediante el porcentaje
de disminución del valor RMS del ruido.

### Medición 2. Retardo de detección

Se aplica un escalón sintético de temperatura
de 25 °C a 28 °C.

El retardo corresponde al tiempo necesario para
alcanzar el 50 % del cambio aplicado, equivalente
a una temperatura de 26.5 °C.

También se realiza un análisis complementario
del error total frente a la señal de referencia.

---

## 8. RESULTADOS FINALES

### Reducción porcentual del ruido

| Filtro digital | Semilla 115 | Promedio de 500 ensayos |
|---|---:|---:|
| Media móvil | 62.44 % | 55.23 % |
| IIR de primer orden | 58.55 % | 53.90 % |
| FIR con Hamming | 56.39 % | 49.44 % |

Los resultados muestran que el filtro de media
móvil obtuvo la mayor reducción promedio del ruido
entre las tres configuraciones evaluadas.

### Retardo de detección

| Filtro digital | Retardo |
|---|---:|
| Media móvil | 2 h |
| IIR | 1 h |
| FIR Hamming | 3 h |

El filtro IIR presentó el menor retardo al alcanzar
el 50 % del cambio de temperatura.

### Error total frente a la referencia

| Señal | Error RMS |
|---|---:|
| Señal sin filtrar | 0.571 °C |
| Media móvil | 1.38 °C |
| IIR | 1.10 °C |
| FIR Hamming | 2.05 °C |

Aunque los filtros redujeron el ruido,
también introdujeron distorsión y retardo.

Con el nivel de ruido estudiado, la señal
sin filtrar presentó el menor error total.

---

## 9. ANÁLISIS COMPLEMENTARIO

Se realizó un barrido de parámetros para evaluar
el compromiso entre suavizado y retardo.

Se modificaron:

- Número de muestras de la media móvil.
- Coeficiente de suavizado del filtro IIR.
- Número de coeficientes del filtro FIR.

El ajuste IIR con α = 0.70 presentó un error
medio de 0.55 °C, frente a 0.60 °C de la señal
sin filtrar, en el barrido de 200 realizaciones.

También se determinaron los umbrales de ruido
a partir de los cuales resulta conveniente
aplicar los filtros en la serie estudiada.

---

## 10. REPRODUCCIÓN DE LA SIMULACIÓN

Para reproducir el proyecto:

1. Abrir el enlace de Google Colab.
2. Verificar que se utilicen los datos reales ERA5.
3. Ejecutar todas las celdas.
4. Revisar las tablas de resultados.
5. Analizar las gráficas generadas.
6. Descargar los archivos de simulación.

El programa permite generar las señales procesadas,
las métricas de evaluación y las figuras utilizadas
para el análisis del proyecto.

---

## 11. LIMITACIONES

Los datos utilizados corresponden a un reanálisis
meteorológico y no a mediciones directas de
un sensor físico.

El ruido incorporado es artificial y responde
a un modelo gaussiano blanco.

El proyecto constituye una aplicación académica
de tratamiento digital de señales y no representa
un procedimiento de calibración metrológica.

---

## 12. CONCLUSIONES

Los tres filtros digitales permitieron reducir
las perturbaciones añadidas a los registros
históricos de temperatura.

La media móvil presentó la mayor reducción
promedio del ruido, mientras que el filtro IIR
alcanzó el menor retardo de detección.

Sin embargo, con los parámetros iniciales,
los tres filtros incrementaron el error total
respecto de la señal de referencia.

Por tanto, la selección del filtro debe considerar
el compromiso entre reducción de ruido, retardo
y conservación de las variaciones térmicas.

---

## 13. INTEGRANTES

| Nombre | Carnet |
|---|---|
| Ruendy Josué Granados López | GL19016 |
| Carlos Alejandro Jiménez Martínez | JM21009 |
| Herbert Enrique Gómez Núñez | GN21001 |

**Docente:** Lic. José Antonio Fuentes Velásquez.

**Universidad de El Salvador — Ciclo II 2026**

---

## 14. REFERENCIAS Y ATRIBUCIÓN

Los registros meteorológicos utilizados proceden
de Open-Meteo, mediante el modelo de reanálisis ERA5.

Documentación oficial:

https://open-meteo.com/en/docs/historical-weather-api

El procesamiento digital se realizó mediante
Python, NumPy, SciPy, pandas y Matplotlib.

---
