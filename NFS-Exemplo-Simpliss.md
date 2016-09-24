# BrNfe Exemplos

Em todas as operações deve se utilizar o método `request` para enviar os dados para a prefeitura, e o método `response` terá a resposta com as informações devolvidas pela prefeitura. Veja [nesse tópico](https://github.com/Brunomm/br_nfe/wiki/NFS-Exemplos-Resposta) mais informações sobre as respostas. 

```ruby
@ws.request

@response = @ws.response
@original_response = @ws.original_response

```


## Simpliss Sistemas v1.0

###1 - CancelaNfse
```ruby
@ws = BrNfe::Service::Simpliss::V1::CancelaNfse.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'

	record.certificate_pkcs12_password = 'MINHASENHA'
	record.certificate_pkcs12_path     = 'local/do/meu/certificado.pfx'
	# record.certificate_pkcs12 = @certificado # Se você já tem em sua app um certificado instanciado e aberto
	# record.env = :test # Default is :production
	record.nfe_number          = 5525
	record.codigo_cancelamento  = 1
	record.codigo_ibge_municipio_prestacao = 4255680
	record.emitente = {
		cnpj: 12345678901234,
		inscricao_municipal: '66598-6',
		razao_social: 'Minha empresa LTDA',
		endereco: {
			codigo_municipio: '46544',
			...
		}
	}
end

```


### 2 - ConsultaLoteRps
```ruby
@ws = BrNfe::Service::Simpliss::V1::ConsultaLoteRps.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'

	record.protocolo          = 'E1AS5D43ASDAS23'
	record.emitente = {
		cnpj: 12345678901234,
		inscricao_municipal: '66598-6',
		razao_social: 'Minha empresa LTDA',
		endereco: {
			codigo_municipio: '46544',
			...
		}
	}
end
```

### 3 - ConsultaNfsPorRps
```ruby
@ws = BrNfe::Service::Simpliss::V1::ConsultaNfsPorRps.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'
	
	record.rps do |rps|
		rps.numero = 6444
		rps.serie = 'SN'
		rps.tipo = '1'
	end
	record.emitente = {
		cnpj: 12345678901234,
		inscricao_municipal: '66598-6',
		razao_social: 'Minha empresa LTDA',
		endereco: {
			codigo_municipio: '46544',
			...
		}
	}
end
```

### 4 - ConsultaNfse
```ruby
@ws = BrNfe::Service::Simpliss::V1::ConsultaNfse.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'
	
	record.numero_nfse  = 5525 # não obrigatório
	record.data_inicial = 1.month.ago
	record.data_final   = DateTime.now
	record.emitente do |emitente|
		emitente.inscricao_municipal = '66598-6',
		emitente.cnpj         = 12345678901234,
		emitente.razao_social = 'Minha empresa LTDA',
		emitente.endereco     = BrNfe::Endereco.new(codigo_municipio: '46544', ...)
	end
end
```

### 5 - ConsultaSituacaoLoteRps
```ruby
@ws = BrNfe::Service::Simpliss::V1::ConsultaSituacaoLoteRps.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'
	
	record.protocolo = 'E1AS5D43ASDAS23'
	record.emitente  = BrNfe::Service::Emitente.new(cnpj: 12345678901234, ...) 
end
```

### 6 - RecepcaoLoteRps
```ruby
@ws = BrNfe::Service::Simpliss::V1::RecepcaoLoteRps.new do |record|
	# Login e senha do sistema da prefeitura é obrigatório.
	record.username = '12345678901234' 
	record.password = 'SENHA'
	
	record.certificate_pkcs12_password = 'MINHASENHA'
	record.certificate_pkcs12_path     = 'local/do/meu/certificado.pfx'
	record.emitente  = BrNfe::Service::Emitente.new(cnpj: 12345678901234, ...)
	record.numero_lote_rps = 988
	record.lote_rps        = [
		# RPS 1
		BrNfe::Service::Rps.new({
			destinatario: {
				cpf_cnpj:            '12345678901',
				razao_social:        'RAZÃO SOCIAL OU NOME DA PESSOA',
				nome_fantasia:       'NOME FANTASIA PARA PESSOA JURIDICA',
				telefone:            '4933256644',
				email:               'email@valido.com',
				inscricao_municipal: '12313',
				inscricao_estadual:  '1231351',
				endereco:            {
					logradouro:       'RUA ARLINDO DE NIZ',
					numero:           456,
					complemento:      'E',
					bairro:           'Centro',
					nome_municipio:   'Chaoecó',
					codigo_municipio: '4204202',
					uf:               'SC',
					cep:              '89801-000',
				}
			},
			# Para a Simpliss é obrigatório ter ao menos 1 item
			items: [BrNfe::Service::Item.new({description: "Manutenção equipamento", quantidade: 1, valor_unitario: 50})],
			
			total_base_calculo_st: 0,
			total_issqn_st: 0,
			numero: 55,
			serie: 'SN',
			tipo: 1,
			data_emissao: Date.current,
			status: '1', # 1 = Normal, 2 = Cancelamento
			competencia: Date.current,
			# numero_substituicao: 54,
			# serie_substituicao: 'SN',
			# tipo_substituicao: '2',
			# codigo_obra: 554,
			# codigo_art: 223,
			valor_total_servicos: 50.0,
			base_calculo: 50.0,
			deducoes: 0.0,
			iss_retido: false,
			total_iss_retido: 0.0,
			total_iss: 1.0,
			iss_aliquota: 2.0, # = 2.0%
			valor_liquido: 50.0,
			valor_pis: 0.0,
			valor_cofins: 0.0,
			valor_inss: 0.0,
			valor_ir: 0.0,
			valor_csll: 0.0,
			outras_retencoes: 0.0,
			desconto_incondicionado: 0.0,
			desconto_condicionado: 0.0,
			# responsavel_retencao: '1',
			item_lista_servico: '0107',
			# codigo_tributacao_municipio: 5456,
			exigibilidade_iss: '01',
			codigo_municipio: 4204202,
			municipio_incidencia: 4204202,
			# codigo_pais: 1058,
			# numero_processo: 54546,
			# outras_informacoes: 'Informações adicionais',
			cnae_code: 6202300,
			description: 'Descrição detalhada dos serviços'
		}),		
		# RPS 2
		BrNfe::Service::Rps.new do |rps|
			rps.destinatario         = BrNfe::Service::Destinatario.new({
				cpf_cnpj:            '12345678901',
				razao_social:        'NOME DA PESSOA',
				email:               'email@valido.com',
				endereco:            {
					logradouro:       'RUA ARLINDO DE NIZ',
					numero:           456,
					bairro:           'Centro',
					codigo_municipio: '4204202',
					cep:              '89801-000',
				}
			})
			# Para a Simpliss é obrigatório ter ao menos 1 item
			items: [BrNfe::Service::Item.new({description: "Manutenção equipamento", quantidade: 2, valor_unitario: 150.0})],
			rps.numero               = 556
			rps.serie                = 'SN'
			rps.tipo                 = '1'
			rps.data_emissao         = DateTime.now
			rps.status               = '1'
			rps.competencia          = Date.today
			rps.valor_total_servicos = '300.00'
			rps.total_iss            = '6.98'
			rps.iss_aliquota         = '0.02'
			rps.base_calculo         = '300.00'
			rps.iss_retido           = '2'
			rps.item_lista_servico   = '0107'
			rps.description          = "MENSALIDADE PLANO PRO. 300,00 \n\nValor Aprox dos Tributos: R$ 6,59 Federal, R$ 0,00 Estadual e R$ 1,62 Municipal \n Fonte: IBPT/FECOMERCIO SC 5oi7eW"
			rps.codigo_municipio     = '4204202'
			rps.cnae_code            = '6202300'
		end
	]
end
```