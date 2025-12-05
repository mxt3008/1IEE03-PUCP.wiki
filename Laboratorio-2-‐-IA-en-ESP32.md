# 1. Introducción a TinyML en ESP32

TinyML (Tiny Machine Learning) es una rama de la inteligencia artificial que permite ejecutar modelos de aprendizaje automático en dispositivos con recursos limitados, como microcontroladores, sensores inteligentes y sistemas embebidos de ultra bajo consumo.

A diferencia de los entornos tradicionales de cómputo, donde el modelo se ejecuta en servidores o computadores de escritorio, TinyML realiza la **inferencia directamente en el dispositivo**, sin necesidad de conexión a internet ni procesamiento externo. Esto permite construir sistemas autónomos, de baja latencia y con un consumo energético reducido.

El **ESP32-WROOM-32**, incorporado en esta experiencia, ofrece un equilibrio ideal entre capacidad de cómputo, conectividad y eficiencia energética, permitiendo la ejecución de modelos ligeros entrenados previamente. En este laboratorio se presentarán los conceptos fundamentales detrás del flujo de trabajo de TinyML, desde la adquisición de datos hasta la inferencia en tiempo real.

## 1.1. ¿Qué es TinyML?

TinyML es la disciplina que permite entrenar y desplegar modelos de Machine Learning en dispositivos con memoria del orden de los **kilobytes** y potencias de cómputo muy reducidas en comparación con un computador convencional. Estos modelos son optimizados para realizar tareas como:

- Detección de patrones en señales analógicas
- Clasificación de eventos
- Reconocimiento básico de gestos o sonidos
- Predicción de valores ambientales
- Control inteligente de actuadores

El objetivo no es replicar modelos grandes, sino **extraer comportamiento útil con recursos mínimos**. En lugar de procesar imágenes complejas, los modelos se centran en señales simples (luz, temperatura, movimiento, audio de baja complejidad) y utilizan estructuras livianas como árboles de decisión, redes neuronales compactas o clasificadores basados en distancias.

Los modelos típicos en TinyML tienen:

- **Tamaño:** 4–60 KB
- **RAM necesaria:** 2–20 KB
- **Latencia:** menor a 20 ms
- **Consumo energético:** extremadamente bajo

Esto los hace ideales para sistemas embebidos autónomos.

## 1.2. ¿Por qué TinyML en un ESP32?

El ESP32 integra características avanzadas que lo posicionan como una plataforma ideal para TinyML:

- Doble núcleo a 240 MHz
- 520 KB de SRAM
- 4 MB de Flash externa
- ADC de 12 bits para señales analógicas
- Interfaces digitales rápidas (I2C, SPI, UART)
- Conectividad Wi-Fi y Bluetooth

Aunque no es un microcontrolador dedicado exclusivamente a IA, su capacidad computacional permite ejecutar modelos compactos mediante frameworks como:

- **TensorFlow Lite Micro (TFLM)**
- **Edge Impulse SDK**
- **Arduino TinyML libraries**
- **Clasificadores personalizados escritos a mano (KNN, promedios, filtros)**

El propósito de este laboratorio no es entrenar modelos complejos, sino **demostrar el flujo básico de inferencia embebida**: capturar datos, entrenar en PC, convertir el modelo y ejecutarlo en el ESP32.

## 1.3. Flujo de trabajo típico en TinyML

El ciclo de desarrollo en TinyML sigue un proceso estructurado, similar al mostrado en frameworks de alto nivel, pero adaptado a las limitaciones del microcontrolador:

### 1.3.1. Captura de datos

El primer paso consiste en adquirir datos desde los sensores del ESP32 (por ejemplo, LDR, DHT22, acelerómetro, micrófono).

Los datos capturados representan las señales que el modelo deberá aprender.

Estos datos suelen almacenarse en formato:

- CSV
- JSON
- Matrices de características (“feature vectors”)

y posteriormente exportarse a una computadora donde se realiza el entrenamiento.

### 1.3.2. Entrenamiento del modelo

El entrenamiento se realiza en un computador utilizando herramientas como:

- Python + scikit-learn
- TensorFlow / Keras
- Edge Impulse Studio

El modelo se entrena con los datos recolectados, clasificando patrones o prediciendo valores.

### 1.3.3. Conversión del modelo a formato microcontrolador

Una vez entrenado, el modelo debe:

- simplificarse,
- cuantizarse a 8 bits,
- y transformarse en un archivo C/C++ (array binario) compatible con el ESP32.

Este archivo normalmente se integra como:

```cpp
const unsigned char model_data[] = { … };
```

<html>
<body>
<!--StartFragment--><h3><strong>1.3.4. Inferencia en el ESP32</strong></h3>
<p>El microcontrolador:</p>
<ol>
<li>Lee sensores en tiempo real</li>
<li>Normaliza o preprocesa la señal</li>
<li>Alimenta estos datos al modelo</li>
<li>Obtiene una predicción (clase, índice o valor)</li>
<li>Activa actuadores según el resultado</li>
</ol>
<p>Este flujo será implementado íntegramente en la parte práctica del laboratorio.</p>
<h2><strong>1.4. Arquitectura interna de un modelo TinyML</strong></h2>
<p>Un modelo desplegado en un ESP32 suele componerse de:</p>
<ul>
<li><strong>Capa de entrada:</strong> recibe las características (por ejemplo, 2 sensores × 3 intervalos).</li>
<li><strong>Capas ocultas:</strong> pocas neuronas (4–16), activadas mediante ReLU o tanh.</li>
<li><strong>Capa de salida:</strong> produce la clase o valor predicho.</li>
<li><strong>Interpretación de salida:</strong> se determina qué acción ejecutar (girar un servo, encender un LED, emitir un sonido, etc.).</li>
</ul>
<p>Por lo general, el diseño se orienta a modelos pequeños y estables, evitando estructuras profundas.</p>
<h2><strong>1.5. TinyML vs. IA tradicional</strong></h2>

Característica | TinyML | IA en PC/servidor
-- | -- | --
Lugar de ejecución | En el microcontrolador | CPU/GPU
Tamaño de modelo | 1–60 KB | MB–GB
Entrenamiento | PC/Cloud | PC/Cloud
Latencia | Muy baja | Media/alta
Conectividad | No requerida | Requerida para datos
Aplicaciones | Sensores simples, gestos, control, predicción básica | Visión, audio avanzado, lenguaje natural


<p>En este laboratorio se trabajará exclusivamente con <strong>inferencia local</strong>: el modelo ya viene entrenado, y el ESP32 solo ejecuta el resultado.</p>
<h2><strong>1.6. Limitaciones y consideraciones en despliegues TinyML</strong></h2>
<p>Aunque potente, el ESP32 tiene restricciones que deben ser consideradas:</p>
<ul>
<li>Memoria RAM limitada para modelos grandes</li>
<li>Sin unidad de cómputo especializada (no hay GPU o NPU)</li>
<li>Precauciones con cortes de energía durante inferencia</li>
<li>Necesidad de evitar operaciones de coma flotante intensivas</li>
<li>Modelos deben ser altamente optimizados</li>
</ul>
<p>Por ello, los algoritmos seleccionados deben ser simples, rápidos y energéticamente eficientes.</p>
<h2><strong>1.7. Objetivos del Laboratorio 2</strong></h2>
<p>Al finalizar esta sesión, el estudiante será capaz de:</p>
<ul>
<li>Comprender el flujo completo de TinyML en un microcontrolador.</li>
<li>Adquirir datos desde sensores ambientales o de movimiento.</li>
<li>Entrenar un modelo ligero aplicando clasificación o predicción básica.</li>
<li>Convertir el modelo para su ejecución en el ESP32.</li>
<li>Ejecutar inferencia en tiempo real para controlar actuadores.</li>
<li>Integrar sensores, modelo y comportamiento del sistema en un programa coherente.</li>
</ul>
<h2><strong>1.8. Requisitos previos</strong></h2>
<ul>
<li>Conocimientos del Lab 1: GPIO, ADC, PWM, servos y lectura de sensores.</li>
<li>Familiaridad básica con C/C++ en Arduino IDE.</li>
<li>Instalación previa del soporte para ESP32 en Arduino IDE.</li>
<li>Capacidades básicas de manejo de datos tabulares (CSV).</li>
</ul>
<!-- notionvc: 4ef2ada2-c738-48dc-b305-d3b6b61e7b65 --><!--EndFragment-->
</body>
</html>