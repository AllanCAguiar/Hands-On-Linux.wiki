# 2.3 - Driver - Lendo do Dispositivo

### 2.3.1 - Por quê é necessário usar um buffer?
Por que a mensagem pode chegar em fragmentos, sendo necessário um buffer para armazenar esses fragmentos e constuir a mensagem completa

### 2.3.2 - Como detectar o final de uma mensagem?
Basta procurar por um '\n' para identificar o final de uma mensagem

### 2.3.3 - Código da função usb_read_serial
```c
static int usb_read_serial(void) {
    int actual_size = 0;
    int recv_size = 0;  // Quantidade de caracteres já recebidos em recv_line
    int i = 0;
    int parameter = 0;
    memset(recv_line, '\0', sizeof(recv_line));
    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    while(recv_size < MAX_RECV_LINE) {
      usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in), usb_in_buffer, MAX_RECV_LINE, &actual_size, 2500);
      strcat(recv_line, usb_in_buffer);
      for (i = recv_size; i < recv_size + actual_size; i++) {
        if (recv_line[i] == '\n') {
            recv_line[i + 1] = '\0';
            printk(KERN_INFO "SmartLamp: %s", recv_line);        
            sscanf(recv_line, "%*s %*s %d", &parameter);
            return parameter;   
        }
      }
      recv_size += actual_size;
    }
    printk(KERN_INFO "SmartLamp: Erro \n");  
    return -1;
}

```

### 2.3.4 - Como extrair o valor numérico da resposta?
Usando a funcão sscanf

Exemplo:
```c
sscanf(recv_line, "%*s %*s %d", &parameter);
```
Aqui, recv_line é o commando inteiro, o primeiro e o segundo campos são ignorados e o parâmetro da resposta é capturado e passado para a variável "parameter"


### 2.3.5 - Dificuldades encontradas

### 2.3.6 - Contribuições
Allan Aguiar e Arthur Matias fizeram a tarefa juntos no laboratório