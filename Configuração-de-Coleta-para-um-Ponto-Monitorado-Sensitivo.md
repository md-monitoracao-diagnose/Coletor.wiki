# Configuração de Coleta para um Ponto Monitorado Sensitivo

Nesta seção, serão apresentadas opções de configuração no MDM para ponto monitorado sensitivo.

## Configuração de Usuários Individuais

* Na janela inicial do mdm, clicar em “Arquivo>Acesso>Gerenciar Usuários” (se o seu usuário tiver permissão de administrador)

* Figura 43: Acesso>Gerenciar Usuários

* Na janela que se abre, clicar em "adicionar"

* Figura 44: Propriedades do Usuário

* Na aba "Cadastro", completar com as informações conforme o seu padrão.
* Na aba "Acesso", selecionar as plantas que o usuário terá acesso.
* Ao terminar, Clicar em “OK” duas vezes

* Figura 45: Aba Acesso 

## Configuração de Turnos

* Clicar no menu “Coleta Off-line”, selecionar "Gerenciar Turnos".
* Clicar em “Novo”.

* Figura 46: Gerenciar Sistemas

* Figura 47: Cadastro de Turnos

* Na janela que se abre, configurar os turnos conforme o seu padrão.
* Clicar em OK.

* Figura 48: Propriedades do Turno

## Configuração de Grupo de Usuários

* Clicar no menu “Coleta Off-line”, selecionar "Gerenciar grupo de usuários".
* Na janela que se abre, clicar em "Adicionar".

* Figura 49: Grupo de Usuários

* Fazer configuração de nome e descrição conforme o seu padrão.
* Clicar em adicionar.

* Figura 50: Adicionar Grupo de Usuários

* Selecionar os usuários que fazem parte do grupo.
* Clicar em “OK” três vezes.

* Figura 51: Seleção Usuários

## Configuração do Tipo de Sensor Sensitivo

* Clicar no menu “Configurar”, selecionar a opção "Novo>Tipo de Sensor".

* Figura 52: Configuração Tipo de Sensor

* Na janela que se abre, configurar “Nome” como “Sensorial”.
* Em “Tipo do Transdutor”, selecionar a opção “Sensitivo”.
* Em “Unidade”, selecionar a unidade apropriada para a grandeza relacionada com o ponto monitorado.
* Em “Taxa de Amostragem (Hz)” e “Número de Amostras”, completar com o valor 1 (um).
* Clicar em “OK”. O Tipo do ponto monitorado sensitivo foi criado, repetir esse procedimento para tantos quantos forem os tipos de pontos sensitivos diferentes.

* Figura 53: Propriedades do Tipo de Sensor

* No menu “Configurar”, na opção "Editar>Tipo de Sensor", estão todas as configurações possíveis do sensor.

* Figura 54: Edição de Propriedades

## Configuração do Ponto Monitorado Sensitivo

* Expandir a árvore de sistemas, componentes e subcomponentes pertencentes a planta.
* Clicar com o botão direito sobre o componente desejado e selecionar a opção “Editar”.

* Figura 55: Árvore de Sistemas

OBS: Existem outras formas de acessar/criar pontos monitorados além desta usada neste manual, sendo assim o método acima foi utilizado para efeito didático.

* Na janela que se abre, clicar na aba “Pontos Monitorados", depois clicar em “Adicionar”.

* Figura 56: Propriedades do Componente

* Em “Tipo de Sensor”, escolher o tipo “Sensorial”, criado durante a seção 3.4 deste manual.
* Preencher as demais opções conforme o seu sistema. Clicar em “OK”. O ponto monitorado foi criado.

* Figura 57: Propriedade do Ponto Monitorado

## Configuração de Sistemas

* Clicar no menu “Coleta Off-line”, selecionar "Gerenciar Sistemas".
* Na janela que se abre, preencher as informações conforme for apropriado ao seu sistema.
* Clicar em “Adicionar”.

* Figura 58: Propriedades do Sistema

OBS: O código de barras é usado no aplicativo de coleta, e também é necessário para a execução de uma rota.

* Em “Subsistemas e Componentes”, navegar até os pontos monitorados que fazem parte deste sistema.
* Selecionar os pontos desejados e clicar no botão “Incluir”.
* Clicar em “OK”. O sistema foi criado.

* Figura 59: Selecionar Pontos Monitorados

## Configuração de Rotas

* Clicar no menu “Coleta Off-line”, selecionar "Gerenciar Rotas".
* Na janela que se abre, preencher com as informações referentes ao seu sistema.
* Clicar em “Periodicidade”, definir conforme for a necessidade desta rota. Clicar em “OK”.
* Clicar em “Adicionar”. 

* Figura 60: Propriedades da Rota e Periodicidade da Rota

* Na janela que se abre, em “Sistema”, selecionar o sistema que faz parte desta rota (criado na Seção 3.6).
* Em “Ponto Monitorado”, selecionar o ponto desejado. Perceba que aparecerá o tipo de sensor.
* Em “Enunciado”, complete com a pergunta apropriada para aquele ponto monitorado e tipo de sensor.
* Caso a pergunta seja de “Sim ou Não”, clicar nesta opção.

* Figura 61: Propriedades do Sistema/ Pergunta do Tipo “Sim ou Não”

* Caso a pergunta tenha várias opções de resposta, adicione quantas respostas forem necessárias, clicando em “Adicionar nova resposta” configurando-as dentro das respostas esperadas ou não, com seus respectivos valores associados.

* Figura 62: Propriedades do Sistema/ Pergunta com “Três Opções de Resposta”

OBS: As Subrotas são ativadas quando configuradas nas opções de resposta. Elas se comportam como rotas normais, mas só são executadas dadas as condições de resposta, podendo serem ou não utilizadas. A opção de “Nota” permite abrir um chamado no próprio aplicativo de coleta, tendo diversas opções de configuração. Além disso, observar que não podem haver dois pontos monitorados iguais na mesma rota, esse conflito causa um erro no envio dos dados no “Coletor Offline”.