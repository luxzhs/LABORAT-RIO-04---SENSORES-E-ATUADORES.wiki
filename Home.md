
Aluno: Luiz Felipe Guimarães Azevedo <br />
RA: 21908992

# EXERCÍCIO 1 - SENSORES E ATUADORES 
 * # MATERIAIS UTILIZADOS 

![](https://csg.tinkercad.com/things/4dpskvBvwBl/t725.png?rev=1548363269550000000&s=&v=1&type=circuits) 
 # Arduino Uno R3
![](https://www.vidadesilicio.com.br/media/catalog/product/cache/2/thumbnail/450x450/9df78eab33525d08d6e5fb8d27136e95/l/d/ldr.jpg)
 # Fotocélula ldr 5 mm
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSVUiytzUyzGKceV3SxVR5HopEyEvkFUlO-4g&usqp=CAU)
# Buzzer 5v
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQdsnR5psgMnW5bLBpGSt_h1UGzKbg6QWIggCQN_ZGHhl0NA7BTQPdwDDYzsw&usqp=CAc)
# Resistor 10kΩ
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTCqr-2OrRWZTGkM8XeWeTlygOfQFdOcpA-TgrS_BCGLaYxaWOhn3hDk7m3YA&usqp=CAc)
# Resistor 390Ω
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTe8yBnbyQlhcm8B_rj1BmtIYPJ_55MlNs-Xp3-heKszbBiDB-0O0BQZlDR50rKbE9odeJuZpw&usqp=CAc)
# Led vermelho
 * # ESQUEMA

![](https://live.staticflickr.com/65535/51132645003_afeebaad2b_h.jpg)  
O buzzer foi conectado a porta digital 8, fazendo com que o sistema dispare um alarme sonoro ao ligar e quando a luminosidade aumenta, o alarme sonoro aumenta também  
* # CÓDIGO 
* Primeiro é ligado o buzzer no pino de saída 8
* Faz a leitura do sensor
* Imprime o que foi lido pelo sensor
* Mapeia a leitura do sensor para o auto-falante 
* Se o valor lido é maior que 500, liga o led vermelho
* Senão, apaga o led

<code>int sensorReading = 0;

<code>int ledPin = 7;

<code>void setup()

<code>{ pinMode(A0, INPUT);

<code>Serial.begin(9600); pinMode(8, OUTPUT); }

<code>void loop() { sensorReading = analogRead(A0);

<code>Serial.println(sensorReading);

<code>tone(8, 440 * pow(2.0, (constrain(int(map(sensorReading, 0, 1023, 36, 84)), 35, 127) - 57) / 12.0), 1000);

<code>delay(10);

<code>if (sensorReading >= 700) digitalWrite(ledPin,HIGH);

<code>else digitalWrite(ledPin,LOW);

<code>Serial.print("Valor lido pelo LDR = ");

<code>Serial.println(sensorReading);

<code>delay(500); }

* # PROJETO NO TINKERCAD

<a href="https://www.tinkercad.com/things/jZMfrK10QJ6-lab04-str/editel?sharecode=NTFedKuagwQQ4S-0x_MtffVua3ik6ypxfoJt1XQe8mY">Tinkercad</a></p>