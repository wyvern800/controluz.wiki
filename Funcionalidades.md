![](https://i.imgur.com/USZkCSl.jpg)

## Funcionalidade 1: Requisito 1 - Controle do led..  
**SENDO** um usuário autenticado e com as permissões necessárias.  
**POSSO** enviar comandos para equipamentos.  
**PARA** atuar e consultar estado do equipamento.  
  
### Cenario 1: Ligar LED  
**Dado que** o estado do led consta como ligado no sistema.  
**Quando** o usuário executa palmas, ou a clica no botão através do celular.  
**E** o led deverá acender.  
**E** envia ao Firebase o status como ligado.  
  
### Cenário 2 : Desativamento  
**Dado que** o estado do led consta como ligado no sistema.  
**Quando** o usuário executa palmas, ou a clica no botão através do celular.   
**E** o led deverá acender.  
**E** envia ao Firebase o status como ligado.  
  
### Cenário 3 : Falha
**Quando** executo o comando de ligar o led.  
**E** o sistema transmite o comando para o led.  
**E** o arduíno falha em ligar o led.  
**Então** o arduíno retorna um relatório de erro ao sistema.  
**E** uma mensagem de erro aparece na tela do celular.  