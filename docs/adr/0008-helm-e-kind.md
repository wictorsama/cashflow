# ADR-0008 — Helm e kind para implantação, com entrega em camadas

Status: Aceita
Data: 2026-11-16

## Contexto

O projeto deve subir em contêineres e Kubernetes de forma automática, com redundância, executável localmente por qualquer desenvolvedor e pensado para a nuvem (RNF-12, RNF-13).

## Decisão

- **kind** (Kubernetes in Docker) com 4 nós (1 *control-plane* e 3 *workers*) como cluster local. Reproduzível também no GitHub Actions. Com mais de um nó é possível demonstrar distribuição de réplicas e sobrevivência à perda de um nó.
- **Helm** como empacotamento: **um chart** com os serviços e as dependências, com `values-local.yaml` (kind), `values-gcp.yaml` e um exemplo de nuvem (`values-cloud-example.yaml`). O operador do PostgreSQL (CloudNativePG) é instalado antes, pelo chart oficial.
- **Sem Compose:** estava previsto para o desenvolvimento e não foi entregue; o próprio kind cumpre esse papel.
- **Script único** (`up.ps1`) que cria o cluster, constrói e carrega as imagens, instala o operador e o chart e aguarda a prontidão.
- **Entrega em camadas:** camada 1 com serviços e Gateway redundantes (≥ 2 réplicas, *anti-affinity*, *probes*, *PodDisruptionBudget*, *rolling update*; HPA no chart, desligado localmente) e dependências em instância única; camada 2 (entregue, ver [14](../14-alta-disponibilidade.md)) com PostgreSQL (CloudNativePG) e RabbitMQ (3 nós, *quorum queues*) replicados; Redis fica único por ser só cache.

## Alternativas consideradas

| Alternativa | Motivo do descarte |
|---|---|
| Kustomize | Bom para sobreposições, mas as dependências já vêm em Helm e o Helm é o padrão de mercado. |
| minikube / Kubernetes do Docker Desktop | Menos reproduzíveis em CI e com topologia multi-nó menos direta. |
| Somente Compose | Não demonstra redundância, autocura nem portabilidade para nuvem. |
| Um chart por serviço | Mais arquivos e versões para o mesmo resultado, num sistema deste tamanho. |

## Consequências

- (+) O mesmo chart serve local e nuvem; o pipeline prova o ambiente em um cluster efêmero.
- (+) Entregar a camada 1 primeiro priorizou os serviços; a camada 2 entrou depois.
- (−) Na camada 1, as dependências em instância única são pontos únicos de falha localmente.
- (−) Exige `kind`, `helm` e Docker na máquina; o script verifica os pré-requisitos e orienta a instalação.
