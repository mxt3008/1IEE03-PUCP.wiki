# Capítulo 1  — Introducción a TinyML en ESP32

1.1. ¿Qué es TinyML?

1.2. Arquitectura interna de los modelos embebidos

1.3. Flujo de trabajo para instalar y ejecutar modelos en ESP32 (Arduino IDE)

# Capítulo 2 — Señales y características (equivalente a “Landmarks”)

En MediaPipe, los *landmarks* son puntos clave. En ESP32, el equivalente conceptual son los features extraídos de sensores:

- Variación de luz → LDR
- Temperatura/humedad → DHT22
- Movimiento → MPU6050
- Sonido → micrófono electret / MEMS

2.1. Features de sensores ambientales

2.2. Features de sensores inerciales

2.3. Normalización y representación de señales

# Capítulo 3 — Integración de TinyML en el ESP32

3.1. Captura de datos en tiempo real (ADC, I2C)

3.2. Procesamiento del modelo (inferencia en tiempo real)

3.3. Recomendaciones de rendimiento

# Capítulo 4 — Control de GPIO mediante IA embebida

4.1. Modelos basados en sensor ambiental

4.2. Modelos basados en movimiento (IMU)

4.3. Mapeo de predicciones → acciones GPIO

# Capítulo 5 — Ejemplos prácticos

5.1. Encender un LED cuando el modelo detecta patrón de luz

5.2. Mover un servo según clasificación del modelo

5.3. Activar buzzer según detección de evento ambiental