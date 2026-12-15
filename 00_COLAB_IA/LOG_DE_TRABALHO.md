# Log de trabalho

TL;DR: C0 e C1 concluídas; C2 validada e revisada; C3 com CI verde e imagens no ECR, faltando prova negativa dos gates; C4 com manifestos validados e overlay atualizado. Bootstrap e base aplicados segundo o registro de 2026-11-24. PR #2 mesclado em 2026-12-15, sete workflows verdes, `dev` avançada sobre a `main` sem perda. NAT/EKS/RDS/k8s aguardam a janela única autorizada.

Última atualização: 2026-12-15, Codex.

Formato: entrada nova no topo, sem apagar as anteriores. Cada entrada termina com "Estado p/ próximo agente". Horários em America/Sao_Paulo (UTC-03:00).

## 2026-12-15 20:04 (-03:00) — Codex — PR #2 mesclado, imagens verificadas e branches sincronizadas

Feito: aprovado o PR #2 para C0–C4 após sete workflows verdes no head `afa1735`; merge na `main` em `99497eb`, sem apagar `dev`. Os sete workflows do merge passaram, incluindo os três jobs de publicação no ECR e os três de atualização do GitOps. Leitura no ECR us-east-2 confirmou as imagens de `ngo`, `donation` e `volunteer` com a tag do merge. Os commits `8b178e4`, `62d2711` e `d55ebac` gravaram essa tag no overlay. `dev` avançada por `git merge --ff-only origin/main`, preservando o histórico desde o rebase anterior. O registro local original do Claude (`01f94bf`) está no histórico rebaseado como `5edb08d`, com o mesmo conteúdo. Documento de revisão criado e estado de README, dossiê, plano, pendências e ponteiros atualizado.
Decisões/Por quê: D-006 — merge commit no PR e sincronização por fast-forward, sem force-push ou exclusão de branch. D-019 — manter NAT, EKS, RDS, k8s e gravação para o dia único autorizado. O parecer aprova o trabalho de C0–C4, não as metas SRE/DR nem C5–C10.
Arquivos: `00_COLAB_IA/02_TRABALHO/REVISAO_PR_2_2026-12-15_v01.md`, `00_COLAB_IA/{LEIA-PRIMEIRO.md,LOG_DE_TRABALHO.md,PENDENCIAS_E_PROXIMOS_PASSOS.md,PLANO_DE_ACAO.md,DOSSIE_CONTEXTO.md}`, `README.md`, `.claude/CLAUDE.md`; `gitops/overlays/prod/kustomization.yaml` veio dos commits do robô na `main`.
Descobertas: documento acrescentado ao PR: `docs/requisitos/Escopo-Fase-5-SolidaryTech.md` (`01dbe35`, 2026-11-28); retificado em 2026-12-15 para a janela única, com SLO/SLA/RTO/RPO ainda propostos. F-003 e F-004 resolvidos antes do merge. Três imagens confirmadas no ECR pela AWS CLI; sem deploy no cluster nesta sessão. Fonte: PR #2, Actions, `aws ecr describe-images`, `git log` e testes locais de 2026-12-15.
Estado p/ o próximo agente: após commitar e enviar este handoff à `dev`, começar por PENDENCIAS e pelo parecer acima. Preparar offline C5–C9 e o roteiro da janela única; consultar AWS por leitura antes do dia marcado. Para cada apply/destroy, apresentar plano salvo e obter autorização específica (P-004). C5–C10 permanecem pendentes; metas SRE e RTO/RPO exigem decisão do usuário (P-006/P-007).

## 2026-12-15 19:53 (-03:00) — Codex — Correção F-004 verificada offline

Feito: `go mod verify`, `go vet` e `go test -race -cover -count=1` passaram em contêiner Go 1.27.5 (59,5% de cobertura); `govulncheck` v1.10.0 retornou 0 vulnerabilidades chamadas, mantendo 2 avisos em módulos requeridos cujas funções não são chamadas. O Compose reconstruiu as imagens com o Dockerfile atualizado e concluiu o fluxo ONG → doação → SQS e voluntários, incluindo `traceparent` e spans dos três serviços, sem `/health` nos traces. Varredura de segredos e `git diff --check` passaram.
Decisões/Por quê: a correção F-004 está pronta para CI: só a versão do módulo afetado e o patch do Go mudaram; nenhum handler ou contrato de negócio foi alterado. A aprovação do PR continua condicionada ao novo CI verde.
Arquivos: `services/donation-service/{Dockerfile,go.mod,go.sum,README.md}`, `docs/CI-CD.md`, `README.md`, `00_COLAB_IA/{DECISOES.md,PENDENCIAS_E_PROXIMOS_PASSOS.md,LOG_DE_TRABALHO.md}`.
Descobertas: o caminho de publicação na SQS continua funcional no ensaio local; o scan oficial do Go registra 0 vulnerabilidades alcançáveis após a atualização (fonte: saída do `govulncheck`, 2026-12-15).
Estado p/ o próximo agente: revisar e commitar o diff de F-004, enviar à `dev`, aguardar os 7 workflows do PR #2 no novo head e só mesclar quando todos estiverem verdes. Não executar apply/destroy AWS.

## 2026-12-15 19:51 (-03:00) — Codex — CI revelou vulnerabilidade corrigível no Go

Feito: commits de correção do teste Terraform e retificação documental enviados à `origin/dev` (`332bd4b`). O novo CI passou em Terraform, GitOps, Compose e serviços Python. O workflow de repositório falhou ao obter a imagem fixa do actionlint no Docker Hub (desafio de acesso), mas passou ao repetir somente o job via `gh`. O job SCA do donation falhou por GO-2026-7051; atualizado `golang.org/x/net` de v0.62.0 para v0.64.0 e o toolchain do Dockerfile de Go 1.27 para 1.27.5. `go mod tidy` manteve apenas a troca de `x/net`; `go test` e `go vet` locais passaram; `govulncheck` em contêiner Go 1.27.5 retornou 0 vulnerabilidades chamadas.
Decisões/Por quê: não mesclar com SCA vermelho. F-004 tem correção oficial em x/net v0.64.0 e biblioteca padrão Go 1.27.5, conforme https://pkg.go.dev/vuln/GO-2026-7051 (consultado em 2026-12-15). A atualização é mínima e não muda a regra de negócio.
Arquivos: `services/donation-service/{Dockerfile,go.mod,go.sum,README.md}`, `docs/CI-CD.md`, `README.md`, `00_COLAB_IA/{DECISOES.md,PENDENCIAS_E_PROXIMOS_PASSOS.md,LOG_DE_TRABALHO.md}`.
Descobertas: F-004: a vulnerabilidade estava em um caminho de chamada do cliente SQS; não era apenas dependência não utilizada. O erro do actionlint foi do registro externo, não de lint, pois o mesmo digest passou localmente e no rerun do CI.
Estado p/ o próximo agente: executar build e fluxo Compose com o Go 1.27.5 e x/net v0.64.0, rodar security-check e revisar diff, commitar e enviar o ajuste. Aguardar todos os checks do novo head verdes antes de decidir merge; não criar recursos AWS de maior custo.

## 2026-12-15 19:40 (-03:00) — Codex — Revisão offline, rebase e retificação da janela AWS

Feito: revisado o PR #2 contra o enunciado da FIAP (p. 2–7), o mapa de requisitos e os guias da Fase 4 (somente leitura). Conferidos 34 checks verdes e 6 ignorados, Variables presentes por nome e ausência de comandos de apply/deploy de cluster nos workflows. Testes offline: `security-check` limpo, actionlint e shellcheck limpos, `terraform fmt` limpo, 88/88 cenários Terraform em 10 pastas, Go test/vet verdes, Python 17/17 e 8/8, GitOps com 11 objetos válidos e Compose com tracing concluído (fluxo e spans dos três serviços). Corrigido o teste da base e rebaseada a `dev` local sobre `origin/dev`, preservando o commit do Claude e o documento de escopo remoto.
Decisões/Por quê: D-019 registra a decisão do usuário de preparar tudo offline e reservar NAT/EKS/RDS/k8s e gravação para um único dia autorizado, preservando créditos. O documento de escopo de 2026-11-28 fica íntegro como proposta inicial, com retificação datada sobre a janela única e as metas ainda não aprovadas. O PR só será mesclado depois do CI da nova revisão.
Arquivos: `terraform/base/tests/base.tftest.hcl` (commit local `0a6c1ae` após rebase); `README.md`, `AGENTS.md`, `.claude/CLAUDE.md`, `terraform/README.md`, `docs/requisitos/Escopo-Fase-5-SolidaryTech.md` e documentos de `00_COLAB_IA/` alterados para o handoff e a decisão D-019.
Descobertas: F-003 — `terraform test` carregava o `terraform.tfvars` local, com NAT desligado, e falhava no cenário do default ligado. Fixar `enable_nat_gateway = true` dentro do teste tornou os 9 cenários da base reproduzíveis sem alterar a configuração da AWS. O enunciado prevê dois meses para o projeto, mas não obriga infraestrutura ligada em várias janelas; uma amostra de um dia não prova SLO de 30 dias.
Estado p/ o próximo agente: revisar o diff documental, rodar a varredura de segredos, fazer commit curado e push na `dev`, aguardar os checks do novo head, então mesclar o PR #2 se todos estiverem verdes. Verificar as publicações no ECR e o overlay; sincronizar `dev` com `main` e fechar o handoff. Não executar apply/destroy AWS nesta sessão.

## 2026-12-15 19:25 (-03:00) — Codex — Revisão do PR #2 iniciada

Feito: iniciado o pedido do usuário de revisar o PR #2, sincronizar as branches sem perda, rodar testes offline e atualizar o projeto, sem aplicar recursos AWS. PR #2 conferido: aberto, mesclável, 34 checks concluídos com sucesso e 6 ignorados no commit `01dbe35`. Lido o documento de escopo adicionado à `origin/dev`; iniciada a conferência contra o enunciado da FIAP e a referência somente leitura da Fase 4.
Decisões/Por quê: nenhum merge antes de concluir revisão e testes. O usuário autorizou o merge se cabível; autorizou publicar imagens por CI, mas reservou o deploy de recursos de consumo elevado para uma única janela de gravação.
Arquivos: esta entrada acrescentada a `00_COLAB_IA/LOG_DE_TRABALHO.md`.
Descobertas: `dev` local e `origin/dev` divergem por um commit exclusivo de cada lado; as alterações locais anteriores de LOG e PENDENCIAS estão preservadas. O novo documento propõe SLO/SLA/RTO/RPO e uma sequência de oito semanas; verificar a compatibilidade com a janela AWS única antes de aprovar o PR.
Estado p/ o próximo agente: se a sessão for interrompida, continuar pela revisão do documento de escopo e dos workflows, executar testes offline, corrigir divergências documentais, preservar o commit local e a atualização remota, só então decidir o merge.

## 2026-12-15 18:27 (-03:00) — Codex — Leitura do projeto e conferência da retomada

Feito: lidos o protocolo, as pendências, o topo deste LOG, o plano, o dossiê, o README e as decisões relevantes. Conferidos o Git local e o PR #2 no GitHub. O PR permanece aberto; seus 7 workflows terminaram com sucesso e seus 40 checks são 34 success e 6 skipped. `git fetch origin` atualizou apenas a referência remota local. Nenhum merge, push, apply ou destroy foi executado.
Decisões/Por quê: mantida a sequência de publicação e sincronização da D-006. Como a pergunta do usuário foi uma análise para retomada, a publicação e a infraestrutura não foram alteradas. O documento de escopo novo contém metas propostas; P-006 e P-007 continuam sem aprovação registrada.
Arquivos: `00_COLAB_IA/LOG_DE_TRABALHO.md` e `00_COLAB_IA/PENDENCIAS_E_PROXIMOS_PASSOS.md` atualizados para o handoff.
Descobertas: `dev` local = `01f94bf`; `origin/dev` = `01dbe35`, com um commit exclusivo de cada lado. A mudança remota adiciona `docs/requisitos/Escopo-Fase-5-SolidaryTech.md` (2026-11-28); a local registra Variables e PR. O estado AWS atual não foi consultado nesta sessão [INCERTO]. Fontes: `git status`, `git log`, `git show` e GitHub PR #2 em 2026-12-15.
Estado p/ o próximo agente: começar pela seção "Retomada conferida em 2026-12-15" de PENDENCIAS. Revisar o documento de escopo e o diff do PR, preservar os dois commits divergentes, seguir a sequência autorizada de merge/CI/ECR e só depois planejar cluster/k8s com leitura atual da AWS e autorização específica (P-004). As duas atualizações de handoff desta sessão ficaram sem commit para não reiniciar os checks do PR.

## 2026-11-24 15:14 — Claude — Variables gravadas e PR #2 aberto (CI em andamento)

Pedido do usuário: "Sim, publicar". A pergunta era se eu publicava as imagens no ECR gravando as Variables, abrindo o PR `dev` → `main` e fazendo o merge com o CI verde.
Feito:
- Conferido antes:
  - a `main` não tem proteção nem rulesets;
  - Actions habilitado;
  - token padrão só de leitura (o job do robô declara `contents: write`);
  - `allow_auto_merge=false`, `allow_merge_commit=true` e `delete_branch_on_merge=false`.
- `bash scripts/github/set-repo-variables.sh` gravou `AWS_REGION`, `ECR_REGISTRY`, `AWS_ROLE_ARN`, `AWS_SELF_HEALING_ROLE_ARN` e `EKS_CLUSTER_NAME` às 18:12 UTC, conferido com `gh variable list`.
- [PR #2](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/pull/2) aberto da `dev` para a `main`. Ele ficou vinculado à sessão, com Auto-fix ligado pelo app, que avisa em falha de CI, conflito ou comentário.
- CI do PR às ~15:12: 12 checks verdes e 22 em andamento. O PR dispara os 7 workflows, porque o filtro de paths do `pull_request` olha o diff inteiro do PR.
Registro commitado só localmente: um push na `dev` agora reiniciaria todo o CI do PR.
Estado p/ próximo agente:
1. Com todos os checks do PR #2 verdes, rodar `gh pr merge 2 --merge` (nunca `--delete-branch`). O merge já foi autorizado pelo usuário.
2. Na `main`: conferir os 3 workflows dos serviços (job de publicação no ECR e commit do robô em `gitops/overlays/prod/kustomization.yaml`) e listar as imagens no ECR.
3. Sincronizar a `dev` com a `main`: rebase deste commit local sobre `origin/main` e push da `dev`.

## 2026-11-24 14:15 — Claude — Base aplicada na AWS (sem NAT)

Pedido do usuário: "Sim, aplicar a base".
Feito: `terraform -chdir=terraform/base apply base.tfplan` (14:09:11 → 14:10:19): `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.` Um plano gerado logo depois deu "No changes". Planos e texto do apply guardados em `02_TRABALHO/validacao-local-base-2026-11-24/` (ignorada).
Verificação (leitura na conta, us-east-2): 0 NAT Gateway e 0 EIP; VPC `10.0.0.0/16` com as 4 tags obrigatórias; endpoints de gateway S3 e DynamoDB `available`; ECR `solidarytech/{ngo,donation,volunteer}-service` com IMMUTABLE e scan no push; fila `solidary-donations` com SSE e redrive para `solidary-donations-dlq` depois de 5 recebimentos; tabela `SolidaryTechVolunteers` ACTIVE, PAY_PER_REQUEST, chave `volunteer_id`, SSE ENABLED e PITR ENABLED; role `solidarytech-github-ci` com trust `sub` = `repo:fiap-devops-arqcloud-2026@287716251/tech-challenge-05@1454212968:ref:refs/heads/main` e `aud` = `sts.amazonaws.com`; role `solidarytech-github-self-healing` criada.
Observação: o commit `9f11b97` levou só a matriz do plano, porque um script de atualização dos documentos falhou; o diário e as pendências entraram no commit seguinte.
Estado p/ próximo agente: bootstrap e base existem na AWS; cluster e k8s não. Próximo: gravar as Variables do repositório com `scripts/github/set-repo-variables.sh` (pede autorização; antes, `--dry-run` mostra o que seria gravado). Depois: PR `dev` → `main` (pede autorização) para os pipelines publicarem as imagens no ECR. Para usar a base, cada máquina precisa do `terraform/base/backend.hcl` e do `terraform.tfvars` locais (copiar dos `.example`, com o bucket e a conta reais).

## 2026-11-24 12:05 — Claude — Plano salvo da base gerado (aguardando autorização)

Feito: `terraform/base/backend.hcl` (cópia do bootstrap) e `terraform/base/terraform.tfvars` (conta real e `enable_nat_gateway = false`), ambos locais e ignorados; `init` com o backend S3 e `plan -out=base.tfplan` (somente leitura; o lock do S3 é criado e solto pelo próprio Terraform).
Resultado: `Plan: 36 to add, 0 to change, 0 to destroy.` Nenhum NAT Gateway nem EIP. Recursos: VPC, 6 sub-redes (2 públicas, 2 privadas, 2 de banco), route tables, Internet Gateway, endpoints de gateway S3 e DynamoDB, 3 ECR com lifecycle, fila e DLQ, tabela DynamoDB, DB subnet group e 2 roles com policies inline. Trust só para `repo:fiap-devops-arqcloud-2026@287716251/tech-challenge-05@1454212968:ref:refs/heads/main` com `aud` `sts.amazonaws.com`; o CI só tem ações de push e pull no ECR, e o self-healing só `eks:DescribeCluster`. Tags obrigatórias presentes. Texto do plano em `02_TRABALHO/validacao-local-base-2026-11-24/` (ignorada).
Estado p/ próximo agente: o plano `terraform/base/base.tfplan` está salvo, mas só vale enquanto nada mudar na conta e no código; na dúvida, gere de novo. Com a autorização do usuário: `terraform -chdir=terraform/base apply base.tfplan`, conferir as saídas e seguir a seção "Fase AWS" de PENDENCIAS (Variables do GitHub, PR para a `main`).

## 2026-11-24 11:50 — Claude — Bootstrap aplicado na AWS: primeiro recurso da Fase 5

Pedido do usuário: "Pode fazer o bucket s3. O e-mail é [informado no chat]. Quais os proximos passos? Caso seus creditos estejam perto de acabar nunca se esqueça de atualizar o projeto antes para que o proximo agente ou voce retome de onde parou." O e-mail não está no repositório: fica só em `terraform/bootstrap/terraform.tfvars` (local, ignorado pelo Git) e no AWS Budgets.
Feito:
- O plano anterior tinha o e-mail de exemplo, então foi refeito com o e-mail real: `Plan: 1 to import, 8 to add, 1 to change, 0 to destroy`, sem `must be replaced`, e o e-mail não aparece no texto (variável `sensitive`).
- `terraform apply bootstrap.tfplan` (11:38:53 → 11:39:59): `Apply complete! Resources: 1 imported, 8 added, 1 changed, 0 destroyed.`
- Etapa 2 do README do bootstrap: `backend.hcl` local gerado pelos outputs, `backend_override.tf` removido e `terraform init -migrate-state -force-copy -backend-config=backend.hcl` (o `-force-copy` responde "yes" à cópia do estado sem prompt). Plano seguinte: "No changes". Objeto `phase5/prod/bootstrap.tfstate` (21.845 bytes) no bucket.
- Desvio do README, para não apagar nada: as cópias locais (`terraform.tfstate`, os dois planos) foram movidas para `00_COLAB_IA/02_TRABALHO/validacao-local-bootstrap-2026-11-24/` (ignorada pelo Git), junto com o texto do plano e do apply.
- Nova regra do usuário registrada (D-018) no LEIA-PRIMEIRO, no AGENTS.md e no `.claude/CLAUDE.md`.
Verificação (leitura na conta, 11:45): bucket com versionamento Enabled, AES256, os 4 bloqueios públicos, `BucketOwnerEnforced` e policy negando `aws:SecureTransport = false`; tags `Project=SolidaryTech`, `Environment=Production`, `CostCenter=NGO-Core` e `ManagedBy=Terraform` no bucket e no provedor OIDC (a tag `fiap=fase4` saiu); Budget `solidarytech-mensal` com 50.0 MONTHLY COST, alertas ACTUAL 50/80/100 e FORECASTED 100, 1 assinante. Os `.terraform.lock.hcl` não mudaram.
Resolvido: a API do Budgets aceitou o filtro por tag ainda não ativada (era risco aberto na revisão da C2).
Estado p/ próximo agente: só o bootstrap existe na AWS. Próximo: gerar o plano salvo da base com `enable_nat_gateway = false` (`terraform/base/backend.hcl` e `terraform.tfvars` locais, a partir do `backend.hcl` do bootstrap e da conta) e pedir ao usuário a autorização do apply. A ordem completa da fase AWS está em PENDENCIAS, seção "Fase AWS".

## 2026-11-23 23:10 — Claude — Primeira execução do CI no GitHub: tudo verde

Feito:
- O push da C3 (`721b9bb`) travou por mais de 4 h no `git-credential-manager`: push que altera `.github/workflows/` exige o escopo `workflow`, e o gerenciador esperava uma autorização numa janela invisível. Encerrei só os processos daquele push (iniciados às 18:35) e refiz com o token do `gh` naquele comando, sem mudar a configuração (`git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push origin dev`). Chegou em segundos. Registrado no LEIA-PRIMEIRO.
- Primeira execução real dos workflows, num push na `dev`, com 7 execuções e todas `success`:
  - Terraform (verificação offline): 11 jobs ([run 45307505576](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307505576));
  - ngo-service, donation-service e volunteer-service (CI/CD): 5 jobs verdes cada (testes, lint, SAST, SCA, imagem), com "Publicar no ECR" e "GitOps" pulados, como esperado fora da `main` ([45307506028](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307506028), [45307505817](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307505817), [45307506022](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307506022));
  - GitOps (validação dos manifestos), Repositório (3 jobs) e Integração (Docker Compose) ([45307505676](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307505676), [45307505847](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307505847), [45307505662](https://github.com/fiap-devops-arqcloud-2026/tech-challenge-05/actions/runs/45307505662)).
- Matriz do plano: REQ-OBR-08, 09 e 31 em "execução no CI"; REQ-OBR-10 parcial (o push no ECR depende da infra).
Estado p/ próximo agente: C3 concluída. Próximo passo, que é do usuário (P-004): autorizar a fase AWS. Começa pelo plano do bootstrap (somente leitura, estado local com `backend_override.tf`), depois o apply do bootstrap e a migração do estado, depois a base com o NAT desligado, depois as Variables do GitHub e o PR para a `main`, que publica as imagens. O cluster só numa janela combinada. O e-mail dos alertas do Budget precisa de aprovação do usuário (dado pessoal).

## 2026-11-23 18:40 — Claude — C3 pronta e ensaiada; integração com a C4

Feito:
- Workflow `finalizar-c3-cicd` (`wf_a1547d2f-535`) concluído com os 2 agentes.
  - CI: conferiu e completou os 9 workflows, criou o `gitops-check.yml` e o job do robô do GitOps nos dois reutilizáveis (Kustomize 5.8.3 por digest, `--network none`, trava que só aceita mudança nas linhas `image`, 5 tentativas com rebase), alinhou o `docs/CI-CD.md` e fixou por digest as imagens do `scripts/gitops/validate.sh`.
  - Ensaio: cada gate rodado localmente nas versões do CI, com três correções (`defer func() { _ = rows.Close() }()` no donation, W391 no ngo e o pylint com as dependências instaladas) e as configurações `.golangci.yml`, `.flake8`, `.pylintrc` e `.trivyignore` (só comentários).
- Integração pelo orquestrador:
  - `--ignorefile ''` nos dois relatórios do Trivy de cada reutilizável (sem isso, o Trivy lê o `.trivyignore` do diretório atual por padrão e um CVE aceito sumiria do relatório; a flag foi testada no Trivy 0.76.2).
  - README principal, AGENTS.md (comando do `validate.sh` e link para os comandos de reprodução), `terraform/README.md` (a varredura de segredos já vê arquivos novos) e `gitops/README.md` (link para como voltar uma versão).
Verificação (local, 2026-11-23): actionlint 1.7.12 nos 9 workflows, sem achados; `scripts/gitops/validate.sh` verde (11 objetos; kubeconform 11/11; kube-linter e shellcheck sem achados); `security-check` limpo; Compose 13/13 depois das correções de lint. Relatado pelo ensaio: Go com 14 testes e 59,5% de cobertura com `-race`, golangci, gosec e govulncheck verdes; ngo 17 e volunteer 8 testes; flake8 0, pylint 9,47 e 9,x, bandit 0, pip-audit 0, Trivy fs 0; robô simulado com 132 conferências e 0 falhas.
Não feito: nenhuma execução no GitHub ainda (acontece com o push deste commit na `dev`); Variables do repositório (dependem do apply da base e de autorização); prova de barreira derrubando (roteiro no `docs/CI-CD.md`).
Estado p/ próximo agente: conferir a primeira execução dos workflows no GitHub depois do push (`gh run list --branch dev`) e corrigir o que falhar no runner Linux. Em seguida, pedir ao usuário a autorização do primeiro plano na AWS (P-004): bootstrap com o `backend_override.tf` local, como no `terraform/bootstrap/README.md`.

## 2026-11-23 13:40 — Claude — Revisão da C2 concluída e correções aplicadas

Feito:
- Workflow `wf_c7818595-765` concluído: 3 revisores (resultado em cache) e o verificador. 18 achados: 1 ALTA, 3 MÉDIAS e 14 BAIXAS. 15 foram CONFIRMADOS e corrigidos em 31 arquivos de `terraform/`, quase todos de documentação e testes. 1 ficou INCERTO: a retenção de backup do RDS no plano FREE, que a documentação oficial não esclarece; fica 7 dias e o README do `cluster` documenta a troca para 1.
- Decisões do orquestrador aplicadas (D-017): bucket `-an` com `prevent_destroy` (o destroy final usa um `state_bucket_override.tf` local, ignorado pelo Git); `PullOnly` nos nós; `state_bucket` validado pelo sufixo `-<conta>-<região>-an`.
- Addons do EKS 1.37 conferidos por leitura em us-east-2: os 5 existem (`metrics-server` v0.9.1-eksbuild.2).
- README principal atualizado: estado das camadas e árvore com `terraform/` e `gitops/`. Contrato da C2 com uma segunda retificação.
Verificação: relatório do verificador com `fmt -check` limpo, `validate` verde nas 10 pastas, 88 cenários de `terraform test` e 0 falhas, e `security-check` limpo. Reexecução independente da suíte pelo orquestrador registrada no commit.
Pendências que a revisão deixou para as camadas seguintes:
- C3: checagem estática de `default_tags` nos 4 `providers.tf` e de `node_tags` no cluster; `id-token: write` só nos jobs que assumem role, e sem `environment:` neles (mudaria o subject do OIDC).
- C5/C6: StatefulSets com `persistentVolumeClaimRetentionPolicy.whenDeleted: Delete`.
- C8: o RBAC do self-healing não pode ler Secrets (o `db-schema` tem a senha mestre), criar Pods ou Jobs, nem fazer patch livre em Deployments.
- Primeiro apply: o Budget usa campos obsoletos na API (`CostFilters`/`CostTypes`), e não se sabe se a API aceita filtrar por tag ainda não ativada.
- Leitura estrita do REQ-OBR-03: o provedor OIDC nasceu no console na Fase 4 e é adotado por import; recriá-lo pelo código seria decisão do usuário.
Estado p/ próximo agente: commitar as correções da revisão (só `terraform/` e os documentos), aguardar a finalização da C3 (`wf_a1547d2f-535`) e seguir o plano: validações gerais, commit da C3, CI no GitHub e autorização do primeiro plano na AWS.

## 2026-11-23 13:00 — Claude — Retomada depois do limite de uso

Feito:
- C4 commitada e enviada (`61ba960`).
- Revisão da C2 (`wf_c7818595-765`): os três revisores terminaram e o resultado ficou em cache no journal; o verificador parou no limite de uso. Ele foi retomado com `resumeFromRunId` às 12:55, e só ele roda.
- C3 (`wf_476ffd4c-f67`): os três agentes pararam no limite de uso, mas deixaram em disco `_ci-go.yml`, `_ci-python.yml`, os três chamadores, `terraform-check.yml`, `compose-integration.yml`, `repo-check.yml`, `set-repo-variables.sh`, `docs/CI-CD.md`, `.trivyignore` e as configurações de lint. As notas em `scratchpad/c3/` registram SHAs, versões, digests e decisões.
- Novo workflow `finalizar-c3-cicd` (`wf_a1547d2f-535`), com 2 agentes em paralelo e donos de arquivos separados: (1) completar e conferir os workflows, criar `gitops-check.yml`, acrescentar o job do robô que grava a tag no overlay e alinhar `docs/CI-CD.md`; (2) rodar localmente cada gate exatamente como os workflows definem e corrigir os achados nos serviços. Achados já conhecidos: errcheck em `donation-service/main.go` (`defer rows.Close()`), W391 no fim de `ngo-service/app.py` e pylint sem as dependências instaladas.
Estado p/ próximo agente: aguardar os dois workflows. Depois, conferir o resultado deles e rodar de novo as validações: Terraform offline (10 pastas), `scripts/gitops/validate.sh`, `scripts/test-compose.sh`, testes dos serviços, actionlint e `security-check.sh`. Em seguida, commitar a C2 revisada e a C3, conferir a primeira execução do CI no GitHub e pedir ao usuário a autorização do primeiro plano na AWS (P-004). Se um workflow cair de novo, retomar com `resumeFromRunId`: o que terminou fica em cache.

## 2026-11-22 22:00 — Claude — Retomada: C2 revisão e C3 relançadas; C4 validada

Pedido: o usuário pediu para retomar o trabalho.
Feito:
- Revisão da C2 (`wf_c7818595-765`) e C3 (`wf_476ffd4c-f67`) relançadas às 21:54. Os agentes leem o progresso salvo em `scratchpad/revisao-c2/` e `scratchpad/c3/`, que sobreviveu à parada.
- C4: `scripts/gitops/validate.sh` e `gitops/.kube-linter.yaml` escritos. Duas correções vieram do kube-linter: `unhealthyPodEvictionPolicy: AlwaysAllow` no PDB e `ttlSecondsAfterFinished` no Job. Também o `gitops/README.md`, com a divisão de donos entre GitOps e Terraform.
- Varredura de segredos: o ID da conta só é aceito no formato `<conta>.dkr.ecr.` dentro de `gitops/`. Testado com amostras falsas: o overlay passa; o mesmo endereço fora de `gitops/` e um ID solto dentro dele reprovam.
Verificação (local, 2026-11-22):
- `bash scripts/gitops/validate.sh`: cópias de SQL idênticas; 11 objetos renderizados pelo Kustomize 5.8.3; nenhum objeto do Terraform no GitOps; kubeconform estrito 11/11 válidos (schemas 1.34.12); kube-linter sem achados; shellcheck sem achados.
- `apply.sh` contra `postgres:17.12-alpine3.24`, com mestre não superusuário (`CREATEROLE CREATEDB`, como no RDS). 1ª execução: usuários, bancos, tabelas e seed (2 ONGs). 2ª execução: idempotente e com a senha do `ngo_app` trocada; a conexão pela rede já usou a senha nova. `ngo_app` recusado no `donation_db` ("does not have CONNECT privilege"); tabelas com dono `ngo_app`. A conferência da senha antiga por `127.0.0.1` não vale, porque a imagem oficial dá trust para conexões locais.
Não feito: workflow `gitops-check` e o job do CI que grava a tag no overlay (esperam a C3, para não disputar `.github/workflows/`); teste do gerador de tráfego no Compose (a C3 usa o Compose e as mesmas portas agora).
Estado p/ próximo agente: aguardar os dois workflows. Depois, integrar os resultados: correções da revisão da C2, a C3, o `gitops-check` e o job de tag; rodar de novo as validações (Terraform offline, `validate.sh`, `test-compose.sh` e os gates da C3); commitar e pedir ao usuário a autorização do primeiro plano na AWS (P-004).

## 2026-11-22 17:00 — Claude — Parada por limite de uso: C2 no GitHub, C3 e C4 em andamento

Feito:
- Commit `5c9d9c0` (C2 validada offline) enviado: `origin/dev = 5c9d9c0`.
- Revisão da C2 e C3 relançadas às 16:32 e PARADAS às ~17:00 pelo orquestrador (limite de uso da conta). O progresso dos revisores e dos agentes da C3 ficou em `scratchpad/revisao-c2/*.md` e `scratchpad/c3/*.md`, fora do repositório, e pode ter sido apagado se o scratchpad for limpo. O verificador da C2 não chegou a rodar: `terraform/` continua igual ao commit `5c9d9c0`.
- C4 iniciada à mão, NÃO commitada e AINDA NÃO validada: `gitops/base/` (Deployments, Services e PDB dos 3 serviços, Job `db-schema` como hook PreSync com `apply.sh` e cópias de `services/*/db/init.sql` em `sql/`, gerador de tráfego com `curlimages/curl:8.23.0`) e `gitops/overlays/prod/` (tags marcadoras até a primeira publicação).
- Decisão da C4, testada: o ID da conta fica no overlay (registro do ECR), gravado só pelo robô do CI. Um override só de nome no `kustomize edit set image` APAGA a tag (testado com o kustomize 5.8.3, o mesmo do ArgoCD 3.6.2), então não dá para tirar o registro do Git.
- Conferidos: UID/GID 100/101 do curl e 70/70 do postgres; imagens `ghcr.io/yannh/kubeconform:v0.8.0`, `stackrox/kube-linter:v0.8.3` e `koalaman/shellcheck:v0.11.0` existem; os schemas do kubeconform só vão até o Kubernetes 1.34.12.
Arquivos fora do Git: parciais da C3 (`.github/workflows/terraform-check.yml`, `compose-integration.yml` e `repo-check.yml`, `scripts/github/set-repo-variables.sh`, `services/donation-service/.golangci.yml`) e toda a pasta `gitops/`.
Estado p/ próximo agente:
1. Relançar a revisão da C2 (script `revisar-c2-terraform`) e a C3 (script `implementar-c3-cicd`). Os dois leem os arquivos de progresso, se existirem.
2. C4: escrever `scripts/gitops/validate.sh` (cópias de SQL idênticas; nenhum Namespace, Secret, ServiceAccount, StorageClass nem ConfigMap `aws-endpoints` em `gitops/`; build com o kustomize 5.8.3; kubeconform `-strict` com schemas 1.34.12; kube-linter com exceção justificada para `non-existent-service-account`, porque as ServiceAccounts vêm do Terraform; shellcheck nos dois scripts). Acrescentar à varredura de segredos a exceção `<12 dígitos>.dkr.ecr.` só em `gitops/`. Depois disso, o workflow `gitops-check` e o job do CI que grava a tag no overlay.
3. Só então commitar a C3 e a C4 e pedir ao usuário a autorização do primeiro plano na AWS (P-004).

## 2026-11-22 16:40 — Claude — Workflows derrubados por falha de rede; C2 salva em commit

Feito:
- Os workflows de revisão da C2 e de implementação da C3 terminaram sem resultado: todos os 7 agentes falharam com `API Error: Can't reach the API server (ENOTFOUND)`, uma falha de DNS. Eles já tinham parado às ~07:03 de 2026-11-21 e sido reiniciados às 11:20. A rede foi conferida às 16:30 de 2026-11-22: GitHub, registro do Terraform e PyPI responderam.
- Nenhum arquivo de `terraform/` mudou depois da validação de 2026-11-21 06:44 (conferido por data de modificação): o verificador da revisão não chegou a corrigir nada.
- A C3 deixou arquivos parciais: `.github/workflows/terraform-check.yml`, `compose-integration.yml` e `repo-check.yml`, `scripts/github/set-repo-variables.sh` e `services/donation-service/.golangci.yml`. Eles ficaram FORA deste commit, como ponto de partida da nova tentativa; os workflows dos serviços (`_ci-go.yml`, `_ci-python.yml` e os chamadores) não chegaram a ser escritos.
- Commit local da C2 validada offline (91 arquivos de `terraform/`, docs da C2 e a varredura de segredos ampliada), para que nada se perca se a rede cair de novo e para que as correções da revisão apareçam num diff próprio.
Estado p/ próximo agente: relançar a revisão da C2 (três frentes e o verificador) e a C3 a partir dos parciais. Os workflows agora gravam o progresso em `scratchpad/revisao-c2/` e `scratchpad/c3/`, fora do repositório; se caírem de novo, esses arquivos guardam os achados já feitos. Depois: rodar de novo a validação offline, commitar as correções e a C3 e pedir ao usuário a autorização do primeiro plano na AWS (P-004).

## 2026-11-21 06:55 — Claude — C2 em andamento: Terraform escrito e validado offline

Pedido: o usuário respondeu "Sim, seguir" à pergunta de seguir para a C2 começando por leituras na conta AWS com o perfil `default`.
Feito:
- Leituras somente de leitura na conta (2026-11-20 ~22:10): [LEITURA_AWS_C2](02_TRABALHO/LEITURA_AWS_C2_2026-11-20_v01.md). Conta limpa; provedor OIDC do GitHub existente; EKS 1.37 padrão; cota de 16 vCPU; US$ 126,41 de crédito; PostgreSQL 17.11; tipos elegíveis ao plano FREE. Política `AmazonEC2ContainerRegistryPullOnly` conferida (2026-11-21).
- Versões atuais conferidas nos registros: aws 6.73.0, kubernetes 3.5.0, helm 3.3.0, random 3.9.1, módulo VPC 6.8.0, charts argo-cd 10.18.2 (v3.6.2) e argocd-apps 2.0.8. Subject OIDC imutável do repositório conferido na API do GitHub.
- Contrato entre as raízes: [DESENHO_C2_TERRAFORM](02_TRABALHO/DESENHO_C2_TERRAFORM_2026-11-20_v01.md) (D-017).
- Workflow de implementação (3 agentes em paralelo + 1 de integração, ~8,7 h): `terraform/bootstrap`, `base`, `cluster`, `k8s` e os módulos `ecr`, `messaging`, `iam-ci`, `eks`, `rds` e `irsa`, adaptados da Fase 4, com README por raiz e `terraform/README.md`.
- `scripts/security-check.sh` passou a varrer também arquivos novos ainda não adicionados (`git grep --untracked`, `ls-files --others --exclude-standard`) e IDs de conta de 12 dígitos (permitidos só 000000000000 e 123456789012, do Moto). Testado com amostras falsas num repositório descartável.
Verificação (offline, 2026-11-21): `fmt -check` limpo; `init -backend=false` e `validate` verdes nas 10 pastas; `terraform test` com 83 cenários e 0 falhas; nenhuma divergência de nome entre produtores e consumidores de remote state; varredura de segredos limpa nos 91 arquivos novos.
Decisões do orquestrador sobre o que os agentes deixaram em aberto (D-017): bucket de estado no namespace regional da conta (`-an`) com `prevent_destroy`; nós com `PullOnly`; DynamoDB mantém a chave gerenciada; retenção de backup do RDS de 7 dias a confirmar na documentação (a Fase 4 usou 1 dia nesta conta FREE).
Em andamento: workflow de revisão adversarial (segurança e IAM; correção na AWS; FinOps, requisitos e docs) e um verificador que refuta ou confirma cada achado, aplica as decisões acima e as correções confirmadas e reroda os testes. Ele só altera `terraform/`.
Não feito: nenhum `plan` ou `apply` com backend; nada adicionado ao Git nesta camada.
Estado p/ próximo agente: se a revisão já terminou, conferir o resultado dela (relatório do verificador) e rodar de novo `fmt -check`, `validate` e `test` nas 10 pastas antes do commit. Depois, commit curado da C2 (arquivo por arquivo, incluindo os 10 `.terraform.lock.hcl`, sem as pastas `.terraform/`) e push na `dev`. O primeiro `plan` real só com autorização do usuário (P-004), começando pelo bootstrap com o `backend_override.tf` local descrito em `terraform/bootstrap/README.md`.

## 2026-11-20 21:50 — Claude — C1 concluída: serviços e contêineres

Feito:
- `donation-service`: `go.mod` corrigido (F-001) e `go.sum` gerado; `pgx` v5.13.0, `x/crypto` 0.59.0, OpenTelemetry 1.47.0 (D-016). `telemetry.go`: logs JSON com `trace_id`, tracing opt-in, desligamento gracioso. `sqs.go`: span PRODUCER com `traceparent` nas MessageAttributes (D-013). `main.go` com mudanças mínimas e `App.routes()`. 14 testes (go-sqlmock e SQS falsa).
- `ngo-service` e `volunteer-service`: dependências atualizadas (F-002, D-016); `telemetry.py` (logs JSON e spans de Flask, psycopg2 e botocore); `RealDictCursor` no pool. 17 e 8 testes (pool falso e Moto).
- Dockerfiles multi-stage com UID 10001, `.dockerignore` em lista de permissão, `pip` removido do runtime Python e atualizações de segurança do sistema aplicadas no build.
- `docker-compose.yaml` (PostgreSQL 17 com os dois bancos e os schemas do coordenador, Moto com fila e tabela, três serviços com healthcheck), `docker-compose.otel.yaml` (Collector local), `compose/`, `.env.example`, `scripts/integration/test_fluxo.py` e `scripts/test-compose.sh`.
- READMEs dos três serviços; README principal com a execução local; AGENTS.md com os comandos.
Verificação (local, 2026-11-20):
- `go vet` e `go test`: 14/14. O `-race` exige cgo e não roda neste Windows; fica para o CI Linux.
- `pytest` em `python:3.13-slim`: ngo 17/17, volunteer 8/8.
- `scripts/test-compose.sh`: 13/13 verificações. Com `WITH_OTEL=1`: 14/14 (inclui o `traceparent` na mensagem), spans dos três serviços no Collector e `/health` fora dos traces.
- Spans vistos no Collector: ngo (SERVER `GET/POST /ngos`, CLIENT `INSERT`/`SELECT`) e donation (SERVER `GET/POST /donations`, CLIENT `INSERT`/`SELECT donations`, PRODUCER `send solidary-donations`). Volunteer confirmado pelo `service.name`; os nomes dos spans dele não entraram na extração porque o lote ainda não tinha sido exportado. Daí a espera com tentativas no script.
- Trivy 0.76.2 (HIGH e CRITICAL, `ignore-unfixed=false`): **CRITICAL 0 nas três imagens**. Donation: HIGH 0. Ngo e volunteer: HIGH 47 cada, todos de 18 pacotes do Debian 13 sem correção publicada; nenhum HIGH com correção. Antes das correções havia: `pgproto3/v2` (HIGH sem correção no pgx v4), resolvido com o pgx v5; `msgpack` e `pkg_resources` embutidos no pip, resolvidos removendo o pip; e `zlib1g` com correção, resolvido pela atualização do sistema no build.
- Imagens com usuário 10001:10001; tamanhos 59 MB (donation), 226 MB (ngo) e 264 MB (volunteer).
- Diff dos serviços revisado contra `80a967f`: mudaram logs, telemetria, `RealDictCursor` no pool, desligamento e driver. SQL, validações, status e payloads ficaram iguais.
Achados: F-001 (`go.mod` inválido) e F-002 (Flask 2.2.2 incompatível com Werkzeug 3), registrados no DOSSIE.
Não feito: lint e SAST (gosec, golangci-lint, flake8, pylint, bandit) ficam para a C3; nenhuma operação AWS.
Estado p/ próximo agente: C2. Começar pelas leituras na conta listadas em PENDENCIAS; elas precisam do perfil da AWS CLI (P-004). Escrever as quatro raízes e validar offline (`fmt`, `validate`, `test`) antes de pedir qualquer apply. O Compose fica como referência dos nomes da fila (`solidary-donations`), da tabela e dos bancos.

## 2026-11-20 21:15 — Claude — C0 concluída: fundação do repositório e colaboração

Pedido: montar o projeto inteiro, só com os obrigatórios do mapa, com boas práticas de arquitetura cloud e DevOps, tudo comentado e documentado, mantendo o projeto atualizado para o Codex retomar a qualquer momento; trabalhar em camadas; não inventar dados e perguntar o que bloquear.
Feito:
- Respostas do usuário registradas em DECISOES (D-001 a D-015), com citação literal: conta da Fase 4 em modo liga/desliga; New Relic e Slack reaproveitados e PagerDuty em conta nova; DR pela Opção A (Velero); fluxo dev → PR → main como na Fase 4; README do coordenador movido para `docs/enunciado/`; Budget de US$ 50/mês. Escolhas técnicas do agente registradas para veto (D-009 a D-015).
- PR #1 (guias de estudo e mapa) já estava mesclado na `dev` pelo usuário (`4a6ef6b`); trabalho seguiu na `dev`.
- Commit `80a967f`: serviços e README do coordenador sem alterações (README movido byte a byte; SHA-256 `398fe05a…757e8756` antes e depois; HEAD do repositório oficial ainda `79f5c20`).
- Criados: `AGENTS.md`, `.claude/CLAUDE.md`, `00_COLAB_IA/` (LEIA-PRIMEIRO, PLANO_DE_ACAO com matriz dos 47 obrigatórios, PENDENCIAS, LOG, DECISOES, DOSSIE, ORGANIZACAO), `02_TRABALHO/MAPEAMENTO_BASE_FASE4_2026-11-20_v01.md` (gerado do workflow de leitura da Fase 4: 4 leitores + cruzamento), README do projeto, `docs/enunciado/README.md`, `.gitignore`, `.gitattributes`, `.editorconfig`, `SECURITY.md` e `scripts/security-check.sh`.
Verificação: `git check-ignore` confirma `.env`, `*.tfstate`, `*.tfplan`, `backend.hcl`, `*.tfvars`, kubeconfig e `*.pem` ignorados, e os `*.example` versionáveis; `security-check.sh` sem achados; mapeamento sem IDs de conta, e-mails ou nomes (varredura por regex).
Ambiente local: Go 1.27.1, Python 3.15.2, Terraform 1.16.0, kubectl 1.36.1, AWS CLI 2.35.11 e Docker Compose 5.6.1 instalados; Docker Desktop parado; sem Helm, Trivy, golangci-lint, Node e make.
Não feito: nenhuma operação AWS (nem leitura). Commit da C0 e push na `origin/dev` feitos logo depois desta entrada.
Estado p/ próximo agente: começar a C1 pela primeira caixa de PENDENCIAS. Ligar o Docker Desktop antes da validação (P-001). Dependências desatualizadas do código recebido (Flask 2.2.2, Go 1.21, aws-sdk-go v1) seguem a D-009: atualizar só o que o build ou o Trivy exigirem, registrando o motivo.

## 2026-11-20 15:53–20:35 — Claude — Leitura da Fase 4 e cruzamento com os obrigatórios

Feito: workflow de leitura do `tech-challenge-04` (somente leitura) com quatro leitores (IaC, CI/CD e GitOps, observabilidade e incidentes, serviços e colaboração) e um cruzamento com os 47 obrigatórios. Resultado: 11 camadas, 12 dúvidas consolidadas (DU-01 a DU-12) e 30 riscos, convertidos no mapeamento de `02_TRABALHO/` e no PLANO_DE_ACAO. As dúvidas viraram perguntas ao usuário ou decisões técnicas registradas (tabela de resolução no início do mapeamento).
Estado p/ próximo agente: não repetir a leitura; usar o mapeamento como referência e conferir no código da Fase 4 antes de copiar qualquer trecho.

## 2026-11-20 — Claude — Guias de estudo da Fase 5 e mapa de requisitos

Feito: cinco guias de estudo (um por pasta de aulas) e o mapa de requisitos (`docs/requisitos/`: 47 obrigatórios, 46 bônus, 19 sugestões e 22 dúvidas para o tutor). Commit `7552369`, PR #1 para a `dev`, mesclado pelo usuário (`4a6ef6b`).
Estado p/ próximo agente: material de estudo concluído; não faz parte das camadas de implementação.
