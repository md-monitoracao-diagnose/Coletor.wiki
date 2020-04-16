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
