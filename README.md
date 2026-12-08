<p align="center"><img src="https://raw.githubusercontent.com/OpenWorld-lab/Open-Build/main/brand/logo.png" width="96" alt="Open World"></p>

<h1 align="center">Open-Phi4</h1>
<p align="center"><b>O Phi-4 mini rodando no seu PC, só com o processador e a RAM.</b><br>Sem placa de vídeo, sem conta, sem nuvem.</p>

---

O Phi-4 mini (3,8B) e forte em raciocinio, matematica e codigo para o tamanho.

O script vê quanta RAM o seu PC tem e escolhe o maior modelo que cabe com folga. Depois baixa o [llama.cpp](https://github.com/ggml-org/llama.cpp) certo para o seu sistema e abre o chat. Ele também aparece no menu do [Open-LLMs](https://github.com/OpenWorld-lab/Open-LLMs), junto com as outras IAs.

## Como usar

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/OpenWorld-lab/Open-Phi4/main/run.ps1 | iex
```

**Linux e macOS:**

```bash
curl -fsSL https://raw.githubusercontent.com/OpenWorld-lab/Open-Phi4/main/run.sh | bash
```

Com o repositório clonado: `powershell -ExecutionPolicy Bypass -File .\run.ps1` no Windows, ou `./run.sh` no Linux e no macOS.

Na primeira vez, ele baixa o modelo. Se a internet cair, é só rodar de novo: o download continua de onde parou.

## Modelos

| Modelo | Tamanho | RAM recomendada | Ponto forte |
| --- | --- | --- | --- |
| **Phi-4 mini Q6_K** (`Q6_K`) | 3,2 GB | 9 GB | Quase a qualidade original. |
| **Phi-4 mini Q4_K_M** (`Q4_K_M`) | 2,5 GB | 8 GB | O melhor custo-beneficio. |
| **Phi-4 mini Q3_K_M** (`Q3_K_M`) | 2,1 GB | 7 GB | Para PC com pouca RAM. |

Para escolher um modelo: `run.ps1 -Model Q4_K_M` no Windows, ou `MODEL=Q4_K_M ./run.sh` no Linux e no macOS.
Para ver quais modelos cabem no seu PC: `run.ps1 list` ou `./run.sh list`.

## Modos

| Comando | O que faz |
| --- | --- |
| `run.ps1` / `./run.sh` | Chat no terminal |
| `run.ps1 server` / `./run.sh server` | Interface web e API compatível com OpenAI em `http://localhost:8080` |
| `run.ps1 list` / `./run.sh list` | Lista os modelos e mostra quais cabem neste PC |
| `run.ps1 info` / `./run.sh info` | Mostra o que foi detectado, sem baixar nada |

## Velocidade

Na CPU, quem limita a velocidade é a memória: a cada palavra, o PC lê o modelo inteiro da RAM. Por isso, um modelo com metade do tamanho gera mais ou menos o dobro de palavras por segundo.

Para ter uma ideia, num notebook comum (i5-13420H, 16 GB):

- o Gemma 4 12B (7 GB) gera **1,9 tokens/s**, valor medido;
- um modelo de 2 GB deve passar de 6 tokens/s, valor estimado pelo tamanho.

Para ficar mais rápido: feche o navegador e outros programas pesados e deixe o notebook na tomada, no modo de desempenho máximo.

## Licença

Os scripts deste repositório são código aberto, sob a licença **MIT** ou a **Apache 2.0**, à sua escolha ([LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE)).

- Modelos: Microsoft. Phi-4 mini sob a licenca MIT da Microsoft.
- Motor: [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT).

Parte do **Open World — your universe, open source**.
