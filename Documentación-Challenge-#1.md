# Diseño e Implementación de un Sistema IoT para la Detección Temprana de Incendios en los Cerros Orientales de Bogotá con Monitoreo en Tiempo Real y Notificación Automática a Autoridades

## Autores : Rafael Salcedo, Tomás Barrios y Andrea Sosa

## Resumen General

Este trabajo tiene como objetivo diseñar un sistema IoT para realizar la detección temprana de incendios en los cerros orientales de Bogotá. La solución propuesta se basa en un sistema que utiliza sensores de temperatura, detección de gases inflamables y detección de llamas que están todos conectados a un microcontrolador Arduino Uno R3. Una pantalla LCD es la forma que usa para mostrar la información y si se detecta un incendio se activa un sistema de alarmas visuales y sonoras. El objetivo de esta solución está en la combinación de la detección temprana de incendios junto con la mejora del tiempo de respuesta ante situaciones de emergencia favoreciedno los escenarios de prevención y control de incendios que ocurren en las áreas ecológicas más vulnerables.

**Motivación y Justificación**

Los incendios forestales ocasionan daños importantes por los efectos que producen a la biodiversidad y al ecosistema de los cerros orientales de Bogotá, además de acarrear perdidas económicas y en la calidad de aire [1]. Por el momento, los incendios en los cerros orientales de Bogotá son detectados por la observación y por lo tanto el tiempo de respuesta es elevado. Automatizar la detección de incendios favorece la rapidez de respuesta ante situaciones de emergencia. Para el prototipo se ha elegido un hardware de bajo coste por la necesidad de que el sistema sea escalable en versiones futuras y sea accesible a la mayoría de los casos en la región.

**Estructura de la documentación**

1. **Introducción** - Contexto del problema y objetivos del proyecto.
2. **Solución Propuesta** - Descripción del sistema (hardware, software) y restricciones de diseño.
 **Requisitos del Sistema** - Requisitos funcionales: detección de incendios, activación de alarmas, visualización en LCD, etc; requisitos no funcionales: eficiencia, fiabilidad, resistencia ambiental, etc; requisitos de interfaz de comunicación.
 **Diseño del sistema** - Descripción de hardware, conexiones de sensores y actuadores, diagrama de software.
4. **Implementación y Configuración** - Montaje físico, configuración de software y pruebas preliminares.
5. **Validación Experimental** - Metodología; evaluación del rendimiento y análisis de resultados en diferentes escenarios.
6. **Análisis de Resultados** - Eficiencia de deteccion, fiabilidad, rendimiento, limitaciones.
7. **Implementación Real** - Consideraciones y viabilidad.
6. **Conclusiones y Mejoras** - Resumen de hallazgos más relevantes; limitaciones y recomendaciones para próximas optimizaciones.
 

## Solución Propuesta

### Objetivos

Para garantizar que el diseño del sistema IoT cumpla con los requisitos establecidos, se han definido los siguientes objetivos bajo la metodología SMART:

**Específico:** Desarrollar un prototipo funcional capaz de detectar incendios en los cerros orientales de Bogotá mediante la medición de temperatura, presencia de gases y detección de llamas, alertando in situ con alarmas visuales y sonoras.

**Medible:** Implementar un sistema con sensores calibrados para detectar incrementos de temperatura periodos cortos, concentraciones de gases por encima de 700 ppm y llamas en un radio cercano.

**Alcanzable:** Utilizar un microcontrolador Arduino Uno R3 y sensores de bajo costo del kit SunFounder para la implementación del sistema.

**Relevante:** Minimizar los tiempos de respuesta ante incendios en una zona ecológica crítica mediante la detección y alerta en tiempo real.

**Limitado en el tiempo:** Completar la implementación y validación del prototipo en un periodo definido.

### Diseño del Sistema

El diseño del sistema IoT para la detección temprana de incendios se basa en una arquitectura de hardware y software que cumple con el estándar **ISO/IEC/IEEE 29148:2011** para la especificación de requisitos de sistemas.

### Requisitos del Sistema

#### Requisitos Funcionales

- Detectar aumentos abruptos de temperatura y presencia de gases inflamables.
- Identificar la presencia de llamas en el entorno.
- Activar alarmas visuales y sonoras en caso de detección de incendio.
- Mostrar en tiempo real los valores de los sensores en el display LCD.

#### Requisitos No Funcionales

- El sistema debe operar con un consumo energético eficiente.
- La detección debe ser rápida y confiable para minimizar falsas alarmas.
- Debe ser resistente a condiciones ambientales adversas.

#### Requisitos de Interfaz

- Comunicación entre el microcontrolador y los sensores mediante protocolos estándar (I2C, OneWire, entradas analógicas/digitales).
- Interfaz visual mediante LCD 16x2 para mostrar información en tiempo real.
- Alarmas audibles y visuales para una respuesta rápida.

### Restricciones del Diseño

#### Técnicas  
- Uso exclusivo de hardware de bajo costo y fácil acceso (Arduino Uno R3 y sensores SunFounder).  
- Operación autónoma sin necesidad de conexión a internet.  
- Capacidad de procesamiento limitada del microcontrolador.  

#### Económicas  
- Desarrollo con componentes de bajo costo para garantizar accesibilidad y viabilidad.  

#### Espacio y peso  
- Diseño compacto y liviano para facilitar su instalación en zonas de difícil acceso.  

#### Escalabilidad  
- Posibilidad de ampliar la red de sensores en futuras versiones para mejorar cobertura y precisión. Así como la implementación de protocolos de configuración.



### Arquitectura del Sistema

#### Arquitectura Hardware

El sistema se basa en una estructura de hardware que integra diversos componentes esenciales para la detección y respuesta ante incendios. En su núcleo, el **microcontrolador Arduino Uno R3** recibe y procesa señales provenientes de sensores especializados:  

- **DS18B20** para temperatura.  
- **MQ-2** para gases inflamables.  
- **Sensor infrarrojo** para la detección de llamas.  

Para la retroalimentación al usuario, se emplea una **pantalla LCD 16x2 I2C** que muestra en tiempo real los valores capturados. Además, se han implementado mecanismos de alerta mediante un **buzzer pasivo** para emitir sonidos de advertencia y un sistema de **luces LED (rojo, amarillo y verde)** que indica el estado del sistema. En caso de detectarse positivo dos de los factores, se emitirá una alarma de ciclo largo, menos alarmante, y se encenderá un LED amarillo. Por otro lado, si se detectan 3 factores, la alerta será de ciclo corto, alarmante y se encederá un LED rojo.

Esta configuración permite la detección rápida de incendios en entornos críticos, facilitando una respuesta inmediata ante situaciones de riesgo.

#### Arquitectura Software

El software se ha diseñado definiendo funciones para cada una de las principales responsabilidades del sistema. Se han implementado funciones específicas para:

- **Adquisición de datos** desde los sensores.  
- **Procesamiento de los valores capturados** y aplicación de umbrales para determinar condiciones de alerta.  
- **Gestión de actuadores** como el buzzer y los LEDs para generar alarmas visuales y sonoras.  
- **Actualización de la pantalla LCD** con la información del estado del sistema.  

Esta estructura facilita la organización y mantenimiento del código, permitiendo una mejor comprensión e implementación del sistema.

### Diagramas

Se han elaborado un **diagrama de bloques** y un **diagrama de actividad** para describir la arquitectura y el flujo del sistema.

- **Diagrama de bloques (Hardware):** Representa la estructura general del sistema, mostrando la relación entre los sensores, el microcontrolador y los actuadores.  
  - El **Arduino Uno R3** actúa como el centro de procesamiento, recibiendo datos del sensor de temperatura **DS18B20** mediante el protocolo **OneWire**, del sensor de gas **MQ-2** a través de una **entrada analógica** y del sensor de llama infrarrojo por una **entrada digital**.  
  - Los datos procesados se reflejan en la pantalla **LCD 16x2**, conectada mediante el protocolo **I2C**.  
  - En caso de detección de una condición de alerta, el sistema activa los actuadores: un **buzzer pasivo** para la alarma sonora y LEDs para la indicación visual del estado del sistema.  

![Untitled diagram-2025-02-17-152027 (1)](https://github.com/user-attachments/assets/84c51b59-52b8-427b-abb1-c3ce80432c63)
- **Diagrama de bloques (Software):** muestra el flujo de decisión del sistema IoT para detectar incendios, indicando cómo los sensores evalúan condiciones y activan alarmas según la severidad del evento.
    - Entrada de Sensores: El sistema recopila datos de un sensor de temperatura DS18B20, un sensor de gas MQ y un sensor de llama/botón.
    - Evaluación de Condiciones: Arduino analiza si dos o más sensores detectan valores anómalos para determinar una posible situación de incendio.
    - Estados del Sistema:
        - Estado Seguro: Si menos de dos sensores detectan peligro, se enciende el LED verde y el LCD muestra las lecturas.
        - Posible Incendio: Si exactamente dos condiciones se cumplen, se enciende el LED amarillo y el LCD muestra una advertencia.
        - Incendio Seguro: Si las tres condiciones se cumplen, se activa el LED rojo, el buzzer y el LCD indica "Peligro".
    - Notificación y Alarma: En caso de incendio confirmado, el buzzer suena en intervalos y los LEDs indican la severidad del evento.
    - Reinicio del Sistema: Cuando las condiciones vuelven a la normalidad, el sistema apaga las alarmas y enciende el LED verde.


![mermaid-diagram-2025-02-17-165325 (1)](https://github.com/user-attachments/assets/9ec52be5-cdf9-457a-bf0d-b1773e7b5c71)

- **Diagrama de actividad:** Ilustra el flujo de decisiones del sistema.  
  - Se inicia con la **medición de datos** por parte de los sensores.  
  - Los valores son enviados al **microcontrolador Arduino Uno R3**, que evalúa si los valores superan los umbrales establecidos.  
  - En caso afirmativo, se activa una **alarma** mediante el buzzer y los LEDs.  
  - Independientemente de la activación de la alarma, los **datos de los sensores se actualizan continuamente** en la pantalla LCD en tiempo real.  
  - Para representar el **ciclo continuo de lectura de sensores**, se ha utilizado una **estructura de bucle** en el diagrama, asegurando que el sistema opere de manera ininterrumpida.  

![activity diagram iot (1)](https://github.com/user-attachments/assets/a4185632-02b4-46af-9f08-a1936a3029f1)


### Interconexión Hardware

El sistema se diseñó considerando la escalabilidad a una solución real. Se presentan los esquemáticos de interconexión del **prototipo funcional**.
![image](https://github.com/user-attachments/assets/aaf86671-eba1-4ff9-b376-60f5acb49035)

### Umbrales de Temperatura de Incendio
En el proceso de diseño, inicialmente se estableció un umbral de temperatura entre **8.4°C y 13°C**. Sin embargo, durante las pruebas en laboratorio, se observó que la temperatura ambiente promedio era de **24°C**, por lo que se escaló el umbral a **27°C** para facilitar las pruebas y garantizar una detección efectiva.

### Detección de Gases, Humo y Llama
El sistema incorpora sensores específicos para detectar incendios:
- **Sensor DS18B20 (Medición de Temperatura)**: Se utilizó este sensor debido a su alta fiabilidad y precisión en la detección de temperatura, permitiendo establecer umbrales adecuados para la detección de incendios.
- **Sensor MQ-2 (Detección de Gases Inflamables y Humo)**: Se estableció un umbral de **300 ppm** como valor crítico para indicar la presencia de gases inflamables en concentraciones peligrosas.
- **Sensor de Llama**: Detecta la presencia de llamas en un rango de 760 nm a 1100 nm de longitud de onda. Se ha configurado para activar alertas cuando se detecta radiación infrarroja en un umbral superior al nivel de fondo normal.

### Estándares de Ingeniería Utilizados
Para garantizar la confiabilidad del sistema, se han considerado los siguientes estándares:
- **ISO/IEC/IEEE 29148:2011**: Definición de requerimientos funcionales y no funcionales en sistemas de ingeniería.
- **IEEE 802.15.4**: Protocolo de comunicación inalámbrica para IoT de bajo consumo, aplicable a la conectividad entre los sensores y la unidad central.
- **UML y SMART**: Métodos utilizados para la documentación y estructuración del diseño del sistema.

### Criterios de Diseño Establecidos
Los criterios de diseño fueron definidos considerando la funcionalidad y las condiciones del entorno de implementación:
- **Precisión en la medición**: Se seleccionaron sensores con márgenes de error mínimos para evitar falsas alarmas.
- **Tiempo de respuesta**: El sistema debe detectar una anomalía y generar una alerta en menos de **5 segundos**.
- **Tolerancia a fallos**: Redundancia en la detección mediante múltiples sensores para minimizar falsos positivos.
- **Consumo energético**: Se diseñó el sistema para operar con bajo consumo energético, empleando protocolos de comunicación optimizados.

Con estas modificaciones, el diseño del sistema cumple con estándares reconocidos y garantiza una detección temprana de incendios eficiente y precisa.


## Configuración Experimental

### Objetivo de la Experiencia
Validar el funcionamiento del sistema de detección temprana de incendios mediante pruebas controladas con los sensores de temperatura, gas y llama, evaluando la respuesta de los actuadores (LEDs, buzzer y LCD) bajo diferentes escenarios de riesgo.

### Descripción del Alambrado
El sistema está conectado en una **placa protoboard**, con el **Arduino Uno R3** como unidad central de procesamiento.

#### Conexión de Sensores:
- **DS18B20 (Temperatura)** → Pin digital 2
- **MQ-2 (Gas)** → Pin analógico A1
- **Sensor de llama** → Pin digital 1

#### Conexión de Actuadores:
- **LED verde** → Pin digital 8
- **LED amarillo** → Pin digital 10
- **LED rojo** → Pin digital 9
- **Buzzer** → Pin digital 12
- **Pantalla LCD I2C** → SDA (A4), SCL (A5), VCC (5V), GND (GND)

---

## Resultados Experimentales

### Pruebas Realizadas
Se realizaron **pruebas unitarias** para verificar el correcto funcionamiento de cada sensor y actuador de forma independiente, seguidas de **pruebas de integración** para evaluar la respuesta del sistema completo.

#### **Pruebas Unitarias:**
- **Sensor de Temperatura:** Se compararon las lecturas del DS18B20 al aire y rodeándolo con las manos para ver su comportamiento y verificar precisión.
- **Sensor de Gases:** Se expuso el MQ-2 a diferentes fuentes de gas y se midió su respuesta.
- **Sensor de Llama:** Se probó con una fuente de llama real y con objetos oscuros para evaluar sensibilidad.
- **Actuadores (LEDs, buzzer y LCD):** Se activaron manualmente con señales digitales desde el Arduino.

#### **Pruebas de Integración:**
Se probaron tres escenarios distintos, combinando los sensores y evaluando la reacción del sistema:

##### **Escenario 1: Condiciones normales (Sin peligro)**
- **Entrada:** Temperatura ambiente (23°C), sin gases detectados, sin presencia de llama.
- **Salida esperada:**
  - LED verde encendido
  - LED amarillo y rojo apagados
  - Buzzer inactivo
  - LCD muestra valores normales
- **Resultado obtenido:** Coincide con la expectativa.

##### **Escenario 2: Posible Incendio (2 factores activados)**
- **Entrada:** Aumento de temperatura (> 25°C) y detección de gases inflamables (> 700 en valor analógico).
- **Salida esperada:**
  - LED amarillo encendido
  - LED rojo apagado
  - Buzzer activado con intervalo de 2 segundos
  - LCD muestra "POSIBLE INCENDIO!"
- **Resultado obtenido:** Coincide con la expectativa.

##### **Escenario 3: Incendio Confirmado (3 factores activados)**
- **Entrada:** Aumento de temperatura (> 25°C), detección de gases (> 700) y detección de llama.
- **Salida esperada:**
  - LED rojo encendido
  - LED amarillo y verde apagados
  - Buzzer activado con intervalo de 500 ms
  - LCD muestra "INCENDIO SEGURO!"
- **Resultado obtenido:** Coincide con la expectativa.

---

## Análisis de Resultados

### **Eficiencia en la Detección**
- El sistema responde correctamente a los distintos niveles de alerta.
- Se observó que el sensor MQ-2 tarda unos segundos en estabilizarse, lo que puede generar retrasos en la detección de gases.
- Al igual que el sensor de gases MQ-2, el sensor de temperatura DS18B20 tarda tiempo en equilibrarse luego de un cambio de temperatura.

### **Fiabilidad y Precisión**
- La combinación de sensores evita falsas alarmas, ya que se requiere la activación de al menos dos factores para generar una alerta significativa.
- La medición de temperatura del DS18B20 es estable y precisa.

### **Rendimiento del Hardware**
- El Arduino Uno maneja correctamente los sensores y actuadores sin sobrecarga.
- El buzzer y los LEDs responden sin retrasos.
- La actualización del LCD es constante.

### **Limitaciones Detectadas**
- **Sensor de llama:** Puede ser afectado por la iluminación ambiental; se recomienda calibración adicional.
- **Tiempo de activación del MQ-2:** Requiere precalentamiento antes de ofrecer mediciones estables.

## Implementación Real y Viabilidad del Sistema

Si bien el prototipo desarrollado permite evaluar el concepto de detección temprana de incendios mediante sensores conectados a un Arduino Uno R3, su implementación a gran escala requiere modificaciones y mejoras para garantizar su efectividad en entornos reales.

### Consideraciones para la Implementación Real

Para desplegar el sistema en una zona extensa como los cerros orientales de Bogotá, se deben abordar los siguientes aspectos clave:

- **Infraestructura de Comunicaciones**: La falta de conectividad en muchas áreas obliga a considerar tecnologías de comunicación de largo alcance como LoRaWAN o redes de malla [2].
- **Autonomía Energética**: Se requeriría alimentación mediante paneles solares y/o baterías de respaldo para asegurar el funcionamiento continuo.
- **Sensores de Grado Industrial**: Para mejorar la precisión y durabilidad, los sensores del prototipo deben ser reemplazados por versiones más robustas y con certificaciones ambientales.
- **Mecanismos de Alerta**: Se integrarían sistemas de alerta remota a cuerpos de bomberos y autoridades mediante plataformas en la nube y aplicaciones móviles.

### Viabilidad Técnica y Económica

- **Factibilidad Técnica**: El uso de tecnología IoT con comunicación inalámbrica y sensores especializados es viable, pero requiere pruebas extensivas en condiciones reales para calibrar umbrales y minimizar falsas alarmas.
- **Costos de Implementación**: La migración del prototipo a un sistema funcional a gran escala implica costos elevados en hardware, infraestructura y mantenimiento. Sin embargo, su implementación escalonada en zonas críticas podría optimizar la inversión.
- **Sostenibilidad**: La integración con fuentes de energía renovables y el uso de redes de bajo consumo permitirían un mantenimiento eficiente y costos operativos reducidos.
- **Impacto Social y Ambiental**: Un sistema de detección temprana de incendios contribuiría significativamente a la conservación de los ecosistemas, reducción de pérdidas económicas y protección de comunidades cercanas.

## Conclusiones, Retos y Trabajo Futuro

El prototipo del sistema IoT para detección temprana de incendios en los cerros orientales de Bogotá, ha mostrado ser una solución eficaz y realizable para mejorar la respuesta ante emergencias. Durante las pruebas, el sistema ha reaccionado correctamente a niveles de alerta, mostrando capacidad para diferenciar entre una amenaza potencial y una confirmación de incendio.
### Retos Presentados
La calibración de los sensores, sobre todo el sensor de temperatura, presentó algunos inconvenientes debido a rangos de temperaturas inapropiados de acuerdo al ambiente.
La sensibilidad del sensor de llamas frente a la iluminación ambiental provocó la necesidad de ajustar los umbrales de detección.
La integración del software fue necesario optimizarla, ya que la actualización de datos en la pantalla LCD podía afectar la velocidad de respuesta del sistema.
### Trabajo Futuro
Se buscaría implementar comunicación sin hilos para enviar alertas remotas a entidades del gobierno y brigadas de emergencia.
Ampliar el sistema sirviendo de más sensores distribuidos sobre diferentes puntos de los cerros.
Integrar inteligencia artificial en el objetivo de mejorar la correcta detección de incendios, así como reducir las falsas alarmas.
Desarrollar una aplicación móvil que permita el monitoreo, el mismo tiempo, realizar configuraciones sobre el sistema de manera remota.
El sistema desarrollado supone un gran avance para la detección temprana de incendios, así como una base sólida para futuras mejoras y escalabilidad. 

## Referencias

[1] D. Beltrán, "Alerta por incendios forestales en el norte de Bogotá: vecinos alarmados por gruesa columna de humo," Infobae, 23 de enero de 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/01/23/nuevo-reporte-de-incendios-forestales-en-el-norte-de-bogota-se-registra-una-columna-de-humo/. [Accedido: 17 de febrero de 2025].

[2] BECOLVE DIGITAL, "¿Qué es LoRaWAN?", BECOLVE Digital Blog, [Online]. Available: https://becolve.com/blog/que-es-lorawan/. [Accessed: 17-Feb-2025].

## Anexos
Código fuente:
```xml
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

// Definición de pines y umbrales
#define TEMP_THRESHOLD 25       // 37°C para prueba (ajustar a 15°C para Bogotá)
#define GAS_THRESHOLD 700       // Valor analógico para gases
#define FLAME_BUTTON_PIN 1      // Sensor de llama

// Configuración de componentes
const int buzzer = 12;          // Zumbador en D12
const int gasSensorPin = A1;    // Sensor de gas en A1

// LEDs
int red_led = 9;                // LED Rojo en D9
int green_led = 8;              // LED Verde en D8
int yellow_led = 10;            // LED Amarillo en D10 (nuevo)

// LCD con I2C (dirección 0x27 puede variar, usar I2C Scanner si es necesario)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Configuración del sensor de temperatura DS18B20
#define ONE_WIRE_BUS 2          // Pin donde está conectado el sensor DS18B20
OneWire oneWire(ONE_WIRE_BUS);  
DallasTemperature sensors(&oneWire); 

// Variables de estado
bool alarmActive = false;            
unsigned long previousAlarmTime = 0; 
int alarmInterval = 0;               

void setup() {
  pinMode(buzzer, OUTPUT);
  pinMode(red_led, OUTPUT);
  pinMode(green_led, OUTPUT);
  pinMode(yellow_led, OUTPUT);         // Configuración del LED amarillo
  pinMode(FLAME_BUTTON_PIN, INPUT_PULLUP);

  lcd.init();       
  lcd.backlight();  

  digitalWrite(green_led, HIGH); // Estado seguro inicial
  digitalWrite(red_led, LOW);    // Aseguramos que rojo esté apagado
  digitalWrite(yellow_led, LOW); // LED amarillo apagado inicialmente

  lcd.setCursor(0, 0);
  lcd.print("Sistema Listo");

  sensors.begin();
}

void loop() {
  // Lectura de sensores
  sensors.requestTemperatures();                
  float temp = sensors.getTempCByIndex(0);        
  int gasValue = analogRead(gasSensorPin);        
  bool buttonFlame = digitalRead(FLAME_BUTTON_PIN) == LOW; 
  
  // Contar condiciones cumplidas
  int conditionsMet = 0;
  if (temp > TEMP_THRESHOLD) conditionsMet++;
  if (gasValue > GAS_THRESHOLD) conditionsMet++;
  if (buttonFlame) conditionsMet++;

  // Lógica de detección
  if (conditionsMet >= 2) {
    // Actualiza los LEDs en cada iteración
    triggerAlarm(conditionsMet);
    alarmActive = true;
    
    // Configura el intervalo de la alarma según las condiciones
    if (conditionsMet == 2) {
      alarmInterval = 2000; // Posible incendio: cada 2 segundos
    } else if (conditionsMet == 3) {
      alarmInterval = 500;  // Incendio seguro: cada 0.5 segundos
    }
    // Activa la alarma según el intervalo
    if (millis() - previousAlarmTime >= alarmInterval) {
      tone(buzzer, 1000, 500); // Activa el zumbador por 500 ms
      previousAlarmTime = millis();
    }
  } else {
    if (alarmActive) resetSystem();
    alarmActive = false;
  }

  updateDisplay(temp, gasValue, buttonFlame, conditionsMet);
}

// Función para activar la alarma y configurar los LEDs según las condiciones
void triggerAlarm(int conditionsMet) {
  lcd.clear();
  lcd.setCursor(0, 0);
  digitalWrite(green_led, LOW); // Desactiva el LED verde

  if (conditionsMet == 2) {
    // Se enciende solo el LED amarillo
    digitalWrite(red_led, LOW);
    digitalWrite(yellow_led, HIGH);
    lcd.print("POSIBLE INCENDIO!");
  } else if (conditionsMet == 3) {
    // Se enciende el LED rojo y se apaga el amarillo
    digitalWrite(red_led, HIGH);
    digitalWrite(yellow_led, LOW);
    lcd.print("INCENDIO SEGURO!");
  }
}

// Función para resetear el sistema
void resetSystem() {
  noTone(buzzer);
  digitalWrite(red_led, LOW);
  digitalWrite(yellow_led, LOW);
  digitalWrite(green_led, HIGH);
}

// Actualizar pantalla LCD
void updateDisplay(float temp, int gas, bool flame, int conditionsMet) {
  lcd.clear();
  lcd.setCursor(0, 0);
  
  if (alarmActive) {
    if (conditionsMet == 2) {
      lcd.print("POSIBLE INCENDIO!");
    } else if (conditionsMet == 3) {
      lcd.print("INCENDIO SEGURO!");
    }
    lcd.setCursor(0, 1);
    lcd.print("Llama:");
    lcd.print(flame ? "SI " : "NO ");
  } else {
    lcd.print("Temp: ");
    lcd.print(temp);
    lcd.print("C");
    lcd.setCursor(0, 1);
    lcd.print("Gas: ");
    lcd.print(gas);
    lcd.print("   ");
  }
}
```

