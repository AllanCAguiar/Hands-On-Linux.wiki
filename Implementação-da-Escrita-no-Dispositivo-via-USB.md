# 2.2 - Driver - Escrevendo para o Dispositivo

### 2.2.1 - Descrição dos parâmetros utilizados na função usb_bulk_msg():
* smartlamp_device: O dispositivo USB da lâmpada inteligente que queremos controlar
* usb_out: O "canal" de saída usado para enviar comandos para a lâmpada
* usb_out_buffer: O comando formatado que será enviado (ex: "SET_LED 100")
* message_len: O tamanho exato do comando a ser enviado
* &actual_size: Onde a função nos informa quantos bytes foram realmente enviados
* 0: Timeout - zero significa que a função espera forever até completar o envio

### 2.2.2 - Código-fonte

```c
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;
    int message_len; 
    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);
    // TASK 2.2: Implemente o envio do comando para o dispositivo
    // Dica: Formate o comando no buffer usb_out_buffer e envie usando usb_bulk_msg
    // O formato esperado é: "COMANDO PARAMETRO\n"
    sprintf(usb_out_buffer,"%s %d\n",cmd, param);
    message_len = strlen(usb_out_buffer);
    ret = usb_bulk_msg(smartlamp_device,usb_sndbulkpipe(smartlamp_device, usb_out),usb_out_buffer,message_len,&actual_size,1000);
    if (ret != 0){
        printk(KERN_INFO "SmartLamp: Falha ao enviar o comando: %s %d\n", cmd,param);
        return -1;
    }

    return 0;
}

}
```

### 2.2.3 - Formato do Comando e o Caractere '\n' na SmartLamp
O formato do comando é:
* ```COMANDO PARAM\n ```

O \n (newline) serve como sinalizador de fim de mensagem para o dispositivo saber quando o comando está completo.

### 2.2.4 - Compilação e saída do dmesg
<img width="960" height="148" alt="compilacao" src="https://github.com/user-attachments/assets/8324dff7-1f65-4f8c-a70f-81fcbf32d97e" />

<img width="1100" height="185" alt="Screenshot_20251004_110550" src="https://github.com/user-attachments/assets/46782b6f-a069-4e77-b876-1cc67a840e1c" />


### 2.2.5 - Dificuldades encontradas
Foi um pouco complicado compreende o que cada parâmetro da função ```usb_bulk_msg``` fazia. Mas com alguma pesquisa foi possível compreender a função.

### 2.2.6 - Contribuições
O Arthur Silva fez a tarefa inteira