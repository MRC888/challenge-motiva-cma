# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

**FIAP | Ciência da Computação | Enterprise Challenge 2026.2 — Motiva**  
**Sprint 1 — Pesquisa, análise e planejamento da solução**

## Sumário

1. [Equipe](#1-equipe)
2. [Contexto e problema](#2-contexto-e-problema)
3. [Frente 1 — Contexto e problema](#3-frente-1--contexto-e-problema)
4. [Frente 2 — Base técnica e organização dos dados](#4-frente-2--base-técnica-e-organização-dos-dados)
5. [Frente 3 — Arquitetura e inteligência de decisão](#5-frente-3--arquitetura-e-inteligência-de-decisão)
6. [Plano para a Sprint 2](#6-plano-para-a-sprint-2)
7. [Conclusão](#7-conclusão)
8. [Referências](#8-referências)

**Opções de aprofundamento escolhidas:** Frente 1 — A, B e C · Frente 2 — A, B e C · Frente 3 — A, B e C.

## 1. Equipe

**Mugiwaras**

| Integrante | RM |
|---|---|
| Alice Brenda Gomes dos Santos | 574916 |
| Douglas Goltz | 574439 |
| Marcelo Santos | 576131 |

## 2. Contexto e problema

A operação de rodovias depende de equipamentos tecnológicos que permitem acompanhar o tráfego, identificar ocorrências e prestar assistência aos usuários. Esses ativos geram leituras, alarmes, testes de funcionamento e registros de manutenção. Quando essas informações estão distribuídas entre diferentes sistemas, torna-se difícil identificar sinais de degradação e decidir quais equipamentos precisam de intervenção primeiro.

Um equipamento com muitos alarmes nem sempre é o mais urgente. Por outro lado, um equipamento aparentemente online pode apresentar leituras inconsistentes ou perder uma função essencial em um trecho crítico. Por isso, a proposta do CMA não se limita a contabilizar falhas: reúne dados, avalia a condição do ativo, identifica tendências e relaciona esses resultados ao impacto operacional.

**Pergunta central:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco?

O CMA será um sistema de apoio ao Centro de Controle Operacional (CCO) e às equipes de manutenção. Nesta Sprint, apresentamos a pesquisa, os modelos matemáticos, as regras e a arquitetura que orientarão o desenvolvimento. Os exemplos são simulados, não representam dados operacionais reais da Motiva e não constituem uma solução em produção.

### Objetivos

- Centralizar informações de cadastro, condição e histórico de ativos rodoviários.
- Identificar condições normais, de atenção e críticas com critérios explicáveis.
- Calcular um índice de saúde de 0 a 100 e acompanhar sua evolução.
- Recomendar ações de manutenção considerando condição, tendência e criticidade operacional.
- Apresentar os resultados em um painel com indicadores, mapa, histórico e fila de atendimento.

## 3. Frente 1 — Contexto e problema

### 3.1 Equipamentos rodoviários — Opção A

As rodovias utilizam diferentes sistemas de transporte inteligentes (ITS), entre eles CFTV, painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas, dispositivos de comunicação de emergência (Callbox) e sistemas de detecção automática de incidentes (DAI). A rede de comunicação e a alimentação elétrica sustentam o funcionamento desses ativos [1–5]. A própria ANTT descreve o monitoramento de rodovias concedidas por câmeras e por alertas de detecção automática de incidentes [3].

#### Visão geral dos equipamentos

| Equipamento | Contribuição para segurança e continuidade | Falhas típicas | Informações que revelam o problema | Impacto de uma indisponibilidade |
|---|---|---|---|---|
| CFTV | Acompanhar o trecho e verificar ocorrências à distância | Perda de imagem, câmera desalinhada ou com imagem degradada, falha de energia ou rede | Disponibilidade do sinal, qualidade da imagem, último quadro recebido | Ocorrências sem confirmação visual pelo CCO |
| PMV — painel de mensagens variáveis | Informar os usuários sobre desvios, acidentes e condições da pista | Painel apagado, módulos com defeito, mensagem diferente da enviada, perda de comunicação | Estado do painel, mensagem enviada × exibida, módulos com falha | Usuários sem orientação em situações de risco |
| SAT — análise de tráfego | Medir volume e velocidade para avaliar o fluxo | Sensor descalibrado ou danificado, contagem incorreta, dados ausentes | Coerência das leituras, amostras ausentes, último dado válido | Avaliação errada do fluxo e dos congestionamentos |
| SCA — estação meteorológica | Registrar chuva, visibilidade, vento e outras condições que afetam a segurança | Sensor descalibrado, leituras travadas, perda de comunicação | Leituras coerentes com a região, variação anormal, último dado válido | Alertas de condição climática tardios ou incorretos |
| Callbox | Canal de solicitação de auxílio pelo usuário | Botão inoperante, falha de áudio, bateria descarregada | Testes de chamada, bateria/tensão, conectividade | Perda de um canal de atendimento |
| DAI — detecção automática de incidentes | Sinalizar ocorrências para verificação da operação | Falsos alarmes, incidentes não detectados, perda de imagens | Disponibilidade das entradas, latência, alertas confirmados | Atraso na detecção de incidentes |
| Rede de comunicação e energia | Sustentar o funcionamento de todos os ativos acima | Queda de link, falha de energia, bateria ou nobreak esgotados | Latência, perda de pacotes, tensão, último contato | Falha simultânea de vários equipamentos |

Em geral, os sinais mais úteis para identificar problemas são o **último dado válido**, a **disponibilidade e a qualidade das leituras**, os **alarmes** e o **histórico de manutenção**. A indisponibilidade de um ativo afeta a segurança quando ele cumpre uma função que não é coberta por outro equipamento no mesmo trecho.

#### Aprofundamento (Opção A)

Para o aprofundamento, selecionamos **SAT, Callbox e DAI**, por representarem funções complementares: análise do tráfego, atendimento ao usuário e identificação de incidentes.

| Equipamento | Função | Possíveis falhas | Dados para monitoramento | Impacto da falha |
|---|---|---|---|---|
| SAT — Sistema de Análise de Tráfego | Coletar volume, velocidade e, quando disponível, classificação de veículos | Sensor danificado ou descalibrado, contagem incorreta, perda de comunicação | Volume, velocidade, coerência das leituras, amostras ausentes e último dado válido | Avaliação incorreta do fluxo e dos congestionamentos |
| Callbox — Comunicação de emergência | Permitir que o usuário solicite auxílio em caso de pane, acidente ou emergência | Botão inoperante, falha de áudio, bateria descarregada, perda de comunicação | Testes de chamada, conectividade, bateria/tensão, sucesso das chamadas e histórico | Perda de um canal de atendimento, principalmente em locais com cobertura celular limitada |
| DAI — Detecção Automática de Incidentes | Sinalizar ocorrências por meio de imagens ou sensores, para verificação pela operação | Falsos alarmes, incidentes não detectados, perda de imagens, atraso de processamento | Disponibilidade das entradas, latência, alertas confirmados, falsos positivos e último dado válido | Atraso na detecção de incidentes ou mobilização desnecessária de equipes |

**Análise:** os três sistemas dependem de comunicação e energia, mas suas falhas têm consequências diferentes. Uma indisponibilidade do Callbox em área sem sinal celular pode ter impacto superior ao de um sensor com cobertura alternativa. Assim, a prioridade deve considerar a função do ativo, a duração da falha, o trecho e a redundância disponível, e não somente a quantidade de alarmes.

### 3.2 Manutenção corretiva, preventiva e preditiva

| Modalidade | Quando ocorre | Exemplo | Benefício e limitação |
|---|---|---|---|
| Corretiva | Depois de uma falha identificada | Reparar um Callbox cujo botão deixou de responder | Restaura a função; pode gerar indisponibilidade e custos imprevistos |
| Preventiva | Em intervalos definidos de tempo ou uso | Inspecionar e recalibrar sensores SAT periodicamente | Reduz falhas associadas ao desgaste; pode intervir em ativos ainda saudáveis |
| Preditiva | A partir de medições, histórico e tendências | Investigar o crescimento das leituras ausentes antes da interrupção total do SAT | Ajuda a antecipar intervenções; depende da qualidade dos dados e da validação dos critérios |

As três modalidades podem coexistir [6,7]. A manutenção preditiva se baseia na condição medida do equipamento, e não em um calendário fixo [6,7]. O acompanhamento contínuo permite detectar alterações, comparar condições, planejar recursos e registrar a evolução do ativo. Monitorar continuamente, porém, não significa automaticamente prever falhas: são necessários dados confiáveis e métodos de análise avaliados.

### 3.3 Soluções existentes — Opção B

| Solução | Funcionalidades e indicadores | Vantagens | Limitações e contribuição ao CMA |
|---|---|---|---|
| IBM Maximo Health [8] | Pontuações de saúde, risco e criticidade; ordenação dos ativos por pontuação para priorizar a manutenção | Consolida informações operacionais e de manutenção | Depende da integração e configuração dos módulos. Inspira a separação entre saúde e impacto operacional |
| SAP Asset Performance Management [9] | Monitoramento da condição por indicadores, regras configuráveis (condição se/então) e alertas | Associa dados e regras de decisão | Exige parametrização e cadastros consistentes. Inspira regras de classificação rastreáveis |
| Siemens Senseye Predictive Maintenance [10] | Análise de sinais históricos, tendências e anomalias; Attention Index, pontuação da necessidade de atenção de um ativo, gerada por aprendizado de máquina | Ajuda a identificar ativos que precisam de investigação | Voltado especialmente a máquinas industriais. Inspira a análise temporal, cuja aplicação rodoviária exige validação |

Essas plataformas são referências conceituais; não há confirmação de que sejam utilizadas pela Motiva. O CMA propõe adaptar as ideias ao contexto rodoviário, considerando criticidade do trecho, redundância e dependência da infraestrutura de comunicação. Não pretendemos reproduzir integralmente plataformas comerciais.

### 3.4 Cenários operacionais simulados — Opção C

| Condição | Dados simulados | Risco | Ação inicial |
|---|---|---|---|
| Normal — CBX-R1-142 | Online; teste de chamada bem-sucedido há 6 h; bateria 92%; último contato há 1 min; nenhum alarme crítico em 24 h | Baixo risco imediato | Monitorar e manter preventiva prevista |
| Atenção — SAT-R1-045 | Online; 15% de leituras ausentes ou incoerentes; quatro alarmes médios em 24 h | Dados de fluxo podem não refletir a situação real | Inspecionar sensor, rede e calibração; acompanhar tendência |
| Crítica — DAI-R1-087 | Sem imagens há 45 min; nenhum alerta de incidente no intervalo; trecho sensível e sem redundância | Incidentes podem passar despercebidos | Priorizar atendimento e reforçar a observação manual pelo CCO |

No cenário SAT, a inspeção inicial pode evoluir para manutenção programada quando a análise histórica indicar degradação, como demonstrado na Frente 3. No DAI, a ausência de alertas durante a falha não significa ausência de incidentes.

## 4. Frente 2 — Base técnica e organização dos dados

### 4.1 Cadastro, histórico e estruturação — Opção A

O cadastro identifica o ativo e sua condição atual. O histórico preserva eventos de alarme, teste, inspeção e manutenção. Para acompanhar tendências, armazenaremos também medições datadas e resultados calculados. A ligação entre os registros será feita pelo identificador único `id_ativo`.

| Grupo | Campos principais | Finalidade |
|---|---|---|
| Identificação | `id_ativo`, `tipo` (SAT, CBX, DAI), `modelo`, `data_instalacao` | Identificar ativo e características técnicas |
| Localização | `rodovia`, `km`, `sentido`, `latitude`, `longitude` | Localizar o equipamento e permitir consultas por trecho |
| Operação | `estado_operacional`, `ultimo_contato`, `ultimo_dado_valido`, `disponibilidade_24h`, `qualidade_24h` | Acompanhar comunicação, funcionamento e validade das leituras |
| Manutenção | `ultima_manutencao`, `intervalo_preventivo` | Verificar atraso de manutenção |
| Impacto | `criticidade_trecho` (1, 2, 3), `possui_redundancia` | Avaliar consequências da indisponibilidade |
| Diagnóstico calculado | `indice_saude`, `condicao`, `tendencia`, `prioridade`, `acao_recomendada` | Exibir resultados com justificativa |
| Histórico de eventos | `id_evento`, `id_ativo`, `data_hora`, `tipo_evento`, `severidade`, `descricao`, `responsavel`, `id_alarme_ref` (quando aplicável) | Registrar ocorrências, encerramentos de alarmes e decisões |
| Histórico de medições | `id_ativo`, `data_hora`, variáveis medidas, `indice_saude`, versão da regra | Acompanhar tendência e reproduzir cálculos anteriores |

A criticidade do trecho é inicialmente definida com base no impacto da perda da função: baixa (1), média (2) ou alta (3). O cadastro da redundância deve indicar se outro ativo funcional consegue cobrir a mesma função no local.

#### Registros simulados

Rodovia 1 é uma identificação fictícia. As coordenadas serão simuladas na Sprint 2; nenhum ponto abaixo representa a localização real de um ativo da Motiva.

| Ativo | Tipo | Km/sentido | Estado | Sem dado válido (min) | D (%) | Q (%) | Dias desde manutenção | Intervalo preventivo (dias) | Criticidade | Redundância |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|
| CBX-R1-142 | Callbox | 142/norte | Online | 1 | 100 | 100 | 30 | 180 | 3 | Não |
| SAT-R1-045 | SAT | 45/sul | Online | 2 | 97 | 85 | 100 | 90 | 2 | Não |
| DAI-R1-087 | DAI | 87/norte | Degradado | 45 | 70 | 60 | 200 | 120 | 3 | Não |

A disponibilidade de 70% do DAI inclui interrupções anteriores dentro das 24 horas, além da falha atual. A qualidade de 60% considera os alertas avaliados ao longo da janela, não apenas os 45 minutos finais. O Callbox tem criticidade alta pela pouca cobertura celular; o DAI, pelo histórico de acidentes no trecho.

#### Histórico ilustrativo de ocorrências

Instante de referência: 28/11/2026, às 10h. O quadro é um recorte do histórico; não contém todos os alarmes utilizados no indicador de 24 horas.

| Evento | Ativo | Data/hora | Tipo | Severidade | Descrição |
|---|---|---|---|---|---|
| EV-0009 | DAI-R1-087 | 28/11/2026 09:15 | Alarme | Crítica | Perda de imagem de entrada; ativo |
| EV-0008 | CBX-R1-142 | 28/11/2026 04:00 | Teste | Baixa | Chamada concluída; bateria em 92% |
| EV-0007 | SAT-R1-045 | 28/11/2026 03:40 | Alarme | Média | Leituras incoerentes na faixa 2 |
| EV-0006 | DAI-R1-087 | 27/11/2026 22:10 | Alarme | Média | Latência acima do normal |

Um teste bem-sucedido não conta como alarme. A quantidade de alarmes usada no cálculo é agregada exclusivamente a partir de eventos do tipo alarme. A resolução de um alarme registra um novo evento vinculado ao original, sem apagar o histórico.

#### Consulta e atualização

- Nova leitura válida: atualizar condição operacional, último dado válido e métricas da janela; guardar a medição e recalcular o diagnóstico.
- Nova ocorrência: registrar o evento com horário e responsável; se for manutenção concluída, atualizar a última manutenção.
- Leitura inválida: registrar a inconsistência, sem substituir o último dado válido nem atribuir nota artificialmente alta.
- Consulta: localizar pelo código, filtrar por tipo, rodovia, condição ou trecho e ordenar por saúde ou prioridade.

### 4.2 Estruturas de dados e algoritmos

| Necessidade | Estrutura | Algoritmo / justificativa |
|---|---|---|
| Localizar ativo por ID | Dicionário | Acesso pela chave, em tempo médio O(1) |
| Filtrar por condição ou tipo | Lista de registros | Busca linear O(n), adequada para percorrer todos os ativos |
| Localizar ativos em intervalo de km | Lista ordenada por km, separada por rodovia | Busca binária dos limites O(log n), mais O(k) para devolver k resultados |
| Ranking de saúde | Lista | Ordenação crescente pelo índice; `sorted` em O(n log n) no pior caso |
| Próxima intervenção | Fila de prioridade | Ordenar pela urgência da ação e pelo escore; heap com inserção/retirada O(log n) |
| Acompanhar histórico | Lista de eventos por ativo, ordenada por data | Recuperar eventos do período e preservar o encadeamento cronológico |

Para a fila de prioridade, `heapq` usa um heap mínimo; a chave será formada por valores negativos para que maior urgência e maior escore sejam recuperados primeiro. Quando o diagnóstico mudar, a entrada anterior deverá ser substituída ou invalidada para impedir recomendações desatualizadas. Referências técnicas: [11–13].

### 4.3 Algoritmo de classificação — Opção B

O estado operacional (`online`, `degradado`, `offline`) descreve a comunicação ou operação atual; a **condição** (`normal`, `atenção`, `crítica`) é o resultado das regras de diagnóstico. Um ativo online pode estar em atenção.

| Tipo de ativo | Limite proposto sem dado válido |
|---|---:|
| SAT | 15 min |
| Callbox | 30 min |
| DAI | 10 min |

Esses limites são parâmetros experimentais, a calibrar conforme frequência esperada de telemetria, características dos equipamentos e validação operacional. No Callbox, por exemplo, o intervalo de comunicação não é o mesmo que o intervalo de testes de chamada.

**Ordem das regras (primeira aplicável):**

1. Se houver alarme crítico ativo conhecido, condição crítica.
2. Se o tempo conhecido sem dado válido ultrapassar o limite do tipo, condição crítica.
3. Se faltarem dados obrigatórios ou existirem dados inválidos que impeçam o diagnóstico, condição atenção, com indicação de dados insuficientes e inspeção; não fabricar índice de saúde.
4. Se IS < 50, condição crítica.
5. Se 50 ≤ IS < 80, condição atenção.
6. Se 80 ≤ IS ≤ 100, condição normal.

A verificação dos sinais críticos conhecidos precede a checagem de completude para que um campo ausente não esconda uma falha já identificada. O índice pode ser calculado independentemente quando seus próprios dados forem válidos, mesmo que uma regra crítica já tenha determinado a condição. A regra acionada fica registrada junto ao diagnóstico.

![Fluxograma de classificação do CMA](assets/fluxograma-classificacao.png)

#### Exemplo de lógica computacional (pseudocódigo)

```text
PARA cada ativo:
    validar os campos e registrar inconsistências
    calcular IS se as variáveis necessárias forem válidas; senão, IS = indisponível
    SE alarme crítico ativo conhecido:
        condição = crítica; motivo = alarme crítico
    SENÃO SE tempo sem dado conhecido excede o limite aplicável:
        condição = crítica; motivo = ausência de dados
    SENÃO SE dados obrigatórios insuficientes ou inválidos:
        condição = atenção; motivo = dados insuficientes
    SENÃO SE IS < 50:
        condição = crítica
    SENÃO SE IS < 80:
        condição = atenção
    SENÃO:
        condição = normal
    calcular tendência e recomendar ação quando possível
    registrar resultado e motivo
FIM
```

Funções separadas poderão validar registros, calcular o índice, classificar, estimar tendência e recomendar ações. Laços percorrerão os ativos; condicionais aplicarão as regras. Os resultados alimentarão indicadores, consultas e a fila de atendimento.

### 4.4 Índice de saúde — Opção C

O índice de saúde (IS) sintetiza a condição observada do equipamento em uma escala de 0 a 100. Não representa diretamente a probabilidade de falha nem a criticidade do trecho.

| Variável | SAT | Callbox | DAI |
|---|---|---|---|
| D — disponibilidade em 24 h (%) | Tempo em operação de coleta | Tempo com comunicação ativa | Tempo processando imagens |
| Q — qualidade em 24 h (%) | Percentual de leituras esperadas válidas e coerentes | Percentual de testes de chamada concluídos com sucesso | Percentual de alertas avaliados confirmados |
| Alarmes em 24 h | Sensor e comunicação | Bateria, áudio e comunicação | Imagem e processamento |
| t, T (dias) | Tempo desde a manutenção e intervalo preventivo | Mesmo critério | Mesmo critério |

Quando não houver amostras ou testes suficientes para calcular Q, a métrica será considerada indisponível, e não automaticamente 100%. A qualidade dos alertas do DAI mede a proporção de acertos entre os alertas avaliados, não a taxa de incidentes detectados; esta última poderá ser avaliada separadamente mediante registros de ocorrências confirmadas.

#### Modelo matemático

$$IS = 100(0{,}35S_D + 0{,}25S_Q + 0{,}20S_A + 0{,}20S_M)$$

$$S_D = D/100, \qquad S_Q = Q/100$$

$$A_p = n_{baixa} + 2n_{media} + 5n_{critica}$$

$$S_A = \max(0, 1-A_p/10)$$

$$S_M = \begin{cases}1, & t \le T \\ \max(0,1-(t-T)/T), & t>T\end{cases}$$

Cada componente tem valor entre 0 e 1. Os pesos somam 1; a disponibilidade recebe 35% por representar a continuidade da função, a qualidade recebe 25% porque dados incorretos podem comprometer decisões, e alarmes e manutenção recebem 20% cada. Os alarmes têm peso conforme severidade; a penalização é limitada a 10 pontos ponderados. As entradas devem respeitar D e Q entre 0 e 100, contagens inteiras não negativas, t ≥ 0 e T > 0.

Os pesos, os limites e as faixas foram propostos para o protótipo e não derivam de uma calibração da Motiva. Serão avaliados na próxima Sprint.

#### Aplicação em três equipamentos

| Variável | CBX-R1-142 | SAT-R1-045 | DAI-R1-087 |
|---|---:|---:|---:|
| D (%) | 100 | 97 | 70 |
| Q (%) | 100 | 85 | 60 |
| Alarmes (baixa / média / crítica) | 1 / 0 / 0 | 0 / 4 / 0 | 0 / 2 / 1 |
| A_p | 1 | 8 | 9 |
| S_A | 0,90 | 0,20 | 0,10 |
| t / T | 30 / 180 | 100 / 90 | 200 / 120 |
| S_M | 1,0000 | 0,8889 | 0,3333 |
| IS calculado | 98,00 | 76,98 | 48,17 |
| IS exibido (inteiro) | 98 | 77 | 48 |
| Condição | Normal | Atenção | Crítica |

Exemplo SAT: `100 × (0,35 × 0,97 + 0,25 × 0,85 + 0,20 × 0,20 + 0,20 × 0,888888…) = 76,9777…`.

O cálculo e a classificação usam o valor sem arredondamento; o painel pode exibir duas casas decimais ou um inteiro como síntese, sem modificar as faixas. O DAI também é crítico por possuir alarme ativo e estar 45 minutos sem imagens, independentemente do índice. O SAT permanece online, mas apresenta perda de qualidade e atraso na manutenção preventiva.

### 4.5 Resumo dos dados e indicadores do CMA

A tabela reúne os dados de entrada e os indicadores que acompanharão a condição dos equipamentos, relacionando-os às informações sugeridas no enunciado.

| Dado ou indicador | Origem | Como será usado |
|---|---|---|
| Identificação, tipo e localização (`id_ativo`, `tipo`, `rodovia`, `km`, `sentido`) | Cadastro | Localizar o ativo, filtrar e exibir no mapa |
| Estado operacional (`online`, `degradado`, `offline`) | Leitura mais recente | Situação atual; não substitui a condição calculada |
| Tempo sem dado válido (min) | Último dado válido | Regra de ausência de dados, com limite por tipo de ativo |
| Disponibilidade D e qualidade Q em 24 h (%) | Leituras e testes | Componentes do índice de saúde |
| Quantidade e severidade dos alarmes em 24 h | Histórico de eventos (somente eventos do tipo alarme) | Penalização no índice e regra de alarme crítico ativo |
| Tempo de funcionamento (`data_instalacao`) | Cadastro | Contexto técnico do ativo; não entra no índice nesta versão |
| Histórico de inspeções e manutenção (`ultima_manutencao`, `intervalo_preventivo`) | Cadastro e eventos | Cálculo do atraso de manutenção (t e T) |
| Criticidade do trecho e redundância | Cadastro | Matriz de ações e pontuação de prioridade |
| **Índice de saúde (IS)**, de 0 a 100 | Calculado | Condição atual do ativo |
| **Condição** (normal, atenção, crítica) | Calculada pelas regras | Classificação e sinalização |
| **Tendência** (pontos de IS por dia) | Regressão linear sobre as medições | Identificar degradação e estimar o cruzamento dos limites |
| **Prioridade P** | Calculada | Ordenar a fila dentro de cada ação |
| Indicadores agregados do painel | Calculados | Ativos por condição, IS médio por tipo e trecho, disponibilidade média, ativos com manutenção em atraso |

## 5. Frente 3 — Arquitetura e inteligência de decisão

### 5.1 Arquitetura da solução — Opção C

A arquitetura separa o recebimento dos dados, sua organização, o diagnóstico, a decisão e a apresentação. Essa divisão facilita o desenvolvimento e os testes de cada componente.

![Arquitetura do CMA: cinco camadas e retorno da manutenção](assets/arquitetura-cma.png)

| Camada | Responsabilidade | Funcionalidades previstas |
|---|---|---|
| 1. Aquisição | Receber dados de ativos | Importar registros simulados, leituras, alarmes e testes |
| 2. Organização | Validar, padronizar e armazenar | Cadastro, histórico de eventos, medições e registros de inconsistência |
| 3. Diagnóstico | Avaliar condição e degradação | Índice de saúde, classificação e regressão linear |
| 4. Decisão | Definir recomendações e ordenar atendimento | Criticidade operacional, regra de ação, prioridade e justificativa |
| 5. Apresentação | Apoiar gestores e equipes | Painel, mapa, tendências, comparação, ficha e fila de atendimento |

A manutenção realizada retorna ao histórico e alimenta os próximos diagnósticos. A camada de decisão recomenda intervenções; a autorização e a execução continuam sob responsabilidade da equipe operacional.

### 5.2 Regras de diagnóstico e priorização — Opção A

A saúde descreve a condição atual; a tendência indica se o ativo está piorando; a criticidade operacional representa o impacto de uma falha. Não são medidas equivalentes.

#### Matriz de ações

| Condição | Criticidade baixa | Criticidade média | Criticidade alta |
|---|---|---|---|
| Normal | Monitorar | Monitorar | Monitorar |
| Atenção | Inspecionar | Inspecionar | Programar manutenção |
| Crítica | Programar manutenção | Priorizar atendimento | Priorizar atendimento |

- **Monitorar:** manter acompanhamento e rotina preventiva.
- **Inspecionar:** verificar remotamente ou na próxima rota técnica.
- **Programar manutenção:** propor ordem de serviço com prazo definido pelo gestor.
- **Priorizar atendimento:** sinalizar atendimento imediato para avaliação e acionamento da operação.

Regra complementar proposta: queda superior a 2 pontos de IS por dia eleva a ação em um nível, limitada a priorizar atendimento. Para dados insuficientes, a ação mínima é inspeção. A redundância é analisada junto à criticidade na avaliação operacional; não altera o IS. Na Sprint 2, propomos testar um ajuste explícito: se houver redundância funcional confirmada, considerar a criticidade efetiva um nível abaixo (mínimo 1), somente para ordenação e ações não emergenciais. Sinais críticos de perda de função com impacto imediato exigem avaliação humana urgente, sem redução automática pela redundância. Os três exemplos não possuem redundância, portanto mantêm a criticidade original.

#### Pontuação de prioridade

$$P=(100-IS)F_c+B_t$$

| Criticidade | F_c |
|---|---:|
| Baixa | 1,0 |
| Média | 1,5 |
| Alta | 2,0 |

`B_t = 10` quando a inclinação da tendência for inferior a −2 pontos/dia; caso contrário, `B_t = 0`. Se não houver histórico suficiente, a tendência é marcada como indisponível e não recebe bônus. O valor P é um escore relativo de priorização, não uma probabilidade ou percentual.

Para evitar que uma condição crítica seja escondida por um índice elevado, a fila será organizada primeiro pela urgência da ação recomendada e, dentro da mesma ação, por P decrescente. Quando P não puder ser calculado, o ativo permanecerá na fila de verificação, sinalizado, com desempate pela criticidade e antiguidade do evento. Sinais críticos conhecidos de impacto imediato têm precedência. Toda recomendação deve apresentar o motivo da classificação e da prioridade.

| Ativo | IS | Condição | Criticidade | Tendência | P aproximado | Ação |
|---|---:|---|---|---|---:|---|
| DAI-R1-087 | 48,17 | Crítica | Alta | Indisponível | 103,67 | Priorizar atendimento |
| SAT-R1-045 | 76,98 | Atenção | Média | −2,5/dia | 44,53 | Programar manutenção |
| CBX-R1-142 | 98,00 | Normal | Alta | Estável (cenário simulado) | 4,00 | Monitorar |

O Callbox é importante, mas está saudável. O SAT exige atenção à degradação e o DAI já apresenta falha relevante. Essa distinção impede que a prioridade seja definida exclusivamente pela localização ou pelo número de alarmes.

### 5.3 Análise de tendências e previsão — Opção B

A regressão linear simples estima a trajetória do indicador de saúde ao longo do tempo [14]. Consideramos x = dia da medição, y = IS e o modelo `y = a + bx`, em que b é a variação estimada em pontos por dia.

$$b=\frac{\sum_i(x_i-\bar{x})(y_i-\bar{y})}{\sum_i(x_i-\bar{x})^2},\qquad a=\bar{y}-b\bar{x}$$

Para tornar o exemplo original reproduzível, usamos a seguinte série simulada, coerente com a queda de 92 para 77 em sete dias apresentada no estudo inicial:

| Dia | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---:|---:|---:|---:|---:|---:|---:|
| IS — SAT-R1-045 | 92 | 89 | 87 | 84 | 82 | 79 | 77 |

Resultado: `b = −2,5` pontos/dia e `a = 94,2857`. O modelo aproxima o IS por `94,2857 − 2,5x`. O limite 50 é atingido no dia `(50 − 94,2857)/(−2,5) = 17,7143`. A partir do dia 7, faltam aproximadamente **11 dias** para cruzar o limite crítico, se a tendência permanecer. O sistema pode, assim, recomendar manutenção antes dessa projeção.

![Série simulada e projeção de regressão linear](assets/tendencia-sat.png)

O valor 77 do dia 7 está arredondado e é coerente com o índice 76,98 calculado anteriormente. A projeção não é uma garantia de falha. A regra inicial exige pelo menos sete medições válidas em dias distintos, com indicação do período utilizado. Se não houver tendência de queda, não se estima cruzamento futuro do limite. Se houver oscilação significativa, manutenção interveniente ou mudança abrupta de operação, a previsão deve ser revista; na Sprint 2 será avaliado o ajuste da regressão e seus resíduos.

### 5.4 Painel operacional

| Área | Visualização / funcionalidade | Decisão apoiada |
|---|---|---|
| Resumo | Total de ativos; normal, atenção, crítica; disponibilidade média; manutenção atrasada | Entender a condição geral |
| Mapa | Localização por rodovia, km, sentido e coordenadas; ícones com condição identificada também em texto | Localizar problemas e organizar rotas |
| Fila de atendimento | Ação, prioridade, motivo, criticidade e filtros | Identificar o que investigar primeiro |
| Tendências | Série temporal, limite crítico e projeção quando aplicável | Antecipar degradação |
| Comparação | Gráficos do IS médio por equipamento e trecho | Identificar padrões e grupos em pior condição |
| Ficha do ativo | Cadastro, eventos, variáveis do IS, cálculos, regra acionada e ação | Explicar e auditar recomendações |

Os indicadores agregados utilizarão somente índices válidos; a quantidade de registros sem índice será exibida separadamente. A disponibilidade média será calculada sobre ativos com disponibilidade válida, indicando a cobertura da base. As visualizações não dependerão exclusivamente de cores para comunicar condições.

### 5.5 Papel da análise computacional e da Inteligência Artificial

A análise computacional permitirá padronizar dados, consultar registros, calcular indicadores, classificar condições e ordenar prioridades de forma consistente. A primeira versão será baseada em regras determinísticas e regressão linear simples: métodos compreensíveis, reproduzíveis e testáveis. Uma regressão é um modelo estatístico, e não implica, por si só, um sistema de IA avançado.

Como evolução, técnicas de detecção de anomalias e aprendizado de máquina poderão ser avaliadas para reconhecer padrões de degradação em históricos maiores. A implementação dependerá de dados suficientes, avaliação de falsos positivos e falsos negativos e comparação com a abordagem por regras. Não será necessário um modelo generativo para tomar decisões de manutenção.

A IA poderá auxiliar na identificação de padrões e na apresentação de explicações; o sistema não deverá acionar intervenções de campo autonomamente. Dados, parâmetros, horário e justificativa de cada recomendação deverão ser registrados, permitindo a revisão humana.

Durante a elaboração da Sprint 1, ferramentas de IA generativa (como o Claude) foram utilizadas como apoio à pesquisa, à organização e à revisão da documentação. As fontes foram conferidas pela equipe e as decisões (pesos, limites, regras e arquitetura) foram definidas e justificadas pelos integrantes. Os modelos e critérios são propostas acadêmicas que devem ser compreendidas e validadas pelos integrantes da equipe.

## 6. Plano para a Sprint 2

A próxima etapa será a implementação de um protótipo demonstrável, alimentado inicialmente por dados simulados. A escolha das tecnologias abaixo é uma proposta técnica inicial, sujeita à confirmação pela equipe e às orientações da FIAP.

### 6.1 Tecnologias propostas

| Componente | Tecnologia | Justificativa |
|---|---|---|
| Motor de análise | Python 3.10+ | Funções, condicionais, estruturas e algoritmos; regressão com `statistics.linear_regression` |
| Dados de entrada | CSV / JSON | Formatos simples, inspecionáveis e fáceis de gerar e importar |
| Persistência | SQLite (`sqlite3`), se necessário | Banco local leve, sem servidor separado [15] |
| Painel | HTML e CSS, com gráficos e mapa esquemático gerados pelo Python | Interface demonstrável e separada do motor; sem dependência de API externa na primeira versão |
| Testes | `unittest` | Validação reproduzível das fórmulas, regras e casos de borda |
| Versionamento | Git e GitHub | Histórico de alterações, revisão e colaboração |

O mapa inicial poderá utilizar coordenadas simuladas em SVG ou representação esquemática da rodovia. Caso a Sprint 2 permita outras bibliotecas ou JavaScript, a equipe poderá avaliar uma interface interativa e mapas geográficos, sem tornar isso requisito para o motor de diagnóstico.

### 6.2 Sequência de implementação

| Etapa | Funcionalidades | Critério de conclusão |
|---|---|---|
| 1. Dados | Definir esquema, gerar históricos SAT/CBX/DAI, importar e validar registros | IDs únicos, valores coerentes, erros identificados e histórico preservado |
| 2. Diagnóstico | Implementar IS, classificação, regras de ausência e alarmes | Reproduzir os três cenários e testar limites 50/80, campos inválidos e alarmes ativos |
| 3. Tendências | Armazenar medições datadas, calcular regressão e projeções | Reproduzir a série SAT de sete dias e lidar com histórico insuficiente |
| 4. Decisão | Implementar criticidade, bônus, ações, fila e justificativas | Ordenar os cenários, testar redundância e precedência de ações críticas |
| 5. Painel | Exibir resumo, localização, ranking, gráficos e ficha do ativo | Visualizações correspondem aos resultados do motor de análise |
| 6. Validação | Integrar os componentes, testar cenários e documentar execução | Testes dos cálculos e das regras, revisão da equipe e demonstração do protótipo |

### 6.3 Casos mínimos de teste planejados

- Ativo saudável em trecho crítico continua em monitoramento.
- Ativo online com degradação recebe atenção e ação correspondente.
- Alarme crítico conhecido não é mascarado por dados incompletos.
- DAI acima do limite de tempo sem imagens recebe classificação crítica.
- Índices exatamente 50 e 80 são classificados nas faixas corretas; índices inválidos são rejeitados.
- Dados ausentes não geram índice artificial; regressão com menos de sete dias não gera previsão.
- Alteração de condição atualiza a fila sem duplicar recomendações obsoletas.
- Manutenção concluída atualiza cadastro e histórico, sem apagar ocorrências anteriores.

Antes de utilizar dados reais, será necessário calibrar pesos, limites de telemetria, fatores de criticidade, bônus de tendência, critérios de redundância e prazos de atendimento com especialistas e dados operacionais. Nenhum parâmetro experimental constitui SLA ou recomendação oficial da Motiva.

## 7. Conclusão

O CMA propõe uma abordagem que conecta monitoramento, organização de dados e manutenção orientada por risco. O índice de saúde resume a condição observada, as regras identificam situações que exigem atenção imediata, e a análise temporal indica possíveis tendências de degradação. A criticidade ajuda a transformar os diagnósticos em recomendações compatíveis com a operação rodoviária.

A principal contribuição desta Sprint é definir uma base explicável para o protótipo: o gestor pode compreender por que determinado ativo exige intervenção, quais informações sustentam a decisão e quais limitações ainda precisam ser consideradas. Na Sprint 2, essas propostas serão implementadas e avaliadas com dados simulados.

## 8. Referências

**Material do desafio:** FIAP / Motiva. *Enterprise Challenge 2026.2 — Sprint 1*, enunciado fornecido no portal acadêmico. Base de pesquisa: documento da equipe *Sprint 1 — Challenge Motiva — CMA*, de 28/11/2026.

1. ANTT. [Resolução nº 6.000, de 1º de dezembro de 2022](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=11107&cod_modulo=422&link=S&numeroAto=00006000&orgao=DG%2FANTT%2FMI&seqAto=000&tipo=RES&valorAno=2022). Segunda norma do Regulamento das Concessões Rodoviárias (bens, obras e serviços); trata, entre outros pontos, do sistema de gestão operacional e do inventário de bens da concessão.
2. ANTT. [Portaria SUROD nº 59, de 25 de agosto de 2026](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=9230&cod_modulo=623&numeroAto=00000059&orgao=SUROD%2FANTT%2FMT&seqAto=ATT&tipo=POR&valorAno=2026). Procedimento operacional padrão da SUROD para os sistemas de processamento, monitoramento e fiscalização de dados dos contratos de concessão rodoviária federal.
3. ANTT. [Centro Nacional de Supervisão Operacional — Rodovias](https://www.gov.br/antt/pt-br/assuntos/rodovias/cnso-rodovias). Monitoramento de rodovias concedidas por câmeras e alertas de detecção automática de incidentes.
4. FHWA. *Freeway Management and Operations Handbook*. [Chapter 15 — Detection and Surveillance](https://ops.fhwa.dot.gov/freewaymgmt/publications/frwy_mgmt_handbook/chapter15_02.htm); [Chapter 17 — Communications](https://ops.fhwa.dot.gov/freewaymgmt/publications/frwy_mgmt_handbook/chapter17.htm).
5. FHWA. [Chapter 10 — Traffic Incident Management](https://ops.fhwa.dot.gov/freewaymgmt/publications/frwy_mgmt_handbook/chapter10.htm).
6. Pacific Northwest National Laboratory (programa FEMP, U.S. Department of Energy). [O&M Best Practices — Maintenance Approaches](https://www.pnnl.gov/projects/om-best-practices/maintenance-approaches). Definição de manutenção corretiva (reativa), preventiva e preditiva.
7. NIST. [Five Simple Digital Applications That Are Changing Manufacturing](https://www.nist.gov/blogs/manufacturing-innovation-blog/five-simple-digital-applications-are-changing-manufacturing). Seção sobre manutenção preditiva.
8. IBM. [What's new in IBM Maximo Health 8.7, IBM Maximo Predict 8.7, and IBM Maximo Health and Predict - Utilities 8.5](https://www.ibm.com/docs/SS7PRM_cd/com.ibm.ah.doc/overview/whats_new_87.html). Documentação do produto.
9. SAP Help Portal. [Monitoramento do estado de ativos — SAP Asset Performance Management](https://help.sap.com/docs/SAP_APM/8c95dca44fda4d56a17f6494f421758d/100020990539425195769226c12e0333.html?locale=pt-BR). Regras, indicadores e alertas de monitoramento da condição.
10. Siemens. [Senseye Predictive Maintenance](https://www.siemens.com/pt-br/products/industrial-digitalization-services/senseye-predictive-maintenance/); [documentação de terminologia e Attention Index](https://developer.siemens.com/senseye/introduction/terminology.html).
11. Python Software Foundation. [Sorting Techniques](https://docs.python.org/3/howto/sorting.html).
12. Python Software Foundation. [bisect — Array bisection algorithm](https://docs.python.org/3/library/bisect.html).
13. Python Software Foundation. [heapq — Heap queue algorithm](https://docs.python.org/3/library/heapq.html).
14. Python Software Foundation. [statistics.linear_regression](https://docs.python.org/3/library/statistics.html#statistics.linear_regression).
15. Python Software Foundation. [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html).

*Links consultados em 01/12/2026. Diagramas, indicadores, parâmetros e dados simulados elaborados para o projeto acadêmico.*
