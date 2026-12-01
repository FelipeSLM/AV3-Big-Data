# Análise da satisfação profissional e do uso de Inteligência Artificial

Este projeto realiza uma análise exploratória e estatística dos dados da pesquisa Stack Overflow Developer Survey 2026. O objetivo é comparar a satisfação profissional de pessoas que utilizam ferramentas de Inteligência Artificial (IA) com a satisfação de pessoas que não utilizam essas ferramentas.

## Arquivo principal

- `Av3_codigo(1).ipynb`: notebook Jupyter com o carregamento, tratamento e análise dos dados, testes estatísticos e gráficos.

## Tecnologias e bibliotecas

- **Python**: linguagem utilizada no projeto.
- **NumPy**: operações numéricas e manipulação de arrays.
- **Pandas**: leitura, filtragem e análise dos dados.
- **SciPy**: realização dos testes estatísticos.
- **Matplotlib**: criação dos gráficos.
- **Jupyter Notebook**: ambiente recomendado para executar o código.

## Instalação

É recomendado utilizar Python 3.10 ou superior.

1. Baixe ou clone este projeto.
2. Abra um terminal na pasta do projeto.
3. (Opcional, mas recomendado) Crie e ative um ambiente virtual:

   **Windows**
   ```bash
   python -m venv .venv
   .venv\\Scripts\\activate
   ```

   **Linux/macOS**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

5. Caso ainda não tenha o Jupyter Notebook instalado, instale-o:

   ```bash
   pip install notebook
   ```

## Como executar

1. Inicie o Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

2. Abra o arquivo `Av3_codigo(1).ipynb`.
3. Execute as células em ordem, de cima para baixo.

O notebook baixa o arquivo CSV diretamente de um endereço público do GitHub. Portanto, é necessário ter conexão com a internet durante a execução da etapa de carregamento dos dados.

## Etapas da análise

1. **Importação das bibliotecas:** carrega NumPy, Pandas, SciPy e Matplotlib.
2. **Carregamento dos dados:** lê o CSV da pesquisa e seleciona as colunas utilizadas.
3. **Preparação da amostra:** filtra pessoas empregadas ou autônomas, remove respostas sem informações essenciais e identifica os grupos que usam e não usam IA.
4. **Resumo estatístico e testes:** calcula quantidade de respostas, média, mediana e desvio padrão da satisfação. Também aplica o teste t de Welch, o teste de Mann-Whitney e calcula o d de Cohen.
5. **Distribuição das notas:** compara a distribuição das notas de satisfação entre os dois grupos.
6. **Tempo diário de uso de IA:** analisa a satisfação média de acordo com o tempo diário de utilização de IA.
7. **Experiência profissional:** compara a satisfação por faixas de experiência profissional e uso de IA.
8. **Porte da empresa:** compara a satisfação por tamanho da organização e uso de IA.

## Colunas utilizadas

| Coluna | Descrição no contexto da análise |
|---|---|
| `Employment` | Tipo de vínculo profissional |
| `JobSat` | Satisfação com o trabalho |
| `AISelect` | Resposta sobre uso de ferramentas de IA |
| `AIDaily` | Tempo diário de uso de IA |
| `WorkExp` | Anos de experiência profissional |
| `OrgSize` | Tamanho da organização |

## Observações

- Os resultados dependem da versão dos dados disponibilizada no endereço remoto da pesquisa.
- O notebook exclui respostas contraditórias sobre o uso de IA, conforme a regra implementada no próprio código.
- Os testes estatísticos indicam diferenças observadas entre os grupos, mas não demonstram, por si só, que o uso de IA causa maior ou menor satisfação profissional.
- A execução completa pode levar algum tempo, pois o arquivo CSV da pesquisa pode ser grande.

## Dependências

As bibliotecas necessárias para a análise estão listadas em `requirements.txt`.
