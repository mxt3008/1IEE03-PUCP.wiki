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

