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
e um resistor fixo em série.
A tensão no ponto de leitura será
proporcional à resistência do LDR
Essa tensão é então lida pelo pino analógico do
ESP32.


*Dificuldade encontradas:

Um pouco de dificuldade na hora de montar o circuito. Mas foi resolvido sem grandes dificuldades.