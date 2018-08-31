# **Introdução**

Devido ao grande avanço da tecnologia em todos os sentidos e áreas que se possa imaginar ao redor do mundo, as casas também se tornaram parte desse processo. As casas automatizadas, ou inteligentes vêm ganhando adeptos, projetos e cada vez mais produtos para que a tecnologia invada de vez as residencias, proporcionando segurança, comodidade e até diversão para os residentes.

Existem vários "gadgets" que colaboram para o funcionamento de uma casa inteligente, o que aqui será tratado exclusivamente, é protótipo que simulará o acionamento das luzes de uma casa através do reconhecimento do som de palmas.

![](https://media.giphy.com/media/l2Je7KakUV8NSv9W8/giphy.gif)

O Protótipo será desenvolvido com a utilização do Arduíno ligado ao protoboard, onde estará conectado um microfone capaz de identificar a intensão do som mas não de diferencia lo,ainda sim para o protótipo o mesmo funcionará bem. O relé de estado sólido estará juntamente com o arduino medindo a intensidade do som para se necessário ajustar de acordo com a intensidade. No sensor que se encontra no microfone, se encontram 2 saídas, a analógica e a digital. Na analógica, a intensidade do som varia proporcionalmente com relação ao seu valor. Já na digital um nível é configurado, caso o som atinja ou ultrapasse aquele nível a saída será 1 caso contrário, sua saída é 0.O potenciômetro altera a sensibilidade do microfone, alterando ambas as saídas. No caso específico desse projeto o potenciômetro será configurado para para não acionar conforme o som ambiente mas sim para quando o som da palma for emitido.

![](https://uploads.filipeflop.com/2018/07/imagemajustando-768x378.png)



                     Assim ficará o projeto com as ligações corretas:

![](https://uploads.filipeflop.com/2018/07/circuito-768x517.png)

# **Código do protótipo** 

 //Programa para acender as luzes com palmas
int pino_som = 7; //Define o pino que será utilizado para o sensor de som
int pino_rele = 5;     //E o que será utilizado para o rele
boolean rele = HIGH; // Define um booleano para poder usar a operacao NAO

void setup() {
  pinMode(pino_som, INPUT); //Coloca o pino do sensor de som como entrada
  pinMode(pino_rele, OUTPUT);   // E o do rele como saida
}

void loop() {
  int som = digitalRead(pino_som); //Verifica se a saida do sensor esta ativa
  
   if(som){ // Se o som estiver alto
    rele = !rele; //Operacao NAO: Se estiver LOW, passa pra HIGH. Se estiver HIGH passa para LOW
    digitalWrite(pino_rele, rele); // Manda o valor da variavel para o rele
    delay(1000); // Aguarda 1 segundo para não ficar ligando e desligando sem parar
   }
}

# **Para informações sobre os hardwares do protótipo:** 
https://github.com/wyvern800/controluz/wiki/Documenta%C3%A7%C3%A3o-Hardware

# **Referências**
## USANDO UM SENSOR DE SOM PARA ACENDER A LUZ BATENDO PALMAS. FILIPE FLOP. Disponível em: <https://www.filipeflop.com/blog/sensor-de-som-acender-luz-palmas/>. Acesso em: 31 ago. 2018.