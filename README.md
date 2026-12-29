# Retina em Foco: Retinografia Portátil de Hardware Aberto com Inteligência Artificial de Borda para Triagem de Condições Oftálmicas

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow)

## Sobre o Projeto

O **Retina em Foco** é um projeto de pesquisa e desenvolvimento tecnológico voltado à criação de um **retinógrafo portátil de baixo custo e hardware aberto**, integrado a **inteligência artificial de borda** para apoiar a triagem de condições oftálmicas.

Equipamentos comerciais para exames de retina costumam ter alto custo e baixa portabilidade, o que dificulta a oferta de triagem em unidades de atenção básica e em campo. Este projeto busca propor uma alternativa acessível, replicável e capaz de realizar o processamento inicial localmente no próprio dispositivo.

## Objetivos

* Desenvolver um protótipo portátil com estrutura mecânica produzida em impressão 3D.
* Estruturar e validar o conjunto óptico e de iluminação para obtenção de imagens da retina com controle de reflexos.
* Integrar sistema embarcado, interface gráfica para o operador e modelos de inteligência artificial para apoio à triagem.
* Documentar todo o processo de forma aberta e modular para facilitar a reprodução e a evolução do protótipo.

## Documentação por Seção

A documentação detalhada está organizada em módulos independentes dentro da pasta `docs/`:

* **[01 — Arquitetura Óptica e Fluxo de Captura](docs/01-arquitetura-optica.md)**  
  Estudos sobre o fluxo de captura, iluminação e estratégias de controle de reflexos.
* **[02 — Lista de Componentes](docs/02-componentes.md)**  
  Peças, especificações e função de cada item *(em atualização — aguardando confirmação final do hardware em uso)*.
* **[03 — Mecânica e Caixa Óptica (3D)](docs/03-mecanica-3d.md)**  
  Evolução da estrutura impressa em 3D, alinhamento dos espelhos e vedação frontal contra vazamento de luz.
* **[04 — Hardware Embarcado, Interface e IA](docs/04-hardware-interface-e-ia.md)**  
  Configuração da placa embarcada, calibração de câmera, interface touch, ambiente de execução e testes com modelos de IA.
* **[05 — Acompanhamento Semanal](docs/05-acompanhamento.md)**  
  Histórico de evolução, impedimentos atuais e próximos passos.