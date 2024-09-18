## API - Cameras IP Versão V3.35

Bem-vindo à documentação da API da linha de câmeras IP da Intelbras. Esta API tem como objetivo fornecer informações e orientações sobre como integrar com os dispositivos de câmeras IP da Intelbras.

Nossas câmeras IP possuem uma interface de comunicação baseada em TCP/IP (Ethernet), tornando a integração simples e independente do sistema operacional e da linguagem de programação utilizados. Neste documento, você encontrará todos os detalhes necessários para utilizar a API e integrar facilmente com nossas câmeras IP.

***




## Convenção de Sintaxe

Em sintaxes de URL e nas descrições dos parâmetros da API, o texto em itálico dentro de colchetes angulares indica conteúdo que deve ser substituído por um valor ou string. Ao substituir a string de texto, os colchetes angulares também devem ser removidos. Por exemplo, `<server>` na sintaxe da URL é substituído pelo número de IP do servidor, e.g., 192.168.1.108.
Strings em negrito indicam uma breve nota explicativa próxima à string.

Pares de nome-valor entre colchetes indicam conteúdo opcional. Por exemplo, `http://<server>/cgi-bin/snapshot.cgi[?channel=1]` pode ser simplificado para `http://<server>/cgi-bin/snapshot.cgi`.

A sintaxe da API deve seguir o padrão de URI (RFC 3986: Uniform Resource Identifiers (URI) Generic Syntax); ou seja, espaços e outros caracteres reservados (e.g., ":", "/", "?", "@", ";", "=", "+", ",", "$", "&") dentro de um par nome-valor devem ser substituídos por %<ASCII hex>. Por exemplo, o espaço deve ser substituído por %20.

Para descrever o intervalo de uma variável, usamos alguns símbolos como _"[]"_ e _"{}"_. Por exemplo, [0-100] indica um inteiro não inferior a 0 e não superior a 100. {0, 1, 2, 3} indica os valores válidos de um inteiro entre 0, 1, 2 e 3.

_"[]"_ após uma string indica um array. O índice é um inteiro e começa do 0. Por exemplo, Snap[channel] pode ser Snap[0], Snap[1], etc.

A variável pode ser de diferentes tipos: _string_, _inteiro_, _bool_ ou _float_. Um _inteiro_ tem 32 bits. O valor para _bool_ é _"true" _ou _"false"_.

_"R/O"_ nos parâmetros significa se o parâmetro é obrigatório ou não. _"R"_ significa obrigatório(required), _"O"_ significa opcional.



As APIs HTTP suportam os protocolos _HTTP_ e _HTTPS_. Recomenda-se o uso de HTTPS para melhorar a segurança da rede.
Os parâmetros de requisição e resposta das APIs HTTP possuem dois formatos: _key=value_ e _JSON_. Cada API HTTP escolherá um desses formatos, consulte os detalhes da API nos capítulos seguintes.

### Formato _key=value_

Se a API HTTP utilizar o formato key=value para seus parâmetros, a sintaxe da URL será:

`<protocol>://<server><abs_path>[?query]`

_protocol_: Esquema de URL para a requisição específica. Os protocolos HTTP e HTTPS são ambos suportados nesta especificação. Assim, _"http"_, como o protocolo padrão da maioria das APIs (exceto algumas APIs RTSP), pode ser substituído por _"https"_.

_server_: O servidor pode ser _"hostname[]"_. O hostname pode ser o endereço IP ou o nome de domínio totalmente qualificado de um dispositivo IP. A porta é o número de porta que o servidor utiliza para ouvir conexões TCP. Se a porta não for especificada, será assumida a porta padrão. Para HTTP, a porta padrão é 80. Para HTTPS, a porta padrão é 443.

_abs_path_: O Request-URI para os recursos é o abs_path. O abs_path nesta especificação tem geralmente a forma _"/cgi-bin/*.cgi"_.

_query_: O campo de consulta é uma string de informações a serem interpretadas pelo recurso. Consiste em parâmetros relacionados ao recurso e deve ser listado na sintaxe de pares nome-valor _(p1=v1&p2=v2&…&pn=vn)_.

Para APIs HTTP que utilizam o formato _key=value_ para seus parâmetros, geralmente não há corpo HTTP.

**Exemplo de Requisição:** Requisição HTTP com parâmetros no formato _key=value_
``` 
GET http://192.168.1.108/cgi-bin/devVideoInput.cgi?action=getFocusStatus&channel=1 HTTP/1.1  
User-Agent: client/1.0                                                                       
Content-Length: 0                                                                            
```
