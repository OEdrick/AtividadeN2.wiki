Sistema Unreal para Multi-player

Aluno: Édrick Costa Fernandes de Melo
Professor: Felipe Magno
 
Sumário
Introdução.............................................................................................3
Cliente...................................................................................................3
Sistema de replicação..........................................................................3
Replicated e RepNotify.........................................................................3
Criando sessões online.........................................................................3
Testando................................................................................................4
Servidor dedicado..................................................................................4
Fontes....................................................................................................4
 


Introdução
	Em dias atuais, jogos multijogador são mais procurados por apresentarem fácil rejogabilidade e diversão entre amigos. Para isso, a Unreal Engine 4 entrega um meio simples e fácil de programar, entregando a possibilidade de entregar a versão de multijogador para testes bem antes do próprio jogo em si estar pronto.
Cliente
O cliente nada mais é o jogo na visão de um dos jogadores, cada jogador possui um cliente que fica conectado ao servidor principal, chamado servidor dedicado, que por sua vez deve armazenar as informações de todos os clientes e reproduzi-los para os demais, gerando assim a plataforma multijogador.

Sistema de replicação
O sistema de replicação é uma programação aplicada ao servidor que se repete a todos os clientes, por exemplo, se houver a opção de correr aplicada ao servidor, todos os atores do cliente terão essa possibilidade. Caso contrário, apenas um ator terá a programação de correr individualmente.

Replicated e Repnotify
	Ambos os sistemas de replicação servem para informar o servidor de algum evento, seja um item coletado ou um jogador andando. O Replicated envia a informação para o servidor e em seguida envia a informação ao cliente, enquanto o RepNotify tanto o servidor quanto o cliente recebem a informação simultaneamente

Criando sessões Online
Para criar uma sessão Online, é necessário criar a caixa Create Session com o número de jogadores limitados para a sala LAN, caso não seja LAN, a caixa deve estar em false, a caixa Find Session para poder buscar as partidas que pode entrar BluePrintSessionResult dará informações do nome do servidor, ping e número de jogadores. Com BluePrintSessionResult a caixa Join Session poderá ser usada para decidir o local e Destroy Session para encerrar as atividades do servidor.

Testando
	Para testar é simples, utilizando as caixas Event Network Error permitindo para receber o valor descrevendo o erro, respondendo apropriadamente e Event Travel error utilizado normalmente para casos de carregar terrenos que não deveriam ser carregados. Identificar os erros, anotá-los e corrigindo posteriormente.

Servidor dedicado
	Para um servidor dedicado, há as vantagens e desvantagens, O custo de manutenção é maior, entretanto a instabilidade e ping são melhores

Fontes
https://docs.unrealengine.com/en-US/ProgrammingAndScripting/Blueprints/UserGuide/OnlineNodes/index.html
https://docs.unrealengine.com/en-US/Resources/ContentExamples/Networking/1_4/index.html
https://www.youtube.com/watch?v=16BvKb-OPOg&ab_channel=BRY
https://www.youtube.com/watch?v=ujEWtxRSZ0w&t=83s&ab_channel=CesarSC
https://www.youtube.com/watch?v=GcZQ2o6LpDI&t=598s&ab_channel=RyanLaleyGames
https://www.youtube.com/watch?v=yBVz6hrajYQ&t=822s&ab_channel=Flopperam
https://www.youtube.com/watch?v=QGrRV-11sx4&t=616s&ab_channel=SmartPoly

Vídeo apresentação:
https://www.youtube.com/watch?v=e_dlMCcAn1U&ab_channel=Edrick
