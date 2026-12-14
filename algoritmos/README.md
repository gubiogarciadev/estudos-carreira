# algoritmos

Cerca de 75 problemas clássicos (lista NeetCode ou Blind 75), 3 a 4 por semana, em C# com testes.

## Estrutura (criada na primeira semana do módulo A1)

```
algoritmos/
├── Algoritmos.slnx
├── src/Algoritmos/            # uma pasta por padrão (Arrays, DoisPonteiros, JanelaDeslizante, Grafos...)
└── tests/Algoritmos.Tests/    # um arquivo de teste por problema
```

Comandos para criar:

```bash
dotnet new sln -n Algoritmos
dotnet new classlib -o src/Algoritmos
dotnet new xunit -o tests/Algoritmos.Tests
dotnet sln add src/Algoritmos tests/Algoritmos.Tests
dotnet add tests/Algoritmos.Tests reference src/Algoritmos
```

## Ritual por problema

1. Ler o enunciado e escrever, num comentário no topo do arquivo, o link e a complexidade esperada.
2. Escrever os testes com casos de borda (vazio, um elemento, duplicados, limites).
3. Resolver. Se travar por mais de 25 minutos, pedir uma dica ao agente (não a solução).
4. Comparar a complexidade obtida com a esperada.
5. Commit: `Resolve <nome do problema> (<padrão>)`.

## Progresso

| # | Problema | Padrão | Complexidade | Data |
| --- | --- | --- | --- | --- |
| | | | | |
