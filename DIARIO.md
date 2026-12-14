# Diário de Engenharia

Registro semanal (toda sexta) do que aprendi, decidi, quebrei e consertei, no estudo, no trabalho
e no Projeto Mestre. Decisões técnicas do produto ficam como ADR em `plataforma-automacao/docs/adr/`;
aqui eu só registro o link. Modelo de entrada no fim do arquivo.

---

## [2026-12-13] — Início do plano de estudos v2.0

**Contexto:** fechei o Playbook de Engenharia de Software v2.0, que junta carreira, roadmap técnico
e cronograma num documento só. Hoje começa a Fase 1 (Panorama): 7 semanas passando por todos os
módulos, a 2h por dia.

**Problema:** muitos assuntos ao mesmo tempo (fundamentos, testes, CI/CD, IA) e uma demanda
real do trabalho: testes e pipeline no Azure DevOps.

**Solução:** duas fases (panorama, depois aprofundamento) e uma regra para encaixar demandas do
trabalho como prioridades. Primeira prioridade: testes e CI/CD (P1). Decisões D1 a D10 registradas no Playbook.

**Agente:** nada delegado ainda. Aqui o agente é tutor; na plataforma, nível N0/N1 até os portões de qualidade existirem no CI.

**Aprendizado:** escrever o plano mostrou onde eu não sei avaliar meu próprio nível.
O mapa de proficiência vai dizer onde estou de verdade.

**Projeto Mestre / trabalho:** estrutura criada em dois repositórios (`estudos-carreira` e
`plataforma-automacao`). Sem código ainda; o código começa na semana 2 (módulo A0).

**Notas "Antes" do mapa de proficiência:** (dadas em 13/12/2026; comparar em 30/01/2027)

| Módulo | Nota |
| --- | --- |
| A0 C# e .NET | 3 |
| A1 Algoritmos | 3 |
| A2 Execução e concorrência | 2 |
| A3 Redes | 2 |
| A4 Dados | 3 |
| A5 Síncrono e assíncrono | 2 |
| A6 Arquitetura | 2 |
| A7 Escalabilidade | 2 |
| A8 Nuvem | 2 |
| A9 Segurança | 2 |
| A10 Observabilidade | 2 |
| A11 Manutenibilidade e testes | 2 |
| B1 LLMs | 1 |
| B2 Contexto | 1 |
| B3 Processo com agentes | 1 |
| B4 Arquitetura agêntica | 1 |
| B5 Segurança de IA | 1 |
| B6 Evals | 1 |
| B7 IA no produto | 1 |

---

## Modelo

```markdown
## [AAAA-MM-DD] — Título curto

**Contexto:** o que eu estava fazendo.
**Problema:** o que travou ou a decisão que precisei tomar.
**Solução:** o que fiz e por quê (alternativas descartadas).
**Agente:** o que deleguei, em qual nível, retrabalho e bugs pegos pelo CI ou pela revisão.
**Aprendizado:** o que levo para a próxima vez.
**Projeto Mestre / trabalho:** o que mudou (links para ADRs, se houver).
```
