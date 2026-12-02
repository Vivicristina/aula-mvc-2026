# Arquitetura de Rede — Clínica Vida+

## 1. Fluxo de acesso ao site

O navegador solicita o endereço do site. O DNS localiza o endereço IP do servidor. Em seguida, o navegador solicita a página ao servidor web, que retorna a resposta.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant D as Servidor DNS
    participant S as Servidor Web
    N->>D: Consulta o domínio
    D-->>N: Retorna o endereço IP
    N->>S: Solicita a página
    S-->>N: Retorna a resposta HTTP
    N-->>N: Exibe a página
```

## 2. Consulta DNS

Comando utilizado no terminal:

```bash
nslookup exemplo.com
```

**Resultado:** inserir aqui a saída real do comando `nslookup` executado durante a atividade. O domínio acima é apenas um exemplo; substitua pelo domínio do site analisado.

## 3. Requisições HTTP

As requisições devem ser observadas na aba **Network (Rede)** das ferramentas de desenvolvedor do navegador.

| Nº | Método | Recurso | Status |
|---:|---|---|---|
| 1 | A preencher | A preencher com dado observado | A preencher |
| 2 | A preencher | A preencher com dado observado | A preencher |
| 3 | A preencher | A preencher com dado observado | A preencher |
| 4 | GET | Página inexistente (teste 404) | A preencher com o status observado |

### Cabeçalhos HTTP

- **Host:** informa o domínio do servidor solicitado.
- **User-Agent:** identifica o navegador e, geralmente, o sistema utilizado pelo cliente.
- **Content-Type:** informa o tipo de conteúdo enviado no corpo da requisição ou retornado na resposta.

**Evidências:** registrar os valores reais dos cabeçalhos observados no DevTools. Não preencher com valores presumidos.

## 4. HTTPS

HTTPS é a versão segura do HTTP. Ele utiliza criptografia TLS para proteger a comunicação entre o navegador e o servidor.

Isso ajuda a impedir que terceiros leiam ou alterem os dados durante a transmissão. Também permite verificar a identidade do servidor por meio de um certificado digital.

O HTTPS é importante para proteger informações pessoais e dados dos pacientes da Clínica Vida+.

---

## 5. Itens a completar com evidências da atividade

- [ ] Colar a saída real do comando `nslookup`.
- [ ] Preencher as três requisições reais observadas na aba Network.
- [ ] Fazer o teste de uma URL inexistente e registrar o status HTTP retornado (esperado: 404, se o servidor responder dessa forma).
- [ ] Registrar os valores reais de **Host**, **User-Agent** e **Content-Type** observados nas requisições/respostas.
