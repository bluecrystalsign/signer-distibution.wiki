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
### ActiveX
* Suporte a Internet Explorer no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'

* Baixe o <a href="https://github.com/bluecrystalsign/signer-distibution/blob/master/instalador_windows.zip" target="_blank">binário</a>

* Veja o <a href="https://github.com/bluecrystalsign/signer-source-vstudio" target="_blank">fonte</a>

**Exemplos**
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/index.html" target="_blank">formato ADRB 2.1</a> compativel com o <a href="http://www.iti.gov.br/legislacao/143-icp-brasil/legislacao/790-doc-icp" target="_blank">DOC-ICP-15 da ICP-Brasil</a>
 
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_activexNoSP.html" target="_blank">formato CMS/PKCS#7 (sem atributos assinados)</a>

### Applet (MS-CAPI)
* Suporte a qualquer navegador no Windows
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Utiliza JNA para acesso ao MS-CAPI
* Baixe o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/Applet" target="_blank">binário</a>
* Veja o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Java%20Applet/blucrystal.applet.capi_1" target="_blank">fonte</a>

Para utilizar esse Applet, deve-se instalar o <a target="_blank" href="https://www.microsoft.com/en-us/download/details.aspx?id=30679">Visual C++ Redistributable for Visual Studio 2012</a>

**Exemplos**
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_capi.html" target="_blank">formato ADRB 2.1</a> compativel com o <a href="http://www.iti.gov.br/legislacao/143-icp-brasil/legislacao/790-doc-icp" target="_blank">DOC-ICP-15 da ICP-Brasil</a>
 
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_capiNoSP.html" target="_blank">formato CMS/PKCS#7 (sem atributos assinados)</a>

### Applet (PKCS#11), 
* Suporte a qualquer navegador e sistema operacional
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Exige que o caminho e nome da biblioteca PKCS#11 do token/cartão seja configurada como parâmetros do Applet.
* Deve ser usada a biblioteca da JRE 32 bits por limitações criptográficas da 64 bits.

* Baixe o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/PKCS11" target="_blank">binário</a>
* Veja o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Java%20Applet/blucrystal.applet.pkcs11_1" target="_blank">fonte</a>

**Exemplos**
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_p11.html" target="_blank">formato ADRB 2.1</a> compativel com o <a href="http://www.iti.gov.br/legislacao/143-icp-brasil/legislacao/790-doc-icp" target="_blank">DOC-ICP-15 da ICP-Brasil</a>
 * Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_p11NoSP.html" target="_blank">formato CMS/PKCS#7 (sem atributos assinados)</a>

### DLL MS-CAPI (32 e 64 bits)
* Suporte a aplicações desktop (32 e 64 bits) no Windows
* Pode ser incorporado na própria aplicação
* Baixe o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/DLL" target="_blank">binário</a>
* Veja o <a href="#" target="_blank">fonte</a>

Para utilizar essas DLL, deve-se instalar o <a target="_blank" href="https://www.microsoft.com/en-us/download/details.aspx?id=30679">Visual C++ Redistributable for Visual Studio 2012</a>

**Exemplos**
* Assinando no <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/doc/ittru%20vb%20Desktop/ittru%20exemplo%20assinar" target="_blank">formato ADRB 2.1 (VB.NET 3.5) </a> compativel com o <a href="http://www.iti.gov.br/legislacao/143-icp-brasil/legislacao/790-doc-icp" target="_blank">DOC-ICP-15 da ICP-Brasil</a>

Veja em [[erros e problemas]] algumas situações que você pode enfrentar