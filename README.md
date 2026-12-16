# Taylor Swift no Billboard Hot 100: estreia, permanência e lançamentos

MVP de análise exploratória e pré-processamento de dados da pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

**Autora:** Laís Sankari Nogueira Ribeiro

## Problema

O trabalho analisa a trajetória das músicas de Taylor Swift no Billboard Hot 100 e o que está associado ao tempo de permanência delas no chart.

- **H1.** Músicas que estreiam no top 10 permanecem mais semanas no Hot 100 do que músicas que estreiam abaixo da 40ª posição.
- **H2.** No caso de Taylor Swift, músicas que estreiam em bloco (junto com várias outras músicas dela na mesma semana, geralmente na semana de lançamento de um álbum) permanecem mais semanas no Hot 100 do que músicas que estreiam sozinhas.

O objetivo é descritivo; não há treinamento de modelos.

## Principais resultados

- **H1 sustentada:** a mediana de permanência é de 9 semanas para as músicas que estrearam no top 10, 2 para as que estrearam entre 11 e 40 e 1 para as que estrearam entre 41 e 100.
- **H2 não sustentada:** o resultado foi o contrário do esperado. Músicas que estreiam em bloco ficam menos tempo no chart (mediana de 2 semanas) do que as que estreiam sozinhas (10 semanas), com diferentes limites de bloco e também sem as regravações.
- A maioria das músicas fica pouco tempo no chart (mediana de 2 semanas por música), e cerca de 88% delas têm a melhor posição já na semana de estreia.

## Dados

| Item | Descrição |
| --- | --- |
| Fonte original | Billboard Hot 100 (revista *Billboard*) |
| Compilação | [mhollingshead/billboard-hot-100](https://github.com/mhollingshead/billboard-hot-100), arquivo `all.json` |
| Período | 04/08/1958 a 12/12/2026 |
| Cópia usada | `dados/hot100_completo.csv.gz`, gerada por `extracao_dados.ipynb` em 14/12/2026 |
| Recorte | músicas cujo crédito começa com "Taylor Swift", mais o dueto com Zayn: 274 músicas |
| Condições de uso | o repositório não declara licença; dados usados apenas para fins acadêmicos |

A compilação original é atualizada todos os dias. Para que os resultados não mudem, o trabalho usa uma cópia fixa salva neste repositório, e o notebook principal a lê pelo link *raw* do GitHub, sem login. O notebook `extracao_dados.ipynb` mostra como a cópia foi gerada e não precisa ser executado para reproduzir a análise.

## Como executar

1. Abra o notebook no Google Colab: [mvp_taylor_swift_hot100.ipynb](https://colab.research.google.com/github/lais-sankari/mvp-taylor-hot100/blob/main/mvp_taylor_swift_hot100.ipynb) (versão do repositório) ou [cópia no Google Drive](https://colab.research.google.com/drive/1HmRk6Kn_zs1-eOOZ5PchNAxvSU-CoxzP).
2. No menu **Ambiente de execução**, escolha **Executar tudo**.

As bibliotecas usadas estão em `requirements.txt`.

## Estrutura do repositório

```
.
├── README.md
├── requirements.txt
├── mvp_taylor_swift_hot100.ipynb   # análise (notebook principal)
├── extracao_dados.ipynb            # geração da cópia fixa dos dados
└── dados/
    └── hot100_completo.csv.gz
```

## Estrutura do notebook

1. Problema e perguntas
2. Fonte e significado dos dados
3. Ambiente e carregamento
4. Análise exploratória (recorte, estatísticas, visão por música, H1 e H2)
5. Pré-processamento e decisões (D1 a D4)
6. Respostas e conclusão
7. Checklist de entrega
