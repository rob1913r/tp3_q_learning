# FUNDIA-TP3
### Trabalho Prático 3: Fundamentos de Inteligência Artificial

Repositório dedicado ao desenvolvimento do Trabalho Prático 3 da disciplina **Fundamentos de Inteligência Artificial**, da Universidade Federal de Minas Gerais (UFMG): o controle de um robô coletor de lixo, o Marvin, com aprendizado por reforço (*Q-learning* tabular).

## 👥 Autores

- Rafael Campello Soares
- Arthur Rafael Silva Teixeira
- Roberto Júnior Cassimiro Campolina
- Lucas Araújo Campos Szuster

**Instituição:** Universidade Federal de Minas Gerais (UFMG)  
**Departamento:** Departamento de Engenharia Elétrica  
**Local:** Belo Horizonte, MG, Brasil

---

## ⚙️ Instalação

### 1. Pré-requisitos

- Python 3.10 ou mais recente
- `pip`

### 2. Crie e ative um ambiente virtual

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

---

## 🚀 Como executar

Todo o código está no notebook `main.ipynb`, como pede o enunciado: o ambiente (grade 50 x 50), o agente (*Q-table*, política ε-greedy e atualização do *Q-learning*), os experimentos e as figuras do relatório. As células seguem a ordem das tarefas do enunciado.

Para executar célula por célula, abra `main.ipynb` no VS Code (extensão Jupyter) ou no Jupyter, com o ambiente virtual acima como *kernel*.

Para executar o notebook inteiro pela linha de comando, gravando as saídas no próprio arquivo:

```bash
python3 -c "import nbformat; from nbclient import NotebookClient; nb = nbformat.read('main.ipynb', as_version=4); NotebookClient(nb, timeout=3600).execute(); nbformat.write(nb, 'main.ipynb')"
```

A execução completa leva cerca de 15 minutos. Todas as execuções usam sementes fixas, então rodar de novo reproduz exatamente os mesmos números.

### Resultados gravados

Cada experimento grava suas execuções em `outputs/<experimento>.npz`, com as séries por episódio (recompensa, lixos coletados, coletas malsucedidas, movimentos inválidos e ε), as *Q-tables* finais, as visitas a cada par (s, a) e a avaliação da política gananciosa. Se o arquivo já existe, o notebook apenas o carrega; para refazer tudo do zero, basta apagar a pasta `outputs/`.

As figuras do relatório são gravadas em `relatorio/figuras/`.

### Reprodução das tabelas e figuras

| Item do relatório | Seção do notebook |
|---|---|
| Testes das regras do ambiente e da atualização | Tarefa 2, *Testes do ambiente e do agente* |
| Varredura de α e γ (`alphaGammaSweep.pdf`) | Tarefa 3, *Escolha de α e γ* |
| Curva de aprendizado e eventos por episódio (`mainTraining.pdf`) | Tarefa 3, *Treinamento principal* |
| Tabela de ε fixo e agendas de decaimento (`exploration.pdf`) | Tarefa 4 |
| Política aprendida (`policyWalls.pdf`) e ciclos da política congelada | Tarefa 5 |

### Sementes

| Uso | Sementes |
|---|---|
| Mapa de paredes | 2026 |
| Varredura de α e γ | 100 a 104 (finalistas: mais 105 a 114) |
| Treino principal e Tarefa 4 | 0 a 9 |
| Episódios de teste da política congelada | 10000 a 10019 |
