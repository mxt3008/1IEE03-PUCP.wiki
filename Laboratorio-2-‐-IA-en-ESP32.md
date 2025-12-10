<html>
<body>
<!--StartFragment--><h1><strong>1. Introducción a TinyML en ESP32</strong></h1>
<p>La aplicación de modelos de aprendizaje automático en microcontroladores ha dado origen a un área emergente conocida como <strong>TinyML</strong>, cuyo propósito es ejecutar inferencias de IA directamente en dispositivos de bajo consumo, sin necesidad de conectividad constante ni recursos de cómputo avanzados. En contraste con técnicas habituales que requieren CPU o GPU de alto rendimiento, TinyML emplea modelos optimizados que pueden ejecutarse en hardware con apenas unos kilobytes de memoria dinámica.</p>
<p>En este laboratorio utilizaremos el <strong>ESP32-WROOM-32</strong> junto con <strong>TensorFlow</strong> (para entrenamiento) y <strong>TensorFlow Lite Micro (TFLM)</strong> (para inferencia), estableciendo un flujo de trabajo completo que permita adquirir datos, entrenar un modelo en una computadora y desplegarlo en el microcontrolador.</p>
<p>A lo largo de esta sesión el estudiante aprenderá a:</p>
<ul>
<li>Capturar datos con sensores del ESP32.</li>
<li>Preprocesar y preparar estos datos para entrenamiento.</li>
<li>Entrenar un modelo ligero utilizando TensorFlow en Python.</li>
<li>Convertir el modelo entrenado a TensorFlow Lite.</li>
<li>Portar el modelo al formato micro (<code>tflite</code>) compatible con TFLM.</li>
<li>Ejecutar inferencias en tiempo real dentro del ESP32.</li>
<li>Emplear las predicciones del modelo para controlar actuadores.</li>
</ul>
<p>Este laboratorio constituye la primera aproximación formal a IA embebida dentro del curso.</p>
<h2><strong>1.1. ¿Qué es TinyML?</strong></h2>
<p>TinyML corresponde a una categoría específica dentro del aprendizaje automático cuya meta principal es ejecutar modelos directamente sobre microcontroladores con:</p>
<ul>
<li><strong>Potencia limitada</strong></li>
<li><strong>Memoria de pocos kilobytes</strong></li>
<li><strong>Procesadores sin unidades de aceleración</strong></li>
<li><strong>Consumo energético extremadamente bajo</strong></li>
</ul>
<p>Modelos TinyML típicos se enfocan en tareas simples pero útiles:</p>
<ul>
<li>Clasificación de patrones en señales ambientales.</li>
<li>Reconocimiento de gestos utilizando IMUs.</li>
<li>Detección de eventos acústicos.</li>
<li>Predicción de condiciones (luz/temperatura).</li>
<li>Control inteligente de actuadores.</li>
</ul>
<p>A diferencia de sistemas como Raspberry Pi (que ejecutan un sistema operativo y pueden correr MediaPipe, OpenCV o modelos más grandes), el ESP32 <strong>no cuenta con sistema operativo ni recursos de cómputo intensivo</strong>. Por ello, los modelos deben ser ligeros, cuantizados y optimizados.</p>
<p>TinyML se centra en modelos con:</p>
<ul>
<li>1–3 capas densas</li>
<li>Redes neuronales muy pequeñas (decenas de parámetros, no millones)</li>
<li>Modelos lineales o KNN optimizados</li>
<li>Versiones cuantizadas de modelos básicos de TensorFlow</li>
</ul>
<h2><strong>1.2. TensorFlow, TFLite y TFLite Micro</strong></h2>
<p>Para implementar IA en microcontroladores se utiliza la familia TensorFlow Lite, dividida en tres niveles:</p>
<h3><strong>1.2.1. TensorFlow (Python)</strong></h3>
<p>Es el entorno utilizado para <strong>entrenar</strong> el modelo.</p>
<p>Aquí se realiza:</p>
<ul>
<li>Limpieza y normalización de datos</li>
<li>Definición de la arquitectura del modelo</li>
<li>Entrenamiento (fit)</li>
<li>Validación y métricas</li>
</ul>
<h3><strong>1.2.2. TensorFlow Lite (TFLite)</strong></h3>
<p>Convierte el modelo de TensorFlow en un archivo liviano <code>.tflite</code>.</p>
<p>Este archivo está optimizado para dispositivos con recursos limitados (móviles, microprocesadores ARM, etc.).</p>
<p>Pasos principales:</p>
<ul>
<li>Conversión del modelo</li>
<li>Cuantización a 8 bits</li>
<li>Simplificación de kernels</li>
</ul>
<h3><strong>1.2.3. TensorFlow Lite Micro (TFLM)</strong></h3>
<p>Es la versión ultraligera que funciona en microcontroladores.</p>
<p>El modelo <code>.tflite</code> se compila dentro de un arreglo C++:</p>
<pre><code class="language-cpp">const unsigned char model[] = { ... };
</code></pre>
<p>TFLM ejecuta la inferencia usando implementaciones extremadamente pequeñas de operadores (conv, dense, relu, softmax, etc.).</p>
<p>Es esta versión la que usaremos en el ESP32 para inferencia en tiempo real.</p>
<h2><strong>1.3. ¿Por qué TinyML en el ESP32-WROOM-32?</strong></h2>
<p>El ESP32 posee un conjunto de características que permiten ejecutar modelos TFLM con rendimiento adecuado:</p>
<ul>
<li>Doble núcleo de 240 MHz</li>
<li>Memoria SRAM de 520 KB</li>
<li>Wi-Fi y Bluetooth integrados</li>
<li>ADC de 12 bits para sensores analógicos</li>
<li>Tiempos de interrupción bajos</li>
<li>Arquitectura eficiente para tareas repetitivas</li>
</ul>
<p>Aunque su RAM es limitada para modelos grandes, permite trabajar con:</p>
<ul>
<li>Perceptrones multicapa pequeños</li>
<li>Modelos densos de pocas neuronas</li>
<li>KNN muy livianos</li>
<li>Algoritmos basados en ventanas de tiempo (gestos, audio simple)</li>
</ul>
<p>El ESP32 es suficientemente poderoso para ejecutar inferencias con latencias de 5–50 ms, lo cual es adecuado para la mayoría de aplicaciones educativas y prototipados de IA.</p>
<h2><strong>1.4. Flujo de trabajo en TinyML con TensorFlow Lite Micro</strong></h2>
<p>El proceso empleado en este laboratorio sigue el flujo estándar académico de TinyML:</p>
<h3><strong>1.4.1. Captura de datos (ESP32)</strong></h3>
<p>Los datos se obtienen desde sensores conectados al microcontrolador:</p>
<ul>
<li>Señales analógicas (LDR, potenciómetro, fotoresistencia)</li>
<li>Señales ambientales (DHT22)</li>
<li>IMU (MPU6050)</li>
<li>Señal acústica simplificada (micrófono electret)</li>
</ul>
<p>Estos datos se envían por Serial al computador para formar un <strong>dataset</strong>.</p>
<h3><strong>1.4.2. Preprocesamiento y limpieza (Python)</strong></h3>
<p>En esta etapa se corrigen valores erróneos, se normalizan rangos y se forman vectores de características adecuados para el modelo.</p>
<h3><strong>1.4.3. Entrenamiento del modelo (TensorFlow)</strong></h3>
<p>El modelo se construye usando <code>Keras</code>:</p>
<ul>
<li>Capa de entrada → señales sensadas</li>
<li>1–2 capas densas</li>
<li>Capa de salida → clases (por ejemplo 0, 1, 2)</li>
</ul>
<p>Se evalúa su precisión y estabilidad.</p>
<h3><strong>1.4.4. Conversión a TFLite (TensorFlow Lite Converter)</strong></h3>
<p>El modelo se convierte a <code>.tflite</code>:</p>
<pre><code class="language-python">converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()
</code></pre>
<p>Puede incluirse cuantización entero-a-entero.</p>
<h3><strong>1.4.5. Conversión a C++ (xxd u otras herramientas)</strong></h3>
<p>El archivo <code>.tflite</code> se convierte en un arreglo <code>const unsigned char[]</code>.</p>
<h3><strong>1.4.6. Inferencia en el ESP32 (TFLM)</strong></h3>
<p>El ESP32 ejecuta inferencias evaluando la señal en tiempo real y produciendo salidas:</p>
<ul>
<li>Encender LED</li>
<li>Activar servo</li>
<li>Emitir sonido</li>
<li>Mostrar valores por serial</li>
<li>Tomar decisiones de control</li>
</ul>
<p>Este flujo será implementado paso a paso durante el laboratorio.</p>
<h2><strong>1.5. Arquitectura interna de un modelo TFLM</strong></h2>
<p>Los modelos que pueden ejecutarse en un ESP32 son necesariamente compactos.</p>
<p>En esta práctica típicamente se usan:</p>
<ul>
<li>Redes densas (MLP)</li>
<li>1–2 capas ocultas</li>
<li>8–16 neuronas por capa</li>
<li>Función de activación ReLU o tanh</li>
<li>Salida Softmax para clasificación</li>
</ul>
<p>El resultado final suele ser:</p>
<ul>
<li>Una predicción de clase (0, 1, 2)</li>
<li>O un valor aproximado (regresión)</li>
</ul>
<p>Estos valores serán utilizados para activar actuadores y demostrar el comportamiento inteligente del sistema.</p>
<h2>1.6. TinyML vs IA tradicional</h2>

Característica | IA tradicional (TensorFlow) | IA optimizada (TensorFlow Lite) | TinyML embebido (TFLM en ESP32)
-- | -- | -- | --
Lugar de ejecución | PC, GPU, servidor | Teléfonos, SBC, sistemas ARM | Microcontroladores (ESP32, STM32, etc.)
Tamaño típico del modelo | 10 MB – 2 GB | 500 KB – 10 MB | 4 KB – 100 KB
Memoria disponible | GB de RAM | 1–4 GB | 50–300 KB
Velocidad de inferencia | Alta (con GPU) | Media | Muy alta (latencia baja)
Cuantización | No requerida | Frecuente | Obligatoria (8 bits)
Tipo de modelos | CNN profundas, transformers | CNN pequeñas, modelos móviles | MLP pequeños, clasificadores simples
Consumo energético | Alto | Medio | Muy bajo
Conectividad requerida | Puede requerir internet (cloud) | No necesariamente | No requiere conexión alguna
Aplicaciones típicas | Visión avanzada, lenguaje, audio complejo | Detección móvil, apps interactivas | Sensores, control inteligente, IoT autónomo
Rol de TensorFlow/TFLite | Entrena y ejecuta | Ejecuta versión optimizada | Ejecuta versión microintegrada


<h2><strong>1.7. Limitaciones prácticas del ESP32 para IA</strong></h2>
<p>Aunque potente para su categoría, el ESP32 presenta restricciones importantes que deben considerarse:</p>
<ul>
<li>Memoria útil reducida para modelos (&gt;80 KB genera fallas de carga)</li>
<li>No posee aceleradores matemáticos</li>
<li>Operaciones de coma flotante deben minimizarse</li>
<li>Modelos cuantizados funcionan mejor</li>
<li>El sistema puede reiniciarse si el modelo consume demasiada RAM</li>
<li>El uso simultáneo de conectividad Wi-Fi + TFLM puede ser inestable</li>
</ul>
<p>En este laboratorio se trabajará con modelos cuidadosamente seleccionados para evitar estos problemas.</p>
<h2><strong>1.8. Objetivos del laboratorio</strong></h2>
<p>Al finalizar la sesión, el estudiante será capaz de:</p>
<ul>
<li>Comprender la relación entre TensorFlow, TensorFlow Lite y TFLM.</li>
<li>Capturar y preparar datos reales para entrenar un modelo supervisado.</li>
<li>Entrenar un modelo ligero utilizando TensorFlow/Keras.</li>
<li>Convertir el modelo al formato <code>.tflite</code> compatible con microcontroladores.</li>
<li>Integrar TFLM en un programa de ESP32.</li>
<li>Ejecutar inferencias en tiempo real.</li>
<li>Controlar actuadores según la salida del modelo.</li>
<li>Verificar la operación de un sistema embebido inteligente de extremo a extremo.</li>
</ul>
<h2><strong>1.9. Requisitos previos</strong></h2>
<ul>
<li>Haber completado el <strong>Laboratorio 1</strong> (GPIO, sensores, PWM, servos).</li>
<li>Conocimientos básicos de programación en C/C++ y Arduino IDE.</li>
<li>Python instalado (3.8+), junto con TensorFlow.</li>
<li>Arduino IDE configurado con soporte para ESP32.</li>
<li>Entender nociones básicas de machine learning (clases, entrenamiento, predicción).</li>
</ul>
<!-- notionvc: 07352eaa-8a95-4c99-930e-2ebdf72ede11 --><!--EndFragment-->
</body>
</html>