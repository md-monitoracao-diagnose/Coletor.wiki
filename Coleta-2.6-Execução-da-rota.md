# **Execução da rota**

## **1. Código de barras**

Após a seleção da rota desejada, se dará o início da coleta de dados. Caso um código de barras esteja cadastrado no sistema correspondente, ele será solicitado ao inicio da execução de cada sistema. Este código deverá estar fixado no equipamento, atestando assim a presença do usuário no local.

(imagem) Figura 10: Leitura do código de barras

Os seguintes ícones estão disponíveis nesta tela:
* (imagem)
Desvia a ordem de execução da coleta para um sistema escolhido. Para maiores detalhes, consulte a seção “2.6.5 – Alterar ordem da coleta”.
* (imagem)
Botão “Validar”: Valida o código de barras inserido e libera a rota para início.
Caso um código de barras não esteja cadastrado no sistema atual, esta janela não será exibida.

## **2. Início da coleta**

Após o início da coleta, o usuário deverá responder as questões da rota. As questões podem ser do tipo: instrumentada, sensitiva ou dinâmica.

## **3. Tipo de coleta**

### 1. Dados instrumentados

Os dados instrumentados deverão ser preenchidos com um valor numérico onde, normalmente, existe o auxílio de um aparelho realizando a medição dos dados do ponto monitorado.
Caso o dado inserido esteja dentro da faixa de validação, o campo será colorido com a cor verde.
Caso o dado inserido esteja fora da faixa de validação, o campo será colorido com a cor vermelha.

* Figura 11: Valor instrumentado dentro da faixa de validação

* Figura 12: Valor instrumentado fora da faixa de validação

### 2. Dados sensitivos

Os dados sensitivos são os dados que representam os sentidos humanos (olfato, visão, tato, audição) e deverão ser respondidos dentre as opções disponíveis.
Caso a resposta marcada seja a resposta esperada, o campo será colorido com a cor verde.
Caso a resposta marcada não seja a resposta esperada, o campo será colorido com a cor vermelha.

* Figura 13: Resposta sensitiva é a esperada

* Figura 14: Resposta sensitiva não é a esperada

### 3. Dados dinâmicos

Os dados dinâmicos são medidos com o auxílio de um coletor dinâmico USB. Primeiramente, deve-se selecionar um canal na caixa de seleção à direita.

* Figura 15: Coleta dinâmica

Após a seleção do canal, deve-se dar um duplo clique no botão coletar, e aguardar o término da aquisição.

* Figura 16: Coletando dados

Após o término da coleta, os dados aquisitados serão plotados em seus campos correspondentes.
Caso o valor de RMS esteja dentro da faixa de validação, será colorido com a cor verde.
Caso o valor de RMS esteja fora da faixa de validação, será colorido com a cor vermelha.

* Figura 17: Coleta dinâmica concluída

Ao término da coleta, é possível ainda aplicar um zoom nos gráficos para analisar os resultados com maior clareza, bastando dar um duplo clique em qualquer um dos gráficos.

* Figura 18: Zoom aplicado nos gráficos

### 4. Diagrama de coleta de dados dinâmicos

O diagrama a seguir ilustra o processo de coleta de dados de vibração.
*Figura 19: Coleta de dados dinâmicos

### 5. Diagrama de fluxo da rota

O diagrama a seguir ilustra os tipos de entrada de dados possíveis, descritos acima.
* Figura 20: Diagrama de fluxo da rota

4. Demais opções da coleta

(imagem) Estado do equipamento: Permite selecionar a atual situação do equipamento, que pode ser Normal (padrão), Desligado (equipamento sem uso no momento) ou indisponível (equipamento avariado).

* Figura 21: Estado do Equipamento

(imagem) Anexos: Permite o usuário tirar uma foto, gravar áudio, inserir um comentário ou abrir uma nota técnica / solicitação de serviço.

* Figura 22: Anexos

![alt text](https://drive.google.com/drive/folders/1drm5sAwnGjaqgNJE_Lw89TzNFhLEe2_d "Figura")
* Figura 23: Imagem Capturada com o coletor

* Figura 24: Gravação de áudio

* Figura 25: Inserir comentário

* Figura 26: Abertura de nota técnica / solicitação de serviço

(imagem) Informações: Ao clicar neste ícone, serão exibidas informações relativas ao ponto monitorado.

* Figura 27: Informações

## 5. Alterar ordem da coleta

Caso seja necessário, é oferecida ao usuário a possibilidade de alterar a ordem da coleta, em função de paradas por manutenções não programadas ou emergenciais. Esta função está disponível no formulário de leitura de código de barras, ou no menu principal.

* Figura 28: Alterar ordem da coleta

Ao selecionar a opção de desvio, um novo formulário aparecerá para seleção do novo sistema a ser coletado. O usuário poderá então escolher qualquer sistema, incluindo um sistema já coletado, caso deseje coletar os dados novamente.

* Figura 29: Seleção do sistema para alteração

Após a seleção, uma confirmação será exibida. Caso confirmada, o novo sistema será iniciado.

* Figura 30: Confirmar Alteração

## 6. Interromper Coleta

O usuário também tem a possibilidade de interromper a coleta por motivos não esperados. A opção de interromper coleta também está disponível no formulário de leitura de código de barras e no menu principal.

* Figura 31: Interromper coleta

Ao selecionar a opção, um novo formulário será exibido. O usuário deverá selecionar o motivo em uma lista pré-definida. Os motivos podem ser: Perturbação, Outros serviços e Fim de Turno. Também é possível inserir um comentário opcional.

* Figura 32: Justificar interrupção

Ao confirmar a interrupção, a aplicação retornará à sua tela inicial.

## 7. Sub-rotas

Caso estejam configuradas e determinados critérios sejam atendidos, serão executadas sub-rotas.

Os critérios para execução das sub-rotas são:

- Ponto Instrumentado: Valor informado fora da faixa de validação;
- Ponto sensitivo:  Resposta não esperada selecionada;
- Ponto dinâmico: Valor de RMS gerado fora da faixa de validação.

Caso o critério seja atendido, o sistema informará a necessidade da execução da sub-rota.

* Figura 33: Confirmar Sub-rota

O usuário tem a opção de executar a sub-rota no momento da resposta. Mesmo que responda “não”, a execução da sub-rota é obrigatória, e sua não execução impedirá a conclusão da rota.

Caso a sub-rota ainda não tenha sido executada, um ícone vermelho aparecerá ao lado do ícone de informações

* Figura 34: Sub-rota não executada

Caso a sub-rota tenha sido executada corretamente, um ícone verde substituirá o ícone vermelho.

* Figura 35: Sub-rota executada