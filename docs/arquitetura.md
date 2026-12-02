Arquitetura de Rede — Clínica Vida+

1. Fluxo de acesso ao site

O navegador solicita o endereço do site. O DNS localiza o endereço IP do servidor. Em seguida, o navegador solicita a página ao servidor web, que retorna a resposta.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant D as Servidor DNS
    participant S as Servidor Web
    N->>D: Consulta o domínio
    D-->>N: Retorna o endereço IP
    N->>S: Solicita a página
    S-->>N: Retorna a resposta
    N-->>N: Exibe a página

2. Consulta DNS

Comando utilizado:

nslookup exemplo.com

Resultado: substituir este espaço pelo resultado real do comando nslookup realizado durante a atividade.

3. Requisições HTTP

Registrar quatro requisições observadas na aba Network do navegador.

Método	Recurso	Status
GET	A preencher	A preencher
GET	A preencher	A preencher
GET	A preencher	A preencher
GET	Página inexistente (teste 404)	A preencher

Cabeçalhos HTTP

* Host: domínio do servidor solicitado.
* User-Agent: identifica o navegador utilizado.
* Content-Type: informa o tipo de conteúdo enviado ou recebido.

Evidências: preencher com os dados reais observados no DevTools.

4. HTTPS

HTTPS é a versão segura do HTTP. Ele utiliza criptografia TLS para proteger a comunicação entre o navegador e o servidor.

Isso ajuda a impedir que terceiros leiam ou alterem os dados durante a transmissão. Também permite verificar a identidade do servidor por meio de um certificado digital.

O HTTPS é importante para proteger informações pessoais e dados dos pacientes da Clínica Vida+.
