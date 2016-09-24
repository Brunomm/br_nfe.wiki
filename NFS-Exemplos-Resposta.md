Com o objetivo de facilitar a vida dos desenvolvedores, foi desenvolvido um padrão de resposta para cada operação realizada. A seguir veja os exemplos e quais os dados obtidos nas respostas de cada operação.

## 1. Métodos padrões
### 1.1. Padrão de mensagens 
Em todas as operações realizadas pode acontecer da prefeitura retornar mensagens de erros e alertas. Normalmente essas mensagens são compostas por um **Código**, uma **mensagem** e uma possível **solução**. Essas mensagens podem vir e forma de `Hash` ou em forma de `String`, então sua aplicação deve tratar esses dois tipos de mensagens.
Para obter as mensagens utilize o método `error_messages`. A gem br_nfe sempre irá retornar um Array de mensagens, mesmo que seja encontrado apenas uma. 
Segue um exemplo:
```ruby
@response.error_messages
#=> [{:code => "E86", :message => "Deu erro", solution: "Faça alguma coisa"}, "Erro desconnhecido"]
```

### 1.2. Status
O método `status` é utilizado para obter o status obtido da operação. Pode retornar os seguintes status:
- `:success` -> É quando deu tudo certo com a requisição e não retornou nenhum erro.
- `:falied` -> Quando a requisição foi completada com sucesso, porém retornou com erros.
- `:soap_error` -> Quando a requisição não foi completada com sucesso e ocorreu uma exceção do tipo `Savon::SOAPFault`. 
- `:http_error` -> Quando a requisição não foi completada com sucesso e ocorreu uma exceção do tipo `Savon::HTTPError`.
- `:unknown_error` -> Quando ocorre um erro desconhecido.

Em todos os status (exceto de `:success`) vai existir mensagens de erros no método `error_messages`.
 
### 1.3. XML original
O método `original_xml` retorna o XML de resposta do web service. Retorna com a tag Envelope.

### 1.4. successful_request? e unsuccessful_request?
Esses 2 métodos podem ser utilizados para saber se a requisição foi bem sucedida ou não.

## 2. Valores obtidos por operação
A seguir veremos os valores obtidos especificamente para cada operação;

### 2.1. Cancelamento
- `data_hora_cancelamento` -> Retorna a data e hora do cancelamento da NFS-e
- `codigo_cancelamento` -> Retorna o código usado para o cancelamento
- `numero_nfs` -> Retorna o número da NFS-e

### 2.2. ConsultaLoteRps
- `notas_fiscais` -> Array de objetos de NotasFiscais. (veja [NFS Retorno NotaFiscal](https://github.com/Brunomm/br_nfe/wiki/NFS-Retorno-NotaFiscal))
- `protocolo` -> Número do protocolo do Lote RPS

### 2.3. ConsultaNfsPorRps
- `notas_fiscais` -> Array de objetos de NotasFiscais. (veja [NFS Retorno NotaFiscal](https://github.com/Brunomm/br_nfe/wiki/NFS-Retorno-NotaFiscal))

### 2.4. ConsultaNfse
- `notas_fiscais` -> Array de objetos de NotasFiscais. (veja [NFS Retorno NotaFiscal](https://github.com/Brunomm/br_nfe/wiki/NFS-Retorno-NotaFiscal))

### 2.4. ConsultaSituacaoLoteRps
* `numero_lote` -> Número do lote encontrado
* `situation` -> Utilizado para saber se o Lote RPS já foi processado e se foi processado com sucesso ou teve algum erro. Os valores que podem retornar são: `unprocessed`, `unreceived`, `success` ou `error`.

### 2.2. RecepcaoLoteRps
- `protocolo` -> Número do protocolo do Lote RPS. É com esse protocolo que irá fazer as consultas para saber se o lote processou ou não.
- `data_recebimento` -> Data (ou Data e Hora) que a prefeitura recebeu o lote para processamento.
- `numero_lote` -> Número do lote recebido. 
