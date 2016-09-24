A Nota fiscal de retorno é um objeto da classe [BrNfe::Service::Response::NotaFiscal](https://github.com/Brunomm/br_nfe/blob/master/lib/br_nfe/service/response/nota_fiscal.rb) que é instanciada quando existe algum XML de nota fiscal no retorno do web service.

A Toda a NFS instanciada tem seu XML e os dados setados de acordo com o XML.

Veja as informações que podem ser obtidas:

**Associações:**

* [destinatario](https://github.com/Brunomm/br_nfe/blob/master/lib/br_nfe/service/destinatario.rb) 
* [emitente](https://github.com/Brunomm/br_nfe/blob/master/lib/br_nfe/service/emitente.rb) 
* [condicao_pagamento](https://github.com/Brunomm/br_nfe/blob/master/lib/br_nfe/condicao_pagamento.rb) 
* [intermediario](https://github.com/Brunomm/br_nfe/blob/master/lib/br_nfe/service/intermediario.rb) 

**Atributos:**

```ruby
numero_nf
codigo_verificacao
data_emissao
url_nf
xml_nf # Contém uma string do XML 
rps_numero
rps_serie
rps_tipo
rps_situacao
rps_substituido_numero
rps_substituido_serie
rps_substituido_tipo
data_emissao_rps
competencia
outras_informacoes
natureza_operacao
regime_especial_tributacao
optante_simples_nacional
incentivador_cultural
item_lista_servico
cnae_code
description
codigo_municipio
valor_total_servicos
deducoes
valor_pis
valor_cofins
valor_inss
valor_ir
valor_csll
iss_retido
outras_retencoes
total_iss
base_calculo
iss_aliquota
valor_liquido
desconto_condicionado
desconto_incondicionado
responsavel_retencao
numero_processo
municipio_incidencia
orgao_gerador_municipio
orgao_gerador_uf
cancelamento_codigo
cancelamento_numero_nf
cancelamento_cnpj
cancelamento_inscricao_municipal
cancelamento_municipio
cancelamento_sucesso
cancelamento_data_hora
nfe_substituidora
codigo_obra
codigo_art
``` 