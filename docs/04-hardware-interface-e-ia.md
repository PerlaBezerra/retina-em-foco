# Hardware Embarcado, Interface e Inteligência Artificial

Esta seção documenta o desenvolvimento da parte eletrônica e computacional do protótipo do retinógrafo portátil (**Retina em Foco**), frente conduzida por **Douglas Tranquilino**.

Essa etapa envolve a configuração do Raspberry Pi, o funcionamento da câmera, o desenvolvimento da interface de utilização do equipamento e a integração de modelos de inteligência artificial para processamento de imagens.

---

## Objetivo da Frente

Desenvolver e configurar o sistema embarcado do protótipo para:

- **Funcionamento do equipamento:** configurar o Raspberry Pi para controlar os componentes e executar as funções necessárias.
- **Captura de imagens:** ajustar a câmera para obter imagens com enquadramento e iluminação adequados.
- **Interface de utilização:** desenvolver uma tela de controle simples, permitindo acessar as funções de fotografia, vídeo, visualização de arquivos e ajustes.
- **Inteligência artificial:** preparar o ambiente e integrar modelos capazes de processar imagens diretamente no Raspberry Pi.
- **Desempenho:** realizar testes para verificar a velocidade de processamento, o consumo de memória e a estabilidade do sistema.

---

## Evolução e Atividades

### Configuração do Raspberry Pi 4

- **Atividade desenvolvida:** manutenção e recuperação do Raspberry Pi 4, responsável por executar os programas e controlar as funções do equipamento.
- **Situação atual:** foram identificados problemas em algumas bibliotecas do sistema, que precisaram ser reinstaladas. Também foi realizada uma limpeza de arquivos temporários e a liberação de mais de 430 MB de memória CMA, utilizada em operações relacionadas a dispositivos como a câmera e o processamento gráfico.
- **Problemas identificados:** o cartão SD apresentou lentidão na gravação de arquivos e corrupção de dados, prejudicando o funcionamento de alguns programas. Também foram identificados avisos de alimentação elétrica insuficiente.
- **Status:** Em andamento.
- **Próximo passo:** verificar a integridade do sistema, avaliar a substituição do cartão SD por uma unidade mais rápida e revisar a fonte de alimentação e o cabo.

### Câmera e captura de imagens

- **Componente utilizado:** sensor de câmera OV5647.
- **Atividade desenvolvida:** ajustes na câmera para melhorar a qualidade das imagens capturadas.
- **Situação atual:** foram realizados ajustes no balanço de branco, na exposição e na redução de ruídos da imagem. Também foi corrigido um problema de recorte que prejudicava o enquadramento da captura.
- **Configurações realizadas:** fotografias com resolução de 1944 × 1944 pixels e vídeos com resolução de 640 × 640 pixels.
- **Status:** Ajustes realizados, com necessidade de continuidade dos testes.
- **Próximo passo:** continuar verificando a qualidade das imagens e o funcionamento da câmera junto aos demais componentes ópticos.

### Iluminação infravermelha

- **Atividade desenvolvida:** integração da iluminação infravermelha ao sistema embarcado.
- **Situação atual:** foi recebida uma peça de iluminação infravermelha para testes de conexão com o Raspberry Pi. Durante a verificação, foi identificado que ela não atende à necessidade de iluminação para o foco sem luz visível. Além disso, ainda são necessários cabos para realizar a conexão.
- **Status:** Pendente de solução.
- **Próximo passo:** verificar uma alternativa de iluminação adequada e providenciar os cabos necessários para realizar os testes de integração.

### Interface e controles do equipamento

- **Atividade desenvolvida:** desenvolvimento da interface gráfica para a tela touchscreen de 3,5 polegadas, permitindo controlar as funções do retinógrafo.
- **Situação atual:** foi desenvolvida uma interface com fundo preto, botões e ícones para facilitar a visualização e utilização do equipamento.
- **Funções implementadas:**
  - **FOTO:** acesso à função de captura de fotografias.
  - **VÍDEO:** acesso à gravação de vídeos.
  - **FICHEIROS:** visualização das imagens e vídeos armazenados.
  - **AJUSTES:** acesso aos controles da câmera.
  - Controles de exposição, zoom, brilho, contraste e nitidez.
  - Opções de tela cheia e rotação de 180° da imagem.
- **Status:** Interface desenvolvida, aguardando continuidade dos testes de integração com a tela.
- **Próximo passo:** verificar o funcionamento dos controles e a integração da interface com os demais componentes do equipamento.

### Gerenciamento de imagens e vídeos

- **Atividade desenvolvida:** criação de uma área para organizar e visualizar os arquivos capturados pelo equipamento.
- **Situação atual:** foram implementadas funções para visualizar fotografias e vídeos, exibir miniaturas, retornar à tela anterior, analisar imagens, apagar arquivos e reproduzir vídeos.
- **Status:** Funcionalidades implementadas.
- **Próximo passo:** continuar verificando o funcionamento durante os testes do equipamento.

### Integração da Inteligência Artificial

- **Atividade desenvolvida:** preparação do Raspberry Pi para executar modelos de inteligência artificial e processar imagens.
- **Situação atual:** foi configurado um ambiente de 64 bits utilizando Docker, com instalação das ferramentas necessárias para executar modelos de inteligência artificial.
- **Modelo integrado:** MobileNetV2 INT8, utilizando a tecnologia TFLite.
- **Funcionamento:** ao selecionar uma imagem e pressionar o botão **ANALISAR**, o sistema executa o modelo e apresenta as três principais classificações previstas.
- **Observação:** o modelo utilizado nesse teste realiza classificação geral de imagens. Essa implementação ainda não representa um sistema de diagnóstico de doenças oculares.
- **Status:** Modelo integrado e testes iniciais realizados.
- **Próximo passo:** realizar testes comparativos com modelos YOLO INT8, utilizando diferentes resoluções e configurações de processamento para avaliar o desempenho no Raspberry Pi.

### Testes de desempenho

- **Atividade desenvolvida:** realização de testes para avaliar o funcionamento do modelo de inteligência artificial diretamente no Raspberry Pi 4, utilizando quatro threads (linhas de execução).
- **Resultados obtidos:**

| Medição | Resultado |
|---|---:|
| Latência média | 151,1 ms |
| Velocidade | 6,6 FPS |
| Carregamento do modelo | 73 ms |
| Memória RAM utilizada | 55,4 MB |
| Temperatura da CPU | 58,4 °C |

- **Status:** Testes iniciais realizados.
- **Próximo passo:** comparar o desempenho dos modelos YOLOv8n, YOLO11n e YOLO26n nas resoluções 416 e 640, utilizando 1, 2 e 4 threads.

---

## Resumo do Status Atual

| Item / Atividade | Status | Próximo passo |
|---|---|---|
| Raspberry Pi 4 | Em andamento | Verificar o sistema e melhorar o armazenamento e a alimentação elétrica. |
| Câmera OV5647 | Ajustes realizados | Continuar os testes de captura e qualidade das imagens. |
| Iluminação infravermelha | Pendente de solução | Verificar uma alternativa de iluminação e providenciar os cabos necessários. |
| Interface touchscreen | Desenvolvida | Continuar os testes de funcionamento e integração com a tela. |
| Gerenciador de arquivos | Implementado | Verificar o funcionamento durante os testes. |
| Inteligência artificial | Modelo integrado | Realizar testes comparativos com modelos YOLO INT8. |
| Desempenho do sistema | Testes iniciais realizados | Comparar os resultados com diferentes quantidades de threads. |

---

## Próximas Etapas

- Executar testes comparativos dos modelos YOLOv8n, YOLO11n e YOLO26n, nas resoluções 416 e 640.
- Comparar o desempenho utilizando 1, 2 e 4 threads.
- Aplicar os ajustes necessários para corrigir os problemas de memória identificados.
- Verificar a integridade do sistema de arquivos.
- Avaliar a substituição do cartão SD por um modelo A2 ou SSD.
- Revisar a alimentação elétrica do Raspberry Pi.
- Migrar definitivamente para o Raspberry Pi OS de 64 bits.
- Verificar a integração da iluminação infravermelha ao sistema.
- Continuar os testes da interface touchscreen e da captura de imagens.