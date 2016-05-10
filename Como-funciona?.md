O projeto tem uma superclasse para todas as classes que representam um tipo de arduino: ```BaseDuino```.
Esta classe recebe os bytes e os organizam a fim de se obter a instrução que será executada.



A classe UsbDuino é uma subclasse de BaseDuino que implementa a interface IDuino e personaliza as configurações e bibliotecas particulares do mesmo.

O mesmo ocorre para as outras classes WifiDuino e EtheDuino. Porém, essas duas tem um comportamento similar, onde é estabelecido um servidor com IP e Porta definidos.



