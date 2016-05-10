#Como configurar o software?
O software irá enviar informações para o arduino. Ele pode ser implementado seguindo o projeto básico desenvolvido em VB.NET no link [[arduino-software-communication](https://github.com/labqui/arduino-software-communication)].

Seu princípio básico pode ser escrito em diferentes linguagem de programação. Basta a aplicação se conectar ao arduino e escrever **```X=100;```** onde:
* X é a letra que faz referência a uma função já gravada no arduino.
* ```100``` é um parâmetro a ser passado, como o tempo em milissegundos para apagar um LED, por exemplo.
* Mais de um parâmetro poderá ser passado, basta adicionar ```:``` separando-os.
* o ```;``` é o indicativo do fim a instrução enviada. Quando o arduino lê esse caracter, ele executa a função ```X``` passando os parâmetros ```100```; 