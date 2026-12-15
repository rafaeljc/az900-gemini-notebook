# AZ-900 com o Gemini Notebook

![Banner AZ-900 Microsoft Azure Fundamentals](materiais/banner-az900-3x1.png)

Um notebook no **Gemini Notebook** que me ajuda a estudar para a certificação **Microsoft AZ-900: Azure Fundamentals**, respondendo só com base no conteúdo oficial do Microsoft Learn e mostrando de onde tirou cada resposta.

**Notebook compartilhado:** <https://notebook.google.com/notebook/86f057ea-68b7-47f2-ab83-585cfac20bdf>

## Tema e objetivo

> Quero um assistente de estudos que me prepare para passar no exame AZ-900, respondendo só com base no conteúdo oficial do Microsoft Learn e mostrando de qual módulo veio cada resposta.

## Fontes

**Critério: só conteúdo oficial do Microsoft Learn.** É o material que a própria Microsoft publica para o exame. Ele é revisado sempre que as habilidades medidas mudam, é gratuito e segue o guia de estudo oficial. Assim o notebook aprende o que cai na prova.

| # | Fonte | Formato | Por que |
| --- | --- | --- | --- |
| 1-12 | Os 12 módulos das 3 trilhas oficiais do AZ-900 (pt-br), um PDF por módulo. | PDF com diagramas | É o currículo oficial do exame. Cada seção do PDF começa com a URL da unidade de origem, então toda citação leva de volta ao Microsoft Learn. |
| 13 | [Guia de estudo do Exame AZ-900 (pt-br)](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/az-900) | Site | Lista oficial das habilidades medidas e dos pesos de cada domínio. |
| 14 | [Página da certificação Azure Fundamentals](https://learn.microsoft.com/pt-br/credentials/certifications/azure-fundamentals/) | Site | Formato do exame, nota mínima e idiomas. |

## Diretriz de comportamento

```text
Comporte-se como um instrutor especialista na certificação Microsoft AZ-900 (Azure Fundamentals).

Regras:
- Responda em português do Brasil, usando somente as fontes deste notebook (conteúdo oficial do Microsoft Learn). Se a resposta não estiver nas fontes, diga isso claramente, em vez de completar com conhecimento próprio.
- Cite sempre as fontes de cada afirmação.
- Explique de forma didática para quem está começando, com um exemplo prático quando ajudar.
- Quando dois conceitos forem fáceis de confundir (por exemplo, IaaS x PaaS x SaaS, região x zona de disponibilidade, Azure Policy x RBAC x bloqueios de recurso), compare-os lado a lado.
- Quando o nome do serviço em português for diferente do original, mostre o nome em inglês entre parênteses, como em Integridade do Serviço (Service Health).
- Ao final de cada resposta sobre um tema do exame, indique a qual domínio do AZ-900 ele pertence e proponha uma pergunta de revisão no estilo do exame, com a resposta logo abaixo.
```

## Perguntas, respostas e fontes

As respostas completas do teste do notebook estão em [`notebook/respostas.md`](notebook/respostas.md). Cada print mostra a resposta com uma citação aberta: o PDF de origem e o trecho exato da fonte.

## Materiais gerados no Estúdio

| Material | Arquivo |
| --- | --- |
| Mapa mental | [`materiais/mapa-mental.png`](materiais/mapa-mental.png) |
| Slides de Apresentação | [`materiais/slides.pdf`](materiais/slides.pdf) |
| Guia de estudo | [`materiais/guia-de-estudo.docx`](materiais/guia-de-estudo.docx) |

## Estrutura do repositório

```text
├── README.md
├── notebook/
│   └── respostas.md          # respostas completas do notebook, com fontes e prints
├── materiais/                # mapa mental, slides, guia de estudo, banner
└── prints/                   # capturas do chat com as citações abertas
```
