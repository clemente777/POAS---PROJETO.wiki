# Cronograma de Desenvolvimento por Requisito Funcional

## 1ª Etapa (12/03/2026 a 18/05/2026)

### RF01 – Cadastro, Login e Logout

* Cadastro de usuários;
* Login e logout;
* Testes da funcionalidade.

---

## 2ª Etapa (19/05/2026 a 20/07/2026)

### RF02 – Agendamento de Consultas

* Cadastro de consultas;
* Alteração e cancelamento de consultas;
* Testes da funcionalidade.

### RF03 – Agendamento de Serviços (Banho, Tosa e Outros)

* Cadastro de serviços;
* Agendamento de serviços;
* Testes da funcionalidade.

---

## 3ª Etapa (10/08/2026 a 13/10/2026)

### RF04 – Venda de Produtos

* Cadastro e listagem de produtos;
* Testes da funcionalidade.

### RF05 – Adicionar Produtos ao Carrinho

* Inclusão e remoção de produtos no carrinho;
* Testes da funcionalidade.

### RF06 – Busca de Produtos

* Pesquisa de produtos;
* Exibição dos resultados;
* Testes da funcionalidade.

### RF07 – Dashboard e Visualização de Dados

* Exibição de uma visão geral das principais informações do sistema, como quantidade de consultas, serviços agendados, produtos cadastrados e vendas     realizadas;
* Apresentação das informações por meio de gráficos e indicadores visuais, facilitando a análise dos dados.

### RF08 – Gerenciamento de Clientes

* Cadastro de clientes;
* Listagem de clientes cadastrados;
* Busca de clientes.




# Requisitos Não Funcionais

## RNF01 – Navegação entre funcionalidades

* O sistema deverá permitir que o usuário navegue entre as funcionalidades disponíveis por meio de uma estrutura de navegação consistente.
* O sistema deverá manter os elementos de navegação organizados e identificáveis em todas as telas.

## RNF02 – Controle de acesso

* O sistema deverá exigir autenticação por login e senha para permitir o acesso às funcionalidades restritas.
* O sistema deverá impedir que usuários não autenticados acessem diretamente funcionalidades protegidas.
* O sistema deverá restringir o acesso às informações de acordo com as permissões do usuário autenticado.

## RNF03 – Tempo de resposta

* O sistema deverá apresentar o resultado das operações de consulta, cadastro, alteração e exclusão em até 3 segundos em condições normais de funcionamento.
* O sistema deverá retornar os resultados das buscas de produtos sem exigir o recarregamento completo da página.

## RNF04 – Disponibilidade do sistema

* O sistema deverá permanecer disponível para acesso durante 24 horas por dia, de acordo com a proposta de atendimento da clínica veterinária.
* Quando ocorrer uma indisponibilidade ou falha durante uma operação, o sistema deverá informar o usuário sobre o problema ocorrido.

## RNF05 – Adaptação a dispositivos

* O sistema deverá permitir a utilização de suas funcionalidades em computadores, tablets e smartphones.
* A interface deverá adaptar seus elementos ao tamanho da tela do dispositivo utilizado.
* As funcionalidades principais não deverão depender exclusivamente de uma resolução específica de tela.

## RNF06 – Integridade das informações

* O sistema deverá impedir o armazenamento de dados que não atendam às regras de validação definidas.
* As operações de cadastro, alteração e exclusão deverão manter a consistência das informações armazenadas.
* O sistema não deverá armazenar parcialmente uma operação que não tenha sido concluída corretamente.

## RNF07 – Organização do código-fonte

* O código-fonte deverá ser organizado em módulos de acordo com as responsabilidades de cada funcionalidade.
* O sistema deverá manter separadas as responsabilidades relacionadas à interface, regras de negócio e acesso aos dados.
* A organização do código deverá permitir a realização de alterações e correções sem afetar funcionalidades não relacionadas.

## RNF08 – Validação das entradas

* O sistema deverá validar os dados informados pelo usuário antes de realizar o armazenamento das informações.
* O sistema deverá impedir o envio de campos obrigatórios vazios.
* O sistema deverá verificar se os dados informados atendem ao formato e às regras definidas para cada campo.
* O sistema deverá informar ao usuário quais dados estão inválidos ou incompletos antes de concluir a operação.

---

## 4ª Etapa (14/10/2026 a 18/12/2026)

### Finalização

* Correção de erros identificados durante os testes;
* Realização dos testes finais das funcionalidades;
* Atualização da documentação do projeto;
* Preparação da apresentação final;
* Apresentação do projeto.
