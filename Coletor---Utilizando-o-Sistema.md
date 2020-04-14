## Conhecendo o Sistema
Nesta seção serão apresentadas as funções de utilização do sistema.
### Acesso ao Sistema
Ao abrir o sistema, a seguinte interface será exibida:

(colocar imagem)

Caso já esteja configurado o acesso ao Sistema MDM, o usuário poderá inserir suas credenciais de acesso e realizar login no coletor. Caso o acesso ainda não esteja configurado, consulte a seção “2.2.2 – Configurar acesso ao MDM”.

Os botões da interface contam com as seguintes funções:
* Botão “OK”: realiza a função de login no coletor.
* Botão “Cancelar”: Encerra a aplicação.
* Botão Menu (Ícone da engrenagem): Abre o menu de opções.
### Itens do menu de opções
1. Arquivos Auxiliares
Exibe o conteúdo de uma pasta pré-configurada, para acesso a arquivos que auxiliem o usuário durante a execução das rotas, como por exemplo manuais de operação e datasheet de equipamentos. Para configurar o diretório onde os arquivos são exibidos, consulte a seção “2.2.3 – Configurações”.

(colocar imagem)

2. Acesso MDM
Esta opção configura os dados de acesso ao sistema MDM, através dos quais os sistemas se comunicam.
Os seguintes campos estão disponíveis:
* “Acessar o MDM via”: Define o método de comunicação entre coletor e Sistema MDM. Webservice é a opção padrão e única disponível no momento.
* “Host”: Define o endereço ip ou nome do servidor que possui a instância do barramento de comunicação.
(colocar imagem)
* “Nome MDM”: Define o nome da instância do barramento de comunicação.
Os seguintes botões estão disponíveis:
* “Testar”: Testa e valida as configurações informadas nos campos acima.
* “OK”: Encerra a tela atual, salvando as configurações inseridas.
* “Cancelar”: Encerra a tela atual, descartando as configurações inseridas.

(colocar imagem)

3. Configurações
Esta opção fornece configurações adicionais para o coletor, como o tamanho da fonte que será utilizada na aplicação e a pasta de arquivos auxiliares, destacada no item “2.2.1 – Arquivos Auxiliares”.
4. Exibir teclado
Esta opção mostra o teclado de acordo com a vontade do usuário, em ocasiões onde o teclado pode não aparecer automaticamente.
5. Personalização Ponto/Vírgula
Os valores com casas decimais estão padronizados para serem preenchidos com “vírgula”, como opção ao usuário que preferir a utilização de “ponto”, sugere-se a mudança do idioma nas configurações do dispositivo utilizado para o inglês, nesse formato o aplicativo de coleta se manterá em português e permitirá a utilização do ponto no lugar da vírgula.
6. Sobre
Exibe a versão de compilação do coletor.

(colocar imagem)

7. Sair
Encerra a aplicação.
### Tela de boas vindas
Após realizar o login no sistema, será exibida uma tela de boas vindas, contendo as seguintes opções:
* “Nova Coleta de dados”:  Ao clicar sobre esta opção, um submenu será exibido, com as seguintes opções:
    * “Obter nova lista de rotas”: O coletor tentará comunicar-se com o servidor MDM para obter uma lista de rotas disponíveis para iniciar do zero. Rotas que já tenham sido iniciadas ou estejam em execução por outro usuário aparecerão como indisponíveis.
    * “As rotas já estão neste dispositivo”: Neste modo o coletor não necessitará comunicar-se com o servidor MDM, tentando assim encontrar uma lista de rotas que já tenha sido previamente transferida, também para iniciar do zero. Rotas que já tenham sido iniciadas neste dispositivo aparecerão como indisponíveis.
* “Continuar coleta de dados”: Ao clicar sobre esta opção, um submenu será exibido, com as seguintes opções:
    * “Obter nova lista de rotas”: O coletor tentará comunicar-se com o servidor MDM para obter uma lista de rotas disponíveis para continuação, ou seja, que já tenham sido iniciadas por outro usuário e descarregadas com leitura parcial dos dados. Rotas que ainda não tenham sido iniciadas ou estejam em execução por outro usuário aparecerão como indisponíveis.
    * “As rotas já estão neste dispositivo”:  Neste modo o coletor não necessitará comunicar-se com o servidor MDM, tentando assim encontrar uma lista de rotas que já tenha sido previamente transferida, e que já tenha sido iniciada. Rotas que que ainda não tenham sido iniciadas neste dispositivo aparecerão como indisponíveis.
* “Formulário”: Este modo permite que uma rota seja executada para preenchimento de dados que já tenham sido coletados em papel, porém, no momento da coleta, o coletor encontrava-se indisponível. No momento da descarga de dados, o coletor solicitará ao usuário informar data e hora para gravação do registro.
* “Enviar dados coletados”: Envia os dados coletados no dispositivo para gravação de um registro no servidor.
* “Devolver Rota”: Devolve uma rota que tenha sido obtida por engano pelo usuário, liberando assim para execução pelos demais usuários.

(colocar imagem)

### Obtendo uma lista de rotas disponíveis
Caso a opção do menu selecionado seja “Obter nova lista de rotas”, o coletor tentará estabelecer comunicação com o servidor MDM para obter uma lista de rotas disponíveis. Caso a comunicação seja bem sucedida, uma lista de rotas será exibida. O usuário poderá então selecionar quantas rotas desejar para transferência. As rotas serão, então, armazenadas no dispositivo.

(colocar imagem)

Após selecionar a(s) rota(s) desejada(s), clique na seta para avançar.

1. Condições para a disponibilidade da rota
As rotas somente ficarão disponíveis se:
* O turno do usuário logado seja o mesmo turno associado à rota;
### Iniciar rota
Após obtenção da rota do servidor, é hora de selecionar a rota para iniciar a coleta de dados. Selecione apenas uma rota e clique na seta de avanço para iniciar sua execução.
O botão da lixeira tem a função de apagar os dados da rota, útil para quando se deseja descartar dados coletados e reiniciar uma coleta.

(incluir imagem)

