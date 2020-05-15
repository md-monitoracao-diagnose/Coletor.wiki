# **Execução da rota**

## **1. Código de barras**

Após a seleção da rota desejada, se dará o início da coleta de dados. Caso um código de barras esteja cadastrado no sistema correspondente, ele será solicitado ao inicio da execução de cada sistema. Este código deverá estar fixado no equipamento, atestando assim a presença do usuário no local.

![Barras](https://user-images.githubusercontent.com/63313018/82086834-7db59f80-96c5-11ea-83d7-5bc9530c359d.png)
* Figura 10: Leitura do código de barras

Os seguintes ícones estão disponíveis nesta tela:
* ![Desvio](https://user-images.githubusercontent.com/63313018/82086917-99b94100-96c5-11ea-9b03-b824b36c680a.png)Desvia a ordem de execução da coleta para um sistema escolhido. Para maiores detalhes, consulte a seção “2.6.5 – Alterar ordem da coleta”.
* ![Interromper](https://user-images.githubusercontent.com/63313018/82086964-a473d600-96c5-11ea-980f-9bd2fbe542b0.png) Interrompe a coleta. Para maiores detalhes, consulte a seção “2.6.6 - Interromper coleta”.

Botão “Validar”: Valida o código de barras inserido e libera a rota para início.
Caso um código de barras não esteja cadastrado no sistema atual, esta janela não será exibida.

## **2. Início da coleta**

Após o início da coleta, o usuário deverá responder as questões da rota. As questões podem ser do tipo: instrumentada, sensitiva ou dinâmica.

## **3. Tipo de coleta**

### 1. Dados instrumentados

Os dados instrumentados deverão ser preenchidos com um valor numérico onde, normalmente, existe o auxílio de um aparelho realizando a medição dos dados do ponto monitorado.
Caso o dado inserido esteja dentro da faixa de validação, o campo será colorido com a cor verde.
Caso o dado inserido esteja fora da faixa de validação, o campo será colorido com a cor vermelha.

![instrumentado_3](https://user-images.githubusercontent.com/63313018/82086963-a473d600-96c5-11ea-802c-2d974bdcd2d5.png)
* Figura 11: Valor instrumentado dentro da faixa de validação

![instrumentado_2](https://user-images.githubusercontent.com/63313018/82086962-a3db3f80-96c5-11ea-8e66-144398d8b786.png)
* Figura 12: Valor instrumentado fora da faixa de validação

### 2. Dados sensitivos

Os dados sensitivos são os dados que representam os sentidos humanos (olfato, visão, tato, audição) e deverão ser respondidos dentre as opções disponíveis.
Caso a resposta marcada seja a resposta esperada, o campo será colorido com a cor verde.
Caso a resposta marcada não seja a resposta esperada, o campo será colorido com a cor vermelha.

![sensitivo_3](https://user-images.githubusercontent.com/63313018/82086996-ab9ae400-96c5-11ea-8c88-53d6f91e08e2.png)
* Figura 13: Resposta sensitiva é a esperada

![sensitivo_2](https://user-images.githubusercontent.com/63313018/82086995-ab024d80-96c5-11ea-9074-ba4b9f47c0e4.png)
* Figura 14: Resposta sensitiva não é a esperada

### 3. Dados dinâmicos

Os dados dinâmicos são medidos com o auxílio de um coletor dinâmico USB. Primeiramente, deve-se selecionar um canal na caixa de seleção à direita.

![dinamico_1](https://user-images.githubusercontent.com/63313018/82086924-9aea6e00-96c5-11ea-92c5-b6132793456e.png)
* Figura 15: Coleta dinâmica

Após a seleção do canal, deve-se dar um duplo clique no botão coletar, e aguardar o término da aquisição.

![coletando_dados](https://user-images.githubusercontent.com/63313018/82086904-96be5080-96c5-11ea-8363-9e9a9cfb1ab8.png)
* Figura 16: Coletando dados

Após o término da coleta, os dados aquisitados serão plotados em seus campos correspondentes.
Caso o valor de RMS esteja dentro da faixa de validação, será colorido com a cor verde.
Caso o valor de RMS esteja fora da faixa de validação, será colorido com a cor vermelha.

![dinamico_2](https://user-images.githubusercontent.com/63313018/82086927-9b830480-96c5-11ea-8242-3a06e76c8390.png)
* Figura 17: Coleta dinâmica concluída

Ao término da coleta, é possível ainda aplicar um zoom nos gráficos para analisar os resultados com maior clareza, bastando dar um duplo clique em qualquer um dos gráficos.

![dinamico_3](https://user-images.githubusercontent.com/63313018/82086930-9c1b9b00-96c5-11ea-8e56-143d95c591bb.png)
* Figura 18: Zoom aplicado nos gráficos

### 4. Diagrama de coleta de dados dinâmicos

O diagrama a seguir ilustra o processo de coleta de dados de vibração.
*Figura 19: Coleta de dados dinâmicos

### 5. Diagrama de fluxo da rota

O diagrama a seguir ilustra os tipos de entrada de dados possíveis, descritos acima.
* Figura 20: Diagrama de fluxo da rota

4. Demais opções da coleta

![estado_icone](https://user-images.githubusercontent.com/63313018/82086950-a0e04f00-96c5-11ea-891c-a46342b2657c.png) Estado do equipamento: Permite selecionar a atual situação do equipamento, que pode ser Normal (padrão), Desligado (equipamento sem uso no momento) ou indisponível (equipamento avariado).

![Estado](https://user-images.githubusercontent.com/63313018/82086947-a047b880-96c5-11ea-8ab5-db37ebf19f2b.png)
* Figura 21: Estado do Equipamento

![Anexos_icone](https://user-images.githubusercontent.com/63313018/82086825-7bebdc00-96c5-11ea-9be9-cbc0f682e4d5.png) Anexos: Permite o usuário tirar uma foto, gravar áudio, inserir um comentário ou abrir uma nota técnica / solicitação de serviço.

![Anexos](https://user-images.githubusercontent.com/63313018/82086824-7b534580-96c5-11ea-910f-28a27a940499.png)
* Figura 22: Anexos

![WIN_20180626_19_15_37_Pro](https://user-images.githubusercontent.com/63313018/82086810-742c3780-96c5-11ea-9109-c874cf18e8d0.jpg)
* Figura 23: Imagem Capturada com o coletor

![Audio](https://user-images.githubusercontent.com/63313018/82086832-7d1d0900-96c5-11ea-936c-3ad0def76387.png)
* Figura 24: Gravação de áudio

![Comentário](https://user-images.githubusercontent.com/63313018/82086905-9756e700-96c5-11ea-978c-2c75344a3f5d.png)
* Figura 25: Inserir comentário

![SS](https://user-images.githubusercontent.com/63313018/82086805-72627400-96c5-11ea-86d1-bbc314622b08.png)
* Figura 26: Abertura de nota técnica / solicitação de serviço

![Info_icone](https://user-images.githubusercontent.com/63313018/82086954-a178e580-96c5-11ea-94ee-fbdbfc6233d7.png)Informações: Ao clicar neste ícone, serão exibidas informações relativas ao ponto monitorado.

![Detalhes](https://user-images.githubusercontent.com/63313018/82086919-9a51d780-96c5-11ea-9ffe-bea751659f18.png)
* Figura 27: Informações

## 5. Alterar ordem da coleta

Caso seja necessário, é oferecida ao usuário a possibilidade de alterar a ordem da coleta, em função de paradas por manutenções não programadas ou emergenciais. Esta função está disponível no formulário de leitura de código de barras, ou no menu principal.

![Barras_Alterar](https://user-images.githubusercontent.com/63313018/82086836-7db59f80-96c5-11ea-93a3-cdae28ceea29.png) ![Menu_Rota_Alterar](https://user-images.githubusercontent.com/63313018/82086976-a76ec680-96c5-11ea-98c7-2a9180d31170.png)
* Figura 28: Alterar ordem da coleta

Ao selecionar a opção de desvio, um novo formulário aparecerá para seleção do novo sistema a ser coletado. O usuário poderá então escolher qualquer sistema, incluindo um sistema já coletado, caso deseje coletar os dados novamente.

![Alterar](https://user-images.githubusercontent.com/63313018/82086821-7abaaf00-96c5-11ea-83d3-e97f06685926.png)
* Figura 29: Seleção do sistema para alteração

Após a seleção, uma confirmação será exibida. Caso confirmada, o novo sistema será iniciado.

![Alterar_Confirma](https://user-images.githubusercontent.com/63313018/82086822-7b534580-96c5-11ea-93e7-89d7ef185668.png)
* Figura 30: Confirmar Alteração

## 6. Interromper Coleta

O usuário também tem a possibilidade de interromper a coleta por motivos não esperados. A opção de interromper coleta também está disponível no formulário de leitura de código de barras e no menu principal.

![Barras_Interromper](https://user-images.githubusercontent.com/63313018/82086839-7e4e3600-96c5-11ea-8b5c-ca2ad16e9136.png)![Menu_Rota_Interromper](https://user-images.githubusercontent.com/63313018/82086977-a8075d00-96c5-11ea-8946-85000d698f34.png)
* Figura 31: Interromper coleta

Ao selecionar a opção, um novo formulário será exibido. O usuário deverá selecionar o motivo em uma lista pré-definida. Os motivos podem ser: Perturbação, Outros serviços e Fim de Turno. Também é possível inserir um comentário opcional.

![Justifique_Interromper](https://user-images.githubusercontent.com/63313018/82086966-a50c6c80-96c5-11ea-8f96-a8b5a934eb03.png)
* Figura 32: Justificar interrupção

Ao confirmar a interrupção, a aplicação retornará à sua tela inicial.

## 7. Sub-rotas

Caso estejam configuradas e determinados critérios sejam atendidos, serão executadas sub-rotas.

Os critérios para execução das sub-rotas são:

- Ponto Instrumentado: Valor informado fora da faixa de validação;
- Ponto sensitivo:  Resposta não esperada selecionada;
- Ponto dinâmico: Valor de RMS gerado fora da faixa de validação.

Caso o critério seja atendido, o sistema informará a necessidade da execução da sub-rota.

![Subrota](https://user-images.githubusercontent.com/63313018/82086807-72fb0a80-96c5-11ea-9124-3906d9672300.png)
* Figura 33: Confirmar Sub-rota

O usuário tem a opção de executar a sub-rota no momento da resposta. Mesmo que responda “não”, a execução da sub-rota é obrigatória, e sua não execução impedirá a conclusão da rota.

Caso a sub-rota ainda não tenha sido executada, um ícone vermelho aparecerá ao lado do ícone de informações

![Subrota_nao](https://user-images.githubusercontent.com/63313018/82086808-7393a100-96c5-11ea-9b00-073b89fdfd7c.png)
* Figura 34: Sub-rota não executada

Caso a sub-rota tenha sido executada corretamente, um ícone verde substituirá o ícone vermelho.

![Subrota_sim](https://user-images.githubusercontent.com/63313018/82086809-7393a100-96c5-11ea-8c59-7bd02e753aa0.png)
* Figura 35: Sub-rota executada