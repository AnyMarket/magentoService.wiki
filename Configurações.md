### Instalação

* Após a instalação do modulo no Magento, é necessário liberar o acesso via Web Service para o Magento.
* Para liberar o acesso do WS, primeiro é necessário criar uma regra com todas as pemissões para isso acesse **System > Web Services > SOAP/XML-RPC - Roles**.
* Após isso sera necessário acessar **System > Web Services > SOAP/XML-RPC - User** e criar um usuário atribuindo a ele a Role criada no passo anterior.

* Após seguir os passos anteriores basta adicionar na configuração do Anymarket esse usuário e atribuir o restante das configurações de forma correta.

### Configuração modulo instalado no Magento
_Siga os passo abaixo:_
* Acesse System > Configuration > Anymarket > Configurações.
* Insira no OI o código referente ao usuário do Anymarket que sera integrado.
* Insira em Host o seguinte https://modules.anymarket.com.br/magento
* PS: Caso possua apenas uma loja, é necessário configurar em "Todas as lojas"  alem da Loja que ira trabalhar.


### Configuração modulo API de Preço
_Siga os passo abaixo:_
* Configure os atributos de preço para cada marketplace dentro da configuração do Anymarket/Magento.
* Configure dentro de parâmetros -> API de Preço a seguinte URL: **http://modules.anymarket.com.br/magento/public/api/price**, Tipo de Autenticação: **Sem Autenticação**

OBS: Isso fara com que ao criar um anuncio para o marketplace ele leve em consideração o preço configurado no atributo Price do Marketplace.