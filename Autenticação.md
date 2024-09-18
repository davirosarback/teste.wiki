## Autenticação

As câmeras IP suportam autenticação digest, veja o [RFC 7616](https://datatracker.ietf.org/doc/html/rfc7616) para mais detalhes. Se a solicitação HTTP enviada pelo cliente não fornecer informações válidas no cabeçalho "Authorization", a câmera retornará o código de status HTTP 401 e algumas informações para autenticação (chamado desafio Digest). O cliente deve então calcular as informações de autenticação de acordo com o **RFC 7616** e enviar a solicitação novamente com as informações de autenticação utilizando o cabeçalho "Authorization". Os produtos de vídeo retornarão o recurso solicitado apenas se as informações de autenticação estiverem corretas.

### **Exemplo de Requisição:** O cliente envia uma solicitação sem informações de autenticação.
```
GET /cgi-bin/magicBox.cgi?action=getLanguageCaps HTTP/1.1
User-Agent: client/1.0
Content-Length: 0
```

### **Exemplo de Resposta**: O dispositivo envia uma resposta 401 com parâmetros para o cálculo da autenticação
```
HTTP/1.1 401 Unauthorized
Server: Device/1.0
WWW-Authenticate: Digest realm="Device_00408CA5EA04",
nonce="000562fd20ef95ad", qop="auth",
opaque="5ccc069c403ebaf9f0171e9517f40e41"
```

