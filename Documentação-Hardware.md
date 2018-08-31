![](https://i.imgur.com/USZkCSl.jpg)

# Introdução
Esta documentação tem por objetivo explicar cada hardware responsável por fazer o funcionamento do acionamento da luz através da detecção sonora.

# Lista dos componentes:
* Placa Uno R3 + Cabo USB para Arduino
* Módulo Relé de Estado Sólido SSR 1 Canal 5V
* Sensor de Som KY-038 Microfone
* Protoboard 400 Pontos
* 1 Lâmpada

## **Arduíno Uno R3**
O Arduino Uno é uma placa de microcontrolador baseado no ATmega328 . Ele tem 14 pinos de entrada/saída digital (dos quais 6 podem ser usados como saídas PWM), 6 entradas analógicas, um cristal oscilador de 16MHz, uma conexão USB, uma entrada de alimentação uma conexão ICSP e um botão de reset. Ele contém todos os componentes necessários para suportar o microcontrolador, simplesmente conecte a um computador pela porta USB ou alimentar com uma fonte ou com uma bateria e tudo pronto para começar.
![Arduíno](https://uploads.filipeflop.com/2017/07/Arduino_Uno_R3.png)

## **Módulo Relé de Estado Sólido SSR 1 Canal 5V**
Este modulo Relé 5V com 2 canais é a alternativa perfeita pra quem busca um módulo compacto e de qualidade para projetos com Arduino e outros controladores.
![RELÉ](https://uploads.filipeflop.com/2017/07/20120710105621736.jpg)

## **Sensor de Som KY-038 Microfone**
O objetivo deste sensor é medir a intensidade sonora do ambiente ao seu redor, variando o estado de sua saída digital caso detectado um sinal sonoro. Possui um microfone de condensador elétrico e pode ser usado em sistemas de alarme por exemplo.
 O limite de detecção pode ser ajustado através do potenciômetro presente no sensor que regulará a saída digital D0. Contudo para ter uma resolução melhor é possível utilizar a saída analógica A0 e conectar a um conversor AD, como a presente no Arduino por exemplo.

![Microfone](https://uploads.filipeflop.com/2018/07/Sensor-de-som-KY-038-detalhe.png)

## **Protoboard 400 Pontos**

 Este Protoboard é uma excelente ferramenta para a montagem de circuitos eletrônicos, sendo uma maneira rápida, fácil e prática para montar seus projetos. Possui 400 pontos e em sua parte inferior há um adesivo que permite colá-lo em uma superfície isolante.
![!Protoboard](https://uploads.filipeflop.com/2017/07/SKU099734H.jpg)

**Por fim esse deve ser o projeto após as ligações:**
![Projeto](https://uploads.filipeflop.com/2018/07/circuito-1024x689.png)

(Fonte:https://www.filipeflop.com/blog/sensor-de-som-acender-luz-palmas/).



