# Caso de Teste 9 - Teste salvar o prontuário de um paciente e acessar um outro prontuário sem sucesso		
| Roteiro       | Resultado Encontrado          | 
| ------------- |:-------------:|
|  Entrar na URL <http://www.envelheser.com> |O sistema exibe a tela em branco com os campos de pesquisa pelo nome do Cliente |
|Buscar um paciente (Iraci)|O sistema exibe o autocomplete, retorna o nome na forma padronizada e exibe os dados dela|
|Inserir/salvar dados no prontuário|Sistema salva mas não retorna nenhuma mensagem |
|Buscar outro paciente (Luiza)|Sistema exibe os dados cadastrais da Luiza, porém o  prontuário da Iraci continua sendo exibido na tela e os prontuários antigos da Luiza aparecem ao lado dos da Iraci.|
|Buscar outro paciente (José Benedito Ferreira)|Exibe o prontuário do José Benetido mas os prontuários dos outros pacientes não saem da tela (as opções de abrir os outros prontuários) |