💡 Sobre o Projeto

O **TaskFlow CLI** nasceu com o objetivo de aplicar boas práticas de engenharia de software na linguagem C. Em vez de concentrar toda a lógica em um único arquivo monolítico, o sistema separa rigorosamente a camada de interface (`main.c`) das regras de negócio e persistência (`task.c` e `task.h`).

### ✨ Funcionalidades
- [x] **Criação de Tarefas:** Cadastro rápido com geração automática de ID sequencial.
- [x] **Listagem Formatada:** Visualização clara de tarefas pendentes `[ ]` e concluídas `[X]`.
- [x] **Conclusão e Remoção:** Atualização de status e reorganização dinâmica do vetor em memória.
- [x] **Persistência Automática:** Os dados são salvos automaticamente em disco (`tarefas.bin`), mantendo o histórico entre execuções.
- [x] **Tratamento de Buffer:** Prevenção contra loops infinitos causados por entradas inválidas no `stdin`.

---

## 🛠️ Tecnologias e Conceitos Aplicados

* **Linguagem C (Padrão C11)**
* **Arquitetura Modular:** Separação entre arquivos de cabeçalho (`.h` com *Header Guards*) e implementação (`.c`).
* **Estruturas de Dados:** Uso de `structs`, vetores de registros e manipulação segura de strings (`strncpy`, `strcspn`).
* **Persistência em Arquivo:** Leitura e gravação em modo binário (`fopen`, `fread`, `fwrite`).
* **Automação de Build:** Compilação padronizada via `Makefile` com flags rigorosas (`-Wall -Wextra`).

---

## 🚀 Passo a Passo: Como Executar

### Pré-requisitos
Certifique-se de ter o **GCC** (ou MinGW no Windows) e o **Git** instalados.

### 1. Clone o repositório
```bash
git clone [https://github.com/SEU-USUARIO/taskflow-cli.git](https://github.com/SEU-USUARIO/taskflow-cli.git)
cd taskflow-cli
