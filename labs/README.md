# labs

Experimentos práticos que não são código do produto. Cada lab fica em `labs/<código>-<tema>/`
com um `README.md` de três partes: **objetivo**, **como rodar** e **resultado medido**.

Exercícios que fazem sentido dentro do produto (idempotência, outbox, OpenTelemetry, evals do nó de IA)
vão para o repositório `plataforma-automacao`, não para cá.

## Labs previstos no Playbook

| Lab | Módulo | O que provar |
| --- | --- | --- |
| `A2-deadlock-threadpool` | A2 | Reproduzir deadlock com `.Result`, esgotar o thread pool e corrigir |
| `A3-proxy-reverso-tls` | A3 | Nginx com TLS e duas réplicas de uma API em Docker local |
| `A4-indices` | A4 | Query lenta em 1 milhão de linhas, plano de execução, índice e nova medição |
| `A7-carga-k6` | A7 | Medir p95 e throughput de uma API e o efeito de uma otimização |
| `P1-tfvc-pipeline-classico` | P1 | Build clássico com TFVC e gated check-in numa organização gratuita do Azure DevOps (anotações e prints) |
| `B1-tokens-temperatura` | B1 | Contar tokens, comparar temperaturas e estimar custo por execução |
