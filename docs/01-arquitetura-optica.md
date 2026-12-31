
# Arquitetura Óptica e Fluxo de Captura de Imagem

As pesquisas e os estudos relacionados à arquitetura óptica, ao sistema de iluminação e ao fluxo de captura são de responsabilidade da **Equipe de Validação**, formada por:

- **Pérla Bezerra**
- **Rebeca Fernanda**

A equipe é responsável por estudar as soluções utilizadas como referência no projeto original OIO, investigar possibilidades de melhoria, acompanhar os testes realizados pelas demais equipes e analisar os resultados relacionados ao funcionamento óptico e à qualidade das imagens.

As atividades incluem a investigação do uso do infravermelho, do ajuste de foco, do controle da iluminação, da redução de reflexos, da latência e da qualidade das fotografias da retina.

> **Observação:** As propostas de arquitetura óptica e de fluxo de iluminação e captura apresentadas neste documento ainda estão em fase de estudo e pesquisa. Sua implementação depende da análise de viabilidade técnica e dos testes realizados em conjunto com as demais equipes do projeto Retina em Foco.

## 1. Visão Geral

A arquitetura óptica é uma parte fundamental do retinógrafo desenvolvido no projeto Retina em Foco, pois envolve a organização da câmera, da lente, dos espelhos e do sistema de iluminação responsáveis por permitir a visualização e a captura da retina.

O funcionamento adequado desse conjunto depende do alinhamento dos componentes, do controle da iluminação, da distância de trabalho e do ajuste de foco. Esses fatores influenciam diretamente a nitidez, o contraste e a qualidade das imagens obtidas.

Além da arquitetura óptica, também é necessário definir um fluxo de captura que organize as etapas de inicialização, posicionamento do equipamento, visualização da retina, ajuste de foco e obtenção da fotografia.

Dessa forma, os estudos estão organizados em dois eixos principais:

- **Arquitetura óptica e iluminação:** investigação das soluções para melhorar a visualização da retina, controlar a entrada de luz e reduzir reflexos.
- **Fluxo de captura de imagem:** estudo da sequência de funcionamento da câmera e dos sistemas de iluminação durante o posicionamento e a obtenção da fotografia.

Os dois eixos estão relacionados, pois a qualidade da imagem depende tanto da organização dos componentes ópticos quanto da maneira como a câmera e a iluminação são utilizadas durante a captura.

## 2. Referência no Projeto Original OIO

O projeto original OIO foi utilizado como referência para compreender a organização do sistema óptico e as estratégias empregadas na captura de imagens da retina.

A estrutura utiliza um conjunto de componentes ópticos, incluindo uma lente de 20 dioptrias e dois espelhos, para direcionar a imagem até a câmera.

Um dos aspectos importantes observados é a utilização de dois tipos de iluminação em momentos diferentes:

- **Infravermelho (IR):** utilizado para permitir a visualização da retina em ambiente escuro e auxiliar o posicionamento e o ajuste de foco.
- **Luz branca:** utilizada no momento da captura para obter uma fotografia colorida da retina.

No funcionamento descrito para o OIO, a iluminação infravermelha auxilia o operador durante o posicionamento do equipamento. Depois do ajuste, a luz branca é acionada para realizar a captura da imagem.

Também foram identificadas dificuldades relacionadas a reflexos, sombras, distribuição desigual da iluminação e limitações na visualização de detalhes da retina. Esses problemas motivaram estudos de diferentes configurações de iluminação e do uso de filtros polarizadores.

As soluções identificadas no projeto original servem como referência para os estudos do Retina em Foco. Entretanto, não significa que todos os componentes e recursos utilizados no OIO façam parte da configuração atual do equipamento desenvolvido no projeto.

## 3. Estudo da Arquitetura Óptica

A arquitetura óptica envolve a organização e o posicionamento dos componentes responsáveis pela formação da imagem. O objetivo é permitir que a câmera visualize a retina com o mínimo possível de interferências causadas por reflexos, iluminação inadequada ou desalinhamento.

Entre os principais pontos estudados estão:

- Posicionamento da câmera e da lente.
- Alinhamento dos componentes ópticos.
- Distribuição da iluminação ao redor do eixo da câmera.
- Controle da entrada de luz externa.
- Redução dos reflexos gerados pela córnea e por outros elementos ópticos.
- Compatibilidade entre os componentes de iluminação e os filtros utilizados.

### 3.1. Capuz óptico e iluminação Off-Axis

Uma das soluções estudadas é a utilização de um **capuz óptico**, também conhecido como para-sol, em conjunto com a iluminação *Off-Axis*.

O capuz óptico tem a função de limitar a entrada de luz externa e reduzir a interferência de luz parasita no interior do equipamento. Essa estrutura também pode ajudar a controlar o vazamento de luz produzido pelo próprio sistema de iluminação.

A iluminação *Off-Axis* consiste em posicionar as fontes de luz fora do eixo principal da câmera. Em vez de iluminar diretamente pelo mesmo eixo utilizado para capturar a imagem, os LEDs são posicionados em ângulos diferentes.

Essa disposição busca reduzir os reflexos especulares produzidos pela córnea. Quando a luz retorna diretamente para a câmera, pode aparecer na imagem como um ponto branco intenso, dificultando a visualização de estruturas importantes, como os vasos sanguíneos e o disco óptico.

Ao modificar o ângulo de incidência da iluminação, procura-se evitar que esses reflexos retornem diretamente para a câmera.

Na configuração estudada como referência, os LEDs apresentam uma separação vertical aproximada de 33,2 mm entre seus centros, ficando cerca de 16,6 mm acima e abaixo do eixo óptico. Essas medidas devem ser consideradas como referência de estudo, e não como dimensões definitivas do protótipo do Retina em Foco.

A combinação entre capuz óptico e iluminação fora do eixo pode contribuir para:

- Reduzir a entrada de iluminação externa.
- Diminuir reflexos indesejados na imagem.
- Melhorar o controle da iluminação interna.
- Evitar que a luz dos LEDs interfira diretamente na câmera.
- Favorecer uma distribuição mais adequada da iluminação sobre a retina.

A viabilidade dessa configuração depende dos testes realizados com a estrutura mecânica e os componentes ópticos do equipamento.

### 3.2. Filtros polarizadores

Outra alternativa investigada é a utilização de filtros polarizadores para reduzir os reflexos presentes nas imagens.

A polarização permite controlar a orientação das ondas de luz. No sistema de captura, uma das possibilidades estudadas é a utilização de dois filtros com orientações cruzadas:

- Um filtro posicionado na iluminação.
- Outro filtro posicionado na frente da câmera.

Essa configuração é conhecida como polarização cruzada. Seu objetivo é reduzir a intensidade da luz refletida que retorna à câmera, preservando a luz que permite visualizar as estruturas da retina.

Também foram consideradas alternativas como películas polarizadoras lineares e filtros polarizadores circulares (CPL).

Apesar da possibilidade de reduzir reflexos, o uso desses componentes apresenta algumas limitações:

- Os filtros podem diminuir a quantidade de luz que chega à câmera.
- A redução da luminosidade pode exigir ajustes na exposição.
- A polarização cruzada depende do alinhamento correto dos filtros.
- Um filtro adequado para luz visível pode não apresentar o mesmo comportamento no infravermelho.

Por esse motivo, a compatibilidade espectral precisa ser verificada antes de definir qualquer filtro para o equipamento.

**Situação atual:** os filtros polarizadores permanecem como alternativas em estudo. Até o momento, não foram definidos como componentes da arquitetura óptica do projeto Retina em Foco.

### 3.3. Iluminação infravermelha

O infravermelho é importante para permitir a visualização da retina durante o posicionamento do equipamento, principalmente em ambientes com pouca iluminação.

Como a iluminação infravermelha não é percebida da mesma forma que a luz visível, ela pode auxiliar na visualização sem depender de uma iluminação branca contínua.

Nos estudos realizados, foram identificadas duas aplicações distintas relacionadas ao infravermelho:

**Visualização da retina**

A iluminação IR associada à câmera permite visualizar a retina em ambiente escuro e auxilia o operador durante o posicionamento e o ajuste manual de foco.

**Medição de distância**

Também foi planejado um sistema com emissores e receptores infravermelhos para medir a distância entre o equipamento e o olho. Essa informação poderá auxiliar no processo de posicionamento e na investigação de mecanismos de foco automático.

É importante diferenciar as duas funções: medir a distância não significa garantir que a retina esteja automaticamente em foco. Essa relação ainda precisa ser avaliada por meio de testes.

Outro ponto importante é a compatibilidade da câmera com o infravermelho. A câmera OV5647 NoIR de 5 MP foi considerada nos estudos por não possuir o filtro IR-cut habitual das versões convencionais, permitindo maior sensibilidade ao infravermelho.

Ainda assim, é necessário verificar a versão exata da câmera utilizada, sua conexão, o suporte pelo software e o comportamento da imagem com a iluminação IR.

## 4. Fluxo de Captura de Imagem

O fluxo de captura define a sequência de funcionamento do equipamento desde a inicialização até a obtenção da fotografia da retina.

A proposta estudada utiliza o infravermelho para auxiliar o posicionamento e o ajuste de foco, enquanto a luz branca é acionada no momento da captura da imagem colorida.

Essa separação busca evitar que a iluminação branca seja utilizada continuamente durante o posicionamento, além de organizar o funcionamento da câmera e dos LEDs.

### 4.1. Sequência proposta

O fluxo de funcionamento estudado está organizado nas seguintes etapas:

**1. Inicialização do equipamento**

O sistema é iniciado, a câmera é ativada e os componentes necessários para a visualização são preparados.

**2. Ativação da iluminação infravermelha**

A iluminação IR é acionada para permitir a visualização da retina em ambiente escuro.

**3. Posicionamento do equipamento**

O operador posiciona o retinógrafo em relação ao olho, procurando centralizar a região de interesse e obter um enquadramento adequado.

**4. Ajuste de foco**

Com a imagem sendo visualizada pela câmera, o operador realiza o ajuste de foco, buscando obter uma visualização nítida da retina.

O ajuste pode envolver a movimentação da lente e a avaliação da imagem apresentada na interface.

**5. Verificação do enquadramento**

Antes da captura, é necessário verificar se a retina está centralizada, se o foco está adequado e se não existem interferências importantes causadas por reflexos ou iluminação irregular.

**6. Acionamento da luz branca**

Após o posicionamento e o ajuste de foco, a iluminação branca é acionada para permitir a obtenção da fotografia colorida.

O acionamento precisa estar sincronizado com a câmera e com o processo de exposição da imagem.

**7. Captura da fotografia**

A câmera realiza a captura da imagem da retina com a iluminação branca.

**8. Retorno à visualização infravermelha**

Após a captura, poderá ser avaliado o retorno à iluminação infravermelha, permitindo que o operador realize um novo posicionamento ou ajuste antes de outra fotografia.

Essa última etapa depende da possibilidade de controlar separadamente os sistemas de iluminação.

### 4.2. Representação resumida do fluxo

```text
INICIALIZAÇÃO DO EQUIPAMENTO
              |
              v
       ATIVAÇÃO DA CÂMERA
              |
              v
      ATIVAÇÃO DO IR
              |
              v
   VISUALIZAÇÃO DA RETINA
              |
              v
  POSICIONAMENTO DO EQUIPAMENTO
              |
              v
        AJUSTE DE FOCO
              |
              v
  VERIFICAÇÃO DO ENQUADRAMENTO
              |
              v
     ACIONAMENTO DA LUZ BRANCA
              |
              v
       CAPTURA DA IMAGEM
              |
              v
    RETORNO À VISUALIZAÇÃO IR
              |
              v
      NOVO POSICIONAMENTO
       (SE NECESSÁRIO)
```

### 4.3. Pontos técnicos necessários para o fluxo

Para que essa sequência seja implementada, alguns aspectos precisam ser avaliados:

- Possibilidade de controlar a iluminação infravermelha e a luz branca de forma independente.
- Sincronização entre o acionamento dos LEDs e a exposição da câmera.
- Tempo necessário para alternar entre as duas iluminações.
- Possibilidade de visualizar a imagem infravermelha em tempo real.
- Comportamento da câmera durante a mudança entre infravermelho e luz branca.
- Controle da exposição para evitar imagens muito claras ou muito escuras.
- Avaliação da segurança da exposição luminosa ocular.

A sequência descrita é uma proposta de funcionamento baseada nos estudos do projeto original OIO. Sua implementação no Retina em Foco precisa ser confirmada pela equipe responsável pelo hardware e pela interface.

## 5. Ajuste de Foco

O ajuste de foco é uma etapa essencial para obter imagens nítidas da retina. Ele permite adequar a visualização do equipamento à distância e às características ópticas de cada olho.

Nos estudos do projeto original OIO, foram identificadas dificuldades relacionadas às diferenças de refração entre os olhos. Também foi observado que movimentar apenas a lente poderia alterar o campo de visão, dificultando a manutenção de um enquadramento adequado.

Como alternativa, o projeto original investigou mecanismos de movimentação do conjunto óptico, buscando facilitar o ajuste sem comprometer o enquadramento da imagem.

No projeto Retina em Foco, o ajuste de foco também é um ponto que precisa ser avaliado. Entre as possibilidades estudadas estão o ajuste manual e a utilização de sensores infravermelhos para auxiliar na medição da distância entre o equipamento e o olho.

A medição de distância poderá fornecer informações úteis para o posicionamento do retinógrafo e para a investigação de mecanismos de auxílio ao foco. Entretanto, medir essa distância não garante, por si só, que a retina esteja em foco. É necessário verificar a nitidez da imagem obtida.

Outro ponto que merece investigação é a possível diferença de foco entre a iluminação infravermelha e a luz branca, devido ao comportamento óptico em diferentes comprimentos de onda.

Por isso, será importante avaliar se o ajuste realizado durante a visualização em infravermelho permanece adequado no momento da captura colorida.

A forma de ajuste utilizada no equipamento e a viabilidade de automatização ainda precisam ser confirmadas por meio de testes.

## 6. Qualidade da Imagem e Controle de Reflexos

A qualidade da imagem depende da combinação entre o alinhamento óptico, o foco, a iluminação e as configurações da câmera.

Durante a análise das imagens, alguns critérios devem ser observados:

- **Nitidez:** capacidade de visualizar os detalhes das estruturas da retina.
- **Contraste:** diferença adequada entre as estruturas e o fundo da imagem.
- **Iluminação:** distribuição uniforme da luz, sem regiões excessivamente claras ou escuras.
- **Reflexos:** presença de pontos de brilho que possam esconder informações importantes.
- **Centralização:** posicionamento adequado da região de interesse.
- **Campo de visão:** quantidade da região retiniana visualizada na imagem.
- **Coloração:** reprodução adequada das cores na fotografia.
- **Repetibilidade:** capacidade de obter imagens com qualidade semelhante em diferentes capturas.

O controle dos reflexos é especialmente importante porque pontos de luz intensa podem comprometer a visualização de vasos sanguíneos e outras estruturas.

Por isso, o uso do capuz óptico, da iluminação Off-Axis e a investigação dos filtros polarizadores estão relacionados diretamente à busca por imagens com melhor qualidade.

Também é importante avaliar se a iluminação infravermelha permite um posicionamento adequado e se a transição para a luz branca mantém o enquadramento e o foco.

## 7. Visualização, Interface e Latência

A visualização em tempo real permite que o operador acompanhe a imagem capturada pela câmera durante o posicionamento do equipamento.

No projeto original OIO, foram relatados atrasos de aproximadamente 2 a 3 segundos em uma configuração de transmissão. Esse valor pertence à referência estudada e não deve ser considerado uma medição da versão atual do equipamento do Retina em Foco.

No equipamento atual, foram informadas funcionalidades de visualização ao vivo, captura de fotografias, gravação de vídeos, configuração de parâmetros de imagem, armazenamento e acionamento do modelo de inteligência artificial.

Entretanto, ainda é necessário avaliar o comportamento do sistema durante o fluxo completo de captura, principalmente na alternância entre infravermelho e luz branca.

A latência deve ser analisada separadamente em diferentes etapas:

- Tempo de atualização da visualização ao vivo.
- Tempo de resposta ao acionamento da captura.
- Tempo de acionamento e alternância da iluminação.
- Tempo necessário para processamento e armazenamento da imagem.
- Tempo de execução do modelo de inteligência artificial.

Essa separação permite identificar em qual etapa podem ocorrer atrasos ou travamentos.

## 8. Pontos que Precisam ser Validados

Com base nos estudos realizados, os seguintes pontos precisam ser avaliados durante o desenvolvimento e os testes do equipamento:

| Área | O que precisa ser verificado |
|---|---|
| Capuz óptico | Se a estrutura reduz a entrada de luz externa e o vazamento de iluminação interna. |
| Iluminação Off-Axis | Se o posicionamento dos LEDs reduz os reflexos sem prejudicar a iluminação da retina. |
| Filtros polarizadores | Se a polarização cruzada reduz os reflexos e se a perda de luminosidade é aceitável. |
| Infravermelho | Se a câmera permite visualizar a retina adequadamente com a iluminação IR. |
| Medição de distância | Se os sensores conseguem fornecer informações úteis para o posicionamento e o ajuste de foco. |
| Ajuste de foco | Se o foco obtido durante a visualização IR permanece adequado na captura com luz branca. |
| Fluxo de captura | Se é possível alternar entre IR e luz branca de forma controlada e sincronizada com a câmera. |
| Qualidade da imagem | Se as fotografias apresentam nitidez, contraste, iluminação e enquadramento adequados. |
| Latência | Se existem atrasos relevantes na visualização, captura, iluminação e processamento. |

## 9. Considerações Finais

Os estudos sobre a arquitetura óptica e o fluxo de captura são complementares e fundamentais para o desenvolvimento do projeto Retina em Foco.

A arquitetura óptica busca organizar os componentes e controlar a iluminação para reduzir reflexos, evitar interferências externas e melhorar a formação da imagem. Nesse contexto, o capuz óptico, a iluminação Off-Axis e os filtros polarizadores foram investigados como possibilidades para melhorar a qualidade das fotografias.

O fluxo de captura, por sua vez, organiza a utilização desses recursos durante o funcionamento do equipamento. A proposta é utilizar o infravermelho para auxiliar a visualização, o posicionamento e o ajuste de foco, acionando a luz branca no momento de obter a fotografia colorida.

As duas frentes precisam ser avaliadas em conjunto, pois uma iluminação adequada não garante, sozinha, uma imagem de qualidade. É necessário considerar também o alinhamento dos componentes, o foco, a sincronização da câmera e a estabilidade do equipamento.

Dessa forma, os próximos testes deverão verificar a viabilidade das soluções estudadas, identificar possíveis limitações e orientar os ajustes necessários para melhorar a qualidade e a repetibilidade das imagens capturadas pelo Retina em Foco.
