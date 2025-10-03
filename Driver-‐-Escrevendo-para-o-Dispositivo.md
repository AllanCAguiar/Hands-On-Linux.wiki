# 2.2: Driver - Escrevendo para o Dispositivo

## 2.2.1 Descrição dos parâmetros utilizados na função usb_bulk_msg():
* smartlamp_device: O dispositivo USB da lâmpada inteligente que queremos controlar
* usb_out: O "canal" de saída usado para enviar comandos para a lâmpada
* usb_out_buffer: O comando formatado que será enviado (ex: "LED 1" ou "BRIGHTNESS 50")
* message_len: O tamanho exato do comando a ser enviado
* &actual_size: Onde a função nos informa quantos bytes foram realmente enviados
* 0: Timeout - zero significa que a função espera forever até completar o envio

