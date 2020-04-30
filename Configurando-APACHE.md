[TOC]

# DevTools Essentials

A ferramenta usada para esse tutorial será o **[XAMPP](https://www.apachefriends.org/pt_br/index.html)**

![xampp-logo](https://www.apachefriends.org/images/xampp-logo-ac950edf.svg)

## Configurando APACHE

O processo de instalação em ambos sistemas é simples depois de feito o download só clicar em avançar praticamente,o xampp se encarrega de instalar nos diretórios padrões de cada sistema.

### Mac

Faça o download do instalador [aqui](https://sourceforge.net/projects/xampp/files/XAMPP%20Mac%20OS%20X/), será listado  pastas com todas as versões do PHP, como a última versão nesse momento é a 7.4.5.0, abriremos a pasta.

 Opte sempre pelo arquivo **xampp-osx-X.X.X-X-installer.dmg** (instalador) pois o **xampp-osx-X.X.X-X-vm.dmg** requer que exista um servidor já instalado caso contrário pode haver um erro desse tipo ao tentar inicial o servidor:

![xampp vm error](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/xampp-vm-error.png)



#### Caminho padrão

Applications/XAMPP/



### Windows

Faça download do instalador [aqui](https://www.apachefriends.org/xampp-files/7.4.5/xampp-windows-x64-7.4.5-0-VC15-installer.exe).

#### Caminho padrão:

C:/xampp

### Linux

Faça download do instalador [aqui](https://www.apachefriends.org/xampp-files/7.4.5/xampp-linux-x64-7.4.5-0-installer.run).

#### Caminho padrão:

/opt/lampp



### Configuração inicial do  php.ini

##### Onde achar?

Windows: C:/xampp/php/php.ini

Mac:  /Application/XAMPP/xamppfiles/etc/php.ini

Linux: /opt/lampp/etc/php.ini



*Após localizar o arquivo, abra e vamos checar ou alterar alguns parâmetros.*

##### Quantidade de memoria

Quantidade de memória que o php irá usar para fazer o processamento, nas versões antigas do php o padrão era 128M, atualmente o padrão é 512M, caso esteja menos que isso, modifique para 512M.

```ini
; Maximum amount of memory a script may consume
; http://php.net/memory-limit
memory_limit=512M
```

A memória é importante pois caso venha fazer alguma requisição ou processamento, se tiver uma quantidade baixa de memória pode ser que não consiga concluir a tarefa e apareça um erro:

```
Fatal error: Allowed memory size of..
```

##### Error reporting

Valor padrão.

```ini
; Default Value: E_ALL & ~E_NOTICE & ~E_STRICT & ~E_DEPRECATED
; Development Value: E_ALL
; Production Value: E_ALL & ~E_DEPRECATED & ~E_STRICT
; http://php.net/error-reporting
error_reporting=E_ALL && ~E_DEPRECATED & E_STRICT
```

Como está em ambiente de desenvolvimento e localhost, é importante saber todos erros que estão acontecendo, caso exista erros, então deixe o valor como somente **E_ALL**.

```ini
error_reporting=E_ALL
```

Para que os erros sejam mostrados verifique também se o **display_erros** = **on**.

```ini
display_errors=On
```



##### Date timezone

O timezone é responsável para que a data e hora  nas funções retornem a hora certa de acordo com sua localização.

Por padrão poder acontecer de essa propriedade esteja comentada, então retire o "**;**" antes do **date.timezone**, e como por estar no Brasil usaremos o valor America/Sao_Paulo

```ini
[Date]
; Defines the default timezone used by the date functions
; http://php.net/date.timezone
date.timezone = America/Sao_Paulo
```

Se por algum motivo deseja usar outros timezones em seu projeto segue o link do próprio manual do PHP,

basta escolher uma das opções.

Link: https://www.php.net/manual/pt_BR/timezones.php

##### OpenSSL

Para habilitar o certificado SLL, procure por **extension=php_openssl.dll** caso esteja comentado só retirar o "**;**".

```ini
extension=php_openssl.dll
```



Em resumo esse certificado vai permitir que acesse o endereço https://localhost/ por esse link seu navegador identifica sua conexão como segura, já acesso ao link http://locahost/ a conexão fica como não segura, para o desenvolvimento local em algo pequeno não interfere, mas caso seu projeto faça alguma mediação com outra API, pode acontecer algum erro, irei mais a frente mostra a instalação de um certificado local.



Salve o arquivo e feche!



### Configuração inicial do httpd.conf

##### Onde achar?

Windows: C:/xampp/apache/conf/httpd.conf

Mac: /Application/XAMP/xamppfiles/etc/httpd.conf

Linux: /opt/lampp/etc/httpd.conf

##### User

Essa configuração é opcional, mas caso se quiser dizer qual o usuário vai inicializar o serviço, procure **User** no arquivo e troque daemon pelo nome do usuário.

Para saber o nome do usuário no windows basta ir na pasta C:/Users/ e terá uma pasta com o nome do usuário, ou com seu nome.

No Mac/Linux basta ir no terminal e digitar e irá aparecer o nome de usuário em uma das colunas

```
ls -la
```

Depois de saber qual usuário basta trocar daemon pelo nome do usuário

```conf
User nomeusuario
```



##### Rewrite

Caso esteja comentado ou com um "**#**" antes, retire.

Isso é responsável pelas URLs amigáveis.

```conf
LoadModule rewrite_module modules/mod_rewrite.so
```



Salve o arquivo e feche!

Dê um restart nos serviços do xampp!



## Configurando XDEBUG

Para instalar o xdebug siga o processo de instalação abaixo.

Primeiro deveremos inicializar o servidor apache no xampp, em seguida no seu navegador entrar pelo link http://localhost.com  e localizaremos a aba do PHPInfo, é nessa aba que se encontra todas infomações sobre o PHP instalado na sua máquina.

![localhost](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/localhost.PNG)

Isso será mostrado:

![phpinfo](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/phpinfo.PNG)

O próximo passo será copiar todo o conteúdo da página acima, para isso basta pressionar **CTRL**+**A** e  em seguida **CTRL**+**V**, esse conteúdo será usado para saber a extensão correta do **xdebug**, iremos agora entrar nesse link https://xdebug.org/wizard, cole todo conteúdo copiado dentro da caixa de texto, em seguida clique em **Analyse my phpinfo() Output**

![xdebug-wizard](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/xdebug-wizard.PNG)

 Você será redirecionado para uma nova página, será dado instruções de como proceder com a intalação.

![](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/xdebug-output.PNG)

### Intruções no Windows

- Faça download do arquivo indicado

- Mova o arquivo baixado para a pasta C:\xampp\php\ext

- Abra o arquivo **php.ini** na pasta C:\xampp\php\php.ini e no final do arquivo coloque  o que foi indicado no final do arquivo, no meu caso isso, porém dependendo da sua versão do PHP ou da própria versão do xdebug irá aparecer um nome de arquivo diferente, mas só fazer o mesmo processo de colar no final do arquivo **php.ini**.

  ```ini
  zend_extension = C:\xampp\php\ext\php_xdebug-2.9.5-7.4-vc15-x86_64.dll
  ```

  Não se esqueça de salvar o arquivo e reinicial o servidor apache no xampp!

  

### Instruções no Mac



Para ver o funcionamento do xdebug, vá na pasta **C:\xampp\htdocs** no seu windows e crie um arquivo chamado **teste.php**

dentro do arquivo coloque o seguinte comando:

```php
<?php

$array = [1, 2, 3, '4', '5'];
var_dump($array);
```

Salve, vá no seu navegador e entre no link http://localhost/teste.php, e o seu var_dump aparecerá com um estilo diferente.

var_dump antigo e agora com estilo(xdebug).

![](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/php-vardump.PNG)![](https://raw.githubusercontent.com/luuolli/cursos/master/devtools-image/php-vardump-xdebug.PNG)


### Linux