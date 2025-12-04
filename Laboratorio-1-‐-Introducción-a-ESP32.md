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
<img width="1324" height="540" img src="https://github.com/user-attachments/assets/88ce304a-5e40-42af-a1cd-1c727c9fb307">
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
<img width="549" height="400" img src="https://github.com/user-attachments/assets/7824f2e3-316f-4397-9d20-ee902f024416">
<img width="400" height="400" img src="https://github.com/user-attachments/assets/8b18402d-9559-4d66-bdf4-e6b5eff1f267">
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
<img width="568" height="400" img src="https://github.com/user-attachments/assets/364cdf51-6c69-4a7a-9a8d-9fb631f2a061">
<img width="400" height="400" img src="https://github.com/user-attachments/assets/af68aaa4-3c72-4646-8fdb-ba3679fcff8b">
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
