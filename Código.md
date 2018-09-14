![](https://i.imgur.com/USZkCSl.jpg)

### Introdução  
  
Nesta seção, serão descritos os modelos de códigos usados no projeto, separados entre códigos android e códigos arduino.   

### Código Android  
  
Para a codificação android, se usará o javadoc, o qual é integrado ao Android Studio. Mais informações disponíveis em:  
* [Clique aqui para acessar](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html)  
  
### O modelo irá seguir o seguinte padrão:  
* A Activity irá conter um cabeçalho com comentários informando o autor e dando uma descrição da tela e quaisquer frameworks e bibliotecas usadas.  
* Já os métodos devem ser comentados com uma descrição e todos os parâmetros e retornos explicados.   

> Exemplo 1 
    
 `/**`  
 `* @author Matheus, Vinicius, Hugo, Leonardo`  
 `*`  
 `* Esta activity cria um card `  
 `* utiliza MaterialCardView`  
 `*`  
 `* @see MaterialCardView`  
 `* @link https://developer.android.com/reference/com/google/android/material/card/`  
 `*/`

### Código arduino  
Para a programação no Arduino, será usada a IDE própria, fazendo uso da linguagem Wiring. Mais informações disponíveis em:  
* [Clique para acessar](https://en.wikipedia.org/wiki/Wiring_(development_platform))    
  
O modelo será padronizado conforme as seguintes regras:  
* Toda ação ou criação deverá ter um comentário descrevendo a função do código  
  
> Código Atual  
  
`//Programa para acender as luzes com palmas`  
`int pino_som = 7; //Define o pino que será utilizado para o sensor de som`  
`int pino_rele = 5;     //E o que será utilizado para o rele`  
`boolean rele = HIGH; // Define um booleano para poder usar a operacao NAO`  
  
`void setup() {`  
  `pinMode(pino_som, INPUT); //Coloca o pino do sensor de som como entrada`  
  `pinMode(pino_rele, OUTPUT);   // E o do rele como saida`  
`}`  
  
`void loop() {`  
  `int som = digitalRead(pino_som); //Verifica se a saida do sensor esta ativa`  
    
   `if(som){ // Se o som estiver alto`  
    `rele = !rele; //Operacao NAO: Se estiver LOW, passa pra HIGH. Se estiver HIGH passa para LOW`  
    `digitalWrite(pino_rele, rele); // Manda o valor da variavel para o rele`  
    `delay(1000); // Aguarda 1 segundo para não ficar ligando e desligando sem parar`  
   `}`  
`}`  