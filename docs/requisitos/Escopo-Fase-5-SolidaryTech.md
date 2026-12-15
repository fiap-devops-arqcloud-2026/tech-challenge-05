# SolidaryTech | Escopo inicial do Hackathon Fase 5
**Versão 0.1 · 28/11/2026 · Pós Tech DevOps e Arquitetura Cloud**

TL;DR: este arquivo registra a proposta inicial de 2026-11-28. A retificação de 2026-12-15, no fim do documento, define a preparação offline e uma única janela AWS de deploy e gravação. Os números de SLO, SLA, RTO e RPO abaixo continuam propostas, ainda sujeitos a medição e aprovação.

Última atualização: 2026-12-15.

## Objetivo e fronteira da entrega

Em dois meses corridos, colocar os três microsserviços fornecidos em Kubernetes e demonstrar à diretoria da ONG quanto custa operar a plataforma, como a equipe identifica degradações e como recupera as doações após uma falha. O projeto é novo. A experiência do ToggleMaster com AWS e EKS serve de referência para a infraestrutura. O produto avaliado é a SolidaryTech.

| Serviço fornecido | Dependências do código-base | Prova funcional inicial |
|---|---|---|
| ngo-service · Flask · 8081 | PostgreSQL, banco ngo_db | Cadastrar uma ONG e consultar o registro. |
| donation-service · Go · 8082 | PostgreSQL, banco donation_db, e fila SQS | Criar uma doação fictícia, conferir o ID persistido e encontrar o evento correspondente na fila. |
| volunteer-service · Flask · 8083 | DynamoDB, tabela SolidaryTechVolunteers | Cadastrar um voluntário e conferir a persistência na tabela. |

O serviço de doações simula a aprovação do pagamento. Ele grava em PostgreSQL e envia o evento ao SQS de forma assíncrona. A resposta HTTP 201 comprova a gravação, mas a publicação pode falhar depois. Por isso, a demonstração deve acompanhar o mesmo ID no banco e na fila e contabilizar falhas de publicação separadamente.

## Frentes de trabalho e critérios de aceite

| Frente | Trabalho previsto | Evidência para considerar concluído |
|---|---|---|
| Fundação DevOps | Três Dockerfiles otimizados. Provisionar rede, EKS, bancos, mensageria e demais recursos via Terraform. GitHub Actions executa testes, SAST, SCA, scan e build das imagens. Argo CD aplica os manifestos versionados. | Acompanhar uma alteração desde o commit até a aplicação saudável. Guardar execução dos testes e scans, imagem publicada, resultado do Terraform e sincronização no Argo CD. Infraestrutura e deploy devem ser reproduzíveis pelo código. |
| Observabilidade e SRE | Prometheus e Grafana para métricas, Loki para logs e OpenTelemetry integrado ao APM. Instrumentar os três serviços. Criar painel dedicado aos SLOs das doações e ao consumo dos orçamentos de erro. | Exibir um trace de doação, correlacionar o ID com o evento e demonstrar a variação dos indicadores em um ensaio controlado. Registrar horários da falha, detecção e recuperação. |
| FinOps | Aplicar via Terraform as tags Project=SolidaryTech, Environment=Production e CostCenter=NGO-Core nos recursos que suportam tags. Comparar CPU e memória sob carga e ajustar requests/limits via GitOps. | Mostrar tags reais, gráficos antes/depois e commit do ajuste. Entregar forecast mensal por componente com região, volumes, horas, premissas e uma recomendação quantificada, como ajustar os nós após o teste de carga. |
| ITSM e AIOps | Selecionar APM com detecção automática de anomalias disponível na conta. Habilitar a função e preparar uma carga de referência. Definir quem responde e quem comunica. | Registrar a configuração e o resultado observado no ensaio. Documentar o ciclo de detecção, triagem, classificação, acionamento, comunicação às ONGs, mitigação, validação, encerramento e pós-incidente. |
| Segurança e recuperação | Proposta de opção A do enunciado. Usar Velero com bucket em região secundária para manifestos e volumes do cluster. Planejar cópias recuperáveis dos bancos externos e reconciliar os eventos de doação. Restringir permissões por serviço. | Entregar PCN executivo com responsáveis, gatilho de ativação, ordem de recuperação e comunicação. Restaurar em ambiente isolado, localizar a última doação recuperada, criar outra e verificar seu evento. Comparar RTO/RPO medidos com as metas. |

## Metas iniciais para validar nos ensaios

| Indicador | Definição proposta |
|---|---|
| SLI de sucesso e SLO | Pelo menos 99,9% das tentativas válidas de POST /donations recebem 201 em janela móvel de 30 dias. Medir na entrada, incluindo timeouts e falhas de infraestrutura. Excluir requisições inválidas de cliente identificadas. Orçamento de falhas de 0,1%. |
| SLI de latência e SLO | Pelo menos 95% das tentativas válidas recebem 201 em até 500 ms na mesma janela. Orçamento de 5% fora do alvo. Exibir tamanho da amostra e período observado desde o início da coleta. |
| SLA proposto para a ONG | Compromisso de 99,5% das tentativas válidas de doação concluídas por mês civil. Publicar apuração mensal e comunicar incidentes que afetem o recebimento de doações. Validar o compromisso com a equipe antes do pitch. |
| Continuidade das doações | Metas de partida de RTO até 2 h para retomar a criação de doações e RPO até 1 h para os registros. Validar frequência, disponibilidade regional das cópias e tempo de restauração. Registrar qualquer diferença encontrada. |
| Recuperação de incidentes | Repetir a mesma degradação em ensaios comparáveis, antes e depois do alerta e da automação de resposta. Registrar a duração de cada recuperação e calcular o MTTR com o número de ocorrências. |

## Sequência proposta em 2026-11-28 para os dois meses (histórico)

| Período | Marco verificável |
|---|---|
| Semana 1 | Reproduzir os três serviços, executar o teste de doação de ponta a ponta e registrar o primeiro conjunto de evidências. Definir responsáveis, teto de gastos e data oficial de entrega. |
| Semana 2 | Concluir imagens, testes e pipelines. Modelar a infraestrutura e revisar o primeiro forecast antes de provisionar. |
| Semana 3 | Provisionar a base via Terraform, publicar via Argo CD e reproduzir no cluster o teste da primeira semana. |
| Semana 4 | Instrumentar o caminho da doação, publicar o painel SRE e iniciar a coleta contínua de referência para SLOs e AIOps. |
| Semana 5 | Executar carga, ajustar requests/limits pelo GitOps e atualizar o forecast com os dados observados. |
| Semana 6 | Exercitar detecção de degradação, conduzir o incidente e registrar tempos e comunicação. |
| Semana 7 | Ensaiar restauração regional, conciliar doações e eventos e fechar o PCN com os valores medidos. |
| Semana 8 | Fechar lacunas de evidência, consolidar o PDF e gravar o pitch com a demonstração técnica integrada. |

## Primeiro item do backlog

**Como operador, quero provar que uma doação percorre a aplicação, o banco e a fila antes de implantar o cluster.**

1. Fixar a revisão do repositório-base e identificar as variáveis, os scripts SQL e as permissões AWS de cada serviço.
2. Subir PostgreSQL, aplicar os scripts de inicialização e configurar os serviços com a tabela e a fila de teste. Usar dados fictícios.
3. Cadastrar uma ONG e enviar POST /donations com seu ngo_id, amount e donor_name. Guardar o ID retornado, consultar a linha em donation_db e localizar a mensagem correspondente no SQS.
4. Registrar o resultado, a revisão e as evidências sem credenciais. Executar também o cadastro de voluntário. Usar esse roteiro como teste de fumaça após o primeiro deploy e a restauração.

## Entrega acadêmica

- **Repositório da equipe** com código, Terraform e tags, manifestos com requests/limits, pipelines DevSecOps e configuração GitOps.
- **Vídeo de até 20 minutos**. Planejar um pitch de 15 a 20 minutos com a demo integrada. Apresentar arquitetura, custo e PCN enquanto se mostram pipeline, Argo CD, Terraform/tags, traces, alertas, painel SRE e recuperação.
- **Relatório final em PDF** com nomes, RMs, usernames e links de repositório e vídeo. Reservar uma seção para cada frente, com imagens legíveis dos testes, indicadores, forecast, tags, ciclo de incidentes e PCN.
- **Decisões em aberto**. Confirmar calendário oficial, equipe, orçamento, regiões e acesso ao APM. O README lista ElastiCache entre os componentes de infraestrutura. Verificar o uso pretendido e o impacto no forecast antes de dimensioná-lo.

## Retificação operacional — 2026-12-15

O enunciado da FIAP (p. 2) define dois meses corridos para o Hackathon, mas não obriga que a infraestrutura fique ligada durante esse período. Por decisão do responsável pela conta em 2026-12-15, o deploy de recursos de consumo relevante e a gravação ocorrerão **em um único dia autorizado**. O quadro semanal acima permanece como registro da proposta inicial; suas semanas 3 a 7 não são janelas de AWS vigentes.

1. **Antes do dia AWS:** concluir e validar offline os componentes obrigatórios, incluindo observabilidade, SRE, FinOps, incidentes e DR; preparar dados fictícios, roteiro, critérios de verificação e plano de retorno. As imagens podem ser publicadas no ECR pelo CI, sem criar o cluster.
2. **No dia autorizado:** conferir o estado real da conta e os créditos por leitura; gerar e revisar planos Terraform salvos; obter autorização para cada apply; ligar NAT, EKS/RDS e aplicações com monitoramento; executar e gravar os fluxos, medições, alertas, rightsizing e recuperação; destruir os recursos de maior custo com planos revisados e autorização.
3. **Depois do dia:** consolidar vídeo e relatório, mostrando horários, fonte e duração de cada medição. Uma amostra de um dia não prova o cumprimento de um SLO em janela de 30 dias; separar claramente objetivo proposto e resultado observado. As metas numéricas desta versão ainda precisam de aprovação formal antes de serem tratadas como compromisso com as ONGs.

O código recebido não usa cache dedicado. ElastiCache fica fora da infraestrutura planejada até que uma necessidade real ou exigência da FIAP seja confirmada; incluí-lo sem uso consumiria créditos.

**Referências** · Enunciado FIAP “POSTECH - DCLT - Hackathon - Fase 5”, pp. 2–7. [Repositório oficial](https://github.com/dougls/hackathon-DCLT) · [Implementação do fluxo de doações](https://github.com/dougls/hackathon-DCLT/blob/main/donation-service/main.go).
