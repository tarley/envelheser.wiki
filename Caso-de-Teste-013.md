#Caso de Teste 13 - Realizar o registro de um novo prontuário sem que as perguntas estejam preenchidas
			
|Roteiro | Resultado Encontrado|
|------------ | -------------|
Entrar na URL: <http://www.envelheser.com> | O sistema exibe a tela de cadastro em branco com os campos de pesquisa pelo nome do Cliente 
Inserido o nome  José no campo de busca. | O sistema exibiu todas os pacientes com o nome  José inseridos no sistema disponível para selecionar no auto complete
Logo após inserir o nome o auto complete é habilitado disponibilizando o nome do paciente. | O sistema carregou os dados de cadastro do paciente selecionado
Selecionar opção para registrar um novo prontuário para o paciente.| O sistema permite  inserir dados ao questionário do prontuário|
|Ao selecionar para adicionar um novo prontuário, tentar registra-lo no cadastro do paciente sem que nenhuma das perguntas sejam respondidas. | O sistema não permite salvar sem que todos os campos sejam preenchidos, inclusive os campos em aberto relacionados com as respostas sim ou não, mesmo se assinaladas como não, o usuário terá que inserir algo no campo