# Simulación de Pago de Parqueadero 🅿️

**Aplicación de Teoría de Colas en un Sistema de Pago de Parqueadero**

## 📋 Descripción del Proyecto

Este proyecto implementa una **simulación de un sistema de pago de parqueadero** utilizando la **teoría de colas (Queueing Theory)** como fundamento matemático. El objetivo es analizar y optimizar el comportamiento de las colas de vehículos en los sistemas de pago, evaluando métricas de desempeño como tiempo de espera, utilización del servicio y capacidad del sistema.

### Conceptos Aplicados

- **Teoría de Colas**: Modelos matemáticos para analizar sistemas de espera
- **Procesos Estocásticos**: Llegada aleatoria de vehículos y tiempos de servicio variables
- **Simulación de Eventos Discretos**: Modelamiento del sistema en tiempo discreto
- **Análisis de Rendimiento**: Evaluación de KPIs del sistema de pago

## 👥 Integrantes del Proyecto

| Integrante | Rol |
|-----------|-----|
| **Lady Laura Olmos Contreras** | Desarrolladora |
| **Jorge Andrés Hernández Campos** | Desarrollador |
| **Juan Felipe Parra** | Desarrollador |

## 🎓 Contexto Académico

- **Tipo**: Actividad del Curso de Simulación
- **Institución**: [Nombre de la institución]
- **Fecha**: 2026

## 🚀 Características Principales

- [x] Modelamiento de llegada de vehículos (distribución Poisson)
- [x] Simulación de tiempos de servicio (distribución exponencial)
- [x] Implementación de modelo de cola M/M/c (c servidores)
- [x] Cálculo de métricas de rendimiento
- [x] Visualización de resultados
- [x] Análisis comparativo de diferentes configuraciones

## 📊 Métricas Analizadas

- **Tiempo promedio en cola**: Tiempo medio que espera un vehículo antes de ser atendido
- **Tiempo promedio en el sistema**: Tiempo total que invierte un vehículo en el sistema
- **Número promedio de vehículos en cola**: Cantidad media de vehículos esperando
- **Número promedio de vehículos en el sistema**: Cantidad media de vehículos en todo el sistema
- **Utilización del servidor**: Porcentaje de tiempo que el sistema está ocupado
- **Probabilidad de espera**: Probabilidad de que un vehículo tenga que esperar

## 🛠️ Requisitos Técnicos

- Python 3.8+
- Librerías necesarias:
  - `numpy` - Cálculos numéricos
  - `pandas` - Manipulación de datos
  - `matplotlib` - Visualización de gráficos
  - `scipy` - Funciones científicas

## 📦 Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/ladylaura22/Simulacion_Pago_Parqueadero.git
cd Simulacion_Pago_Parqueadero
```

2. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

## 🏃 Uso

```python
# Ejemplo básico de ejecución
python main.py

# Configuración de parámetros
python simulacion.py --servidores 3 --tasa-llegada 2.0 --tasa-servicio 1.5
```

## 📁 Estructura del Proyecto

```
Simulacion_Pago_Parqueadero/
├── README.md                    # Este archivo
├── requirements.txt             # Dependencias del proyecto
├── main.py                      # Punto de entrada principal
├── simulacion/
│   ├── __init__.py
│   ├── modelo_cola.py          # Implementación del modelo de cola
│   ├── generador_eventos.py    # Generación de eventos aleatorios
│   └── calculador_metricas.py  # Cálculo de métricas
├── visualizacion/
│   ├── __init__.py
│   ├── graficos.py             # Funciones de visualización
│   └── reportes.py             # Generación de reportes
└── datos/
    └── resultados/             # Almacenamiento de resultados
```

## 🧮 Teoría de Colas Aplicada

### Modelo M/M/c

- **Arribos**: Proceso de Poisson (M)
- **Servicio**: Exponencial (M)
- **Servidores**: c (número de cajas de pago)

### Parámetros Clave

- **λ (lambda)**: Tasa media de llegada de vehículos por unidad de tiempo
- **μ (mu)**: Tasa media de servicio por servidor
- **ρ (rho)**: Factor de utilización (λ / (c·μ))

## 📈 Resultados Esperados

La simulación permite:
- Determinar el número óptimo de servidores (cajas de pago)
- Estimar costos operacionales
- Evaluar el impacto de cambios en tasas de llegada
- Optimizar la experiencia del cliente

## 📚 Referencias Bibliográficas

- Gross, D., & Harris, C. M. (1998). Fundamentals of Queueing Theory
- Ross, S. M. (2013). Simulation (5th ed.)
- Kelton, W. D., Sadowski, R. P., & Sturrock, D. T. (2014). Simulation with Arena

## 🔗 Enlaces Útiles

- [Teoría de Colas - Wikipedia](https://es.wikipedia.org/wiki/Teor%C3%ADa_de_colas)
- [SimPy Documentation](https://simpy.readthedocs.io/)
- [NumPy Documentation](https://numpy.org/)

## 📝 Licencia

Este proyecto es parte de una actividad académica. Todos los derechos reservados.

## 💬 Contacto

Para consultas o sugerencias sobre el proyecto, contacta a los integrantes del equipo.

---

**Última actualización**: Junio 2026
