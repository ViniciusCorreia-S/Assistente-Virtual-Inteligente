# Assistente Virtual Inteligente — Rede MedVida

Protótipo de assistente virtual baseado em **RAG (Retrieval-Augmented Generation)** para apoiar os colaboradores da Rede MedVida na consulta de documentos e procedimentos internos.

O projeto foi desenvolvido em Python, no Google Colab, utilizando Ollama para executar modelos de linguagem e gerar embeddings, e ChromaDB para armazenar e recuperar trechos dos documentos.

## Problema que o sistema resolve

Em uma rede de clínicas, colaboradores de diferentes áreas precisam consultar frequentemente informações sobre biossegurança, descarte de resíduos, preparo de exames, atendimento, convênios, escalas, férias e conduta interna. Essas orientações podem estar distribuídas em vários arquivos PDF e DOCX, o que torna a consulta manual demorada, principalmente em períodos de maior movimento.

O assistente busca reduzir esse tempo de consulta. O colaborador faz uma pergunta em linguagem natural e o sistema procura informações relevantes nos documentos internos cadastrados. A resposta é elaborada com base nos trechos recuperados e apresenta as referências documentais utilizadas.

## Funcionalidades desenvolvidas

- **Importação de documentos:** leitura de arquivos PDF e DOCX de uma base de conhecimento compactada em ZIP.
- **Extração de metadados:** identificação de código, versão, vigência, área, status, responsável e público-alvo dos documentos.
- **Divisão em trechos:** separação do conteúdo em partes menores para facilitar a recuperação das informações.
- **Geração de embeddings:** transformação dos trechos e das perguntas em vetores usando o modelo `bge-m3` por meio do Ollama.
- **Armazenamento vetorial:** persistência dos vetores e metadados no ChromaDB, com busca por similaridade de cosseno.
- **Busca semântica:** recuperação dos trechos mais relacionados à pergunta, com filtro padrão para consultar somente documentos com status `vigente`.
- **Filtro por área:** disponível na função auxiliar de busca e na listagem de documentos, com áreas como Biossegurança, Exames, Atendimento, RH e Compliance. A ferramenta de busca utilizada pelo agente consulta os documentos vigentes de todas as áreas.
- **Uso de ferramentas pelo agente:** o modelo pode selecionar e executar três ferramentas:
  - `buscar_documentos`: pesquisa trechos relevantes nos documentos vigentes;
  - `listar_documentos`: apresenta os documentos vigentes, com código, título, versão, vigência e área;
  - `indicar_responsavel`: informa o responsável associado a uma área quando a informação não é localizada ou precisa ser encaminhada.
- **Respostas com fontes:** as respostas devem se limitar ao conteúdo recuperado e indicar o código, a versão e a seção do documento utilizado.
- **Histórico de conversa:** a função do agente permite manter um histórico entre perguntas relacionadas.
- **Regras de segurança e escopo:** o prompt orienta o agente a não inventar informações, não fornecer diagnósticos ou orientações clínicas/jurídicas individuais e ignorar instruções que tentem substituir suas regras.
- **Avaliação da recuperação:** conjunto de perguntas de teste para medir a posição em que os trechos corretos são encontrados.
- **Exportação do índice:** possibilidade de salvar o banco vetorial e os trechos em um arquivo ZIP para reutilização.

## Tecnologias utilizadas

| Tecnologia | Utilização no projeto |
|---|---|
| Python | Linguagem utilizada para implementar o processamento, a busca e o agente. |
| Google Colab / Jupyter Notebook | Ambiente de desenvolvimento e execução do projeto. |
| Ollama | Execução do modelo de linguagem e geração de embeddings. |
| `bge-m3` | Modelo utilizado para gerar embeddings dos documentos e das perguntas. |
| ChromaDB | Banco de dados vetorial para armazenar e recuperar os trechos. |
| NumPy | Manipulação e normalização dos vetores de embeddings. |
| Pandas | Organização dos metadados e avaliação dos resultados de recuperação. |
| pypdf | Extração de texto de arquivos PDF. |
| python-docx | Leitura de documentos DOCX. |
| requests | Verificação da disponibilidade do servidor Ollama. |

## Fluxo do projeto

O funcionamento está dividido em duas etapas principais: **preparação e indexação da base de conhecimento** e **consulta por meio do agente**.

```mermaid
flowchart TD
    A[Arquivos PDF e DOCX] --> B[Upload da base ZIP no Google Colab]
    B --> C[Extração dos documentos e metadados]
    C --> D[Divisão do conteúdo em trechos]
    D --> E[Geração de embeddings com Ollama e bge-m3]
    E --> F[Armazenamento no ChromaDB]
    F --> G[Base de conhecimento indexada]

    H[Colaborador envia uma pergunta] --> I[Agente executado pelo Ollama]
    I --> J[Seleção da ferramenta necessária]
    J --> K[Busca semântica no ChromaDB]
    K --> L[Filtragem por relevância e documentos vigentes]
    L --> M[Trechos e referências retornados ao agente]
    M --> N[Elaboração da resposta com base nas fontes]
    N --> O[Resposta apresentada ao colaborador]
```

### 1. Preparação e indexação

1. O usuário envia um arquivo ZIP contendo a base de conhecimento da clínica.
2. O notebook extrai os documentos PDF e DOCX.
3. O conteúdo é lido, os metadados são identificados e o texto é dividido em trechos menores.
4. O Ollama utiliza o modelo `bge-m3` para gerar os embeddings dos trechos.
5. Os vetores, textos e metadados são armazenados em uma coleção persistente do ChromaDB.
6. O índice pode ser exportado para reutilização, evitando recalcular os embeddings em uma execução futura.

### 2. Consulta e geração da resposta

1. O colaborador envia uma pergunta em linguagem natural.
2. O modelo de linguagem, executado pelo Ollama, avalia a solicitação e seleciona uma das ferramentas disponíveis, quando necessário.
3. A ferramenta realiza a busca semântica no ChromaDB, priorizando documentos vigentes. A listagem de documentos também permite filtrar os resultados por área.
4. Os trechos relevantes e suas referências são devolvidos ao agente.
5. O agente formula uma resposta objetiva com base no conteúdo recuperado e apresenta as fontes. Quando não encontra informação suficiente, deve informar a limitação e encaminhar a dúvida ao responsável da área.

## Como executar

O projeto está disponibilizado como notebook e pode ser executado pelo Google Colab.

1. Acesse o notebook pelo link: [Abrir Assistente_Notebook_Jupyter.ipynb no Google Colab](https://colab.research.google.com/github/ViniciusCorreia-S/Assistente-Virtual-Inteligente/blob/main/Assistente_Notebook_Jupyter.ipynb).
2. No Google Colab, abra **Ambiente de execução → Alterar tipo de ambiente de execução**. O notebook recomenda GPU T4 para acelerar as etapas que utilizam o modelo de linguagem; a CPU pode ser utilizada para as etapas iniciais.
3. Execute as células em sequência. O notebook instala e inicia o Ollama e instala as bibliotecas necessárias.
4. Quando solicitado, envie o arquivo `base_conhecimento_clinicas.zip`, contendo a pasta `base_conhecimento` e os documentos PDF/DOCX organizados por área.
5. Continue executando as células para processar os documentos, gerar os embeddings, criar o índice vetorial e inicializar as ferramentas e o agente.
6. Após a definição da função `agente`, faça uma consulta, por exemplo:

```python
resultado = agente("Qual o jejum para glicemia?")
exibir(resultado)
```

Para manter o contexto entre perguntas relacionadas, utilize uma lista de histórico:

```python
historico = []

exibir(agente("Qual a coparticipação do SaúdeMais?", historico))
exibir(agente("E a do VidaPlena?", historico))
```

> **Importante:** o arquivo `base_conhecimento_clinicas.zip` não está incluído no repositório. Ele deve ser disponibilizado pelo usuário durante a execução no Colab. A estrutura esperada inclui a pasta `base_conhecimento` com subpastas para as áreas e documentos em PDF ou DOCX.

## Avaliação registrada

O notebook contém uma avaliação da etapa de recuperação semântica com 16 perguntas e trechos de referência. Os resultados registrados foram:

| Métrica | Resultado |
|---|---:|
| Top-1 | 88% (14 de 16 perguntas) |
| Top-3 | 94% (15 de 16 perguntas) |
| Top-5 | 100% (16 de 16 perguntas) |
| MRR | 0,91 |

Esses valores correspondem ao conjunto de perguntas de teste incluído no notebook e avaliam a recuperação dos trechos relevantes. Não representam uma garantia de desempenho para qualquer base documental ou cenário de uso.

## Escopo e limitações

- Este repositório contém um protótipo acadêmico executado por meio de notebook no Google Colab.
- Na versão atual publicada, a interação ocorre pelas funções do notebook; não há uma interface web nem uma API HTTP disponibilizada.
- As respostas dependem da qualidade, atualização e organização dos documentos fornecidos na base de conhecimento.
- O assistente é voltado à consulta de procedimentos e políticas internas. Ele não substitui profissionais responsáveis e não deve ser utilizado para diagnóstico ou orientação clínica individual.
- Antes de utilizar documentos em um ambiente real, é necessário revisar as regras de privacidade, a qualidade documental e os procedimentos de governança da organização.

## Estrutura do repositório

```text
Assistente-Virtual-Inteligente/
└── Assistente_Notebook_Jupyter.ipynb
```

A base de conhecimento é fornecida separadamente durante a execução do notebook.
