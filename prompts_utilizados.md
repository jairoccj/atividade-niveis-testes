# Prompts utilizados

## Prompt principal do trabalho

> Para o sistema “Motor de Matchmaking Distribuído e Ranqueado (Jogos Multiplayer)”, pesquisar, conceber e documentar as 13 abordagens dos quatro níveis clássicos de teste: unidade; integração Big Bang, Top-Down com stubs, Bottom-Up com drivers, fumaça e regressão; validação UAT, alfa e beta; sistema recuperação, segurança, estresse e desempenho. Para cada abordagem, incluir diagrama Mermaid cabível, explicação correlacionada, objetivo e defeitos procurados. Diferenciar rigorosamente stubs e drivers.

## Prompt específico de Bottom-Up

> Atue como arquiteto de software e engenheiro de testes sênior. Para a integração incremental Bottom-Up com Drivers em um Motor de Matchmaking Distribuído e Ranqueado, proponha três classes ou módulos atômicos da base, um módulo superior que os consome, o projeto de um Driver de Teste que opere antes do controlador principal e os defeitos de interface facilmente detectados.

## Prompt específico de recuperação

> Gere um diagrama de sequência Mermaid válido, com rótulos em português, mostrando a aplicação cliente fazendo uma requisição, o nó primário do banco sofrendo crash, o mecanismo de failover promovendo/redirecionando para a réplica secundária e a resposta chegando ao cliente sem necessidade de nova ação. Explicite retry idempotente e replicação síncrona para sustentar RPO zero.

## Prompts de revisão aplicados

> Revise a cobertura: devem existir exatamente 13 subseções, cada uma com ao menos um diagrama, descrição operacional, objetivo e defeitos visados.

> Revise a coerência conceitual: no Top-Down, o stub é passivo e substitui dependências inferiores; no Bottom-Up, o driver é ativo e substitui temporariamente o chamador superior.

> Revise os diagramas Mermaid quanto a identificadores, setas, participantes e correspondência entre nomes usados no texto e no desenho.

## Observação de transparência

Os prompts acima registram de forma organizada as instruções efetivamente utilizadas para produzir e revisar o estudo. O enunciado original completo foi preservado no histórico da atividade; aqui ele foi consolidado para evitar repetição e facilitar auditoria.

