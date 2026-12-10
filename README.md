# Redes Associativas, Competitivas e Auto-Organizáveis

Atividade 2 da disciplina de **Redes Neurais** – Universidade Estadual do Ceará (UECE).

Implementação manual, só com **NumPy, Pandas e Matplotlib**, de seis arquiteturas clássicas de redes neurais, cada uma testada em um dataset sintético próprio.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/f-claudiosena/Redes-Associativas-Competitivas-e-Auto-Organizaveis/blob/main/Atividade2_Redes_Associativas_Competitivas.ipynb)

## Conteúdo

O notebook [`Atividade2_Redes_Associativas_Competitivas.ipynb`](Atividade2_Redes_Associativas_Competitivas.ipynb) já está salvo com todas as saídas e gráficos.

| Modelo | Dataset | O que é demonstrado |
|---|---|---|
| **Rede de Hopfield** | letras bipolares 10×10 | regra de Hebb, recuperação de padrões com ruído, evolução da energia, taxa de recuperação × ruído, limite de capacidade |
| **Restricted Boltzmann Machine** | padrões binários de 6 bits | unidades visíveis/ocultas, probabilidades de ativação, amostragem, Contrastive Divergence (CD-1), log-verossimilhança exata, geração de amostras |
| **SOM (Kohonen)** | 4 grupos gaussianos em 2D | neurônio vencedor, vizinhança gaussiana, decaimento de η e σ, evolução da grade, U-Matrix, erros de quantização e topográfico |
| **LVQ1** | 3 classes em 2D | protótipos por classe, competição, aproximação/afastamento, regiões de decisão, número de protótipos |
| **ART1** | imagens binárias 5×5 | competição, teste de vigilância, reset, ressonância, criação de categorias, efeito de ρ, estabilidade-plasticidade |
| **Counterpropagation** | pares x → (sen x, cos x) | camada competitiva (Kohonen), camada de associação (outstar), efeito do número de neurônios |

No final há uma tabela comparativa entre os modelos: paradigma, supervisão, competição, recorrência, memória, objetivo e tipo de dado. Ela é seguida da discussão sobre minimização de energia, memória associativa, competição, auto-organização e aprendizado supervisionado.

## Como executar

**Google Colab:** clique em "Abrir no Colab" e use *Ambiente de execução → Executar tudo*. Leva menos de 1 minuto.

**Localmente:**

```bash
pip install -r requirements.txt
jupyter notebook Atividade2_Redes_Associativas_Competitivas.ipynb
```

As sementes aleatórias são fixas, então os resultados são reproduzíveis.
