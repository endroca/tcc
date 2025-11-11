# Análise Qualitativa de Material Particulado utilizando Espectroscopia Raman

## 1. INTRODUÇÃO

### 1.1 Descrição do Problema

**Contexto:**

- Indústrias de mineração geram grande quantidade de material particulado nos pátios de produção
- Necessidade de identificar a composição química desse material para controle ambiental
- Métodos tradicionais de análise são demorados e invasivos

**Problema Principal:**

- Falta de um sistema de monitoramento rápido e não-invasivo para identificação qualitativa de material particulado
- Dificuldade em rastrear as fontes causadoras de geração do material particulado
- Necessidade de análises em tempo real para aprimorar processos de controle

**Impactos:**

- Controle ambiental inadequado
- Custos elevados com análises laboratoriais
- Impossibilidade de monitoramento contínuo

---

### 1.2 Objetivo Geral e Específicos

**Objetivo Geral:**
Desenvolver um sistema automatizado capaz de avaliar qualitativamente o material particulado presente nos pátios industriais da Vale utilizando espectroscopia Raman combinada com técnicas de aprendizado de máquina.

**Objetivos Específicos:**

1. Caracterizar os espectros Raman dos principais materiais presentes no ambiente industrial (antracito, bentonita, bauxita, calcário e minério de ferro)
2. Desenvolver um protótipo de coleta automática de material particulado
3. Implementar uma Rede Neural Convolucional (CNN) para classificação automática dos compostos
4. Validar o sistema em ambiente industrial real
5. Criar uma interface web para monitoramento remoto do sistema

## 2. FUNDAMENTAÇÃO TEÓRICA

### 2.1 Espectroscopia Raman

**Conceito Fundamental:**

- Técnica que avalia modos rotacionais e vibracionais moleculares
- Baseada no espalhamento inelástico de luz (Efeito Raman)
- Descoberta por C.V. Raman em 1928

**Vantagens:**

- Análise não invasiva
- Resposta rápida (30-40 segundos por espectro)
- Não requer preparação prévia da amostra
- Identificação de múltiplos compostos

---

### 2.2 Minerais e Material Particulado

**Minerais Analisados no Projeto:**

1. **Hematita (Fe₂O₃)** - Principal componente do minério de ferro

   - Picos característicos: 225, 247, 292, 411, 497, 612 cm⁻¹

2. **Magnetita (Fe₃O₄)** - Óxido de ferro magnético

   - Pico principal: 670 cm⁻¹

3. **Goetita (α-FeOOH)** - Oxihidróxido de ferro

   - Picos: 243, 299, 385, 481, 549 cm⁻¹

4. **Quartzo (SiO₂)** - Mineral associado

   - Picos: 205, 263, 355, 465 cm⁻¹

5. **Antracito (Carbono)** - Usado no processo

   - Bandas D (1338 cm⁻¹) e G (1582 cm⁻¹)

6. **Calcário (CaCO₃)**

   - Pico característico: 1086 cm⁻¹

7. **Bentonita e Bauxita** - Aditivos industriais
   - Banda característica: ~470 cm⁻¹

---

### 2.2 Minerais e Material Particulado

**Produtos Industriais:**

**PRD (Pelota de Redução Direta):**

- Menor basicidade (CaO/SiO₂)
- Menor quantidade de CaO
- Presença significativa de antracito

**PAF (Pelota de Alto-Forno):**

- Maior basicidade (CaO/SiO₂)
- Maior quantidade de CaO
- Pico característico em 900 cm⁻¹

**Diferenciação:**
O pico a 900 cm⁻¹ está relacionado à quantidade de sílica e óxido de cálcio, podendo ser usado como índice de diferenciação entre PRD e PAF.

---

### 2.3 Redes Neurais Convolucionais (CNN)

**Arquitetura Desenvolvida:**

**Camadas da CNN:**

1. **Camada Convolucional 1:** 32 filtros
2. **Camada Convolucional 2:** 64 filtros
3. **Camada Totalmente Conectada 1:** 1024 nós
4. **Camada Totalmente Conectada 2:** 2 nós (classificação binária)

**Vantagens da CNN:**

- Identificação automática sem pré-processamento extensivo
- Não requer correção de linha de base manual
- Dispensa PCA ou PLS
- Aprendizado de características relevantes automaticamente

**Dataset:**

- 20.000 espectros simulados por composto (treinamento/validação)
- 10.000 espectros positivos (contendo o composto)
- 10.000 espectros negativos (sem o composto)
- Proporções aleatórias entre [0,1 e 1,0]

---

### 2.3 Redes Neurais Convolucionais

**Partição dos Dados:**

- **Treinamento:** 15.000 espectros (75%)
- **Validação:** 2.500 espectros (12,5%)
- **Teste:** 2.500 espectros (12,5%)

**Normalização:**

- Cada espectro normalizado para média zero e variância unitária

**Processo de Treinamento:**

1. Entrada: Espectro Raman bruto
2. Convolução: Extração de características
3. Pooling: Redução dimensional
4. Classificação: Identificação do composto
5. Saída: Probabilidade de presença/ausência

**Métricas de Avaliação:**

- Taxa de Verdadeiros Positivos
- Taxa de Falsos Negativos
- Acurácia geral (~98% nos testes iniciais)

## 3. PROJETO DO SISTEMA

### 3.1 Hardware do Protótipo

**Componentes Principais:**

1. **Sistema de Aquisição Espectral:**

   - Espectrômetro Raman portátil
   - Laser de 532 nm
   - Potência: <100 mW
   - Tempo de integração configurável

2. **Sistema de Coleta de Material:**

   - Bomba de sucção de ar
   - Fita de deposição (lã de vidro)
   - Orifício de sucção: 2 mm de diâmetro
   - Entrada na parte superior (proteção contra chuva)

3. **Controlador:**
   - Raspberry Pi 3 B+
   - Controle de alto nível
   - Execução de comandos
   - Captura e envio de dados

---

### 3.1 Hardware do Protótipo

**Componentes de Comunicação:**

4. **Sistema de Comunicação:**

   - Modem 4G Elsys
   - Amplificador de sinal
   - Seleção de operadoras
   - Acesso remoto via internet

5. **Estrutura Física:**
   - Caixa metálica resistente
   - Proteção contra intempéries
   - Conectores industriais
   - Alimentação: 220V

**Requisitos de Instalação:**

- Altura mínima: 2 metros
- Proximidade: região do virador de vagões
- Suporte: estrutura metálica resistente
- Documentação: aprovação para entrada/saída do equipamento

---

### 3.2 Software e Algoritmos

**Módulos de Software:**

1. **Interface Web de Controle:**

   - Configuração remota do sistema
   - Acionamento da bomba de sucção
   - Configuração do espectrômetro
   - Parâmetros ajustáveis:
     - Tempo de integração
     - Número de médias
     - Intervalo de deposição

2. **Sistema de Aquisição:**

   - Controle automático do espectrômetro
   - Rotina pré-programada
   - Tempo de deposição: 1 hora
   - Captura automática de 24 amostras/dia

3. **Módulo de Análise CNN:**
   - Carregamento do modelo treinado
   - Predição de componentes
   - Cálculo de probabilidades
   - Geração de relatórios

---

### 3.2 Software e Algoritmos (cont.)

**Fluxo de Processamento:**

```
1. Coleta de Material → Deposição na fita (1h)
   ↓
2. Posicionamento → Fita movida para região de análise
   ↓
3. Aquisição → Espectrômetro captura espectro Raman
   ↓
4. Normalização → Espectro normalizado pelo valor máximo
   ↓
5. CNN → Rede neural processa o espectro
   ↓
6. Classificação → Identificação de componentes
   ↓
7. Resultado → Probabilidades para cada composto
   ↓
8. Catalogação → Armazenamento no banco de dados
   ↓
9. Visualização → Disponibilização na interface web
```

---

### 3.3 Integração dos Componentes

**Arquitetura do Sistema:**

```
┌─────────────────────────────────────────────┐
│           PROTÓTIPO DE CAMPO                │
│                                             │
│  ┌──────────────┐      ┌─────────────────┐ │
│  │ Bomba Sucção │──────│ Fita Deposição  │ │
│  └──────────────┘      └─────────────────┘ │
│         │                      │            │
│         └──────────┬───────────┘            │
│                    │                        │
│         ┌──────────▼──────────┐             │
│         │  Espectrômetro      │             │
│         │  Raman (532 nm)     │             │
│         └──────────┬──────────┘             │
│                    │                        │
│         ┌──────────▼──────────┐             │
│         │  Raspberry Pi 3B+   │             │
│         │  (Controle)         │             │
│         └──────────┬──────────┘             │
│                    │                        │
│         ┌──────────▼──────────┐             │
│         │  Modem 4G           │             │
│         └──────────┬──────────┘             │
└────────────────────┼────────────────────────┘
                     │
              Internet (4G)
                     │
         ┌───────────▼────────────┐
         │   SERVIDOR WEB         │
         │                        │
         │  • Interface Controle  │
         │  • Modelo CNN          │
         │  • Banco de Dados      │
         │  • Dashboard          │
         └────────────────────────┘
```

---

### 3.3 Integração dos Componentes

**Melhorias Implementadas:**

**Fase 1 - Teste Inicial (Fev/2020):**

- Entrada lateral
- Orifício de 9 mm
- Fita de cetim
- Botões físicos de controle
- 24 horas de teste

**Fase 2 - Otimizações:**

- Entrada superior (proteção chuva)
- Orifício reduzido para 2 mm
- Fita de lã de vidro
- Controle via web
- Conexionamento melhorado

**Fase 3 - Teste Estendido:**

- Instalação permanente
- 48 horas de operação
- Modem 4G integrado
- Monitoramento remoto completo

---

## 4. RESULTADOS

### 4.1 Caracterização dos Materiais

**Espectros Obtidos em Laboratório:**

**1. Bentonita:**

- Alta fluorescência ao longo do espectro
- Banda característica: ~470 cm⁻¹
- Difícil diferenciação visual da bauxita

**2. Bauxita:**

- Espectro similar à bentonita
- Banda: 465 cm⁻¹
- Necessidade de classificação inteligente

**3. Calcário:**

- Múltiplos picos bem definidos
- Pico mais intenso: 1086 cm⁻¹
- Altamente característico

**4. Antracito:**

- Bandas D: 1338 cm⁻¹
- Bandas G: 1582 cm⁻¹
- Alta fluorescência
- Característica marcante do carbono

---

### 4.1 Caracterização dos Materiais (cont.)

**Produtos Industriais:**

**5. PRD (Pelota Redução Direta):**

- Mistura: hematita + sílica + CaO + antracito
- Pico de 900 cm⁻¹ (baixa intensidade)
- Bandas de carbono presentes
- Menor basicidade

**6. PAF (Pelota Alto-Forno):**

- Mesma composição base do PRD
- Pico de 900 cm⁻¹ (maior intensidade)
- Menor presença de antracito
- Maior basicidade

**Diferenciação PRD vs PAF:**

- Índice: Intensidade do pico 900 cm⁻¹
- PAF apresenta maior basicidade (CaO/SiO₂)
- Carbono não é parâmetro confiável (alta sensibilidade Raman)

---

### 4.2 Resultados do Modelo CNN

**Performance do Modelo:**

**Métricas Alcançadas:**

- **Acurácia:** ~98%
- **Taxa de Verdadeiros Positivos:** Alta (em validação)
- **Taxa de Falsos Negativos:** Baixa (em validação)

**Observações:**

- Base de dados ainda em formulação
- Necessidade de mais testes para validação estatística
- Resultados preliminares promissores

**Capacidades do Sistema:**

- Identificação simultânea de múltiplos compostos
- Cálculo de probabilidade de presença/ausência
- Análise sem pré-processamento manual
- Resposta em tempo real

---

### 4.3 Teste de Campo - Fase 1 (24h)

**Instalação:**

- **Data:** 12 de fevereiro de 2020
- **Local:** Pátio industrial da Vale
- **Duração:** 24 horas
- **Amostras coletadas:** 24 (uma por hora)

**Principais Observações:**

**Horário de maior concentração:**

- Período noturno apresentou maior deposição
- Maior presença de material particulado

**Composição identificada:**

- Traços de minério de ferro
- Presença marcante de antracito

**Amostra 01h35:**

- **Antracito:** 100% de probabilidade
- **Minério de Ferro:** 87% de probabilidade
- Resultado surpreendente: protótipo próximo a área de minério de ferro, mas predominância de antracito

---

### 4.3 Teste de Campo - Fase 1

**Análise da Amostra 01h35:**

**Hipótese para predominância de Antracito:**

- Baixa densidade do antracito
- Facilita deslocamento por longas distâncias
- Ação do vento como vetor de transporte

**Comparação Espectral:**

- Espectro da fita limpa (referência)
- Espectro da amostra coletada
- Diferenças visualmente sutis
- Identificação precisa via CNN

**Desafio:**

- Identificação visual difícil
- Necessidade de análise automatizada
- CNN essencial para classificação confiável

---

### 4.4 Melhorias e Teste de Campo - Fase 2 (48h)

**Adaptações Implementadas:**

**1. Sistema de Coleta:**

- Entrada movida para parte superior
- Proteção contra chuva instalada
- Orifício reduzido: 9 mm → 2 mm
- Objetivo: maior concentração de material/mm²

**2. Material de Deposição:**

- Substituição: fita de cetim → lã de vidro
- Vantagem: melhor eficiência de deposição
- Desvantagem: maior porosidade intercala o pó
- Resultado: sinal espectral menos evidente

**3. Eletrônica e Conexões:**

- Reposicionamento de componentes
- Conexões mais robustas
- Facilita transporte e instalação
- Reduz falhas de conexão

---

### 4.4 Melhorias e Teste de Campo - Fase 2 (cont.)

**4. Sistema de Comunicação:**

- Modem 4G Elsys instalado
- Amplificador de sinal integrado
- Operadora: Claro (teste)
- Conexão remota estabelecida

**5. Controle Remoto:**

- Substituição de botões físicos
- Comandos via interface web
- Facilita manutenção
- Reduz necessidade de abertura em campo

**6. Espectrômetro Dedicado:**

- Raman portátil adquirido
- Laser: 532 nm
- Características ideais para campo
- Uso exclusivo no protótipo

**Teste Estendido:**

- Duração: 48 horas
- Monitoramento remoto completo
- Operação totalmente automatizada

---

### 4.5 Interface Web de Controle

**Funcionalidades Implementadas:**

**Configuração do Sistema:**

- Tempo de integração (ajustável)
- Número de médias (configurável)
- Intervalo de amostragem
- Potência do laser

**Acionamento:**

- Liga/desliga bomba de sucção
- Inicia/para aquisição espectral
- Movimentação da fita
- Controle remoto completo

**Monitoramento:**

- Status do equipamento em tempo real
- Últimas amostras analisadas
- Resultados da classificação
- Histórico de medições

**Análise:**

- Visualização de espectros
- Resultados da CNN
- Probabilidades por composto
- Catalogação automática

---

### 4.6 Resultados da Análise Automatizada

**Exemplo de Saída do Sistema:**

**Amostra: 01h35 (Teste 24h)**

```
Espectro capturado: ✓
Análise CNN executada: ✓

COMPONENTES IDENTIFICADOS:
┌──────────────────┬──────────────┐
│ Composto         │ Probabilidade│
├──────────────────┼──────────────┤
│ Antracito        │    100%      │
│ Minério de Ferro │     87%      │
│ Calcário         │     12%      │
│ Bentonita        │      5%      │
│ Bauxita          │      3%      │
└──────────────────┴──────────────┘

CONCLUSÃO:
Material particulado composto principalmente
por ANTRACITO com presença significativa de
MINÉRIO DE FERRO.
```

**Tempo de Análise:**

- Coleta: 1 hora
- Aquisição espectral: ~40 segundos
- Processamento CNN: <5 segundos
- **Total:** ~1 hora e 1 minuto

---

### 4.7 Análise Comparativa dos Testes

**Fita de Cetim vs Lã de Vidro:**

| Aspecto              | Fita de Cetim | Lã de Vidro    |
| -------------------- | ------------- | -------------- |
| Eficiência deposição | Média         | Alta           |
| Porosidade           | Baixa         | Alta           |
| Sinal espectral      | Mais evidente | Menos evidente |
| Interferência fundo  | Baixa         | Média          |
| Uso comercial        | Não           | Sim            |

**Conclusões:**

- Lã de vidro: melhor deposição, mas interfere no sinal
- Cetim: menor deposição, melhor qualidade espectral
- Necessidade de testar outros materiais
- Trade-off entre eficiência e qualidade

**Orifício de Deposição:**

- Redução de 9 mm para 2 mm: grande eficiência
- Maior concentração de material
- Melhor razão sinal/ruído
- Modificação mantida nas versões finais

---

## 5. CONCLUSÕES E TRABALHOS FUTUROS

### 5.1 Conclusões

**Objetivos Alcançados:**

1. **Caracterização Espectral:** ✓

   - Espectros Raman de todos os materiais obtidos
   - Bandas características identificadas
   - Diferenciação entre PRD e PAF estabelecida

2. **Desenvolvimento do Protótipo:** ✓

   - Sistema de coleta automática funcional
   - Integração hardware/software bem-sucedida
   - Operação remota implementada

3. **Modelo de CNN:** ✓

   - Acurácia de ~98% alcançada
   - Classificação sem pré-processamento
   - Identificação simultânea de múltiplos compostos

4. **Validação em Campo:** ✓
   - Testes de 24h e 48h realizados
   - Sistema operou autonomamente
   - Resultados coerentes obtidos

---

### 5.1 Conclusões

**Principais Contribuições:**

**Científica:**

- Aplicação inovadora de CNN em espectroscopia Raman
- Eliminação de pré-processamento complexo
- Metodologia reprodutível e escalável

**Tecnológica:**

- Protótipo funcional para ambiente industrial
- Sistema de monitoramento remoto integrado
- Automação completa do processo

**Industrial:**

- Monitoramento qualitativo de material particulado
- Identificação de fontes geradoras
- Potencial para otimização de processos

**Ambiental:**

- Ferramenta para controle ambiental
- Monitoramento contínuo viável
- Resposta rápida para tomada de decisão

---

### 5.2 Trabalhos Futuros

**Curto Prazo:**

1. **Expansão da Base de Dados:**

   - Coletar mais amostras reais
   - Aumentar variedade de condições
   - Validar estatisticamente o modelo

2. **Otimização do Substrato:**

   - Testar diferentes tipos de fitas
   - Avaliar interferência no sinal
   - Balancear deposição vs qualidade espectral

3. **Aprimoramento da CNN:**

   - Ajuste fino de hiperparâmetros
   - Validação cruzada mais robusta
   - Testes com arquiteturas alternativas

4. **Calibração em Campo:**
   - Múltiplos pontos de instalação
   - Diferentes condições climáticas
   - Validação com análises laboratoriais

---

### 5.2 Trabalhos Futuros

**Médio Prazo:**

5. **Análise Quantitativa:**

   - Não apenas identificar, mas quantificar
   - Estimar concentrações relativas
   - Correlação com medições gravimétricas

6. **Expansão para Outros Materiais:**

   - Incluir novos compostos no banco de dados
   - Minerais menos comuns
   - Contaminantes específicos

7. **Otimização de Hardware:**

   - Redução de custo dos componentes
   - Miniaturização do sistema
   - Maior autonomia energética

8. **Interface Avançada:**
   - Dashboard com visualizações avançadas
   - Alertas automáticos
   - Integração com sistemas da Vale

---

### 5.2 Trabalhos Futuros

**Longo Prazo:**

9. **Rede de Sensores:**

   - Múltiplos protótipos distribuídos
   - Mapeamento espacial do particulado
   - Identificação de padrões temporais

10. **Integração com Meteorologia:**

    - Correlação com dados de vento
    - Previsão de dispersão
    - Modelo de transporte de poluentes

11. **Sistema de Alerta:**

    - Detecção de anomalias
    - Notificações em tempo real
    - Ações corretivas automáticas

12. **Aplicação em Outras Indústrias:**
    - Siderurgia
    - Cimenteiras
    - Petroquímicas
    - Portos

---

### 5.3 Limitações e Desafios

**Limitações Identificadas:**

1. **Base de Dados:**

   - Ainda em fase de construção
   - Necessidade de mais amostras reais
   - Validação estatística incompleta

2. **Substrato de Deposição:**

   - Trade-off entre eficiência e interferência
   - Necessidade de material ideal ainda não encontrado

3. **Condições Ambientais:**

   - Testes limitados a condições específicas
   - Impacto de temperatura/umidade não totalmente avaliado

4. **Análise Quantitativa:**
   - Sistema atual é apenas qualitativo
   - Quantificação requer desenvolvimento adicional

---

### 5.3 Limitações e Desafios (cont.)

**Desafios Superados:**

1. **Comunicação Remota:**

   - Inicialmente considerado LORA (descartado)
   - Solução: Modem 4G (bem-sucedido)

2. **Coleta de Material:**

   - Design inicial com entrada lateral (ineficiente)
   - Solução: Entrada superior + orifício reduzido

3. **Controle em Campo:**

   - Botões físicos (manutenção difícil)
   - Solução: Interface web (eficiente)

4. **Robustez do Sistema:**
   - Conexões instáveis (fase inicial)
   - Solução: Reposicionamento e melhor conectividade

---

## 6. REFERÊNCIAS BIBLIOGRÁFICAS

---

### Referências Principais

[1] Haskin, L. A. et al. (1997). Raman spectroscopy for mineral identification and quantification for in situ planetary surface analysis.

[2] Li, B. (2015). Spectroscopic studies of iron oxides and their applications in geosciences.

[3] Trabalhos em arqueometria utilizando espectroscopia Raman.

[4] Estudos de biomineralização via Raman.

[5] Aplicações em pedologia.

[6] Análise térmica de minerais.

[7] Ciência planetária e missões espaciais.

[8] Raman, C. V. (1928). A new radiation. Indian Journal of Physics.

---

### Referências - Aprendizado de Máquina

[26-28] Métodos de aprendizado de máquina aplicados à espectroscopia:

- Principal Component Analysis (PCA)
- Partial Least Square (PLS)
- Técnicas de pré-processamento

[29] Técnicas de Blind Source Separation (BSS)

[30] Trabalho base para metodologia CNN aplicada a espectroscopia Raman

- Arquitetura de rede neural convolucional
- Dataset e aumento de dados
- Treinamento e validação

---

### Referências - Mineralogia

[16-18] Caracterização mineralógica de minério de ferro:

- Magnetita, hematita, goetita
- Quartzo, caolinita, silicatos
- Carbonatos

[19-21] Espectroscopia Raman aplicada a minérios metálicos:

- Análise in situ
- Técnicas não invasivas
- Caracterização rápida

[22] Li (2015) - Espectros Raman de minerais de ferro:

- Quartzo e siderita
- Goetita, hematita, magnetita
- Kenomagnetita

---

## AGRADECIMENTOS

- **Vale S.A.** - Suporte financeiro e operacional
- **IFES** - Infraestrutura laboratorial
- **Orientadores** - Direcionamento técnico
- **Equipe do Projeto** - Desenvolvimento e testes
- **Setor de Automação da Vale** - Apoio técnico

---

## PERGUNTAS?

## OBRIGADO!

**Análise Qualitativa de Material Particulado utilizando Espectroscopia Raman**

Desenvolvendo soluções inteligentes para monitoramento ambiental industrial.

---
