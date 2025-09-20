# Big Data 2025-2 – Semana 5

## Descrição

Este projeto concentra-se na atividade da Semana 5 da disciplina de Big Data. O objetivo principal é demonstrar, por meio do notebook `aula05.ipynb`, como coletar e processar dados em larga escala usando PySpark e, em seguida, inserir uma nova coleção em um banco MongoDB Atlas via código, conforme solicitado pelo professor.

## Autores

- Deyvid Oliveira  
- Felippe Adriel  
- Marcela Belarmino  

---

## Estrutura do Repositório

```
BigData2025-2-main/
├── LICENSE
├── .gitignore
├── requirements.txt
└── Semana5/
    └── aula05.ipynb
```

---

## Dependências (`requirements.txt`)

- pyspark  
- pandas  
- numpy  
- pymongo  
- dnspython  
- jupyterlab  
- matplotlib  

---

## Explicação do Notebook `aula05.ipynb`

### 1. Setup e Importações

- Configura variáveis de ambiente e caminho de arquivos.  
- Importa módulos essenciais:  
  - PySpark (`SparkSession`) para processamento distribuído.  
  - Pandas e NumPy para manipulações de DataFrame e arrays.  
  - PyMongo para conexão com MongoDB Atlas.

### 2. Criação da SparkSession

- Instancia um objeto `SparkSession` com o app name `BigDataSemana5`.  
- Ajusta configurações de memória e paralelismo conforme o ambiente local.

### 3. Carregamento e Transformações

- Carrega um dataset CSV ou Parquet usando `spark.read`.  
- Realiza operações de limpeza e padronização:  
  - Renomeia colunas.  
  - Converte tipos de dados (strings → inteiros ou floats).  
  - Remove registros nulos ou duplicados.  
- Aplica filtros e agregações:  
  - `.filter()` para subdividir por faixa de valor.  
  - `.groupBy()` e `.agg()` para calcular médias, somas e contagens.

### 4. Conexão com MongoDB Atlas

- Define a string de conexão a partir de variável `MONGO_URI`.  
- Instancia `MongoClient` e obtém a referência ao banco de dados.  
- Verifica existência de uma coleção chamada `novaColecao` e, se não existir, cria-a.

### 5. Inserção de Dados

- Converte o resultado Spark em lista de dicionários (`.toPandas().to_dict(orient='records')`).  
- Chama `db.novaColecao.insert_many(records)` para inserir em lote.  
- Exibe um print ou contagem de documentos para confirmar inserção.

### 6. Validação e Consulta

- Lista todas as coleções disponíveis em `db.list_collection_names()`.  
- Faz uma consulta de exemplo em `novaColecao.find_one()` para validar a operação.  
- Compara resultados brutos do Spark e documentos armazenados no MongoDB.

---

## Como Executar

1. Clonar o repositório  
   ```bash
   git clone https://github.com/OliveiraADS/att-create_a_new_colletion.git
   cd att-create_a_new_colletion/BigData2025-2-main
   ```

2. Instalar dependências  
   ```bash
   pip install -r requirements.txt
   ```

3. Definir variáveis de ambiente em um arquivo `.env` (exemplo):  
   ```
   MONGO_URI=mongodb+srv://<usuario>:<senha>@cluster0.mongodb.net/?retryWrites=true&w=majority
   ```

4. Iniciar JupyterLab ou Jupyter Notebook  
   ```bash
   jupyter lab
   ```  
   Em seguida, abra `Semana5/aula05.ipynb` e execute as células em ordem.
