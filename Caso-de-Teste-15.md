#Caso de Teste 15 - Realizar cadastro de prontuário no cadastro do paciente e logo em seguida realizar a busca do prontuário e acessa-lo novamente e verificar as informações salvas
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente  
Inserir o nome de um Paciente no campo de busca.| O sistema exibiu todas os pacientes com o nome  José inseridos no sistema disponível para selecionar no auto-complete.
Logo após inserir o nome o auto-complete é habilitado disponibilizando o nome do paciente.| O sistema carregou os dados de cadastro do paciente selecionado
Inserir novo prontuário no cadastro do paciente.| O sistema possibilita a inserção de dados porém ele não salva corretamente os dados
Consultar o prontuário no cadastro do paciente| O sistema permite visualizar porém os campos preenchidos relacionados com o sim ou não, o sistema não salva em banco. 