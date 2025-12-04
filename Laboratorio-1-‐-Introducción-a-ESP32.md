# Indicaciones generales

La presente guía teórica introduce al estudiante al uso del microcontrolador **ESP32-WROOM-32.** Este documento contiene los conceptos fundamentales que deben revisarse antes del laboratorio, donde se realizarán prácticas básicas de programación, uso de GPIO, lectura de sensores y control de actuadores.

En esta primera sesión, el objetivo es que el estudiante conozca la arquitectura general del ESP32, sus pines, características eléctricas y su modo de programación utilizando **Arduino IDE**, entorno seleccionado por su simplicidad, estabilidad y fácil integración con el ciclo de prácticas del curso. El uso de Arduino IDE permite que los alumnos ingresen rápidamente al flujo de trabajo de un microcontrolador real sin la complejidad de herramientas avanzadas, que serán utilizadas en sesiones posteriores si es necesario.

Durante el laboratorio, el estudiante deberá:

- Reconocer físicamente el módulo ESP32-WROOM-32 (versión de 38 pines).
- Identificar los pines más importantes: GPIO, ADC, DAC, PWM, UART, I2C, SPI, alimentación y tierra.
- Instalar y configurar adecuadamente el **Arduino IDE** para programar el ESP32.
- Comprender la estructura básica de un programa (setup + loop).
- Ejecutar programas introductorios: encendido de un LED, lectura digital, lectura analógica, PWM y uso del puerto serial.
- Realizar conexiones de baja complejidad con sensores y actuadores sencillos.

Esta guía es **obligatoria** y su contenido será evaluado en la sesión mediante una prueba teórica corta.

## Notas para el estudiante

- El ESP32 opera **a 3.3 V**, por lo que conectar dispositivos de 5 V directamente puede dañar el módulo.
- Algunos pines no deben usarse como GPIO porque están reservados para el arranque o funciones internas.
- A diferencia de plataformas como Raspberry Pi, el ESP32 **no ejecuta un sistema operativo**, sino firmware cargado directamente mediante el Arduino IDE.
- Todo programa consta de dos funciones principales:
    - `setup()` → se ejecuta una sola vez.
    - `loop()` → se repite indefinidamente.
- Para esta sesión deben traer:
    - Cable USB de datos
    - Laptop con Arduino IDE instalado y placa ESP32 configurada
    - Módulo ESP32-WROOM-32
    - Materiales de práctica indicados por el docente

***


# 1. ESP32

## 1.1. Idea general

El **ESP32-WROOM-32** es un módulo de microcontrolador altamente integrado, diseñado por Espressif Systems para aplicaciones de sistemas embebidos, Internet de las Cosas (IoT), control industrial, robótica, automatización y plataformas con capacidades de conectividad inalámbrica. Su arquitectura combina dos núcleos de procesamiento, Wi-Fi, Bluetooth, conversores analógicos y un amplio conjunto de periféricos de entrada/salida, permitiendo desarrollar sistemas complejos con un costo y consumo muy reducidos.

A diferencia de plataformas de propósito general como Raspberry Pi, el ESP32 no ejecuta un sistema operativo completo. En su lugar, funciona como un **microcontrolador programable**, donde el usuario carga directamente el firmware que ejecuta control total del hardware. Este modelo proporciona tiempos de respuesta muy bajos, control directo de los pines y mayor eficiencia energética.

Para efectos de este curso, el ESP32 será utilizado como plataforma base para la adquisición de datos, el control de sensores y actuadores, y la implementación de algoritmos simples de inteligencia artificial embebida (en sesiones posteriores). En esta primera sesión se revisarán únicamente sus fundamentos de hardware y la programación básica mediante **Arduino IDE**, sin considerar aún modelos de aprendizaje automático.

## 1.2. Hardware

El módulo ESP32-WROOM-32 integra el microcontrolador ESP32 en una placa encapsulada con antena, reguladores y circuitería necesaria para su funcionamiento. El uso más común en entornos educativos se da mediante placas de desarrollo basadas en este módulo (generalmente de 38 pines), que exponen los GPIO y facilitan la conexión por USB.

En esta sección se describen las características más relevantes del dispositivo.


<figure>
<p align="center">
<img width="300" height="300" img src="https://github.com/user-attachments/assets/c7f4cf59-50dc-4c13-8099-6c9051edb17d">
</p>
<figcaption>
<p align="center">
Figura 1. Placa de desarrollo basada en el microprocesador ESP32-WROOM-32. Modelo de 38 pines. [1]
</p>
</figcaption>
</figure>

### 1.2.1. Procesador

El ESP32 incorpora un sistema en chip (SoC) con las siguientes características principales:

- **Arquitectura de doble núcleo:** Dos procesadores Xtensa LX6 a una frecuencia máxima de 240 MHz. Ambos núcleos pueden usarse de forma independiente o conjunta según la aplicación.
- **Motor de aceleración criptográfica:** Incluye hardware dedicado para AES, SHA-2, RSA, ECC, acelerando procesos de seguridad.
- **Controlador Wi-Fi y Bluetooth integrado:** Compatible con 802.11 b/g/n y Bluetooth v4.2 (BR/EDR + BLE).
- **Temporizadores de alta resolución:** Múltiples timers generales y watchdogs independientes.
- **ULP (Ultra Low Power Processor):** Un microcontrolador secundario de bajo consumo ideal para tareas de monitoreo continuo mientras el núcleo principal está en modo de ahorro energético.

En conjunto, estas propiedades permiten que el ESP32 alcance un excelente equilibrio entre potencia de procesamiento, consumo energético y capacidad de integración con sensores.

<figure>
<p align="center">
<img width="400" height="400" img src="https://github.com/user-attachments/assets/ac983b3a-2b0a-468f-a860-2a154240f65e ">
</p>
<figcaption>
<p align="center">
Figura 2. Procesador ESP32-WROOM-32. [2]
</p>
</figcaption>
</figure>

### 1.2.2. Memoria

El ESP32 cuenta con varios tipos de memoria, cada uno con funciones distintas:

- **ROM interna (arranque y funciones básicas):** Contiene el bootloader, controladores iniciales y rutinas esenciales.
- **SRAM interna (memoria dinámica):** Aproximadamente 520 KB disponibles para variables, buffers y pilas de ejecución.
- **Flash externa (4–16 MB según la placa):** En el módulo ESP32-WROOM-32 típico, la memoria flash es de **4 MB** y almacena el firmware, el sistema de archivos (SPIFFS/LittleFS) y recursos del usuario.
- **RTC SRAM:** Memoria de muy bajo consumo preservada durante modos de sueño profundo.

La combinación de SRAM con flash permite ejecutar programas relativamente complejos, incluyendo redes neuronales pequeñas (TinyML), procesamiento de señal o lectura multicanal.

### 1.2.3. Puertos

La placa de desarrollo del ESP32-WROOM-32 expone múltiples interfaces digitales y analógicas, entre las cuales destacan:

- **GPIO digitales:** Más de 25 pines configurables como entrada o salida.
- **ADC (Conversores analógico-digital):** Hasta 18 canales ADC de 12 bits (resolución 0–4095). Se utilizan principalmente para sensores como LDR, potenciómetros, termistores, etc.
- **DAC (Conversores digital-analógico):** Dos salidas DAC (pines 25 y 26), capaces de generar señales analógicas simplificadas.
- **PWM:** Control por modulación de ancho de pulso disponible en la mayoría de GPIO.
- **UART:** Varias interfaces serie para comunicación con sensores o módulos externos.
- **SPI e I²C:** Protocolos estándar para dispositivos como memorias, pantallas, IMUs, sensores de presión, etc.
- **Wi-Fi y Bluetooth integrados:** No requieren hardware adicional.

<figure>
<p align="center">
<img width="728" height="503" img src="https://github.com/user-attachments/assets/2fbec678-1f77-41a3-a809-2a1014b727aa" />
</p>
<figcaption>
<p align="center">
Figura 3. Distribución de pines del ESP32. Un pin puede cumplir múltiples funciones. [3]
</p>
</figcaption>
</figure>

Estas interfaces permiten conectar una amplia variedad de sensores y actuadores, convirtiendo al ESP32 en un dispositivo sumamente versátil.

### 1.2.4. Características eléctricas

El ESP32 es un microcontrolador de **bajo voltaje**, por lo que es indispensable conocer sus límites para evitar daños:

- **Voltaje de alimentación recomendado:** 5 V mediante USB, regulados internamente a 3.3 V.
- **Voltaje máximo permitido en GPIO:** **3.3 V** (no tolera 5 V).
- **Consumo típico:** 80–240 mA dependiendo del modo Wi-Fi/BLE.
- **Modos de bajo consumo:**
    - *Modem-sleep*
    - *Light-sleep*
    - *Deep-sleep*
    
**Es fundamental evitar conectar pines directamente a dispositivos de 5 V como sensores ultrasónicos sin conversores de nivel lógico.**

<figure>
<p align="center">
<img width="835" height="722" img src="https://github.com/user-attachments/assets/066b75bf-bf54-462b-849a-ee2f29ec9051 ">
</p>
<figcaption>
<p align="center">
Tabla 1. Niveles de voltaje máximos, mínimos y típicos para los pines del ESP32, referidos a VDD=3.3V. [4]
</p>
</figcaption>
</figure>

