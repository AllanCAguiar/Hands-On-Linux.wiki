# 2.1 - Driver - Conexão, Configuração e Carregamento

### 2.1.1 - Como encontrar VendorID e ProductID

Abrir o terminal e usar o comando `lsusb` para listar os dispositivos conectados.
Nesse caso foi identificado o drive : `Bus 001 Device 019: ID 10c4:ea60 Silicon Labs CP210x UART Bridge` onde o VendorID = `10c4` e o ProductID = `ea60`.

### 2.1.2 - Necessidade do blacklist

Configurar o blacklist para esse projeto é importante,pois sem ele o driver padrão da usb da esp32 iria carregar. Porém, estamos usando o Smartlamp para executar o projeto com o seu proprio driver.

### 2.1.3 - Tela do dmesg

<img width="1001" height="550" alt="dmesg" src="https://github.com/user-attachments/assets/3ee58e1d-25e4-4177-8762-9b45ca56f630" />


### 2.1.4 - Comandos do driver
-Comando para compilar o driver : `make` (dentro da pasta com o arquivo Makefile) usando o nome para `probe_2025.o`, `serial_read_2025.o` ou `serial_write_2025.o`

-Comando para carregar o módulo no kernel : sudo insmod `nome do arquivo.ko`

-Comando para verificar se o módulo está carregado : lsmod | grep `nome do modulo`

-Comando para visualizar os logs do kernel : dmesg -w 

-Comando para descarregar o módulo : sudo rmmod `nome do arquivo.ko`

### 2.1.5 - Dificuldades encontradas

1) Identificar o VendorID e ProductID.
2) Exectutar o make (Não habituado a usar Makefile)

As solucoes foram baseadas no chatGPT.

### 2.1.6 - Contribuições
*Integrante Matheus Tenazor