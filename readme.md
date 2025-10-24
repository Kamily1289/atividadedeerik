# 💻 Multiprogramação

## 💡 O que é
**Multiprogramação** é uma técnica usada em sistemas operacionais para **executar vários programas ao mesmo tempo**.

---

## ⚙️ Como funciona
- Vários programas são **carregados na memória**.  
- O processador **executa um pouco de cada programa**, alternando rapidamente entre eles.  
- Enquanto um programa **espera (por exemplo, por um dado do disco)**, outro é **executado**.

---

## 🎯 Objetivo
Aumentar o **aproveitamento da CPU**, evitando que ela fique ociosa.

---

## 🧠 Exemplo simples
Enquanto o computador **imprime um documento**, ele também pode **tocar música** e **baixar um arquivo** — tudo “ao mesmo tempo”.

---

## ✅ Vantagens
- Melhor **uso dos recursos** do sistema.  
- **Maior eficiência** e produtividade.

---

## ⚠️ Desvantagens
- **Gerenciamento mais complexo** da memória e dos processos.  
- Pode causar **concorrência por recursos**.

---

---

| Termo                                | Significado simples                                              |
| ------------------------------------ | ---------------------------------------------------------------- |
| **Overhead**                         | Custo adicional para executar uma tarefa                         |
| **Overhead de criação de processos** | Tempo e recursos gastos para criar e configurar um processo novo |

---
| Termo                               | Significado simples                    |
| ----------------------------------- | -------------------------------------- |
| **Mudança de contexto**             | Troca da CPU de um processo para outro |
| **Overhead de mudança de contexto** | Tempo e recursos gastos nessa troca    |

---
## FLUXO SIMPLES:
```
[ Início ] → [ Instrução 1 ] → [ Instrução 2 ] → [ Instrução 3 ] → [ Fim ]

```
## MULTIPLOS FLUXOS:

```
Processo
 ├── Thread 1 → executa tarefa A
 ├── Thread 2 → executa tarefa B
 └── Thread 3 → executa tarefa C

```
| Tipo de processo     | Fluxos de execução | Nome técnico         | Características principais                                  |
| -------------------- | ------------------ | -------------------- | ----------------------------------------------------------- |
| **Fluxo simples**    | 1                  | Processo tradicional | Executa uma tarefa por vez                                  |
| **Múltiplos fluxos** | 2 ou mais          | Multithread          | Executa várias tarefas em paralelo dentro do mesmo processo |


| Termo        | O que é                                           | Memória                                                              |
| ------------ | ------------------------------------------------- | -------------------------------------------------------------------- |
| **Processo** | Programa em execução (com seus próprios recursos) | Tem **memória isolada**                                              |
| **Thread**   | Subtarefa dentro de um processo                   | **Compartilha a mesma memória** com outras threads do mesmo processo |


| Tipo                           | Gerenciamento            | Visto pelo SO           | Paralelismo real | Overhead    | Bloqueio de E/S afeta todas? | Complexidade |
| ------------------------------ | ------------------------ | ----------------------- | ---------------- | ----------- | ---------------------------- | ------------ |
| **User-Level Threads (ULT)**   | Pelo usuário             | Um processo             | ❌ Não            | 🚀 Baixo    | ✅ Sim                        | 🟢 Simples   |
| **Kernel-Level Threads (KLT)** | Pelo sistema operacional | Cada thread             | ✅ Sim            | 🐢 Alto     | ❌ Não                        | 🟡 Médio     |
| **Híbridas**                   | Ambos                    | Várias threads mapeadas | ✅ Sim            | ⚖️ Moderado | ❌ Não                        | 🔴 Alta      |

| Problema                   | Causa                        | Efeito               | Solução                         |
| -------------------------- | ---------------------------- | -------------------- | ------------------------------- |
| **Race condition**         | Acesso simultâneo a dados    | Resultado incorreto  | Sincronização (mutex, semáforo) |
| **Deadlock**               | Espera circular por recursos | Parada total         | Ordem fixa, timeout             |
| **Starvation**             | Falta de tempo de CPU        | Thread nunca executa | Escalonamento justo             |
| **Inversão de prioridade** | Thread alta espera baixa     | Desempenho ruim      | Herança de prioridade           |
| **Depuração difícil**      | Execuções imprevisíveis      | Erros intermitentes  | Logs e ferramentas de debug     |

## EM RESUMO É A EXECUÇAO DE VÁRIAS TAREFAS.

✍️ *Resumo criado para fins de estudo sobre conceitos de sistemas operacionais.*
