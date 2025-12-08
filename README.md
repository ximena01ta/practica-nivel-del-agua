# PRACTICA - NIVEL DEL AGUA

## Introducción
Los datos del ultrasonico podrán ser visibles porque usaremos una pantalla LCD para mandar información del ejercicio de nivel de agua. 

## Materiales
Simulador WOKWI (https://wokwi.com) :
- Tarjeta ESP32
- LCD 16x2
- Ultrasonico
- Leds
- Resistencias

## Procedimiento
1. En el buscador ingresar la página https://wokwi.com

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-05%20010958.png)

2. Seleccionar la opción ``ESP32`` en ambos casos

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-05%20011019.png)
![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-05%20011217.png)

Nos llevará a la siguiente página:

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-05%20010757.png)

3. En la parte de ``sketch.ino`` nos muestra el código anterior que debemos borrar para colocar el nuevo a continuación:

````
#include <LiquidCrystal_I2C.h>
#define I2C_ADDR    0x27
#define LCD_COLUMNS 20
#define LCD_LINES   4
const int Trigger = 4;   //Pin digital 2 para el Trigger del sensor
const int Echo = 15;   //Pin digital 3 para el Echo del sensor
const int led1 = 19;
const int led2 = 18;
const int led3 = 5;
const int led4 = 17;

// defines variables
long duration;
int distance;
int safetyDistance;
LiquidCrystal_I2C lcd(I2C_ADDR, LCD_COLUMNS, LCD_LINES);

void setup() {
  Serial.begin(9600);//iniciailzamos la comunicación
  pinMode(Trigger, OUTPUT); //pin como salida
  pinMode(Echo, INPUT);  //pin como entrada
  digitalWrite(Trigger, LOW);//Inicializamos el pin con 0
  lcd.init();
  lcd.backlight();
pinMode(led1, OUTPUT);
pinMode(led2, OUTPUT);
pinMode(led3, OUTPUT);
pinMode(led4, OUTPUT);
}

void loop()
{

// Clears the trigPin
digitalWrite(Trigger, LOW);
delayMicroseconds(2);

// Sets the trigPin on HIGH state for 10 micro seconds
digitalWrite(Trigger, HIGH);
delayMicroseconds(10);
digitalWrite(Trigger, LOW);

// Reads the echoPin, returns the sound wave travel time in microseconds
duration = pulseIn(Echo, HIGH);

// Calculating the distance
distance= duration*0.034/2;
safetyDistance = distance;

if (safetyDistance >= 300 && safetyDistance <=400)
{
  digitalWrite(led1, HIGH);
  digitalWrite(led2, LOW);
  digitalWrite(led3, LOW);
  digitalWrite(led4, LOW);
     lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("BIENVENIDOS");
  lcd.setCursor(0, 1);
  lcd.print("MODULO 5");

delay(1500);
 lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("HELEN XIMENA");
  lcd.setCursor(0, 1);
  lcd.print("ING.MECANICO");
 
delay(1500);
lcd.clear();
lcd.setCursor(0, 0);
  lcd.print("Distancia: ");
  lcd.print(distance);      //Enviamos serialmente el valor de la distancia
  lcd.print("cm");
lcd.setCursor(0, 1);
lcd.print("tanque a -1/5");
  delay(1000);          //Hacemos una pausa de 100ms
}
else if(safetyDistance >=200 && safetyDistance<=299) 
{
  digitalWrite(led1, HIGH);
  digitalWrite(led2, HIGH);
  digitalWrite(led3, LOW);
  digitalWrite(led4, LOW);
       lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("BIENVENIDOS");
  lcd.setCursor(0, 1);
  lcd.print("MODULO 5");

delay(1500);
 lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("HELEN XIMENA");
  lcd.setCursor(0, 1);
  lcd.print("ING.MECANICO");
 
delay(1500);
lcd.clear();
lcd.setCursor(0, 0);
  lcd.print("Distancia: ");
  lcd.print(distance);      //Enviamos serialmente el valor de la distancia
  lcd.print("cm");
lcd.setCursor(0, 1);
lcd.print("tanque a 1/2");
  delay(1000);          //Hacemos una pausa de 100ms
}
else if(safetyDistance >=100 && safetyDistance <=199) 
{
  digitalWrite(led1, HIGH);
  digitalWrite(led2, HIGH);
  digitalWrite(led3, HIGH);
  digitalWrite(led4, LOW);
       lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("BIENVENIDOS");
  lcd.setCursor(0, 1);
  lcd.print("MODULO 5");

delay(1500);
 lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("HELEN XIMENA");
  lcd.setCursor(0, 1);
  lcd.print("ING.MECANICO");
 
delay(1500);
lcd.clear();
lcd.setCursor(0, 0);
  lcd.print("Distancia: ");
  lcd.print(distance);      //Enviamos serialmente el valor de la distancia
  lcd.print("cm");
lcd.setCursor(0, 1);
lcd.print("tanque a 3/4");
  delay(1000);          //Hacemos una pausa de 100ms
}
else
{
 digitalWrite(led1, HIGH);
  digitalWrite(led2, HIGH);
  digitalWrite(led3, HIGH);
  digitalWrite(led4, HIGH);
       lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("BIENVENIDOS");
  lcd.setCursor(0, 1);
  lcd.print("MODULO 5");

delay(1500);
 lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("HELEN XIMENA");
  lcd.setCursor(0, 1);
  lcd.print("ING.MECANICO");
 
delay(1500);
lcd.clear();
lcd.setCursor(0, 0);
  lcd.print("Distancia: ");
  lcd.print(distance);      //Enviamos serialmente el valor de la distancia
  lcd.print("cm");
lcd.setCursor(0, 1);
lcd.print("tanque lleno");
  delay(1000);          //Hacemos una pausa de 100ms
}
// Prints the distance on the Serial Monitor
Serial.print("Distance: ");
Serial.println(distance);
delay (2000);
}
````

4. En ``Library Manager`` vamos a buscar en la opción de ``+`` la siguiente biblioteca:

- LiquidCrystal I2C

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-06%20004327.png)

5. Para colocar el LCD, ultrasonico, 4 leds y 4 resistencias nos iremos a la parte de ``Simulation`` en la opción de ``+``

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-04%20230350.png)

Buscar:

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-05%20205947.png)
![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-06%20001953.png)
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-06%20115306.png)
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-06%20115155.png)

6. Se hace la conexión del ESP32 con el LCD, ultrasonico, 4 leds y 4 resistencias

![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20182743.png)

7. Iniciamos la simulación con el botón ``play (|>)`` y empezará a darnos el lector

![](https://github.com/ximena01ta/Practica-ultrasonico-con-LCD/blob/main/Captura%20de%20pantalla%202025-12-04%20230350.png)
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20183406.png)

## Resultados
Obtenemos los resultados que manda la unión del ultrasonico, ESP32, LCD, los leds y las resistencias: 

- Tanque lleno
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20204639.png)

- Tanque 3/4 de su capacidad
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20211020.png)

- Tanque 1/2 de su capacidad
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20211109.png)

- Tanque 1/5 de su capacidad
![](https://github.com/ximena01ta/practica-nivel-del-agua/blob/main/Captura%20de%20pantalla%202025-12-07%20211509.png)
