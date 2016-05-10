Um projeto que pretende unificar a comunicação entre o arduino e o computador. Atualmente, as principais interface de comunicação é a (1) USB, a (2) Ethernet e, similarmente a esta última, a de (3) Wireless.
O projeto usb-wifi-ethernet-arduino é único para todas as comunicações supracitadas, porém precisa ser configurado pelo arquivo Config.h de acordo com o método de comunicação utilizado.

O projeto [arduino-software-communication](https://github.com/labqui/arduino-software-communication) trata a parte do software em VB.NET para desktop. Por outro lado, o projeto [usb-wifi-ethernet-arduino](https://github.com/labqui/usb-wifi-ethernet-arduino) a programação do arduino.

_* Atenção: é recomendável o uso da IDE Visual Studio v15._

![Projeto para todos os tipos de arduino](https://github.com/labqui/usb-wifi-ethernet-arduino/blob/master/help/scheme.png)
**Figura 1 - Um só software pode ser implementado para gerir as ações de um arduino, independente do meio que ele irá se comunicar com o computador.**