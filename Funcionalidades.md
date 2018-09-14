![](https://i.imgur.com/USZkCSl.jpg)

### Cenário 1 : Ativação 
**Dado que** o estado do led consta como ligado no sistema.  
**Quando** o usuário executa palmas, ou a clica no botão através do celular.  
**E** o led deverá acender.  
**E** envia ao Firebase o status como ligado.  

***

### Cenário 2 : Desativamento
**Dado que** o estado do led consta como ligado no sistema.  
**Quando** o usuário executa palmas, ou a clica no botão através do celular.   
**E** o led deverá acender.  
**E** envia ao Firebase o status como ligado.  

***

### Cenário 3 : Falha
**Quando** executo o comando de ligar o led.  
**E** o sistema transmite o comando para o led.  
**E** o arduíno falha em ligar o led.  
**Então** o arduíno retorna um relatório de erro ao sistema.  