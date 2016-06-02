#Caso de Teste 020 - Teste de pesquisa se os campos relacionados ao não estão desabilitados
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente 
Inserir o nome de um Paciente no campo de busca e clicar em pesquisar| O sistema exibiu todas os pacientes com o nome José inseridos no sistema 
Selecionar o paciente desejado | Sistema exibe os dados do paciente
Assinalar a opção "não" em cirurgias e, preencher o campo em branco relacionado| O sistema permitiu inserir dados nos campos que deveriam estar desabilitados
Clicar no botão salvar| O sistema permitiu salvar os dados em campos que deveriam estar desabilitados
