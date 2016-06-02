#Caso de Teste 021 - Teste de pesquisa de um novo Prontuário sem atualizar a página
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente 
Inserir o nome de um Paciente no campo de busca e clicar em pesquisar| O sistema exibiu todos os pacientes com o nome José inseridos no sistema 
Selecionar o paciente desejado | O sistema carregou os dados de cadastro do paciente 
Inserir dados no prontuário | O sistema possibilita a inserção de dados porém ele não salva corretamente os dados
Clicar em novo e inserir novo questionário ao prontuário do mesmo paciente| O sistema não apaga o que foi digitado no prontuário anterior se a pagina não for atualizada
