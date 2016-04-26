#Caso de Teste 020 - Teste de pesquisa se os campos relacionados ao não estão desabilitados
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente 
Inserir o nome de um Paciente no campo de busca.| O sistema exibiu todas os pacientes com o nome  José inseridos no sistema disponível para selecionar no auto complete
Logo após inserir o nome o auto complete é habilitado disponibilizando o nome do paciente.| O sistema carregou os dados de cadastro do paciente selecionado
Assinalar a opção não em cirurgias e preencher o campo em branco relacionado| O sistema permitiu inserir dados nos campos que deveriam estar desabilitados
Clicar no botão salvar| O sistema permitiu salvar os dados em campos que deveriam estar desabilitados
