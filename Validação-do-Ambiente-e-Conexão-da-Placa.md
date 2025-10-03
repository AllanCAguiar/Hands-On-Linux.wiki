# 1.1 - Teste de Conexão da Placa (Hello World)
Reponsáveis: 
* Allan Carvalho de Aguiar
* Arthur Silva Matias
* Matheus Tenazor Arce
* Carlos Gabriel Raposo Melo
* Yenin Esther Rodriguez Pernalete
* William dos Santos Gomes


Configurações Realizadas na Arduino IDE:
  - Placa: ESP32-32X
  - Porta: /dev/ttyUSB0
  - Board: ESP32 Dev Module

Resultado Final:

<img width="900" height="600" alt="Screenshot_20250930_201548" src="https://github.com/user-attachments/assets/ae8600cf-f466-4a01-8c2d-516c6fffc4f2" />



Dificuldades Encontradas:

Arthur: O board não era reconhecido pelo arduino IDE, tivemos que modificar o blacklist.conf, além disso uma das nossas placas era o modelo errado.

Contribuições:
Todos os integrantes realizaram essa atividade essa atividade e o Allan submeteu a atividade no github.


# 1.2 - Teste do LED
Reponsáveis: 
* Matheus Tenazor Arce

## 1.2.1 - Código-fonte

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
*Dificuldade encontradas:

Apenas na lógica para executar apenas algumas vezes o led piscando. E a solution foi criar uma variável bool para alertar 
quando o for do blink terminar.


# 1.2 - Prototipação e Teste do Sensor LDR
Reponsáveis: 
* Arthur Silva Matias
## 1.2.2 - Código-fonte

 ```c

#define LDR_PIN 34
int ldrValue;

void setup() {
    Serial.begin(9600);
    Serial.printf("SmartLamp Initialized.\n");
    analogSetAttenuation(ADC_11db);

    delay(1000);
}

void loop() {
    ldrValue = analogRead(LDR_PIN);
    Serial.println(ldrValue);
    delay(500);

}
 ```
![5114278788308077481](https://github.com/user-attachments/assets/865caa15-eda9-4cb6-b7a0-229d14af092d)
## 1.2.3 Por que usar um resistor adicional?

O LDR não gera um sinal elétrico por si só
Ele apenas varia sua resistência com a quantidade
de luz, i.e., mais luz gera menos resistência; menos
luz gera maior resistência. O problema é que o ESP32 não consegue ler
resistência, ele só consegue ler tensão elétrica, por isso usamos um divisor de tensão.
No circuito, ligamos o LDR (que é um resistor variável)
e um resistor fixo em série
A tensão no meio dos dois (ponto de leitura) será
proporcional à resistência do LDR
Essa tensão é então lida pelo pino analógico do
ESP32.


*Dificuldade encontradas:

Um pouco de dificuldade na hora de montar o circuito. Mas foi resolvido sem grandes dificuldades.