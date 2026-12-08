# Introdução à Abordagem Co-Design: Sonoff Basic R2

**SEL0337 – Projetos em Sistemas Embarcados · EESC/USP**
**Projeto Final – Parte 2 (opcional)**

**Produto analisado:** interruptor inteligente Wi-Fi **Sonoff Basic R2**, o mesmo caracterizado na Parte 1 (repositório próprio, ref. [11])

| Integrante | Nº USP |
|---|---|
| Antonio Rosa Galindo | 15440868 |
| Gustavo Breda Coelho | 14746742 |

---

## Sumário

1. [Objetivo e escolha do produto](#1-objetivo-e-escolha-do-produto)
2. [Requisitos do produto](#2-requisitos-do-produto)
3. [As três abordagens aplicadas ao Sonoff](#3-as-três-abordagens-aplicadas-ao-sonoff)
4. [Análise da fase de Desenvolvimento](#4-análise-da-fase-de-desenvolvimento)
5. [Conclusão: abordagem mais viável](#5-conclusão-abordagem-mais-viável-na-fase-de-desenvolvimento)
6. [Solução efetivamente adotada pelo fabricante](#6-solução-efetivamente-adotada-pelo-fabricante)
7. [Análise opcional: Produção e Pós-venda](#7-análise-opcional-produção-e-pós-venda)
- [Referências](#referências)

| Item pedido no roteiro | Seção |
|---|---|
| Escolha do produto (o mesmo da Parte 1) | 1 |
| Análise dos critérios da fase de Desenvolvimento: custo, risco, *time-to-market*, OS/software, escalabilidade, suporte | 4 |
| Abordagem mais viável e o que pesou mais na decisão | 5 |
| Solução adotada pelo fabricante e relação com o co-design | 6 |
| (Opcional) Fases de Produção e Pós-venda | 7 |

---

## 1. Objetivo e escolha do produto

O objetivo é refletir sobre qual abordagem de projeto de hardware e software seria a mais viável na **fase de Desenvolvimento** se tivéssemos de projetar do zero o Sonoff Basic R2. As três opções são: placa dedicada "do zero", Computer on Module (CoM) ou Single Board Computer (SBC).

Escolhemos o mesmo produto da Parte 1 por dois motivos:

1. ele já existe no mercado, então podemos comparar nossa recomendação com a **solução que o fabricante de fato adotou**;
2. ele é um caso extremo e por isso didático: é um produto de **altíssimo volume, baixíssimo custo e requisitos computacionais mínimos**, o que torna as diferenças entre as abordagens bem visíveis.

Como o produto já existe, parte dos riscos de desenvolvimento (aceitação comercial, maturidade da tecnologia Wi-Fi em interruptores) já foi validada pelo mercado. A análise abaixo considera um cenário fictício em que **nossa empresa** lança um produto equivalente, partindo do zero.

## 2. Requisitos do produto

Antes de escolher a arquitetura, levantamos os requisitos que guiam o co-design.

| Tipo | Requisito |
|---|---|
| Funcional | Ligar/desligar uma carga CA de até 10 A por app (Wi-Fi), por botão local e por agendamento |
| Funcional | Restaurar o estado do relé após falta de energia; permitir atualização OTA |
| Desempenho | Resposta a um comando em < 1 s; nenhuma exigência de processamento pesado, vídeo, GUI ou armazenamento |
| Físico | Caber em um invólucro de 88 × 39 × 24 mm (Parte 1, Seção 3.2), instalado dentro de forros, caixas de passagem ou atrás de luminárias |
| Energia | Alimentado pela própria rede (100–240 V CA), sem bateria; rádio sempre ativo para responder rápido (~80 mA no SoC [2]) |
| Ambiente | Temperatura elevada (dentro de forros e caixas), sem ventilação |
| Custo | Preço de atacado em torno de US$ 6 (Parte 1, Seção 2), o que exige custo de materiais (BOM) de poucos dólares |
| Volume | Centenas de milhares a milhões de unidades |
| Regulatório | Certificação de rádio (FCC/CE; no Brasil, homologação Anatel) e segurança elétrica |
| Ciclo de vida | Disponibilidade do componente por vários anos; suporte de firmware e nuvem pós-venda |

**Particionamento hardware/software.** O hardware precisa de apenas três funções físicas: fonte CA-CC, driver do relé e rádio Wi-Fi. Toda a "inteligência" (pareamento, cliente da nuvem, agendamentos, OTA, lógica do botão) fica no **software**, rodando no próprio SoC Wi-Fi. Não há motivo para um processador separado: um SoC Wi-Fi com MCU integrado faz tudo. Essa decisão de co-design já elimina qualquer arquitetura com processador de aplicação + MCU auxiliar.

## 3. As três abordagens aplicadas ao Sonoff

| Abordagem | Como ficaria o Sonoff |
|---|---|
| **Do zero (*chip-down*)** | PCB própria com o SoC ESP8285 soldado diretamente, cristal, antena impressa e rede de casamento de RF projetadas pela equipe, fonte CA-CC e relé |
| **CoM (Computer on Module)** | Literalmente: um módulo Linux (ex.: Toradex Colibri) sobre uma placa-base com fonte e relé. **No mundo dos microcontroladores**, o equivalente é um **módulo Wi-Fi pré-certificado** (ex.: ESP-12F, ou módulos com ESP8285 como os usados pela própria ITEAD em outros produtos) soldado sobre uma placa-base própria com fonte e relé. Analisamos as duas leituras |
| **SBC (Single Board Computer)** | Raspberry Pi Zero 2 W (ou similar) rodando Linux, com uma placa de relé externa e uma fonte CA-CC separada de 5 V / 2 A |

## 4. Análise da fase de Desenvolvimento

A tabela resume nossa avaliação em cada critério, com notas de 1 (pior) a 5 (melhor) para **este produto**. A justificativa de cada critério vem logo depois.

| Critério | Do zero | CoM Linux (Colibri) | Módulo Wi-Fi (CoM "de MCU") | SBC (Pi Zero 2 W) |
|---|:---:|:---:|:---:|:---:|
| 1. Custo de desenvolvimento | 2 | 3 | **4** | 5 |
| 2. Risco de desenvolvimento | 2 | 4 | **4** | 4 |
| 3. Time-to-market | 2 | 3 | **4** | 5 |
| 4. OS / firmware / software | 4 | 2 | **5** | 2 |
| 5. Escalabilidade | 5 | 1 | **4** | 1 |
| 6. Suporte | 3 | 4 | **4** | 3 |
| **Atende aos requisitos do produto?** | Sim | **Não** (custo, tamanho, consumo) | **Sim** | **Não** (custo, tamanho, consumo, fonte) |

### 4.1 Custo de desenvolvimento (NRE)

- **Do zero:** é o maior NRE. Exige projetar a rede de RF (casamento de impedância, antena impressa, cristal de 26/40 MHz), fazer várias iterações de PCB e pagar ensaios de certificação de rádio do produto completo, já que o rádio é projeto nosso. Também exige pessoal com experiência em RF.
- **CoM Linux:** o NRE de hardware cai, porque só se projeta a placa-base. Em compensação, o software cresce: imagem Linux, drivers, *bring-up*. Além disso, o próprio módulo custa dezenas de dólares, o que inviabiliza o produto.
- **Módulo Wi-Fi:** NRE baixo. A placa-base contém só a fonte, o relé, o botão e os LEDs (circuito simples, de duas camadas). O módulo já vem com flash, cristal, antena e RF prontos.
- **SBC:** NRE quase nulo, porque basta comprar a placa e escrever o software. Porém o **custo unitário** (SBC + fonte de 5 V + placa de relé) fica várias vezes acima do preço de venda do produto. O baixo custo de desenvolvimento não compensa.

### 4.2 Risco de desenvolvimento

- **Do zero:** risco alto, concentrado em **RF e certificação**. Um erro na antena ou no casamento de impedância reduz o alcance e pode reprovar o produto nos ensaios de emissão, o que obriga a refazer a PCB. Soma-se o risco da fonte CA-CC ligada à rede, comum a todas as abordagens.
- **CoM / módulo:** risco baixo na parte digital e de RF, porque o módulo já é validado e pré-certificado. O risco remanescente é a fonte e o relé, que existem em qualquer abordagem.
- **SBC:** risco técnico baixo para um protótipo, mas **risco de produto** alto. A SBC não cabe no invólucro, consome alguns watts (o que aquece uma caixa de luz fechada), depende de cartão microSD (sujeito a corrupção em quedas de energia, que são frequentes justamente nesse uso) e tem disponibilidade e preço sujeitos ao mercado de consumo.

### 4.3 Time-to-market

- **Do zero:** o mais longo. Cada iteração de PCB com RF leva semanas, e a certificação do rádio próprio entra no caminho crítico.
- **Módulo Wi-Fi:** curto. Com a certificação modular, os ensaios do produto final são reduzidos. O firmware pode ser desenvolvido desde o primeiro dia em uma placa de desenvolvimento com o **mesmo chip** (ex.: NodeMCU ou ESP-12F), o que permite desenvolver hardware e software em paralelo, que é a essência do co-design.
- **SBC:** o mais rápido para um **protótipo** funcional, em dias. Mas não leva a um produto vendável, então o time-to-market do **produto** é, na prática, indefinido: seria preciso refazer tudo em outra plataforma.

### 4.4 OS / firmware / software

- O requisito de software é pequeno: pilha Wi-Fi/TLS, cliente da nuvem, lógica do relé e OTA. Isso cabe em **1 MB de flash e dezenas de kB de RAM**, com **bare metal ou RTOS**.
- **Do zero e módulo** usam o mesmo SoC e o mesmo SDK do fabricante do chip (Espressif), com exemplos prontos de Wi-Fi, OTA e TLS. O software é idêntico nas duas abordagens, o que permite começar com módulo e migrar para *chip-down* sem reescrever o firmware. Ponto forte do módulo.
- **CoM Linux e SBC** exigem manter uma **distribuição Linux inteira** (kernel, atualizações de segurança, sistema de arquivos) para acionar um relé. Isso é desproporcional: o boot leva dezenas de segundos (contra milissegundos de um MCU), aumenta a superfície de ataque e torna a OTA mais complexa (imagem de centenas de MB em vez de ~500 kB).

### 4.5 Escalabilidade

Aqui escalabilidade tem dois sentidos: escalar o **volume de produção** e escalar a **família de produtos**.

- **Volume:** *chip-down* é imbatível, porque o SoC custa uma fração do preço de um módulo. Em milhões de unidades, alguns décimos de dólar por unidade pagam todo o NRE extra. O módulo tem custo unitário intermediário. SBC e CoM Linux não escalam para esse preço.
- **Família de produtos:** o módulo é muito bom. A mesma placa-base pode ser adaptada para 2 ou 4 canais, versão com medição de energia (POW) ou versão com receptor RF, trocando-se apenas a placa-base e mantendo módulo e firmware.

### 4.6 Suporte

- **Do zero / módulo:** o suporte vem do fabricante do chip (Espressif), com SDK, fórum, notas de aplicação e projetos de referência de RF. Também há uma grande comunidade (Arduino core, Tasmota, ESPHome). Fabricantes de módulos dão suporte adicional ao hardware de RF.
- **CoM Linux (Toradex):** suporte técnico excelente e longo ciclo de vida, mas pensado para produtos industriais de maior valor agregado, não para um interruptor de poucos dólares.
- **SBC (Raspberry Pi):** comunidade enorme, mas suporte comercial e garantias de fornecimento limitados para uso embarcado. Mudanças de revisão e faltas de estoque já ocorreram no passado.

## 5. Conclusão: abordagem mais viável na fase de Desenvolvimento

**Escolha: usar um módulo Wi-Fi pré-certificado sobre uma placa-base própria** (o equivalente, no universo dos microcontroladores, à abordagem CoM + *carrier board*), com o firmware desenvolvido no SDK do SoC.

**O que pesou mais na decisão:**

1. **Risco de desenvolvimento**, porque a parte mais difícil do produto (RF e certificação) vem pronta e validada;
2. **Time-to-market**, porque o firmware começa em paralelo em kits de desenvolvimento com o mesmo chip, e a certificação é simplificada;
3. **OS/Firmware**, porque a solução bare metal/RTOS é adequada ao requisito, e o mesmo firmware serve para uma futura versão *chip-down*.

**Por que não SBC nem CoM Linux.** As duas falham em requisitos **não negociáveis** do produto: custo unitário, tamanho, consumo e dissipação dentro de uma caixa fechada, robustez a quedas de energia e tempo de boot. São plataformas para quando o produto precisa de Linux, ou seja, de GUI, multimídia, visão computacional, redes complexas ou muito armazenamento. Nada disso existe no Sonoff.

**Onde a SBC ainda é útil.** Como **ferramenta de desenvolvimento e teste**, não como produto. Por exemplo, uma Raspberry Pi pode servir de *broker* MQTT ou servidor de testes, de bancada de testes automatizados de produção (gravar firmware via UART e testar o relé) ou de *hub* local. É exatamente o papel que o artigo de Stolojescu-Crisan et al. (Parte 1) dá à Raspberry Pi, como *hub* de vários interruptores Sonoff. Um Arduino ou NodeMCU, por sua vez, serve para a **prova de conceito** nas primeiras semanas.

**Estratégia de evolução recomendada.** Desenvolvimento e primeiros lotes com **módulo**. Depois de validar o mercado e atingir volume, migrar para **chip-down** na revisão seguinte da placa, com o mesmo firmware, para reduzir o custo unitário.

## 6. Solução efetivamente adotada pelo fabricante

Segundo as fotos internas do registro FCC do produto e a documentação técnica da comunidade Tasmota (Parte 1, refs. [2] e [6]), o Sonoff Basic R2 usa uma **placa dedicada com o SoC ESP8285 soldado diretamente na PCB principal (*chip-down*)**, com antena impressa, fonte CA-CC e relé na mesma placa. O mesmo fabricante (ITEAD) usou **módulos próprios** baseados em ESP8285 (família PSF-B) em produtos de menor volume, como as versões de 2 e 4 canais [1].

**Relação com o co-design.** A escolha da ITEAD é coerente com nossa análise:

- O Basic é o produto de **maior volume** da marca, e nele cada centavo de BOM conta. Por isso foi para *chip-down* na revisão R2. A troca do ESP8266 + flash externa pelo **ESP8285 com flash embutida** reduziu ainda mais componentes e área de placa, um passo típico de otimização de custo em produto maduro.
- Produtos de menor volume e mais variações usam **módulos**, priorizando reuso e menor risco, exatamente a lógica de escalabilidade da família descrita na Seção 4.5.
- Como o fabricante já tinha experiência acumulada com o ESP8266 desde o Sonoff original, o risco de RF do *chip-down* era menor para ele do que para uma empresa nova. Isso explica por que a nossa recomendação, de uma empresa entrante, é começar pelo módulo.
- O custo dessa escolha aparece no **pós-venda**: o ESP8285 não suporta criptografia de firmware nem *secure boot* (Parte 1, Seção 4.10). Isso permitiu à comunidade regravar o produto com firmware aberto, o que foi positivo para a popularidade, mas é uma fragilidade de segurança.
- O próprio fabricante retroalimentou a escolha de hardware a partir desses requisitos. O sucessor **BASICR4** trocou o ESP8285 pelo **ESP32-C3**, que acrescenta Bluetooth LE (usado no pareamento) e recursos de segurança [9]. Em outro produto da mesma geração, o MINIR4M, a flash do ESP32-C3 vem **bloqueada** por exigência da certificação Matter, o que impede a regravação [10]. Requisitos de segurança e certificação, típicos do pós-venda, passaram a pesar tanto quanto o custo na definição do hardware.

## 7. Análise opcional: Produção e Pós-venda

| Fase | Do zero | Módulo Wi-Fi | SBC |
|---|---|---|---|
| **Produção** | Menor custo unitário e menos componentes, mas exige calibração e teste de RF em linha | Montagem SMD simples, teste de RF já feito pelo fabricante do módulo; custo unitário um pouco maior | Montagem manual de placas e cabos; custo unitário inviável; depende de estoque de terceiros |
| **Pós-venda** | OTA de firmware pequeno; manutenção do SDK e da nuvem; obsolescência do chip a gerenciar (ESP8285 já está marcado como não recomendado para novos projetos [2]) | Igual ao "do zero"; trocar de módulo é mais fácil se o chip ficar obsoleto | Manter Linux atualizado (segurança) em milhões de unidades; corrupção de cartão SD; alto custo de suporte |

## Referências

[1] Tasmota Project, "Geekcreit Sonoff 2 Channel Relay" (baseado em ESP8285 via módulo ITEAD PSF-B04). Disponível em: https://tasmota.github.io/docs/devices/Geekcreit-Sonoff-2-Channel-Relay

[2] Espressif Systems, *ESP8285 Datasheet*, v2.7, 2025 (marcado como NRND – *not recommended for new designs*). Disponível em: https://documentation.espressif.com/0a-esp8285_datasheet_en.pdf

[3] G. Fernandes, "Design Approaches" (palestra), Toradex Brasil. Material de apoio da disciplina SEL0337, e-Disciplinas.

[4] Capítulo 10 – Requisitos de Hardware e Software. Material de apoio da disciplina SEL0337, e-Disciplinas.

[5] Toradex, "Embedded devices development from scratch" (blog). Disponível em: https://toradex.com/blog/embedded-devices-development-from-scratch

[6] Toradex, "Why choose System on Module over SBC for embedded product development?" (blog), 2015. Disponível em: https://www.toradex.com/blog/system-on-module-over-single-board-computer-for-embedded-development

[7] E. A. Lee and S. A. Seshia, *Introduction to Embedded Systems – A Cyber-Physical Systems Approach*, 2nd ed., MIT Press, 2017.

[8] M. Wolf, *Computers as Components: Principles of Embedded Computing System Design*, 5th ed., Morgan Kaufmann, 2022.

[9] CNX Software, "Review of SONOFF BASICR4 smart switch and S-MATE2 smart remote control," nov. 2023. Disponível em: https://www.cnx-software.com/2023/11/30/review-of-sonoff-basicr4-smart-switch-and-s-mate2-smart-remote-control/

[10] ESPHome Devices, "Sonoff MINIR4M" (ESP32-C3 com flash bloqueada por certificação Matter). Disponível em: https://devices.esphome.io/devices/Sonoff-MINIR4M/

[11] A. R. Galindo e G. B. Coelho, "Caracterização de Sistemas Embarcados: Sonoff Basic R2," SEL0337 – Projeto Final, Parte 1, EESC/USP, 2026. Repositório GitHub: (https://github.com/art-ga/ProjetoFinalSEL0337_pt1)>
