Bem vindo ao Sistema_de_aluguel_de_Onibus wiki!

Cenário de Negócios / Concepção:
1.1 - O problema ou oportunidade percebida: Nos dias atuais, quando uma pessoa precisa se mudar para uma nova casa ou fazer uma viagem e deseja transportar objetos grandes, ou um grande número de pessoas, que não cabem em um carro comum, ou quando uma empresa precisa organizar uma viagem em grupo, como uma excursão, não existe uma plataforma simples e eficaz para alugar um ônibus com motorista. Percebemos essa carência e, com base no modelo de negócios inspirado no Uber, surgiu a ideia de criar um sistema de aluguel de ônibus, onde os passageiros são transportados por motoristas de ônibus com seus próprios veículos.

1.2 A razão ou justificativa para esta demanda: A demanda por esse serviço se justifica pelo desejo dos usuários, sejam eles indivíduos ou empresas, de evitar a contratação de uma empresa de transporte para tarefas simples, economizando tempo e simplificando o processo. Além disso, a confiabilidade é uma preocupação importante, e nosso sistema abordará isso com avaliações dos motoristas de ônibus, que começarão com uma nota máxima e terão sua avaliação ajustada com base no desempenho e nas avaliações dos passageiros.


1.3 A descrição sucinta do produto de software que será produzido: O software funcionará de maneira semelhante ao Uber, oferecendo informações sobre preços de viagens, avaliações dos motoristas de ônibus (tanto em relação à qualidade do serviço quanto à qualidade dos ônibus), capacidade de passageiros e carga, bem como avaliações dos usuários.


1.4 Identificação dos clientes, usuários e demais envolvidos/impactados com o produto:
Clientes: Pessoas comuns e empresas que precisam de transporte em grupo.
Usuários: Motoristas de ônibus com seus próprios veículos.

Parceiros/empresas: Parceiros comerciais que podem estar envolvidos no processo de aluguel de ônibus, como empresas de turismo ou locadoras de ônibus.

1.5 Identificação dos principais critérios de qualidade para o produto: Os principais critérios de qualidade incluirão as avaliações dos motoristas de ônibus para garantir que eles sejam eficientes, confiáveis e ofereçam um serviço de alta qualidade. Isso proporcionará uma experiência de uso mais satisfatória aos passageiros.


Modelo de Caso de Uso:
Identificação dos casos de uso de negócio por ator (cumprir metas do usuário):

Clientes (Passageiros):
Solicitar transporte em grupo.
Visualizar informações sobre os ônibus disponíveis.
Reservar um ônibus para uma data e horário específicos.
Avaliar a viagem e o motorista do ônibus após a conclusão.
Motoristas de ônibus:

Receber solicitações de transporte em grupo.
Aceitar ou recusar solicitações.
Realizar a viagem de acordo com a solicitação aceita.
Receber avaliações dos passageiros após a conclusão da viagem.
Administração do Sistema:

Gerenciar informações sobre motoristas de ônibus.
Monitorar a qualidade do serviço e avaliações dos motoristas.
Descrição resumida dos casos de uso:
Clientes (Passageiros):

Solicitar transporte em grupo: Os passageiros podem solicitar um ônibus para uma viagem em grupo, especificando a data, horário e local de partida e chegada.
Visualizar informações sobre os ônibus disponíveis: Os passageiros podem ver detalhes sobre os ônibus disponíveis, como capacidade, avaliações do motorista e disponibilidade.
Reservar um ônibus: Os passageiros podem selecionar um ônibus disponível e reservá-lo para sua viagem.
Avaliar a viagem e o motorista: Após a viagem, os passageiros podem avaliar o serviço e o motorista, contribuindo para a reputação do motorista no sistema.
Motoristas de ônibus:

Receber solicitações de transporte em grupo: Os motoristas recebem solicitações de viagens em grupo e podem optar por aceitar ou recusar.
Aceitar ou recusar solicitações: Os motoristas podem aceitar as solicitações de viagem que desejam atender ou recusar aquelas que não podem atender.
Realizar a viagem: Após aceitar uma solicitação, os motoristas realizam a viagem conforme especificado pelos passageiros.
Receber avaliações dos passageiros: Os motoristas recebem avaliações dos passageiros após a conclusão da viagem, o que afeta sua reputação no sistema.
Administração do Sistema:

Gerenciar informações sobre motoristas de ônibus: A administração do sistema cuida das informações sobre os motoristas, incluindo registros, verificações e atualizações.
Monitorar a qualidade do serviço e avaliações dos motoristas: A administração monitora as avaliações dos motoristas e toma medidas em casos de má conduta ou desempenho insatisfatório.

### Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1:

![image](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/b747098a-2d62-4d57-add2-a71a3d2515fd)

## TG 2.0 - MODELOS DE DOMÍNIO: 
![MODELAGEM DE DOMINIO](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/c920a8a2-1c64-4eac-a894-a1a8e7dd94ab)


## TG 2.0 - PROTOTIPAÇÃO: 
![prototipo](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/d86384ab-d012-4b93-b87b-bb8ac478fc95)


TG 3.0 - REQUISITOS FUNCIONAIS E SUAS PRIORIDADES:

3.1 - Armazenamento de Dados: O sistema requer informações dos motoristas (dados do ônibus e do motorista) e dos clientes que desejam utilizar o serviço. Essas informações são fundamentais para que o sistema possa executar suas funcionalidades. Prioridade: Importante


3.2 - Cadastro de Clientes: Este módulo permite o registro de dados dos clientes da empresa. Isso simplifica o processo de aluguel de veículos e pagamentos.** Prioridade: Essencial

3.3 - Cadastro de Veículos: Neste módulo, são registrados os dados dos ônibus e dos motoristas da empresa. Isso facilita o processo de aluguel de ônibus, pagamentos e proporciona uma melhor visão do estado dos veículos.** Prioridade: Essencial

3.4 - Aluguel de Ônibus: Esta funcionalidade permite o aluguel de um ônibus e do motorista para transportar o passageiro solicitado pelo cliente. A data e a hora da locação são registradas para controle.** Prioridade: Essencial

3.5 - Avaliações pelos Clientes: O sistema permite que tanto motoristas quanto clientes avaliem o serviço prestado, incluindo o passageiro, o motorista e o estado do ônibus (se está ou não em boas condições). Essas avaliações são essenciais para melhorar a qualidade do serviço. Prioridade: Importante

3.6 - Devolução de Ônibus: Após o uso, o sistema atualiza as informações do ônibus e registra a quantia paga pela locação, bem como a data e a hora da devolução. Prioridade: Importante

3.7 - Acompanhamento de Passageiro: Os clientes têm a possibilidade de acompanhar em tempo real o trajeto do passageiro transportado pelo aplicativo. Prioridade: Importante

4.0 - REQUISITOS NÃO FUNCIONAIS E SUAS PRIORIDADES:

4.1 - Usabilidade: O sistema foi desenvolvido com foco na facilidade de uso, com uma interface amigável, texto de fácil leitura e uma navegação intuitiva por meio de abas para organizar as seções. Prioridade: Importante

4.2 - Confiabilidade: Os dados são armazenados com segurança, associados ao nome de usuário e senha do cliente. Recuperação de dados em caso de falhas é garantida. Prioridade: Essencial

4.3 - Desempenho: O sistema foi otimizado para desempenho eficiente, embora a velocidade de pesquisa de informações seja influenciada pela capacidade do computador ou dispositivo móvel, uma vez que os dados são armazenados fora do sistema. Prioridade: Desejável

4.4 - Segurança: Acesso ao sistema é restrito por meio de autenticação de usuário e senha, garantindo a segurança dos dados e da privacidade do cliente. Prioridade: Importante

**## REGRAS DE NEGÓCIOS: **

#Regra Definição da regra de negócio

1 As entregas variam de acordo com a classificação dos Clientes/Motoristas.

2 A prioridade é atender os clientes com uma avaliação mais alta, conforme estabelecido em regra específica. Por exemplo, os clientes da Classe A recebem prioridade, com acesso aos melhores ônibus e motoristas disponíveis. Em seguida, os clientes da Classe B são atendidos, com alguma redução na velocidade de entrega e na qualidade do ônibus.

3 Os clientes classificados como C são aqueles que levantaram suspeitas em operações de transporte anteriores. Eles entram em uma lista de espera, sem programação para embarque, até que a situação seja regularizada.

TG 4.0 - Modelos de interação com aplicação de padrões GRASP:

4.1 
![tg4 controller](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/b75ddadb-794a-4fab-a021-179f68cc4ab2)
![segunda parte](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/7151faa1-8ea8-495c-8c2a-bd626014c16a)


4.3Tela -Responsabilidades: Pode ser uma interface gráfica do usuário (GUI) ou uma interface de linha de comando. Deve lidar com a interação do usuário, exibição de informações e coleta de entrada.
Atributos: Deve ser desenhada para facilitar a interação intuitiva e eficiente do usuário com o sistema.

Programa - Responsabilidades: Coordena a execução das operações, controla o fluxo de execução e a interação entre diferentes partes do sistema.
Atributos: Deve ser modular e organizado, facilitando a manutenção e a expansão do sistema.


Controller -Responsabilidades: Fornece um ambiente ou estrutura para executar o software, incluindo hardware, sistema operacional e recursos de software.
Atributos: Deve ser estável, compatível e oferecer recursos necessários para a execução eficiente do sistema.

Chamado - Responsabilidades: Pode representar uma solicitação de serviço, uma função a ser executada ou uma instância de comunicação entre diferentes partes do sistema.
Atributos: Deve conter informações relevantes para o contexto do chamado e facilitar a comunicação entre os objetos envolvidos.


Serviço- Responsabilidades: Fornece funcionalidades ou operações específicas que podem ser solicitadas ou utilizadas por outros componentes do sistema.
Atributos: Deve ser robusto, ter uma interface clara e fornecer o serviço esperado de forma confiável.

Disponibilidade: - Responsabilidades: Garantir que os recursos e serviços do sistema estejam prontamente acessíveis e operacionais quando necessários.
Atributos: Deve ser monitorada e gerenciada para minimizar tempos de inatividade e maximizar a acessibilidade do sistema.

Finalizado- Responsabilidades: Indica um estado ou condição em que uma tarefa, processo ou objeto alcançou seu término ou conclusão.
Atributos: Deve comunicar claramente o estado final e, se necessário, realizar ações adicionais após a conclusão.

TG 5.0 - Modularização - Diagrama de componentes:

5.1 
![DIAGARAMA 5](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/4a551389-93c8-4842-b32d-fb62bda7ee15)


5.2 O motivo de cada componente estar conectado a outro é que alguns desses componentes podem ter dependência de outros para sua execução. Um exemplo disso seria que pode ter um componente de "Gerenciamento de ESTOQUE" que depende de um componente de "GERENCIAMENTO DE ALUGUEL" para guardar os dados dos veículos disponíveis para aluguel(Dependência de implementação). Outro motivo seria que um componente pode estar interligado a outro porque precisa da interface fornecida por esse componente. Um exemplo disso seria que pode ter um componente de "Reservas" que depende de um componente de "PAGAMENTO" para calcular o valor do aluguel baseado no tempo e outras questões(Dependência de interface). Também tem um outro motivo que seria os componentes podem estar interligados para permitir a comunicação e a troca de dados entre eles. Um exemplo seria que pode ter um componente de "Notificações" que se interliga a um componente de "Clientes" para levar os dados sobre confirmações de reserva ou atualizações de status (Comunicação e troca de informações). Por último, os componentes podem estar interligados para retratar o fluxo de controle entre eles. Um exemplo disso seria que pode ter um componente de "Gerenciamento de Pedidos" que se interliga a um componente de "ESTOQUE" para começar a preparação e a programação da entrega do Onibus alugado(Fluxo de controle).

TG6 - diagrama de pacotes para representar a arquitetura do sistema do projeto.

![TG6 CORRIGIDO ](https://github.com/Matheuscosta2992/Dev-2/assets/110911027/e16ffee9-d7e0-41ec-994f-fe606c1d91cb)
