# 1.4 - Firmware - Implementação do Protocolo de Comunicação Serial

## 1.4.1 - Código-fonte
```c 
int ledPin = 22;
int ledValue = 50;
int ldrPin = 36;
int ldrMin = 0;
int ldrMax = 4095;
int threshold = 50;
unsigned long previousTime = millis();
unsigned long currentlyTime;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
  pinMode(ldrPin, INPUT);
  // Led inicia apagado.
  digitalWrite(ledPin,LOW); 
  Serial.printf("SmartLamp Conectado!\n");
}

void loop() {
  if(!check) {
/* Pisca 5x* e permanece apagado*/
    for(int i = 0; i < 5; i++) {
      digitalWrite(ledPin,HIGH);
      delay(2000);

      digitalWrite(ledPin, LOW);
      delay(2000);
    }
    digitalWrite(ledPin,LOW);
    check = true;
  }

  currentlyTime = millis();
  if (currentlyTime - previousTime >= 2000) {
    processCommand("GET_LDR");
    previousTime = currentlyTime;
  }
  
  while (Serial.available() > 0) {
    String in = Serial.readStringUntil('\n');
    processCommand(in);
  }

  if (getLdrValue() >= threshold) {
    ledUpdate();
  }
  else {
    analogWrite(ledPin, 0);
  }
}

void processCommand(String command) {
  int parameter = -1;
  int delimiter = command.indexOf(' ');
  if (delimiter != -1) {
    parameter = command.substring(delimiter + 1, command.length()).toInt();
    command = command.substring(0, delimiter);
  }
  if (command.startsWith("SET_LED")) {
    if (parameter >= 0 && parameter <= 100) {
      ledValue = parameter;
      ledUpdate();
      Serial.println("RES SET_LED 1");
    }
    else {
      Serial.println("RES SET_LED -1");
    }
  }
  else if (command == "GET_LED"){
    Serial.print("RES SET_LED ");
    Serial.println(ledValue);
  }
  
  else if (command.equals("GET_LDR")){
    Serial.print("RES GET_LDR ");
    Serial.println(getLdrValue());
  }
  else if (command.equals("GET_THRESHOLD")){
    Serial.print("RES GET_THRESHOLD ");
    Serial.println(getThreshold());
  }
  else if (command.startsWith("SET_THRESHOLD")){
    if (parameter >= 0 && parameter <= 100){
      threshold = parameter;
      Serial.println("RES SET_THRESHOLD 1");
    }
    else{
      Serial.println("RES SET_THRESHOLD -1");
    }
  }
  else{
    Serial.println("ERR Unknown command.");
  }
}

void ledUpdate(){
  int pwmValue = map(ledValue, 0, 100, 0, 255);
  analogWrite(ledPin, pwmValue);
}

int getThreshold(){
  return threshold;
}

int getLdrValue(){
  float value = map(analogRead(ldrPin), ldrMin, ldrMax, 0, 100.0);
  return value;
} 
``` 


## 1.4.2 - Prints
<img width="1920" height="1080" alt="Screenshot_20251004_101400" src="https://github.com/user-attachments/assets/ec7f8694-2352-4038-a8ba-77eae5afdcae" />

Figura 1 - Retorno do comando SET_LED X

<img width="1920" height="1080" alt="Screenshot_20251004_101751" src="https://github.com/user-attachments/assets/57577980-6c0b-4b83-9a31-6511fc848f6b" />

Figura 2 - Retorno do comando GET_LED (o código estava com um erro de digitacão)


<img width="1920" height="1080" alt="Screenshot_20251004_101527" src="https://github.com/user-attachments/assets/8c714db3-1163-4e69-a1a3-028a726796eb" />

Figura 3 - Retorno do comando GET_LDR


<img width="1920" height="1080" alt="Screenshot_20251004_101550" src="https://github.com/user-attachments/assets/6dcf5155-36a3-488d-a350-c4f784c8ffb7" />

Figura 4 - Retorno do comando SET_THRESHOLD X

<img width="1920" height="1080" alt="Screenshot_20251004_101625" src="https://github.com/user-attachments/assets/80617e8f-7523-42ec-8eff-9418bffd6022" />

Figura 4 - Retorno do comando GET_THRESHOLD

## 1.4.3 - Como a normalização foi feita
Os valores foram normalizados usando a funcão map do C

Ex: 
```c
float value = map(analogRead(ldrPin), ldrMin, ldrMax, 0, 100.0);
```

## 1.4.4 - Dificuldades encontradas
Allan Carvalho:
Tive dificuldade para entender a lógica do firmware, mas consegui entender depois de consultar as dicas que estão no Projects e tirando dúvidas com o Mateus


## 1.4.5 - Contribuições
A Yenin Esther fez as atividades relacionadas ao comandos que usam o LED e o Allan Carvalho fez as demais atividades