Bem vindo ao wiki blue crystal (BluC)!

Conheça o nosso site em <a href="http://www.bluecryst.al" target="_blank">www.bluecryst.al</a>

# Arquitetura
Orientado ao Serviço (SOA) seguindo a filosofia de <a href="http://martinfowler.com/articles/microservices.html" target="_blank"> Microservices</a>.

Para utilizar o BluC você precisará implantar o serviço em seu ambiente (homologado para rodar no Tomcat 8). OP servidor é responsável por a maior parte do processo, incluindo a manipulação dos formatos de envelopes assinados e a validação de certificados via OCSP ou LCR.

Mas para acesso local aos componentes criptográficos através do navegador, você pode escolher entre diversos componentes criptográficos: ActiveX, Applet (MS-CAPI), Applet (PKCS#11), DLL MS-CAPI (32 e 64 bits), Extensão do Chrome (com componente nativo Windows) e aplicação 'tray' (para o Windows).

# Comece a usar agora
Se você quiser começar a usar a solução imediatamente, siga o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/Manual%20de%20Instala%C3%A7%C3%A3o.pdf" target="_blank"> Manual</a>.

# Componentes principais  

## Servidores

### Serviço de criação e validação de assinaturas
* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/bluc.war" target="_blank">binário (war) do serviço (bluc.war)</a>

* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/bluc.war" target="_blank">binário da aplicação exemplo</a>

* Veja os <a href="https://github.com/bluecrystalsign/signer-source" target="_blank">fonte do serviço</a>

Existem 2 componentes importantes para o sucesso desse deploy: [[arquivo de propriedades]] e o [[repositório de AC]]

## Clientes

### Rest Signer (apliação Tray)
* Suporte a todos os navegadores no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'

* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/instalador_windows.zip" target="_blank">binário</a>

* Veja o <a href="https://github.com/bluecrystalsign/signer-other-source" target="_blank">fonte</a>

### Extensão Chrome
* Suporte ao Chrome no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'

* Baixe a <a href="https://chrome.google.com/webstore/detail/blue-crystal-signer/inlgdajmhicinhamnepnpdneamfgjcgl?hl=pt-BR" target="_blank">extensão</a>

* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/instalador_windows.zip" target="_blank">binário</a>

* Veja o <a href="https://github.com/bluecrystalsign/signer-other-source" target="_blank">fonte</a>

### ActiveX
* Suporte a Internet Explorer no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'

* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/instalador_windows.zip" target="_blank">binário</a>

* Veja o <a href="https://github.com/bluecrystalsign/signer-source-vstudio" target="_blank">fonte</a>

### Applet (MS-CAPI)
* Suporte a qualquer navegador no Windows
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Utiliza JNA para acesso ao MS-CAPI

Para utilizar esse Applet, deve-se instalar o <a target="_blank" href="https://www.microsoft.com/en-us/download/details.aspx?id=30679">Visual C++ Redistributable for Visual Studio 2012</a> e o <a target="_blank" href="https://www.java.com/pt_BR/download/">Java</a>

### Applet (PKCS#11), 
* Suporte a qualquer navegador e sistema operacional
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Exige que o caminho e nome da biblioteca PKCS#11 do token/cartão seja configurada como parâmetros do Applet.
* Deve ser usada a biblioteca da JRE 32 bits por limitações criptográficas da 64 bits.

### DLL MS-CAPI (32 e 64 bits)
* Suporte a aplicações desktop (32 e 64 bits) no Windows
* Pode ser incorporado na própria aplicação
* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/instalador_windows.zip" target="_blank">binário</a>

* Veja o <a href="https://github.com/bluecrystalsign/signer-source-vstudio" target="_blank">fonte</a>

Para utilizar essas DLL, deve-se instalar o <a target="_blank" href="https://www.microsoft.com/en-us/download/details.aspx?id=30679">Visual C++ Redistributable for Visual Studio 2012</a>

Veja em [[erros e problemas]] algumas situações que você pode enfrentar