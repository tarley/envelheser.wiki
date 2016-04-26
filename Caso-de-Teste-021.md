#Caso de Teste 021 - Teste de pesquisa de um novo Prontuário sem atualizar a página
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente 
Inserir o nome de um Paciente no campo de busca.| O sistema exibiu todas os pacientes com o nome José inseridos no sistema disponível para selecionar no auto complete
Logo após inserir o nome o auto complete é habilitado disponibilizando o nome do paciente.| O sistema carregou os dados de cadastro do paciente selecionado
Inserir dados no prontuário do paciente.| O sistema possibilita a inserção de dados porém ele não salva corretamente os dados
Clicar em novo e inserir novo questionário ao prontuário do mesmo paciente| O sistema não apaga o que foi digitado no prontuário anterior se a pagina não for atualizada
