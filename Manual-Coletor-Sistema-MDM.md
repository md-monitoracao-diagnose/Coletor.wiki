# Manual de utilização do Coletor de dados
## Introdução
### Sobre este manual
Este manual de utilização tem como objetivo fornecer as instruções básicas para utilização do software desenvolvido pela M&D Monitoração e Diagnose LTDA.
### Sobre o software
O coletor de dados é um sistema inteligente para otimização de rotas de inspeção de operação e manutenção de usinas de geração e energia elétrica.
1. Objetivos do sistema
Os principais objetivos do sistema de coleta off-line são:
* Determinar a degradação de componentes do gerador com o emprego de inspeções de dados estáticos (leituras instrumentadas e sensoriais) e dinâmicos (leitura de dados de sinais no tempo);
* Os registros obtidos pela coleta na Rota serão utilizados para avaliar a degradação de componentes conforme modos de falha específicos;
* Abertura automática (diagnóstico automático) e manual (inspeção off-line) de Notas Técnicas no Sistema Oracle EAM;
* Com o auxílio das técnicas de análise de confiabilidade é possível predizer a probabilidade de haver falha em uma próxima campanha operacional;
* A análise subsidia a aplicação da técnica de manutenção preditiva, ou seja, a intervenção de manutenção é executada apenas quando o nível de degradação apresentar uma evolução temporal que indique a proximidade da falha;
* Com esta análise pode-se estender a vida operacional dos componentes além dos dois anos previstos para a execução da manutenção preventiva dos geradores.
2. Integração entre tipos de dados
O sistema MDM, que é um componente fundamental da coleta de dados, permite a integração entre tipos de dados estáticos e dinâmicos, provenientes de diferentes fontes, como do sistema de Supervisão, Compact RIOs e software de coleta off-line. O diagrama abaixo ilustra este cenário.