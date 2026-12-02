# Metro-CDMX-ACO | Optimización de rutas mediante colonia de hormigas

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualización-blue)
![ACO](https://img.shields.io/badge/Algoritmo-ACO-green)
![Estado](https://img.shields.io/badge/Estado-Completado-success)

## Descripción del proyecto

Implementación del algoritmo de Optimización por Colonia de Hormigas (Ant Colony Optimization, ACO) para encontrar rutas eficientes dentro de la red del Metro de la Ciudad de México.

El proyecto combina teoría de grafos, optimización combinatoria, métodos probabilísticos e inteligencia de enjambre para resolver un problema de búsqueda de rutas que considera tanto la distancia recorrida como el número de transbordos.

Los resultados obtenidos mediante ACO se comparan con el algoritmo de Dijkstra para evaluar la calidad de las soluciones encontradas.

## Objetivos

- Representar la red del Metro mediante un grafo ponderado.
- Construir un grafo expandido que permita identificar los cambios de línea.
- Formular una función objetivo que considere distancias y transbordos.
- Implementar ACO desde sus fundamentos matemáticos.
- Analizar el comportamiento de las feromonas y la convergencia.
- Validar experimentalmente las soluciones mediante Dijkstra.
- Evaluar la estabilidad del algoritmo con diferentes semillas aleatorias.

## Resultados principales

| Indicador | Resultado |
|---|---:|
| Líneas modeladas | 12 |
| Estaciones únicas | 163 |
| Estaciones de correspondencia | 28 |
| Nodos del grafo expandido | 195 |
| Conexiones totales | 220 |
| Conexiones de viaje | 183 |
| Conexiones de transbordo | 37 |
| Iteraciones por experimento | 50 |
| Hormigas por iteración | 100 |
| Experimentos que alcanzaron el óptimo | 10/10 |
| Diferencia respecto a Dijkstra | 0 % |

## Modelado matemático

### Representación mediante teoría de grafos

La red del Metro se representa mediante un grafo ponderado:

$$G=(V,E)$$

Donde:

- $V$ representa el conjunto de nodos.
- $E$ representa las conexiones entre nodos.

Para distinguir los desplazamientos dentro de una línea de los cambios entre líneas, se construye un grafo expandido en el que cada nodo se representa mediante:

$$(estación,\ línea)$$

Cada conexión contiene dos atributos: distancia recorrida y número de transbordos.

Esta representación permite contabilizar explícitamente los cambios de línea durante la búsqueda.

El grafo fue validado mediante la comprobación de conexiones bidireccionales, consistencia de pesos y conectividad mediante DFS.

### Función objetivo

Se busca minimizar el costo combinado de una ruta:

$$C(R)=D(R)+\lambda T(R)$$

Donde:

- $R$: ruta entre la estación de origen y destino.
- $D(R)$: distancia total recorrida en metros.
- $T(R)$: número de transbordos.
- $\lambda$: penalización por transbordo.

Para los experimentos se utilizó:

$$\lambda=600$$

Cada transbordo añade una penalización de 600 metros equivalentes al costo total. Este parámetro es experimental y puede modificarse para representar diferentes preferencias de viaje.

## Optimización por colonia de hormigas

ACO es una metaheurística inspirada en el comportamiento colectivo de las hormigas y su capacidad para encontrar caminos mediante el intercambio indirecto de información a través de feromonas.

### Información heurística

El atractivo de una conexión se calcula mediante:

$$\eta_{ij}=\frac{1}{d_{ij}+\lambda t_{ij}}$$

Donde $d_{ij}$ representa la distancia de la conexión y $t_{ij}$ indica si existe un cambio de línea.

### Probabilidad de transición

La probabilidad de seleccionar el siguiente nodo se determina mediante:

$$P_{ij}=\frac{\tau_{ij}^{\alpha}\eta_{ij}^{\beta}}{\sum_{k\in N_i}\tau_{ik}^{\alpha}\eta_{ik}^{\beta}}$$

Donde:

- $\tau_{ij}$: cantidad de feromona.
- $\eta_{ij}$: atractivo heurístico.
- $\alpha$: influencia de las feromonas.
- $\beta$: influencia de la heurística.
- $N_i$: conjunto de vecinos disponibles que no han sido visitados.

### Actualización de feromonas

Al finalizar cada iteración se realiza la evaporación y el depósito de feromonas.

$$\tau_{ij}\leftarrow(1-\rho)\tau_{ij}+\Delta\tau_{ij}$$

Cada hormiga que alcanza el destino deposita sobre las conexiones recorridas una cantidad proporcional a la calidad de su solución:

$$\Delta\tau^{(h)}=\frac{Q}{C(R_h)}$$

De esta manera, las rutas de menor costo reciben un mayor refuerzo.

### Parámetros utilizados

| Parámetro | Valor |
|---|---:|
| Feromona inicial $\tau_0$ | 1.0 |
| Influencia de feromonas $\alpha$ | 1 |
| Influencia heurística $\beta$ | 2 |
| Tasa de evaporación $\rho$ | 0.1 |
| Constante de depósito $Q$ | 1000 |
| Penalización por transbordo $\lambda$ | 600 |
| Número de hormigas | 100 |
| Número de iteraciones | 50 |

## Caso de estudio: Cuatro Caminos – Pantitlán

Se seleccionó una ruta entre dos estaciones terminales de la red del Metro.

La mejor solución encontrada utiliza la Línea 2 desde Cuatro Caminos hasta Pino Suárez, donde se realiza un transbordo hacia la Línea 1 para continuar hasta Pantitlán.

**Cuatro Caminos (L2) → Pino Suárez (L2) → Pino Suárez (L1) → Pantitlán (L1)**

| Indicador | Resultado |
|---|---:|
| Distancia recorrida | 16,030 m |
| Transbordos | 1 |
| Penalización | 600 m equivalentes |
| Costo total | 16,630 m equivalentes |
| Nodos recorridos | 24 |

El costo obtenido fue:

$$C(R)=16030+600(1)=16630$$

## Análisis de convergencia

![Convergencia del algoritmo ACO](images/convergencia_aco.png)

El algoritmo encontró un costo de 16,630 desde la primera iteración y mantuvo este valor como el mejor costo acumulado durante las 50 iteraciones.

Las fluctuaciones del mejor costo por iteración reflejan la naturaleza probabilística del algoritmo y la exploración de diferentes rutas.

## Evolución de hormigas exitosas

![Evolución de hormigas exitosas](images/evolucion_hormigas.png)

La proporción de hormigas que alcanzaron el destino aumentó del 17 % en la primera iteración al 83 % en la última, lo que representa un incremento de 66 puntos porcentuales.

Este comportamiento sugiere que la actualización de feromonas favoreció la construcción de rutas completas conforme avanzaron las iteraciones.

Una ruta exitosa no necesariamente corresponde a una solución óptima.

## Validación mediante Dijkstra

Para comprobar la calidad de las soluciones, se implementó el algoritmo de Dijkstra utilizando una cola de prioridad y la misma función objetivo.

| Indicador | ACO | Dijkstra |
|---|---:|---:|
| Distancia | 16,030 m | 16,030 m |
| Transbordos | 1 | 1 |
| Costo total | 16,630 | 16,630 |

La diferencia relativa respecto al costo óptimo fue:

$$\frac{C_{ACO}-C_{Dijkstra}}{C_{Dijkstra}}\times100=0\%$$

ACO encontró una solución óptima para el caso de estudio bajo el modelo matemático utilizado.

## Evaluación de estabilidad

Se realizaron diez experimentos independientes, utilizando semillas aleatorias del 42 al 51 y reiniciando las feromonas antes de cada ejecución.

| Semilla | Mejor costo | Hormigas exitosas al finalizar |
|---|---:|---:|
| 42 | 16,630 | 83 |
| 43 | 16,630 | 65 |
| 44 | 16,630 | 75 |
| 45 | 16,630 | 80 |
| 46 | 16,630 | 79 |
| 47 | 16,630 | 76 |
| 48 | 16,630 | 72 |
| 49 | 16,630 | 66 |
| 50 | 16,630 | 56 |
| 51 | 16,630 | 83 |

Las diez ejecuciones alcanzaron el mismo costo óptimo. Sin embargo, estos resultados experimentales no constituyen una garantía de optimalidad para cualquier configuración o ruta.

## Tecnologías y herramientas

- Python 3.13
- Jupyter Notebook
- Matplotlib
- random
- heapq
- Git y GitHub

Los algoritmos fueron implementados directamente en Python, sin utilizar bibliotecas especializadas en optimización de grafos.

## Estructura del repositorio

```
Metro-CDMX-ACO/
├── ACO_Metro_CDMX.ipynb
├── images/
│   ├── convergencia_aco.png
│   └── evolucion_hormigas.png
├── requirements.txt
├── .gitignore
└── README.md
```

El notebook contiene el desarrollo matemático, la implementación, las pruebas, las visualizaciones y las conclusiones del proyecto.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/alanccamet/Metro-CDMX-ACO.git
cd Metro-CDMX-ACO
```

### 2. Crear un entorno virtual

```bash
python3 -m venv .venv
```

Activación en macOS o Linux:

```bash
source .venv/bin/activate
```

Activación en Windows:

```bash
.venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Abrir el notebook

```bash
jupyter notebook
```

Abrir `ACO_Metro_CDMX.ipynb` y ejecutar las celdas en orden.

## Limitaciones y trabajo futuro

- El valor de penalización por transbordo es experimental.
- No se consideran tiempos de espera, saturación, velocidad de los trenes ni interrupciones del servicio.
- Los resultados corresponden a la representación estática de la red utilizada en el notebook.
- ACO no garantiza encontrar siempre una solución óptima.
- Para este problema con pesos no negativos, Dijkstra permite obtener una solución exacta; el propósito de ACO es estudiar el comportamiento de una metaheurística.
- Se propone evaluar diferentes combinaciones de origen y destino.
- Se propone realizar un análisis de sensibilidad de los parámetros de ACO y de la penalización por transbordo.

## Conclusiones

La optimización por colonia de hormigas permitió encontrar rutas eficientes dentro del grafo del Metro, incorporando tanto la distancia recorrida como el número de transbordos.

La comparación con Dijkstra permitió verificar la optimalidad de la solución obtenida para el caso de estudio.

El proyecto demuestra la aplicación de herramientas matemáticas y computacionales para formular, implementar y evaluar soluciones a problemas de optimización combinatoria.

## Autor

**Alan Castillo Camet** — [GitHub](https://github.com/alanccamet)

Universidad Nacional Autónoma de México (UNAM)  
Facultad de Estudios Superiores Acatlán  
Licenciatura en Matemáticas Aplicadas y Computación

Proyecto desarrollado en la asignatura de Sistemas Inteligentes.

## Origen del proyecto

Este proyecto fue desarrollado originalmente dentro del repositorio académico [sistemas-inteligentes](https://github.com/alanccamet/sistemas-inteligentes).

Posteriormente se extrajo a un repositorio independiente, conservando la información de autoría y el historial correspondiente al proyecto, con el propósito de presentar de manera especializada su desarrollo matemático y computacional.