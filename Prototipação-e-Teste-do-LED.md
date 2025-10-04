# 1.2 - Teste do LED

### 1.2.1 - Circuito

![WhatsApp Image 2025-10-04 at 10 22 32](https://github.com/user-attachments/assets/9db591a3-8de0-4ce8-a916-989c37c5f94f)

Figura 1 - Circuito para task do led. Pino utilizado 25.
### 1.2.2 - Código-fonte

```c
// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)
int ledPin = 22;
int ledValue;
bool check = false;

int ldrPin;
// Faça testes no sensor ldr para encontrar o valor maximo e atribua a variável ldrMax
int ldrMax;

void setup() {
    Serial.begin(9600);
    pinMode(ledPin, OUTPUT);
    digitalWrite(ledPin,LOW); // Led inicia apagado.

    pinMode(ldrPin, INPUT);
    Serial.printf("SmartLamp Conectado!\n");
    
}

// Função loop será executada infinitamente pelo ESP32
void loop() {
    if(!check){
        /* Pisca 5x* e permanece apagado*/
        for(int i = 0; i < 5; i++){
            digitalWrite(ledPin,HIGH);
            delay(2000);

            digitalWrite(ledPin, LOW);
            delay(2000);
            }
            digitalWrite(ledPin,LOW);
            check = true;
    }
    delay(500);
}


void processCommand(String command) {
    // compare o comando com os comandos possíveis e execute a ação correspondente      
}

// Função para atualizar o valor do LED
void ledUpdate() {
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente
}

// Função para ler o valor do LDR
int ldrGetValue() {
    // Leia o sensor LDR e retorne o valor normalizado entre 0 e 100
    // faça testes para encontrar o valor maximo do ldr (exemplo: aponte a lanterna do celular para o sensor)       
    // Atribua o valor para a variável ldrMax e utilize esse valor para a normalização
}
```
### 1.2.3 Dificuldade encontradas:

Apenas na lógica para executar apenas algumas vezes o led piscando. E a solution foi criar uma variável bool para alertar 
quando o for do blink terminar.

### 1.2.4 Contribuições
O Matheus Tenazor fez a tarefa inteira