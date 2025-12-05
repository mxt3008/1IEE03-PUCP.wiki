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
Figura 3. Distribución de pines del microcontrolador ESP32.No refleja la distribución final de pines en la placa de desarrollo. [3]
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

### 1.2.5. Distribución de pines - Pinout

El módulo de 38 pines basado en el ESP32-WROOM-32 organiza sus pines alrededor de la placa, con funciones específicas:

- Pines de alimentación: 5V, 3.3V y GND.
- GPIO de uso general: distribuidos irregularmente en ambos laterales.
- Pines especiales:
    - GPIO 0, 2, 15 → implicados en el proceso de arranque.
    - GPIO 34–39 → entradas analógicas exclusivamente (no salida).
    - GPIO 25 y 26 → DAC.
    - GPIO 18 y 19 → SPI común.
    - GPIO 21 y 22 → I²C por defecto (SDA, SCL).
- Pines UART: TX0, RX0 usados para programación mediante USB.

<figure>
<p align="center">
<img width="800" height="326" img src="https://github.com/user-attachments/assets/88ce304a-5e40-42af-a1cd-1c727c9fb307">
</p>
<figcaption>
<p align="center">
Figura 5. Distribución de pines para la placa de desarrollo ESP32. Un pin puede cumplir múltiples funciones. [5]
</p>
</figcaption>
</figure>

## 1.3. Software

La programación del ESP32 se realiza mediante un entorno de desarrollo para microcontroladores. Para esta guía introductoria se utilizará exclusivamente el Arduino IDE, seleccionando la tarjeta ESP32 y cargando el firmware directamente a través del puerto USB.

### 1.3.1. Arduino IDE

El Arduino IDE permite escribir programas (llamados *sketches*) utilizando una estructura estándar compuesta por dos partes principales:

- `setup()`: se ejecuta una sola vez al iniciar el ESP32. Aquí se configuran pines, se inicializa el puerto serial, y se preparan librerías o sensores.
- `loop()`: se ejecuta de manera repetitiva. En esta sección se realizan las lecturas de sensores, cálculos, comparaciones, y control de actuadores.

<figure>
<p align="center">
<img width="1000" height="654" img src=" https://github.com/user-attachments/assets/5ad04a4b-9f7c-4e7c-a2b9-e7c7eb28fca3">
</p>
<figcaption>
<p align="center">
Figura 6. Interfaz principal de la plataforma Arduino IDE.
</p>
</figcaption>
</figure>

El IDE integra un compilador, un administrador de librerías y un monitor serial, lo que facilita el proceso de desarrollo y depuración. Para usar el ESP32 es necesario instalar el **core oficial de Espressif** desde el Gestor de Placas.

### 1.3.2. Estructura de un proyecto

Un proyecto básico para ESP32 consiste en:

- Declaración de variables y constantes.
- Inclusión de librerías (`#include <WiFi.h>`, `#include <ESP32Servo.h>`, etc.).
- `setup()` con inicialización de periféricos.
- `loop()` con la lógica que se repetirá indefinidamente.
- Funciones auxiliares en caso de tareas específicas.


Ejemplo mínimo:

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(2, OUTPUT);
}

void loop() {
  digitalWrite(2, HIGH);
  delay(500);
  digitalWrite(2, LOW);
  delay(500);
}
```


La programación en Arduino IDE para ESP32 utiliza C/C++ simplificado, pero permite emplear estructuras más avanzadas si se requieren en proyectos de IA o procesamiento de datos en laboratorios posteriores.

### 1.3.3. Puerto serial

El puerto serial es una herramienta esencial para observar el comportamiento del sistema. Permite imprimir valores de sensores, mensajes de depuración o cualquier información relevante mientras el programa está en ejecución.

Ejemplo básico:

```cpp
Serial.println("Lectura del sensor:");
Serial.println(valor);
```

El monitor serial del Arduino IDE permite visualizar estos mensajes en tiempo real, lo cual es fundamental durante el laboratorio para verificar conexiones, leer valores analógicos, observar umbrales o generar datasets para ejercicios posteriores de IA.

### **1.3.4. Lenguaje y librerías**

El lenguaje utilizado es **C/C++**, ampliamente usado en sistemas embebidos por su eficiencia. El framework de Arduino proporciona funciones simplificadas para controlar el hardware (como `digitalWrite()`, `analogRead()`, `delay()`), pero también es posible trabajar con librerías externas para sensores, actuadores y módulos de comunicación.

Esta capacidad de extender el entorno permitirá que en la guía 2 se introduzcan librerías orientadas a procesamiento de datos y TinyML.

### **1.3.5. Instrucciones de control**

Las instrucciones fundamentales en C/C++ permiten establecer la lógica del programa:

- `if` y `else`: decisiones basadas en condiciones.
- `for`: repeticiones con contador.
- `while`: ejecución continua mientras se cumpla una condición.

Ejemplos:

```cpp
int valor = analogRead(34); // lectura del ADC (0–4095)

if (valor > 2000) {
  digitalWrite(ledPin, HIGH);    // encender LED
} else {
  digitalWrite(ledPin, LOW);     // apagar LED
}
```

```cpp
for (int i = 0; i < 10; i++) {
  digitalWrite(ledPin, HIGH);
  delay(200);
  digitalWrite(ledPin, LOW);
  delay(200);
}
```

```cpp
while (digitalRead(botonPin) == LOW) {
  // El ESP32 no avanza hasta que el botón sea presionado
  Serial.println("Esperando...");
  delay(200);
}
Serial.println("Botón presionado");
```

Estas estructuras serán esenciales para interpretar sensores y controlar actuadores durante la primera sesión.


### 1.3.6. Comandos útiles

En el ESP32, algunos comandos son fundamentales para depurar y comprender el funcionamiento del sistema. A continuación se presentan los más utilizados en los laboratorios:

**Configuración de pines:**
```cpp
pinMode(pin, INPUT);
pinMode(pin, OUTPUT);
pinMode(pin, INPUT_PULLUP);
```
**Lectura y escritura digital:**
```cpp
digitalWrite(pin, HIGH);
digitalWrite(pin, LOW);
int estado = digitalRead(pin);
```
**Lectura analógica (ADC):**
```cpp
int valor = analogRead(pin); // rango 0–4095
```
**PWM (control de brillo o velocidad):**
```cpp
ledcAttachPin(pin, canal);
ledcSetup(canal, frecuencia, resolucion);
ledcWrite(canal, dutyCycle);
```
**Temporización:**
```cpp
delay(ms);
```
**Comunicación serial:**
```cpp
Serial.begin(115200);
Serial.print("Valor: ");
Serial.println(valor);
```
  
Estos comandos serán utilizados durante el laboratorio 1 para realizar pruebas con LED, botones, sensores simples y periféricos básicos.


***
# 2. Elementos de uso común

En esta sección se presentan los componentes electrónicos básicos que se emplearán durante el laboratorio de introducción al ESP32. Estos elementos permiten realizar experiencias iniciales de entrada/salida, comprender las capacidades de los pines del microcontrolador y establecer los fundamentos para prácticas más avanzadas en sesiones posteriores. Los ejemplos aquí descritos están orientados a conexiones simples y seguras, considerando siempre las limitaciones eléctricas del ESP32, particularmente su operación dominante a 3.3 V.

## 2.1. Conexiones eléctricas básicas

El ESP32-WROOM-32 opera con tensiones de **3.3 V**, tanto en sus pines digitales como analógicos. Este nivel de voltaje determina el modo en que se deben conectar sensores pasivos, pulsadores, LEDs y otros elementos básicos durante el laboratorio.

Para realizar conexiones se empleará una **protoboard**, que permite armar y modificar circuitos sin soldadura. Cada columna y fila posee continuidad interna, por lo que debe entenderse su distribución antes de realizar un montaje. Los rieles laterales suelen utilizarse como líneas de alimentación (3.3 V y GND), mientras que la matriz central permite conectar componentes individuales.

### 2.1.1. Polaridad y conexión segura
Un error frecuente en principiantes es invertir polaridades o conectar dispositivos directamente a pines sin resistencia. En todas las prácticas es indispensable revisar que:

- Los LEDs estén siempre acompañados de una resistencia limitadora.
- Los sensores que forman divisores (como un LDR) se conecten correctamente entre 3.3 V, GND y un pin ADC.
- **No se conecte nunca un pin GPIO a 5 V.**

### 2.1.2. LEDs

El LED (Light Emitting Diode) es el componente más simple para comprobar el funcionamiento de los pines de salida del ESP32. Debido a su naturaleza, requiere una **resistencia en serie** para limitar la corriente y evitar daños tanto al LED como al microcontrolador.

#### 2.1.2.1. Conexión típica

- El **ánodo** (pata larga) se conecta a un GPIO del ESP32 mediante una resistencia de 220–330 Ω.
- El **cátodo** (pata corta) se conecta a **GND**.

La resistencia cumple la función de estabilizar el flujo de corriente, evitando que esta exceda la capacidad de salida del pin.

<figure>
<p align="center">
<img width="306" height="300" img src=" https://github.com/user-attachments/assets/f0378130-d315-4771-8755-61b5e302b625">
</p>
<figcaption>
<p align="center">
Figura 7. Conexión básica de un LED a un GPIO del ESP32. 
</p>
</figcaption>
</figure>


Una vez conectado, el LED puede controlarse mediante `digitalWrite()`, estableciendo HIGH o LOW para encenderlo o apagarlo.

### 2.1.3. Pulsador - Push Button

El pulsador es un interruptor momentáneo que une sus terminales cuando se presiona. Para que el ESP32 pueda detectar su estado de manera confiable, es necesario definir un valor lógico estable cuando el botón **no** está siendo presionado. Esto se consigue utilizando resistencias de *pull-up* o *pull-down*. Para eliminar el efecto de rebote de estos componentes, se puede emplear un condensador en paralelo.

#### 2.1.3.1. Pull-up

En una configuración con pull-up, el pin se mantiene en estado HIGH por defecto, y al presionar el botón se conecta a GND, produciendo un estado LOW.

<figure>
<p align="center">
<img width="283" height="300" img src="https://github.com/user-attachments/assets/fc51cea5-6cac-4bdb-aca6-71d18b087cc7 ">
<img width="256" height="299" img src="https://github.com/user-attachments/assets/5c45b147-7c0e-4a66-91e0-85fe56a3b91d ">
</p>
<figcaption>
<p align="center">
Figura 8. Configuración pull-up para un pulsador. [6]
</p>
</figcaption>
</figure>

#### 2.1.3.2. Pull-down

En una configuración con pull-down, el pin permanece en LOW hasta que el botón es presionado y conecta el pin a 3.3 V.

<figure>
<p align="center">
<img width="276" height="299" img src="https://github.com/user-attachments/assets/d45b2c37-0c8b-445d-82d6-cb317b774a0f ">
<img width="252" height="300" img src="https://github.com/user-attachments/assets/ba289ec8-20d2-4d9f-9d02-87e1ecf73236 ">
</p>
<figcaption>
<p align="center">
Figura 9. Configuración pull-down para un pulsador. [6]
</p>
</figcaption>
</figure>

#### 2.1.3.3. Pull-up interno

El ESP32 incorpora resistencias internas, por lo que puede usarse la configuración:

```cpp
pinMode(pinBoton, INPUT_PULLUP);
```
En este caso, el botón se conecta directamente entre el pin y GND. Esta es la configuración recomendada en el laboratorio por su simplicidad y estabilidad.

### 2.1.4. Resistencias

Las resistencias se utilizan para:

1. **Limitar corriente** (por ejemplo, en LEDs).
2. **Formar divisores de voltaje** (como en sensores LDR).
3. **Estabilizar entradas digitales** (pull-up y pull-down externos).

Durante la sesión se emplearán principalmente resistencias de 220 Ω, 330 Ω y 10 kΩ.

<figure>
<p align="center">
<img width="200" height="200" img src="https://github.com/user-attachments/assets/477ad118-53d0-4e78-98f2-e97d4136190e ">
<img width="200" height="200" img src="https://github.com/user-attachments/assets/4e663846-d88b-421c-bcc8-f9d6d0037de8 ">
<img width="200" height="200" img src="https://github.com/user-attachments/assets/7e107171-cfa1-43db-9e8b-997b5515ffc6 ">
</p>
<figcaption>
<p align="center">
Figura 10. Resistencias eléctricas de 220 Ω, 330 Ω y 10 kΩ, respectivamente. [7]
</p>
</figcaption>
</figure>

Su lectura mediante código no es posible directamente; se utilizan como elementos pasivos en el circuito.

### **2.1.5. Protoboard y cables**

El protoboard consta de:

- **Rieles laterales**: normalmente usados para distribución de alimentación. Todos los pines están conectados entre sí en una misma fila.
- **Matriz central**: grupos de cinco terminales conectados entre sí verticalmente.

<figure>
<p align="center">
<img width="562" height="400" img src="https://github.com/user-attachments/assets/32f2a517-90b6-451f-a9c8-badef1b9aa2a ">
</p>
<figcaption>
<p align="center">
Figura 11. Protoboard. En los extremos pueden observarse los rieles laterales (azul y rojo), mientras que en la matriz central se observan los rieles verticales. [8]
</p>
</figcaption>
</figure>


Es fundamental colocar los componentes correctamente: un error común es insertar un LED en la misma línea de continuidad, lo cual produce un cortocircuito silencioso (el LED nunca enciende). Los jumpers macho–macho permiten enlazar el ESP32 con la protoboard.

### **2.1.6. Sensores básicos**

#### 2.1.6.1. LDR (Fotoresistencia)

El LDR varía su resistencia según la cantidad de luz recibida. Para poder leer su valor mediante el ADC del ESP32, debe colocarse en un **divisor de voltaje**, por ejemplo:

- LDR entre 3.3 V y el pin ADC (GPIO 34, 35, 36 o 39).
- Resistencia fija de 10 kΩ desde el pin ADC a GND.

<figure>
<p align="center">
<img width="323" height="400" img src="https://github.com/user-attachments/assets/8d13d6fe-f760-4195-a63d-f8dd3352eaa8">
<img width="400" height="400" img src="https://github.com/user-attachments/assets/1d0a7526-62e2-4e36-b8c0-9e4b17fae055">
</p>
<figcaption>
<p align="center">
Figura 12. LDR y su conexión con el ESP32. [9]
</p>
</figcaption>
</figure>

El ESP32 realiza una lectura analógica en rango 0–4095, donde valores altos corresponden normalmente a mayor intensidad luminosa (dependiendo de cómo se orientó el divisor).

#### 2.1.6.2. Potenciómetro

En algunos casos se utilizará un potenciómetro como sensor analógico de referencia. El terminal central se conecta al ADC del ESP32 y los dos restantes a 3.3 V y GND.

Esto permite crear un valor analógico regulable para pruebas de lectura.

<figure>
<p align="center">
<img width="507" height="400" img src="https://github.com/user-attachments/assets/be5551ed-f7cd-4fd5-bdae-9832d734c7e9">
<img width="341" height="400" img src="https://github.com/user-attachments/assets/3ad6665d-5b3c-4e48-9b1e-88a33952c80e">
</p>
<figcaption>
<p align="center">
Figura 13. Potenciómetro y su conexión con el ESP32. [10]
</p>
</figcaption>
</figure>

## **2.7. Actuadores básicos**

### 2.7.1. Buzzer

Existen dos tipos de buzzer: activo y pasivo.

Para efectos de la sesión:

- El buzzer **activo** produce un sonido al recibir un nivel HIGH.
- El buzzer **pasivo** requiere una señal PWM para generar tonos específicos.

<figure>
<p align="center">
<img width="448" height="400" img src="https://github.com/user-attachments/assets/497e1764-f208-401a-a718-4e516eba2d71">
<img width="367" height="400" img src="https://github.com/user-attachments/assets/fb902b54-f984-44d4-86d6-a0f3a4ee9b62">
</p>
<figcaption>
<p align="center">
Figura 14. Buzzer y su conexión con el ESP32. [11]
</p>
</figcaption>
</figure>

Ambos se conectan entre un GPIO y GND. En algunos modelos es necesario incluir una resistencia para evitar corrientes excesivas.

### 2.7.2. Servo

El servomotor de tipo SG90 puede controlarse desde el ESP32 mediante pulsos PWM, utilizando la librería `ESP32Servo.h`.

El cable amarillo o naranja (señal) se conecta a un GPIO con capacidad PWM, el cable rojo a 5 V y el cable marrón a GND.

<figure>
<p align="center">
<img width="480" height="350" img src="https://github.com/user-attachments/assets/7824f2e3-316f-4397-9d20-ee902f024416">
<img width="350" height="350" img src="https://github.com/user-attachments/assets/8b18402d-9559-4d66-bdf4-e6b5eff1f267">
</p>
<figcaption>
<p align="center">
Figura 15. Servomotor y su conexión con el ESP32. [12]
</p>
</figcaption>
</figure>


### 2.7.3. Sensor ultrasónico

El HC-SR04 permite medir distancia mediante ultrasonido. Utiliza un pin **TRIG** para enviar un pulso y un pin **ECHO** para recibir el eco. El tiempo del pulso recibido es proporcional a la distancia al objeto.

La conexión típica es: TRIG a un GPIO de salida, ECHO a un GPIO de entrada (con divisor resistivo para bajar de 5 V a 3.3 V), VCC a 5 V y GND a tierra. En caso de contar con el módulo HC-SR04+, es posible alimentarlo directamente con 3.3 V, y conectar el pin ECHO directamente al ESP32.

<figure>
<p align="center">
<img width="497" height="350" img src="https://github.com/user-attachments/assets/364cdf51-6c69-4a7a-9a8d-9fb631f2a061">
<img width="350" height="350" img src="https://github.com/user-attachments/assets/af68aaa4-3c72-4646-8fdb-ba3679fcff8b">
</p>
<figcaption>
<p align="center">
Figura 16. Sensor ultrasónico HC-SR04 y su conexión con el ESP32. [13]
</p>
</figcaption>
</figure>

Es útil para detectar obstáculos o estimar proximidad en aplicaciones básicas.

## **2.2. Reglas de seguridad**

Antes de conectar el ESP32 al computador, el estudiante debe verificar:

- No existen conexiones entre 3.3 V y GND.
- No hay ningún pin conectado directamente a 5 V.
- Los LEDs siempre tienen resistencia en serie.
- Los botones tienen pull-up o pull-down válido.
- La placa no toca superficies metálicas.
- El cable USB es de datos.

Estas precauciones son indispensables para evitar daños en el microcontrolador y garantizar un funcionamiento correcto del circuito durante el laboratorio.

***

# 3. Periféricos del ESP32

El ESP32-WROOM-32 es un microcontrolador altamente integrado que ofrece una amplia variedad de periféricos destinados al control de dispositivos externos, lectura de sensores, comunicación digital y generación de señales. Dominar estos periféricos es fundamental para el trabajo en la presente sesión y es la base para aplicaciones más avanzadas, incluyendo control, adquisición de datos e inteligencia artificial embebida.

A diferencia de plataformas con sistema operativo, el ESP32 ejecuta un firmware que interactúa directamente con el hardware. Esto permite un control de bajo nivel sobre los pines, tiempos, interrupciones y buses de comunicación. En este capítulo se describen los periféricos esenciales que se utilizarán en el laboratorio de introducción.

## 3.1. GPIO (General Purpose Input/Output)

Los GPIO son pines configurables que permiten al ESP32 leer señales digitales externas o generar niveles lógicos para controlar actuadores. Cada pin puede configurarse como entrada o salida mediante `pinMode()`.

En entrada digital, el microcontrolador interpreta los niveles lógicos de 0 V (LOW) y 3.3 V (HIGH). En salida, los GPIO pueden entregar corriente limitada para activar componentes como LEDs o buzzers, siempre respetando la corriente máxima permitida (≈12 mA por pin).

El ESP32 cuenta con múltiples GPIO disponibles, aunque algunos están reservados para funciones internas o de arranque; por ello, en el laboratorio se emplearán únicamente los GPIO recomendados para uso general (GPIO 2, 4, 5, 12, 13, 14, 15, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33).

Las funciones principales para su uso son:

```cpp
pinMode(pin, INPUT);
pinMode(pin, INPUT_PULLUP);
pinMode(pin, OUTPUT);

digitalWrite(pin, HIGH);
digitalWrite(pin, LOW);

int estado = digitalRead(pin);
```

## 3.2. ADC (Conversor Analógico-Digital)

El ESP32 integra dos conversores ADC de 12 bits, con capacidad para leer señales analógicas en un rango aproximado de 0 a 3.3 V y convertirlas en valores entre 0 y 4095.

Los pines ADC disponibles en el módulo son: GPIO 32, 33, 34, 35, 36 y 39, siendo los últimos cuatro solo de entrada.

Este periférico permite trabajar con sensores como LDRs, potenciómetros, divisores de voltaje y cualquier señal analógica compatible. La lectura se realiza mediante:

```cpp
int valor = analogRead(pinADC);
```

El valor leído puede fluctuar ligeramente debido al ruido interno del microcontrolador, por lo que es común aplicar promedios o filtrado básico.

## 3.3. PWM (Modulación por Ancho de Pulso)

El PWM permite generar señales digitales que simulan un comportamiento analógico mediante la variación del ciclo de trabajo (duty cycle). Aunque el ESP32 cuenta con un sistema PWM avanzado (LEDC), en esta sesión introductoria se emplearán funciones básicas o librerías simples para controlar dispositivos como buzzers o servomotores.

El PWM puede utilizarse, por ejemplo, para regular brillo de LEDs o velocidad de actuadores. En su forma estándar, el ciclo de trabajo se define entre 0% y 100%, donde un valor alto produce mayor intensidad o energía sobre el componente conectado.

```cpp
ledcSetup(0, 5000, 8);      // canal 0, 5 kHz, 8 bits
ledcAttachPin(5, 0);        // pin 5 al canal 0
ledcWrite(0, 128);          // brillo medio (50%)
```

Este ejemplo establece una señal PWM de 8 bits, donde 0 apaga el LED y 255 lo enciende al máximo.

En prácticas básicas, se emplea la función `analogWrite()` o equivalentes según la configuración del entorno elegido.

## 3.4. UART (Comunicación serial)

La comunicación serial UART permite intercambiar información entre el ESP32 y otros dispositivos, pero en el contexto de este laboratorio se utiliza principalmente para enviar mensajes al computador mediante el **Monitor Serial** del Arduino IDE.

Es útil para depurar programas, mostrar lecturas de sensores, verificar estados lógicos y comprender el comportamiento interno del dispositivo durante la ejecución. Para iniciar la comunicación se utiliza:

```cpp
Serial.begin(115200);
Serial.println("Mensaje inicial");
```

Este periférico será utilizado extensamente durante el laboratorio para observar valores analógicos y digitales.

## 3.5. I²C

El bus I²C permite la comunicación con sensores y módulos que utilizan este protocolo. Es un sistema de dos cables: SDA (datos) y SCL (reloj). El ESP32 cuenta con múltiples controladores I²C y permite asignar pines flexibles, aunque en el laboratorio se emplearán los pines estándar:

- SDA → GPIO 21
- SCL → GPIO 22

Un ejemplo típico consiste en iniciar el bus y consultar un dispositivo:

```cpp
Wire.begin(21, 22);     // SDA = 21, SCL = 22
Wire.beginTransmission(0x40);
Wire.endTransmission();
```

Aquí se verifica que un sensor con dirección **0x40** responde correctamente al bus.

Este protocolo se utiliza con sensores digitales más avanzados (como acelerómetros, giroscopios o pantallas), aunque en esta primera sesión su uso será solo referencial.

## 3.6. SPI

SPI es otro bus de comunicación digital utilizado para dispositivos de alta velocidad como memorias externas, pantallas o sensores específicos. Consta de las líneas MOSI, MISO, SCK y CS.

El bus SPI permite intercambiar datos de alta velocidad con módulos externos. Un ejemplo mínimo consiste en iniciar el bus y enviar un byte:

```cpp
SPI.begin();
SPI.transfer(0x55);     // envía un byte al dispositivo SPI
```

Este tipo de operación se usa en pantallas, memorias o sensores que requieren comunicación rápida.

Aunque el ESP32 permite configurar varios buses SPI, en este curso su utilización será opcional y no se aborda en esta sesión introductoria más allá de su mención.

## 3.7. Temporizadores y funciones de tiempo

El ESP32 ofrece temporizadores internos que permiten medir intervalos de tiempo, controlar retardos y coordinar procesos periódicos. El uso más básico se realiza a través de las funciones estándar:

```cpp
delay(tiempo_ms);
millis();
micros();
```

Estas funciones permiten temporizar acciones como parpadeos, lecturas periódicas o generación de patrones.

## 3.8. Interrupciones

Algunos pines del ESP32 pueden configurarse para generar interrupciones ante cambios de estado. Esto permite reaccionar inmediatamente a eventos externos, como la presión de un botón o la llegada de un pulso.

El ESP32 puede ejecutar una función automáticamente cuando cambia el estado de un pin, por ejemplo un pulsador:

```cpp
attachInterrupt(digitalPinToInterrupt(4), miISR, RISING);
```

La función `miISR` se ejecutará cada vez que el pin 4 detecte un flanco ascendente, permitiendo reaccionar instantáneamente a eventos externos.

Si bien las interrupciones son una herramienta fundamental en aplicaciones avanzadas, en esta primera sesión se mencionan únicamente a modo informativo.

## 3.9. Uso práctico durante el laboratorio

Durante la práctica del laboratorio se emplearán principalmente:

- GPIO para lectura de pulsadores y control de LEDs.
- ADC para lectura de sensores analógicos (LDR o potenciómetro).
- PWM para controlar un buzzer o modular señales simples.
- UART para visualizar datos en el Monitor Serial.

El objetivo es que el estudiante logre configurar correctamente estos periféricos, interpretar su funcionamiento y aplicarlos en circuitos básicos con el ESP32-WROOM-32.

***


# 4. Programación del ESP32 en Arduino IDE

En esta sección se describe el entorno de programación que se utilizará durante la sesión de laboratorio. El Arduino IDE ofrece una plataforma sencilla, estable y ampliamente documentada para desarrollar firmware en el ESP32. A diferencia de entornos más avanzados, su uso permite centrarse en los conceptos esenciales de programación embebida sin distraerse con configuraciones complejas, facilitando el aprendizaje de los conceptos iniciales de entrada/salida, temporización y control de periféricos.

El estudiante deberá ser capaz de escribir, compilar y cargar programas en el ESP32-WROOM-32, así como interpretar las salidas del Monitor Serial para comprender el funcionamiento de su circuito.

## 4.1. Arduino IDE

El Arduino IDE es un entorno de desarrollo ligero que soporta directamente la compilación y carga de programas hacia el ESP32 mediante una extensión oficial de Espressif. Permite escribir código en un lenguaje basado en C/C++, estructurado en dos funciones principales: `setup()` y `loop()`.

La instalación del soporte para ESP32 consiste en agregar la URL correspondiente en el gestor de tarjetas y seleccionar la placa adecuada. Una vez configurado, el IDE permite realizar todo el ciclo de desarrollo desde un solo lugar: escritura, verificación, carga y depuración mediante el puerto serial.

## 4.2. Configuración inicial del Arduino IDE para ESP32

Antes de comenzar cualquier práctica es necesario preparar el entorno con los siguientes pasos:

1. Abrir el Arduino IDE y dirigirse a **Archivo → Preferencias**.
2. En el campo *URL adicional para gestor de tarjetas*, agregar:
    
    `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
    
3. Abrir **Herramientas → Placa → Gestor de tarjetas** e instalar la tarjeta **ESP32** de Espressif.
4. Seleccionar la placa **ESP32 Dev Module** (que es compatible con el ESP32-WROOM-32 de 38 pines).
5. Escoger el puerto adecuado en **Herramientas → Puerto**, generalmente detectado automáticamente al conectar el cable USB.

Una vez completados estos pasos, el entorno está listo para compilar y cargar programas al microcontrolador.

## 4.3. Estructura básica de un programa

El modelo de ejecución del ESP32 se basa en dos bloques principales: `setup()` y `loop()`. Esta estructura es la misma utilizada en otros microcontroladores compatibles con Arduino, pero ejecutada sobre el hardware del ESP32.

Ejemplo de estructura mínima:

```cpp
void setup() {
  // configuración inicial
}

void loop() {
  // ejecución continua
}
```

### 4.3.1. `setup()`

Esta función se ejecuta una sola vez al iniciar o reiniciar el microcontrolador.

En ella se configuran pines, parámetros de comunicación, inicialización de sensores, PWM, I²C, SPI y cualquier otro módulo necesario.

Ejemplo básico:

```cpp
void setup() {
  pinMode(2, OUTPUT);     // configurar GPIO 2 como salida
  Serial.begin(115200);   // iniciar comunicación serial
}
```

### 4.3.2. `loop()`

Esta función se ejecuta de manera continua e infinita. Representa el comportamiento principal del programa, encargado de leer sensores, actualizar actuadores, procesar señales o enviar datos.

Ejemplo básico:

```cpp
void loop() {
  digitalWrite(2, HIGH);
  delay(500);
  digitalWrite(2, LOW);
  delay(500);
}
```

En este ejemplo, el LED conectado al GPIO 2 parpadea indefinidamente.

## 4.4. Configuración de pines

La función `pinMode()` permite establecer el modo de funcionamiento de un pin GPIO. Generalmente se definirá como entrada, entrada con resistencia pull-up interna o salida. Esta configuración determina si el pin leerá información del entorno o controlará un dispositivo externo.

Ejemplos típicos:

```cpp
pinMode(4, INPUT);
pinMode(5, OUTPUT);
pinMode(12, INPUT_PULLUP);
```

Una configuración incorrecta del pin puede producir lecturas inestables o incluso dañar el componente conectado.

## 4.5. Lectura de señales digitales

La lectura digital permite detectar si un pin se encuentra en estado lógico alto o bajo. Es útil en pulsadores, interruptores o sensores digitales simples. El ESP32 interpreta un nivel cercano a 3.3 V como HIGH y un nivel cercano a 0 V como LOW.

Ejemplo:

```cpp
int estado = digitalRead(4);
```

El valor leído puede emplearse para activar o desactivar actuadores o para registrar eventos.

## 4.6. Lectura de señales analógicas

El ESP32 incluye conversores analógico-digital (ADC) de 12 bits que permiten medir señales continuas en un rango aproximado de 0 a 3.3 V. La lectura se expresa como un número entre 0 y 4095.

```cpp
int valor = analogRead(34);
```

Este tipo de lectura se emplea en sensores como LDRs, potenciómetros o divisores de voltaje.

## 4.7. Escritura digital

Para activar actuadores sencillos, como LEDs o buzzers, se utiliza la escritura digital:

```cpp
digitalWrite(5, HIGH);
digitalWrite(5, LOW);
```

El comportamiento del dispositivo dependerá de su conexión eléctrica y del estado lógico del pin.

## 4.8. Temporización

El control del tiempo es esencial para crear secuencias, retardos o mediciones. Las funciones más utilizadas son `delay()`, que detiene la ejecución durante un número de milisegundos, y `millis()`, que devuelve el tiempo transcurrido desde el inicio del programa.

```cpp
delay(500);
unsigned long t = millis();
```

Estas herramientas permiten coordinar lecturas periódicas o generar patrones de parpadeo.

## 4.9. PWM

El ESP32 genera señales PWM mediante su módulo LEDC. Esto permite regular la intensidad de un LED o generar tonos para un buzzer. La señal PWM se define por un ciclo de trabajo que determina el porcentaje de tiempo en que el pin se mantiene en nivel alto.

Ejemplo mínimo:

```cpp
ledcSetup(0, 5000, 8);
ledcAttachPin(5, 0);
ledcWrite(0, 128);   // ciclo de trabajo del 50%
```

## 4.10. Comunicación serial

La comunicación serial permite enviar información desde el ESP32 hacia el computador. Esto resulta fundamental para visualizar lecturas de sensores, depurar y comprender el comportamiento del programa durante el laboratorio.

```cpp
Serial.begin(115200);
Serial.println("Iniciando...");
```

Gracias al Monitor Serial del IDE, se puede observar el funcionamiento interno del microcontrolador en tiempo real.

## 4.11. Instrucciones de control

Las instrucciones de control definen la lógica del programa y determinan cómo reaccionará el ESP32 ante diferentes condiciones o eventos. En el contexto de los sistemas embebidos, estas estructuras permiten interpretar sensores, activar actuadores y coordinar acciones en función del tiempo o del estado del sistema.

Se presentan las estructuras más empleadas en esta sesión.

### 4.11.1. Condicional: `if` / `else`

Permite ejecutar un bloque de instrucciones solo cuando se cumple una condición. Si la condición no se cumple, puede ejecutarse un bloque alternativo mediante `else`.

En el siguiente ejemplo, el ESP32 enciende un LED cuando el pin 4 está en nivel alto. Si el valor leído es bajo, el LED se apaga. Es una lógica típica al trabajar con pulsadores o sensores digitales.

```cpp
int valor = digitalRead(4);
if (valor == HIGH) {
  digitalWrite(2, HIGH);
} else {
  digitalWrite(2, LOW);
}
```

### 4.11.2. Bucle contado: `for`

Ejecuta un bloque de instrucciones un número definido de veces. Es útil cuando se requiere repetición controlada, como patrones de parpadeo, secuencias o recorridos sobre un arreglo.

```cpp
for (int i = 0; i < 10; i++) {
  digitalWrite(2, HIGH);
  delay(100);
  digitalWrite(2, LOW);
  delay(100);
}
```

El LED conectado al GPIO 2 parpadea 10 veces, con intervalos de 100 ms. El contador i determina la cantidad de repeticiones, controlando de manera precisa la duración del patrón.

### 4.11.3. Bucle condicional: `while`

Repite un bloque de instrucciones mientras una condición sea verdadera. Se utiliza para esperar un evento, mantener un estado o supervisar una variable hasta que cambie.

```cpp
while (digitalRead(13) == LOW) {
  // Esperando a que el botón sea presionado
}
```

El ESP32 permanece detenido dentro del bucle mientras el botón conectado al pin 13 esté sin presionar (estado LOW). Cuando el estado cambia, el programa continúa. Este patrón es común en sistemas que requieren sincronización con el usuario o con un sensor.

## 4.12. Librerías adicionales

El Arduino IDE permite extender sus capacidades mediante librerías externas. Algunas de las más utilizadas con el ESP32 son:

- **Wire.h** → comunicación I²C
- **SPI.h** → comunicación SPI
- **ESP32Servo.h** → control de servomotores
- **DHTesp.h** → lectura de sensores DHT
- **NewPing** (solo para ultrasonido, si se requiere)

Durante esta sesión se utilizarán únicamente librerías básicas, pero en próximas prácticas se incorporarán librerías de sensores y módulos adicionales, así como herramientas necesarias para IA embebida (TinyML).


***

# Referencias

[1] Naylamp Mechatronics, “ESP32 DevKitC V4 – WiFi Micro-USB,” Naylamp Mechatronics. [Online]. Available: https://naylampmechatronics.com/espressif-esp/1011-esp32-devkitc-v4-esp32-wifi-micro-usb.html

[2] Naylamp Mechatronics, “ESP-WROOM-32 – WiFi,” Naylamp Mechatronics. [Online]. Available: https://naylampmechatronics.com/espressif-esp/382-esp-wroom-32-esp32-wifi.html

[3] Last Minute Engineers, “ESP32 WROOM-32 Pinout Reference,” LastMinuteEngineers.com. [Online]. Available: https://lastminuteengineers.com/esp32-wroom-32-pinout-reference

[4] Espressif Systems, “ESP32-WROOM-32E / ESP32-WROOM-32UE Datasheet,” Espressif Documentation. [Online]. Available: https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf

[5] J’Entreprends la Relève, “Placa Breakout ESP32 38 Pines – Expansor GPIO,” jentreprendslareleve.com. [Online]. Available: https://jentreprendslareleve.com/Placa-Breakout-ESP32-38-Pines-Expansor-GPIO-Compatible-WROOM-g-555382

[6] PicStart35, “Proyectos Electrónicos,” picstart35.blogspot.com. [Online]. Available: https://picstart35.blogspot.com/p/blog-page_16.html

[7] Sigma Electrónica, “Componentes Electrónicos,” sigmaelectronica.net. [Online]. Available: https://www.sigmaelectronica.net/

[8] Wikipedia, “Placa de pruebas,” Wikipedia. [Online]. Available: https://es.wikipedia.org/wiki/Placa_de_pruebas

[9] Naylamp Mechatronics, “Sensor Fotorresistencia LDR-5528,” Naylamp Mechatronics. [Online]. Available: https://naylampmechatronics.com/sensores-luz-y-sonido/241-sensor-fotorresistencia-ldr-5528.html

[10] Wikipedia, “Potenciómetro,” Wikipedia. [Online]. Available: [https://es.wikipedia.org/wiki/Potenciómetro](https://es.wikipedia.org/wiki/Potenci%C3%B3metro)

[11] Fruugo, “12 V Electronic Piezo Buzzer,” Fruugo. [Online]. Available: https://www.fruugo.ae/buzzer-12v-electronic-8595db-3-24v-active-piezo-buzzer-t-continuous-buzzer-alarm-sound-100mm-length-buzzer-1pc/p-174342926-372861783

[12] Steren, “Servomotor con torque de 10 kgf·cm,” Steren. [Online]. Available: https://www.steren.com.mx/servomotor-con-torque-de-10-kgf-cm.html

[13] Naylamp Mechatronics, “Sensor ultrasónico HC-SR04,” Naylamp Mechatronics. [Online]. Available: https://naylampmechatronics.com/sensores-proximidad/10-sensor-ultrasonido-hc-sr04.html