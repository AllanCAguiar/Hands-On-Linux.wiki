# 1.3 - Prototipação e Teste do Sensor LDR

### 1.3.1 - Por que usar um resistor adicional?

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

### 1.3.2 - Prints do Circuito e Monitor Serial
![5114278788308077481](https://github.com/user-attachments/assets/865caa15-eda9-4cb6-b7a0-229d14af092d)
* Muita luz
<img width="1920" height="1080" alt="luz maxima" src="https://github.com/user-attachments/assets/8579aa00-3832-4014-bcdf-5308fe6bd131" />

* Pouca luz
<img width="517" height="282" alt="luz minima" src="https://github.com/user-attachments/assets/06b88225-4a80-4742-b514-ff276c0b8262" />

## 1.3.3 - Código-fonte

 ```c

#define LDR_PIN 34
int ldrValue;

void setup() {
    Serial.begin(9600);
    Serial.printf("SmartLamp Initialized.\n");
    pinMode(LDR_PIN, INPUT);

    delay(1000);
}

void loop() {
    ldrValue = analogRead(LDR_PIN);
    Serial.println(ldrValue);
    delay(500);

}
 ```

### 1.3.4 - Dificuldade encontradas

Um pouco de dificuldade na hora de montar o circuito. Mas foi resolvido sem grandes dificuldades.

### 1.3.5 - Contribuições 
O Arthur Silva fez a tarefa inteira