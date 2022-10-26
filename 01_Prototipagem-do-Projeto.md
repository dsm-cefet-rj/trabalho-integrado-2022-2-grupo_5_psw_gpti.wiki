# Grupo 5 - YourTeam

## Nome do Produto e seu propósito

YourTeam - Um aplicativo capaz de auxiliar organizações de E-Sports com o planejamento diário e visão estatística de desempenho do time de forma simples e intuitiva, além de oferecer funções que auxiliem o agendamento de eventos e campeonatos.

## Business Case 

O YourTeam foi pensado para otimizar tempo e planejamento dentro de organizações de E-Sports. Com o objetivo de simplificar o planejamento, utiliza técnicas de planejamento eficazes, como o método kanban, de forma intuitiva para o usuário, visando reduzir erros que atrasam a melhora do time.
Tudo isso é feito de forma que o usuário consiga transmitir para toda a organização comentários, enviar planejamentos e datas de eventos, confirmar presença, entre outras funcionalidades. 
Além disso, será possível gerar relatórios com base no desempenho do time em cada campeonato, facilitando a análise de erros e possibilitando um ajuste rápido nos treinos. 

## Processo de Negócio Principal 

Após o usuário criar o perfil de capitão (administrador de equipe(s)), é possível criar uma equipe, o usuário pode adicionar (através de um convite por e-mail) ou deletar membros da sua equipe e definir quais membros também possuem o cargo de capitão.
Além disso, o usuário poderá adicionar ao cronograma de cada equipe eventos, como treinos, workshops, etc. Cada evento terá características como horários, descrições e terá uma lista de membros da equipe associados que devem  participar. 
Essas equipes gerenciadas também podem ser adicionadas em campeonatos, que possuem características como descrição, datas de início e término e situação atual da equipe (Qualificado, desclassificado, oitavas, quartas, semifinal e final…).
O usuário também poderá criar metas de desempenho baseadas no progresso do ‘player’, como taxa de vitórias, derrotas, “MVPs”, vitórias consecutivas, desempenho em campeonatos e treinos, etc.
Por fim para obter-se uma avaliação mais profunda, é possível gerar um relatório individual das metas do “player” em períodos variados com diferentes escopo de eventos.


## Entidades 

Cronograma, Equipe, Metas

## Casos de Uso 

* **Manutenção de Cronograma** - Adicionar evento, Editar evento, Deletar evento, Ler Cronograma (CRUD)
* **Manutenção de Equipe** - Criar Equipe, Adicionar membros, Editar membros, Visualizar membros, Deletar Equipe, (CRUD), Gerenciar capitães
* **Manutenção de Metas** - Adicionar meta, Editar meta, Deletar meta, Ler meta (CRUD)
* **Emissão de Relatório** - Ler Relatório de Desempenho 

15 casos de uso. 

## Telas a projetar 

 
Tela principal, tela de eventos, tela de equipe e tela de metas.

## Matriz Crud


|   | Cronograma|  Equipe | Metas|
| ------------ | ------------ | ------------ | ------------ |
|Adicionar evento| C |  | |
|Editar evento| RU  |  | |
|Deletar evento| D  |  | |
|Ler cronograma| R |  | |
|Criar equipe |   |  C| |
|Adicionar membros|  | C| |
|Editar membros |  | RUD | |
|Visualizar membros |   | R | |
|Deletar equipe|   | D | |
|Adicionar meta|   |  |C |
|Editar meta|   |   |RU |
|Deletar meta|   |  |D |
|Ler meta |   |   |R |
|Ler relatório de desempenho|   | R  | |


## Matriz Perfil x Funcionalidade

Como será uma plataforma com pagamentos por assinatura, o usuario não terá permissão para criação de seu perfil de acesso.

|   | Usuário  |  Capitão|  Admin|
| ------------ | ------------ | ------------ | ------------ |
|Criar membro|  |  | X|
|Adicionar evento|  |  X| X|
|Editar evento|   |  X| X|
|Deletar evento|   |  X| X|
|Ler cronograma|  X|  X| X|
|Criar equipe |   |  | X|
|Adicionar membros|  | X| X|
|Editar membros |  |  X| X|
|Visualizar membros |   X|  X| X|
|Deletar equipe|   |  | X|
|Adicionar meta|   |  | X|
|Editar meta|   |   X| X|
|Deletar meta|   |  X| X|
|Ler meta |   X|   X|  X|
|Ler relatório de desempenho|   |   X| X|

## Priorização dos requisitos

1. Criar Equipe
2. Adicionar membros
3. Editar membros
4. Deletar Equipe
5. Gerenciar capitães
6. Adicionar evento
7. Editar evento
8. Deletar evento
9. Visualizar membros
10. Ler Cronograma 
11. Adicionar meta
12. Editar meta
13. Deletar meta
14. Ler meta
15. Ler Relatório de Desempenho


## Definição dos responsáveis por Entidade

* **Bernardo Macedo:** *Cronograma*
* **Rodrigo Teixeira:** *Equipe*
* **Vinicius Drummond:** *Metas*


## Responsividade Mobile First

