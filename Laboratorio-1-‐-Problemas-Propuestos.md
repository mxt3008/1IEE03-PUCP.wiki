Las experiencias descritas en esta sección constituyen el conjunto de actividades prácticas que el estudiante deberá resolver antes de la primera sesión. Cada una de ellas tiene como objetivo reforzar los conceptos fundamentales del manejo del ESP32, abordando la lectura de señales digitales y analógicas, el control de actuadores básicos, la generación de señales PWM por software, así como la interacción con sensores de distancia y sensores ambientales. Todas las prácticas deben desarrollarse sobre protoboard, verificando las conexiones antes de alimentar el circuito.

Las simulaciones en Wokwi permiten ensayar los montajes antes del laboratorio, aunque se recomienda realizar las pruebas también directamente en hardware para comprender el comportamiento real de cada elemento.

# Experiencia 1 - Encendido y apagado periódico de un LED

## Materiales

- 1 LED
- 1 resistencia de 330 $\Omega$

## Indicaciones

- Conectar el LED al GPIO 2 a través de la resistencia de 330 $\Omega$.
- Escriba un código que encienda y apague el LED de manera cíclica cada 500 ms.

## Simulación

[[1IEE03 - Lab. 1 - Exp.1 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445458839448024065)]

## Solución


```cpp
#define LED 2
void setup() {
  pinMode(LED, OUTPUT);
}
void loop() {
  digitalWrite(LED, HIGH);
  delay(500);
  digitalWrite(LED, LOW);
  delay(500);
}
```

<figure>
<p align="center">
<img width="622" height="600" img src="https://github.com/user-attachments/assets/f30c90a6-5981-41a6-bcda-a49067328ad3 ">
</p>
<figcaption>
<p align="center">
Figura 1. Solución del Problema 1.
</p>
</figcaption>
</figure>

### Reto

- Modificar el código para que el LED parpadee 3 veces rápidamente (máximo 1 segundo por las 3 pulsaciones), haga una pausa de 2 segundos, y repita el patrón indefinidamente.

***

# Experiencia 2 - Control de un LED mediante un pulsador

## Materiales

- 1 LED
- 1 resistencia de 330 $\Omega$
- 1 pulsador
- 1 resistencia de 10 $k\Omega$

## Indicaciones

- Conectar el LED al GPIO 2 y el pulsador al GPIO 13 empleando una resistencia externa en configuración pull-down.
- El LED deberá apagarse al presionar el botón y encenderse al soltarlo.

## Simulación

[[1IEE03 - Lab 1. - Exp.2 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445462345774296065)]


## Solución

```cpp
#define LED 2
#define BUTTON 13

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(BUTTON, INPUT);
}

void loop() {
  int state = digitalRead(BUTTON);
  digitalWrite(LED, state);
}
```

<figure>
<p align="center">
<img width="850" height="600" img src=" https://github.com/user-attachments/assets/d423a4ee-a9b5-41c3-8fd2-8182d95a4282">
</p>
<figcaption>
<p align="center">
Figura 2. Solución del Problema 2.
</p>
</figcaption>
</figure>

### Reto

- Modificar el código para que el LED cambie de estado con cada posición, es decir, actúe como un conmutador.


***


# Experiencia 3 - Control de brillo mediante PWM

## Materiales

- 5 LEDs de colores
- 5 resistencias de 330 $\Omega$

## Indicaciones

- Conectar los LEDs a los pines GPIO 2, 0, 4, 16 y 17.
- Implementar un programa para variar el ciclo de trabajo de cada LED, logrando intensidades de 20%, 40%, 60%, 80% y 100% respectivamente. Para lograrlo, utilice bucles que enciendan y apaguen cada LED dentro de un mismo periodo, variando el tiempo de encendido y apagado según la intensidad deseada.

## Simulación

[[1IEE03 - Lab 1. - Exp.3 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445464341737832449)]

## Solución

```cpp
int leds[] = {2, 0, 4, 16, 17};
float duty[] = {0.2, 0.4, 0.6, 0.8, 1.0};  // porcentaje de brillo
int periodo = 1000; // microsegundos (1 kHz)

void setup() {
  for (int i = 0; i < 5; i++) {
    pinMode(leds[i], OUTPUT);
  }
}

void loop() {
  // Un ciclo completo de PWM por software
  for (int i = 0; i < 5; i++) {
    int tiempo_on = periodo * duty[i];
    int tiempo_off = periodo - tiempo_on;
    digitalWrite(leds[i], HIGH);
    delayMicroseconds(tiempo_on);
    digitalWrite(leds[i], LOW);
    delayMicroseconds(tiempo_off);
  }
}
```

<figure>
<p align="center">
<img width="646" height="600" img src="https://github.com/user-attachments/assets/b28a0b66-b636-4e57-ac82-02b973495268">
</p>
<figcaption>
<p align="center">
Figura 3. Solución del Problema 3.
</p>
</figcaption>
</figure>


### Reto

- Encendido secuencial: Modificar el código para que los LEDs se enciendan uno tras otro con su brillo asignado, manteniendo cada uno activo 1 segundo antes de pasar al siguiente.
- Brillo dinámico: Programar un barrido gradual del brillo (0 → 100 → 0 %) en un único LED, generando un efecto de “respiración”.


***

# Experiencia 4 - Lectura de un sensor de ultrasonido (HC-SR04)

## Materiales

- Sensor de ultrasonido HC-SR04
- 1 resistencia de 330 $\Omega$
- 1 resistencia de 470 $\Omega$

## Indicaciones

- Conectar el sensor a los siguientes pines del ESP32:
    - TRIG → GPIO 12
    - ECHO → GPIO 14 (empleando un divisor de tensión con las resistencias brindadas
    - VCC → 5V, GND → GND
- Implementar un programa que calcule y muestre en el monitor serial la distancia al objeto en centímetros.

<aside>
❗El pin ECHO entrega 5V, lo que dañaría el ESP32,. Por ello, debe emplearse un divisor de
voltaje con las resistencias de 330 $\Omega$ y 470 $\Omega$.

</aside>

## Simulación

[[1IEE03 - Lab 1. - Exp.4 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445531976717305857)]


### Solución

```cpp
#define TRIG 12
#define ECHO 14

void setup() {
  Serial.begin(115200);
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  long duration = pulseIn(ECHO, HIGH);
  float distance = duration * 0.034 / 2;
  Serial.print("Distancia: ");
  Serial.print(distance);
  Serial.println(" cm");
  delay(1000);
}
```

<figure>
<p align="center">
<img width="602" height="600" img src="https://github.com/user-attachments/assets/9d1261fd-0bc8-4752-8381-6c3790b5f71a">
</p>
<figcaption>
<p align="center">
Figura 4. Solución del Problema 4.
</p>
</figcaption>
</figure>


### Reto

- Encender un LED cuando la distancia sea menor a 15 cm y apagarlo en caso contrario.

***

# Experiencia 5 - Control de un servomotor

## Materiales

- 1 Servomotor
- Fuente de 5V — Sea del módulo o externa (con tierra común)

## Indicaciones

- Conectar el pin de control del servomotor al GPIO 13.
- Implementar un programa para que el servomotor gire sucesivamente, en intervalos de 1 segundo, a los ángulos -90°, -45°, 0°, 45°, 90°.

## Simulación

[[1IEE03 - Lab 1. - Exp.5 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445533743548292097)]


## Solución

```cpp
#include <Servo.h>
Servo myservo;

void setup() {
  myservo.attach(13);
}

void loop() {
  int angles[] = {0, 45, 90, 135, 180};
  for (int i=0; i<5; i++){
    myservo.write(angles[i]);
    delay(1000);
  }
}
```

<figure>
<p align="center">
<img width="787" height="600" img src="https://github.com/user-attachments/assets/d50289f8-b7f9-49e5-86f0-6097b5e74e54">
</p>
<figcaption>
<p align="center">
Figura 5. Solución del Problema 5.
</p>
</figcaption>
</figure>


### Reto

- Modificar el código para que el servo oscile de ida y vuelta de forma continua, con una pausa de 2 s en los extremos.

***

# Experiencia 6 - LDR: Control automático de brillo

## Materiales

- 1 LDR
- 1 resistencia de 10 $k\Omega$
- 1 resistencia de 330 $\Omega$
- 1 LED

## Indicaciones

- Conectar el LED al GPIO 2.
- Conectar el LDR mediante un divisor de voltaje usando la resistencia de 10 $k\Omega$. al GPIO 34 (ADC1).
- Implementar un programa que utilice la entrada analógica para medir niveles de luminosidad empleando el LDR, y con esa lectura ajustar al brillo del LED.

## Simulación

[[1IEE03 - Lab 1. - Exp.6 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445544313597961217)]

## Solución

```cpp
#define LDR 34
#define LED 2

void setup() {
  pinMode(LED, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  int lectura = analogRead(LDR);        // Rango: 0–4095
  int brillo = map(lectura, 0, 4095, 255, 0); // más luz → menos brillo

  // PWM por software (~1 kHz)
  digitalWrite(LED, HIGH);
  delayMicroseconds(brillo * 4);
  digitalWrite(LED, LOW);
  delayMicroseconds((255 - brillo) * 4);

  Serial.printf("Luz: %d  Brillo: %d\n", lectura, brillo);
}
```

<figure>
<p align="center">
<img width="805" height="600" img src="https://github.com/user-attachments/assets/70b36828-a848-44d3-895c-59f0490478b7">
</p>
<figcaption>
<p align="center">
Figura 6. Solución del Problema 6.
</p>
</figcaption>
</figure>

### Reto

- Implementar un sistema que encienda el LED solo cuando la luz sea menor a cierto umbral (ej. cuando `lectura>3000`),y permanezca apagado en caso contrario.

***


# Experiencia 7 - Sensor de humedad y temperatura DHT11 / DHT22

## Materiales

- 1 sensor DHT11 o DHT22
- 1 LED
- 1 resistencia de 330 $\Omega$

## Indicaciones

- Conectar el sensor DHT (SDA) al pin GPIO 4 y el LED al GPIO 2.
- Implementar un programa que evalúe la temperatura y humedad ambiental, y encienda el LED si dichos valores superan cierto umbral (>30° y < 40%).

## Simulación

[[1IEE03 - Lab 1. - Exp.7 - Wokwi ESP32, STM32, Arduino Simulator](https://wokwi.com/projects/445544752969166849)]

## Solución

```cpp
#include "DHT.h"

#define DHTPIN 4
#define DHTTYPE DHT22  // o DHT11
#define LED 2

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
  pinMode(LED, OUTPUT);
}

void loop() {
  float temperatura = dht.readTemperature();
  float humedad = dht.readHumidity();

  if (isnan(temperatura) || isnan(humedad)) {
    Serial.println("Error de lectura del DHT");
    return;
  }

  Serial.printf("Temp: %.1f°C | Humedad: %.1f%%\n", temperatura, humedad);

  if (temperatura > 30 || humedad < 40) {
    digitalWrite(LED, HIGH);  // Alerta
  } else {
    digitalWrite(LED, LOW);
  }

  delay(2000);
}

```

<figure>
<p align="center">
<img width="660" height="600" img src="https://github.com/user-attachments/assets/96f5699c-990b-42e9-bed7-c634e9cfa195">
</p>
<figcaption>
<p align="center">
Figura 7. Solución del Problema 7.
</p>
</figcaption>
</figure>

### Reto

- Añadir un segundo LED que indique estado ‘Normal’, es decir, dentro del umbral tolerable.

