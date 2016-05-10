### O projeto aceita 3 tipos de configuração que dependerá do tipo de comunicação com o arduino.

Seja qual for o tipo, você deve configurar os seguintes arquivos:

* Arquivo **Config.h**

```c
#define TypeArduino 1 // Use 1 para USB, 2 para Ethernet ou 3 para WiFly
```

* Arquivo **Kernel.ino**

Altere a classe UsbDuino (1-USB) para EtheDuino (2-Ethernet) ou WifliDuino (3-Wireless) de acordo com o escolhido pelo item anterior.

```c
UsbDuino *_b; //Altere para UsbDuino, EtheDuino ou WifliDuino

void setup() {
	SERIAL_DEBUG_SETUP(9600);
	DEBUG("Available memory", FREE_RAM);
	_b = new UsbDuino(); //Altere para UsbDuino, EtheDuino ou WifliDuino
	_b->init();
	//_b->addSSID("SSID1", "PASS2"); //ONLY TO CLASS WifiDuino
	//_b->addSSID("SSID2", "PASS2"); //ONLY TO CLASS WifiDuino
	_b->Connect();
}

void loop() {
	_b->loop();
}
```

Feito isso, a programação do arduino para a comunicação está funcionando.

## Como personalizar minhas próprias ações no arduino?
As configurações são realizadas dentro do arquivo Customer.cpp
O método ```init``` deve conter as configurações iniciais da aplicação. 

###Exemplo: 
```c++
pinMode(13, OUTPUT); //PARA PISCAR O LED A PARTIR DE UMA INSTRUÇÃO DE UM COMPUTADOR 
```

O método ```execStream``` é chamado sempre que uma ordem for dada ao arduino.


Seguindo a numeração dos caracteres em ASCII ([lista completa](help/asciifull.gif)), temos:

A = 65, B = 66, C = 67, e assim por diante. Cada letra representa um método do arduino.

Obs.: A letra E, no entanto, é reservada para leitura do arduino pelo software desktop bem como a letra R reinicia o arduino. Portanto, essas não devem ser usadas.

Se quisermos que o LED, acoplado a porta 13 de alguns arduinos, seja aceso ou apagado por comando de um software, devemos configurar esta aplicação da seguinte forma:

Quando enviar o comando ```A=1; ``` a função entrará na condição ```if (_class == 65) ``` e passará ```100 ``` como parâmetro. Por outro lado, quando enviarmos ```A=0; ``` ele irá apagar o LED.
```c++
bool Customer::execStream(int _class, char _p[]) {
	if (_class == 65) {
		digitalWrite(13, atoi(_p)); //liga o led do arduino
		BaseDuino::_txtContainer = "LED:ON";
	}
	else if (_class == 66) {
		//UMA AÇÃO PARA A LETRA B
	}
	return true;
}
```