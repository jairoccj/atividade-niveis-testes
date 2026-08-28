# Estratégias de teste para um Motor de Matchmaking Distribuído e Ranqueado

Estudo de caso de Verificação, Validação e Teste de Software (VVTS) para um sistema fictício que agrupa jogadores por habilidade, latência, região e composição de grupo, reserva um servidor de partida e notifica os clientes.

## Premissas e arquitetura de referência

O fluxo nominal é `ClienteJogo` → `ApiGateway` → `MatchmakingController` → `MatchOrchestrator`. O orquestrador grava um `TicketBusca` no `TicketStore`, consulta `RatingRepository` e `LatencyProbe`, publica o ticket na `FilaDistribuida`, pede ao `MatchWorker` que forme uma partida, reserva capacidade pelo `ServidorAllocator` e usa `NotificationService` para avisar os clientes.

O estudo usa os seguintes requisitos fictícios e mensuráveis:

- compatibilidade: diferença máxima inicial de 100 pontos de MMR, ampliada em 25 pontos a cada 10 segundos, limitada a 300;
- qualidade de rede: latência estimada de até 80 ms para a região escolhida;
- integridade: um jogador só pode possuir um ticket ativo e membros de uma mesma `Party` não podem ser separados;
- desempenho nominal: 2.000 solicitações de entrada por segundo, p95 de `POST /tickets` ≤ 200 ms e p99 ≤ 400 ms, com menos de 1% de erros;
- resiliência: RTO de failover do banco ≤ 3 s e RPO = 0 no cenário de replicação síncrona;
- aceitação: 95% das partidas devem ser formadas em até 30 s sob a carga nominal de homologação.

Esses valores são critérios didáticos, não padrões universais. Latência, taxa de erro, throughput e disponibilidade foram escolhidos como indicadores porque expressam a experiência do usuário; percentis evitam que a média esconda a cauda longa ([Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)). A distinção entre teste de componente, integração, sistema e aceitação segue o [ISTQB CTFL v4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf).

---

## 1. Teste de Unidade (Unit Testing)

### 1.1 Verificação de lógica atômica em componente isolado

#### Diagrama de classes

```mermaid
classDiagram
    class CalculadoraCompatibilidade {
        +calcularJanelaMMR(tempoEsperaSeg) int
        +jogadoresCompativeis(a, b, tempoEsperaSeg) boolean
        +calcularScore(a, b) double
    }
    class PerfilJogador {
        +String jogadorId
        +int mmr
        +int latenciaMs
        +String regiao
    }
    class TesteCalculadoraCompatibilidade {
        +janelaInicialEh100()
        +janelaCresceAte300()
        +rejeitaLatenciaAcimaDe80ms()
        +scoreEhSimetrico()
    }

    TesteCalculadoraCompatibilidade --> CalculadoraCompatibilidade : instancia diretamente
    CalculadoraCompatibilidade --> PerfilJogador : recebe valores
```

#### Explicação correlacionada

**Módulo sob teste:** somente `CalculadoraCompatibilidade`, sem banco, rede, relógio real ou fila. `TesteCalculadoraCompatibilidade` cria `PerfilJogador` com valores controlados e chama diretamente `calcularJanelaMMR`, `jogadoresCompativeis` e `calcularScore`.

Casos essenciais cobrem 0, 9, 10 e 80 segundos; diferenças de MMR 99, 100, 101, 299, 300 e 301; latências 79, 80 e 81 ms; e propriedades como `calcularScore(a,b) = calcularScore(b,a)`. O objetivo é provar a regra atômica rápida e deterministicamente. O teste revela erros de limite (`<` em vez de `<=`), arredondamento, crescimento incorreto da janela, falta do teto de 300, pesos errados e assimetria acidental. Não prova integração com persistência ou concorrência.

---

## 2. Teste de Integração (Integration Testing)

### 2.1 Integração Não Incremental (Big Bang)

#### Diagrama de componentes

```mermaid
flowchart LR
    T[Teste E2E Big Bang] --> A[ApiGateway real]
    A --> C[MatchmakingController real]
    C --> O[MatchOrchestrator real]
    O --> R[RatingRepository real]
    O --> P[LatencyProbe real]
    O --> S[TicketStore real]
    O --> Q[FilaDistribuida real]
    Q --> W[MatchWorker real]
    W --> AL[ServidorAllocator real]
    W --> N[NotificationService real]
    R --> DB[(Banco real de teste)]
    S --> DB
```

#### Explicação correlacionada

Todos os componentes reais são conectados de uma só vez. `Teste E2E Big Bang` chama o `ApiGateway`; `MatchmakingController` delega a `MatchOrchestrator`, que consulta `RatingRepository` e `LatencyProbe`, persiste pelo `TicketStore` e publica na `FilaDistribuida`. O `MatchWorker` consome os tickets, chama `ServidorAllocator` e `NotificationService`.

O teste prepara dez jogadores compatíveis e espera dez notificações com o mesmo `matchId`. O objetivo é verificar o encadeamento completo quando os módulos já existem. Revela contratos incompatíveis, configuração, serialização, transações e roteamento. A desvantagem diagnóstica é deliberada: se nenhuma notificação chegar, a causa pode estar em qualquer elo, e interações defeituosas podem mascarar umas às outras. Por isso Big Bang é aceitável para um marco tardio, mas arriscado como única estratégia.

### 2.2 Integração Incremental Top-Down (Descendente) com Stubs

#### Diagrama de classes

```mermaid
classDiagram
    class MatchmakingController {
        -IMatchOrchestrator orquestrador
        +criarTicket(SolicitacaoBusca) RespostaTicket
        +cancelarTicket(jogadorId) void
    }
    class IMatchOrchestrator {
        <<interface>>
        +entrarNaFila(solicitacao) TicketBusca
        +cancelar(jogadorId) void
    }
    class MatchOrchestratorStub {
        -ModoResposta modo
        +entrarNaFila(solicitacao) TicketBusca
        +cancelar(jogadorId) void
        +simularTimeout() void
        +simularConflito() void
    }
    class ApiGateway {
        +postTickets(json, token) HttpResponse
    }

    ApiGateway --> MatchmakingController : chama camada real
    MatchmakingController --> IMatchOrchestrator : depende do contrato
    MatchOrchestratorStub ..|> IMatchOrchestrator : stub injetado
```

#### Explicação correlacionada

O topo é integrado primeiro: `ApiGateway` e `MatchmakingController` são reais. Como a implementação inferior ainda não está disponível, `MatchOrchestratorStub` implementa `IMatchOrchestrator` e retorna respostas predeterminadas. O stub é dependência passiva: ele não inicia o teste; apenas responde às chamadas feitas pelo controlador.

Ao configurar `simularTimeout()` e `simularConflito()`, verifica-se se `criarTicket` traduz resultados em HTTP 504 e 409, preserva `correlationId`, valida o JSON e não expõe detalhes internos. Depois, o stub é substituído pelo `MatchOrchestrator` real e stubs podem descer para `TicketStore` e `FilaDistribuida`. O objetivo é validar cedo o fluxo de controle e os contratos vistos pelo cliente. Revela mapeamento incorreto de campos/status, chamadas ausentes ou duplicadas, tratamento incorreto de erro e inversão de dependência mal definida.

### 2.3 Integração Incremental Bottom-Up (Ascendente) com Drivers

#### Hierarquia proposta e diagrama de classes

```mermaid
classDiagram
    direction TB
    class MatchmakingController {
        +criarTicket(SolicitacaoBusca) RespostaTicket
    }
    class CandidateAssembler {
        -RatingRepository ratingRepository
        -LatencyProbe latencyProbe
        -TicketStore ticketStore
        +montarCandidato(jogadorId, regiao) Candidato
    }
    class RatingRepository {
        +buscarMMR(jogadorId) int
    }
    class LatencyProbe {
        +medir(jogadorId, regiao) int
    }
    class TicketStore {
        +salvarSeAusente(TicketBusca) boolean
        +buscarAtivo(jogadorId) TicketBusca
    }
    class CandidateAssemblerDriver {
        +main(cenario) ResultadoTeste
        +executarCaminhoFeliz()
        +executarTicketDuplicado()
        +executarLatenciaLimite()
    }

    MatchmakingController --> CandidateAssembler : futuro consumidor
    CandidateAssembler --> RatingRepository : módulo atômico 1
    CandidateAssembler --> LatencyProbe : módulo atômico 2
    CandidateAssembler --> TicketStore : módulo atômico 3
    CandidateAssemblerDriver --> CandidateAssembler : chama no lugar do controlador
```

#### Explicação correlacionada

**Hierarquia:** na base estão três módulos atômicos reais e irmãos: `RatingRepository` recupera MMR, `LatencyProbe` mede latência e `TicketStore` garante a unicidade do ticket. No nível imediatamente superior, `CandidateAssembler` consome os três e produz `Candidato`. O futuro `MatchmakingController` ainda não existe.

**Projeto do driver:** `CandidateAssemblerDriver` é um pequeno programa de teste ativo que imita exatamente a chamada futura do controlador. Ele deve:

1. subir banco e serviço de sondagem em contêineres de teste, aplicar esquema e semear jogadores conhecidos;
2. construir as implementações reais de `RatingRepository`, `LatencyProbe` e `TicketStore` com a mesma configuração de produção;
3. instanciar `CandidateAssembler`, chamar `montarCandidato(jogadorId, regiao)` e capturar retorno, exceção, gravações e logs correlacionados;
4. executar caminho feliz, jogador inexistente, timeout da sonda, latência exatamente 80 ms, ticket duplicado e duas chamadas concorrentes para o mesmo jogador;
5. falhar com asserções explícitas e limpar apenas os dados do cenário.

O driver deve ser descartável e não conter regra de negócio que possa “corrigir” a saída. Ao contrário do stub Top-Down, ele inicia chamadas; as dependências inferiores são reais. Quando `MatchmakingController` for implementado, substitui-se o driver pelo consumidor real e sobe-se um nível na integração.

O objetivo é comprovar, antes da existência do controlador, que os serviços inferiores colaboram conforme seus contratos e que `CandidateAssembler` compõe corretamente os resultados.

**Defeitos de interface detectados com facilidade:** a abordagem revela assinatura/tipo divergente (`String` versus UUID), ordem ou unidade errada (milissegundos versus microssegundos), `null` não tratado, exceção/erro mal traduzido, transação ou isolamento inadequado em `salvarSeAusente`, esquema/coluna incompatível, serialização, timeout, ciclo de vida da conexão, chamada duplicada e suposição incorreta sobre idempotência. Ela também localiza melhor a falha: primeiro valida cada módulo da base e só então o cluster formado com `CandidateAssembler`.

### 2.4 Teste de Fumaça (Smoke Testing)

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor Pipeline as Pipeline de implantação
    participant API as ApiGateway
    participant C as MatchmakingController
    participant Q as FilaDistribuida
    participant W as MatchWorker
    participant A as ServidorAllocator

    Pipeline->>API: GET /health/ready
    API-->>Pipeline: 200 pronto
    Pipeline->>API: POST /tickets (jogador sintético)
    API->>C: criarTicket(solicitação)
    C->>Q: publicar(ticket)
    Q-->>W: entregar(ticket)
    W->>A: reservarServidor(matchId)
    A-->>W: servidor reservado
    W-->>Pipeline: evento MatchFound observado
```

#### Explicação correlacionada

Após cada implantação, a `Pipeline de implantação` executa um conjunto curto e largo: readiness, criação de um ticket sintético, publicação/consumo e reserva de servidor. O jogador e o ticket possuem prefixo de teste e expiração automática. Passa somente se `/health/ready` responder 200 e `MatchFound` aparecer em até 15 s.

O objetivo é decidir rapidamente se a build é estável o bastante para testes aprofundados. Revela binário que não inicia, variável/segredo ausente, migração quebrada, dependência indisponível, rota errada e falha grosseira de mensageria. Não substitui testes funcionais exaustivos nem mede desempenho.

### 2.5 Teste de Regressão

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor Suite as Suite de regressão
    participant API as ApiGateway
    participant O as MatchOrchestrator
    participant S as TicketStore
    participant Q as FilaDistribuida

    par duas requisições concorrentes do mesmo jogador
        Suite->>API: POST /tickets (idempotency-key K)
    and
        Suite->>API: POST /tickets (idempotency-key K)
    end
    API->>O: entrarNaFila duas vezes
    O->>S: salvarSeAusente(jogadorId, K)
    S-->>O: criado / já existente
    O->>Q: publicar somente se criado
    O-->>Suite: mesmo ticketId nas duas respostas
    Suite->>Q: contar mensagens do jogador
    Q-->>Suite: exatamente 1
```

#### Explicação correlacionada

Este cenário nasce de um defeito corrigido: uma repetição de `POST /tickets` criava tickets duplicados. A `Suite de regressão` repete concorrentemente a mesma `idempotency-key K`; `TicketStore.salvarSeAusente` deve permitir uma criação, `MatchOrchestrator` deve publicar uma única vez e ambas as respostas devem expor o mesmo `ticketId`.

O objetivo é demonstrar que comportamentos antes aprovados continuam válidos após mudanças. A suíte combina esse teste específico com unidade, contratos e fluxos críticos selecionados por impacto. Revela reintrodução de duplicidade, perda de atomicidade, mudança incompatível no retorno, publicação duplicada e efeitos colaterais de refatoração. Diferentemente do smoke, é mais extensa e orientada ao histórico de riscos.

---

## 3. Teste de Validação (Validation Testing)

### 3.1 Critérios de Aceitação (User Acceptance Testing — UAT)

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor PO as Product Owner
    actor J1 as Líder da Party
    participant API as ApiGateway
    participant M as Motor de Matchmaking
    participant A as ServidorAllocator
    actor J2 as Membro da Party

    PO->>J1: fornece roteiro de aceitação
    J1->>API: buscarPartida(partyId, membros)
    API->>M: criarTicketDaParty(partyId)
    M->>M: selecionar oponentes e região
    M->>A: reservarServidor(matchId, região)
    A-->>M: endpoint do servidor
    M-->>J1: MatchFound(matchId, endpoint)
    M-->>J2: MatchFound(mesmo matchId, endpoint)
    J1-->>PO: confirma experiência aprovada
```

#### Explicação correlacionada

O UAT é conduzido pelo `Product Owner` e representantes dos usuários em homologação. Critério principal em formato Given/When/Then: **Dado** uma `Party` com cinco membros válidos e oponentes compatíveis, **quando** o líder solicitar partida sob carga nominal, **então** os cinco membros recebem `MatchFound` com o mesmo `matchId` e endpoint, ninguém é separado, a região possui latência estimada ≤ 80 ms e 95% das partidas são formadas em até 30 s.

Outros critérios verificam cancelamento por líder, reconexão e mensagem compreensível quando não há capacidade. O objetivo não é encontrar métodos internos defeituosos, mas validar que o produto atende à necessidade de negócio. Revela requisitos mal interpretados, fluxo confuso, regra de Party inadequada e resultado tecnicamente correto porém inaceitável ao jogador.

### 3.2 Teste Alfa (Alpha Testing)

#### Diagrama de componentes

```mermaid
flowchart LR
    QA[Jogadores internos e equipe de QA] --> FF[Feature Flag: coorte alfa]
    FF --> API[ApiGateway de homologação]
    API --> M[Motor de Matchmaking candidato]
    M --> FS[Servidor de partida controlado]
    M --> OBS[Logs, métricas e traces]
    FI[Injetor de falhas interno] -. atraso, perda e crash .-> M
    QA --> FB[Formulário de feedback]
    OBS --> TRI[Triagem da equipe]
    FB --> TRI
```

#### Explicação correlacionada

Funcionários e jogadores convidados usam a versão candidata em ambiente controlado, habilitada por `Feature Flag`. O `Injetor de falhas interno` introduz atraso, perda de mensagem e reinício enquanto `Logs, métricas e traces` permitem correlacionar a experiência relatada no `Formulário de feedback`.

O alfa combina roteiros exploratórios e missões planejadas: Party, cancelamento, reconexão, regiões distintas e expansão da faixa de MMR. O objetivo é descobrir problemas antes da exposição pública, com observabilidade e equipe de desenvolvimento disponíveis. Revela falhas de fluxo, mensagens ruins, condições raras, comportamento sob falha e lacunas de requisitos. Como o público e o ambiente são controlados, não representa toda a diversidade da produção.

### 3.3 Teste Beta (Beta Testing)

#### Diagrama de componentes

```mermaid
flowchart LR
    P[Jogadores externos voluntários] --> G[ApiGateway de produção]
    G --> F{Feature Flag por coorte}
    F -->|5% beta| B[Matchmaking versão candidata]
    F -->|95% controle| E[Matchmaking estável]
    B --> T[Telemetria anonimizada]
    E --> T
    B --> K[Kill switch e rollback]
    P --> R[Canal de feedback e reporte]
    T --> D[Painel comparativo]
    R --> D
```

#### Explicação correlacionada

Uma coorte consentida de jogadores externos usa a versão candidata em condições reais de rede, hardware, fuso e comportamento. A `Feature Flag por coorte` mantém um grupo de controle; `Telemetria anonimizada` compara tempo de espera, abandono, erro, qualidade da partida e p95/p99. O `Kill switch` interrompe a exposição se erro exceder 2% por cinco minutos ou se houver incidente de integridade/segurança.

O objetivo é validar generalização e percepção do produto fora do laboratório. Revela incompatibilidades ambientais, padrões de carga inesperados, vieses regionais, casos de uso emergentes e problemas de usabilidade. Beta não é experimento sem proteção: exige consentimento, minimização de dados, suporte, limite de exposição e rollback.

---

## 4. Teste de Sistema (System Testing)

### 4.1 Teste de Recuperação (Recovery Testing)

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor Cliente as Aplicação cliente
    participant API as API de Matchmaking
    participant Pool as Pool de conexões
    participant Primario as Banco primário
    participant Failover as Mecanismo de failover
    participant Replica as Réplica secundária

    Cliente->>API: POST /tickets
    API->>Pool: salvar ticket
    Pool->>Primario: INSERT do ticket
    Primario->>Replica: replicar WAL síncrono
    Replica-->>Primario: confirmação de persistência
    Note over Primario: Queda abrupta (crash)
    Pool--xPrimario: conexão interrompida
    Failover->>Primario: verificação de saúde falha
    Failover->>Replica: promover para novo primário
    Replica-->>Failover: promoção concluída
    Failover->>Pool: atualizar rota de escrita
    Pool->>Replica: repetir operação idempotente
    Replica-->>API: ticket persistido
    API-->>Cliente: 201 Ticket criado
```

#### Explicação correlacionada

Durante `POST /tickets`, o primário confirma o WAL na `Réplica secundária` e sofre crash antes da resposta. O `Mecanismo de failover` detecta a falha, promove a réplica e atualiza a rota do `Pool de conexões`. A API repete a operação com a mesma chave idempotente; por isso a resposta 201 chega ao cliente sem duplicar o ticket nem exigir nova ação do jogador.

O teste injeta `SIGKILL` no primário exatamente após a confirmação da réplica e mede do lado do cliente: resposta correta, RTO ≤ 3 s, RPO = 0, um único ticket e ausência de split-brain. Também reintegra o nó antigo como réplica, nunca como segundo primário. O objetivo é provar recuperação do sistema completo; revela timeout mal calibrado, retry não idempotente, perda de dado, pool com DNS/rota obsoleta, promoção lenta e split-brain. A documentação do PostgreSQL alerta que replicação streaming é assíncrona por padrão e que failover exige detecção/promoção externa e proteção contra dois primários ([replicação](https://www.postgresql.org/docs/current/warm-standby.html), [failover](https://www.postgresql.org/docs/18/warm-standby-failover.html)); portanto, sincronismo e orquestrador são premissas explícitas deste cenário.

### 4.2 Teste de Segurança (Security Testing)

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor Atacante as Cliente malicioso
    participant G as ApiGateway
    participant RL as RateLimiter
    participant Auth as TokenValidator
    participant C as MatchmakingController
    participant Q as FilaDistribuida
    participant Audit as Auditoria

    Atacante->>G: POST /tickets de outra conta
    G->>RL: verificar cota por conta e IP
    RL-->>G: permitido
    G->>Auth: validar assinatura, expiração e audience
    Auth-->>G: token válido para jogador A
    G->>C: pedido com jogadorId B
    C->>C: autorizar A sobre recurso B
    C->>Audit: registrar tentativa negada sem token
    C-->>Atacante: 403 resposta genérica
    Note over Q: nenhuma mensagem publicada
```

#### Explicação correlacionada

O teste usa uma conta atacante válida e tenta criar/cancelar ticket do jogador B (BOLA/IDOR), altera claims, reutiliza token expirado, envia payloads inválidos e excede limites. `TokenValidator` cuida de autenticidade; `MatchmakingController` ainda precisa autorizar o sujeito A sobre o recurso B. A negação deve retornar 401/403 coerente, produzir auditoria sem credenciais/tokens e não publicar na `FilaDistribuida`.

O objetivo é verificar confidencialidade, integridade, disponibilidade e eficácia dos controles, com autorização formal do ambiente. Revela autenticação/autorizações quebradas, escalada de privilégio, enumeração, injeção, abuso de recursos, segredos em logs e rate limit contornável. A metodologia pode organizar casos por autenticação, autorização, sessão, entrada, criptografia, lógica e API, categorias cobertas pelo [OWASP Web Security Testing Guide](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/00-Introduction_and_Objectives/).

### 4.3 Teste de Estresse (Stress Testing)

#### Diagrama de componentes

```mermaid
flowchart LR
    LG[Gerador de carga crescente<br/>2k → 5k → 10k req/s] --> G[ApiGateway]
    G --> LS{Load shedding}
    LS -->|aceitas| Q[FilaDistribuida]
    LS -->|excesso| E[429 + Retry-After]
    Q --> W[Pool de MatchWorkers]
    AS[Autoscaler] --> W
    M[Coletor de métricas] -. observa .-> G
    M -. observa .-> Q
    M -. observa .-> W
    F[Injetor de falhas] -. remove 30% dos workers .-> W
```

#### Explicação correlacionada

O `Gerador de carga` ultrapassa deliberadamente a capacidade: sobe de 2.000 a 10.000 req/s, mantém o pico, remove 30% dos `MatchWorkers` e depois volta a zero. Registram-se ponto de saturação, profundidade/idade da fila, CPU, memória, p99, erros, partidas duplicadas e tempo de recuperação.

O sistema passa se proteger a integridade, não entrar em falha cascata, rejeitar excesso de modo controlado com 429/`Retry-After` e voltar ao SLO em até cinco minutos após retirar a carga. O objetivo é encontrar o limite e o modo de falha, não provar a meta nominal. Revela vazamento de recursos, backpressure ausente, autoscaling tardio, retry storm, starvation, corrupção e recuperação incompleta. Testar além da capacidade e aplicar descarte gracioso de carga são práticas recomendadas para evitar cascatas ([Google SRE — práticas de produção](https://sre.google/sre-book/service-best-practices/)).

### 4.4 Teste de Desempenho (Performance Testing)

#### Diagrama de sequência

```mermaid
sequenceDiagram
    actor Carga as Gerador de carga nominal
    participant G as ApiGateway
    participant O as MatchOrchestrator
    participant Q as FilaDistribuida
    participant W as MatchWorker
    participant Obs as Métricas e traces

    loop 30 minutos a 2.000 req/s
        Carga->>G: POST /tickets
        G->>O: entrarNaFila
        O->>Q: publicar ticket
        Q-->>W: consumir ticket
        W-->>Carga: evento MatchFound
        G-->>Obs: latência e status HTTP
        W-->>Obs: tempo de fila e formação
    end
    Obs-->>Carga: p50, p95, p99, throughput e erro
```

#### Explicação correlacionada

Com ambiente, massa, versão e aquecimento fixos, o gerador mantém a **carga nominal**, não uma sobrecarga. Mede duas jornadas: criação de ticket e tempo até `MatchFound`. Critérios: throughput sustentado de 2.000 req/s; p95 de `POST /tickets` ≤ 200 ms; p99 ≤ 400 ms; erro < 1%; 95% dos matches em até 30 s; sem crescimento contínuo da fila ou memória.

O objetivo é estabelecer baseline, verificar SLO e detectar regressões entre versões. Revela consulta lenta, serialização cara, contenção de lock, pool subdimensionado, particionamento ruim e cauda longa. Os resultados incluem percentis, distribuição, configuração e intervalo de confiança; uma média isolada não basta. Diferentemente do estresse, este teste permanece dentro da capacidade prevista e responde “o sistema cumpre a meta?”, não “como ele quebra?”.

---

## Matriz de cobertura e diferenciação

| Abordagem | Objeto principal | Duplo/agente especial | Evidência de aprovação |
|---|---|---|---|
| 1.1 Unidade | `CalculadoraCompatibilidade` isolada | nenhum | regras e limites determinísticos |
| 2.1 Big Bang | sistema integrado de uma vez | componentes todos reais | partida e notificação ponta a ponta |
| 2.2 Top-Down | API e controlador superiores | **stub passivo** do orquestrador | contrato e tratamento do topo |
| 2.3 Bottom-Up | serviços de base + `CandidateAssembler` | **driver ativo** no lugar do controlador | interfaces inferiores integradas |
| 2.4 Smoke | build implantada | jogador sintético | fluxo crítico superficial em ≤ 15 s |
| 2.5 Regressão | comportamento antes aprovado | suíte automatizada | defeito corrigido não reaparece |
| 3.1 UAT | necessidade de negócio | usuários/PO | critérios Given/When/Then aceitos |
| 3.2 Alfa | versão candidata controlada | equipe interna + injetor | riscos pré-públicos triados |
| 3.3 Beta | versão candidata em produção limitada | coorte externa + feature flag | métricas e feedback reais aceitáveis |
| 4.1 Recuperação | sistema sob crash | injetor de falha + failover | RTO, RPO, unicidade e ausência de split-brain |
| 4.2 Segurança | controles e superfícies de ataque | cliente malicioso autorizado | ataques negados sem efeito colateral |
| 4.3 Estresse | sistema além do limite | gerador crescente + falhas | degradação controlada e recuperação |
| 4.4 Desempenho | sistema em carga nominal | gerador de carga + observabilidade | SLOs de percentil/throughput atendidos |

## Estratégia de execução

A ordem recomendada é: unidade a cada commit; integrações Bottom-Up e Top-Down durante a construção; regressão continuamente; smoke a cada deploy; Big Bang quando o ambiente completo estiver disponível; desempenho, segurança e recuperação antes da liberação; alfa, UAT e beta com gates de saída claros. A ordem não transforma um nível no outro: ela apenas reduz o custo de diagnóstico ao obter feedback mais específico primeiro.

## Referências

- [ISTQB — Certified Tester Foundation Level Syllabus v4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)
- [Mermaid — sintaxe de diagramas de classes](https://mermaid.js.org/syntax/classDiagram.html)
- [Mermaid — sintaxe de diagramas de sequência](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE — Production Services Best Practices](https://sre.google/sre-book/service-best-practices/)
- [PostgreSQL — Log-Shipping Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL — Failover](https://www.postgresql.org/docs/18/warm-standby-failover.html)
- [OWASP — Web Security Testing Guide](https://wstg.owasp.org/)
