# prooooo_06

# Smart Semantic Search Using ChromaDB

## 1. Project Overview

project_link:https://colab.research.google.com/drive/1BISnn0Uwh_VocLBCNuVRhbR1QDZP_0c1#scrollTo=wR59NEKwmSmP

Smart Semantic Search is a Python-based application that allows users to search for information using natural language queries.

The system understands the meaning of user questions and retrieves relevant information using vector embeddings and semantic similarity search.

It also supports short forms and abbreviations. For example, users can type `py` instead of `Python`, `ml` instead of `Machine Learning`, and `db` instead of `Database`.

## 2. Technologies Used

- Python
- ChromaDB
- Sentence Transformers
- Regular Expressions
- Google Colab

## 3. How Does the Project Work?

The application works through the following steps:

### Step 1: Install Required Libraries

```python
!pip install chromadb sentence-transformers
```

This installs the required Python libraries.

- ChromaDB stores and retrieves vector embeddings.
- Sentence Transformers converts text into numerical vectors.

### Step 2: Load the Embedding Model

```python
model = SentenceTransformer("all-MiniLM-L6-v2")
```

The Sentence Transformer model is loaded.

It converts sentences into numerical representations called embeddings. These embeddings help the system understand the meaning of text.

### Step 3: Create a ChromaDB Collection

```python
client = chromadb.PersistentClient(path="./chroma_db")
collection = client.create_collection(
    name="student_notes",
    metadata={"hnsw:space": "cosine"}
)
```

ChromaDB creates a persistent vector database.

The collection named `student_notes` stores documents, embeddings, and topic information.

The cosine distance setting is used to measure similarity between vectors.

### Step 4: Store Documents

The application contains information about:

- FAISS
- Python
- Artificial Intelligence
- Machine Learning
- Deep Learning
- ChromaDB
- Database

Each sentence is stored as a document.

A separate topic label is assigned to every document. This helps retrieve all sentences belonging to a particular topic.

### Step 5: Generate Embeddings

```python
embeddings = model.encode(documents).tolist()
```

Every document is converted into a numerical vector.

These vectors represent the semantic meaning of the sentences.

### Step 6: Store Data in ChromaDB

```python
collection.add(
    documents=documents,
    embeddings=embeddings,
    metadatas=[{"topic": topic} for topic in topics],
    ids=[str(i) for i in range(len(documents))]
)
```

The documents, embeddings, topic metadata, and unique IDs are stored in ChromaDB.

### Step 7: Short Form Recognition

The application uses a dictionary called `aliases`.

Example:

| Short Form | Full Topic |
|---|---|
| py | Python |
| AI | Artificial Intelligence |
| ML | Machine Learning |
| DL | Deep Learning |
| db | Database |
| chroma | ChromaDB |

The `detect_topic()` function uses Regular Expressions to identify recognized keywords in the user's question.

For example:

Input: `py`

Detected Topic: `Python`

### Step 8: Topic-Based Search

If a recognized topic is found, the application uses:

```python
collection.get(
    where={"topic": selected_topic}
)
```

This retrieves all documents associated with that topic.

For example, entering `py` retrieves all stored Python-related sentences.

### Step 9: Semantic Search

If the question does not match a recognized topic, the system performs semantic search.

First, the user's question is converted into an embedding:

```python
query_embedding = model.encode([question]).tolist()
```

Then ChromaDB searches for similar document embeddings:

```python
results = collection.query(
    query_embeddings=query_embedding,
    n_results=5
)
```

The system retrieves the five most similar documents.

A distance threshold of `0.65` is used to filter results. Only results below this threshold are displayed.

### Step 10: Continuous Question Handling

The application uses a `while` loop to accept multiple questions.

Users can ask different questions without restarting the application.

When the user enters `exit`, the loop stops.

## 4. System Workflow

```text
        User Enters Question
                 |
                 v
       Short Form Recognition
                 |
                 v
         Topic Identified?
            /        \
          Yes         No
           |           |
           v           v
     Topic-Based    Generate Query
        Search       Embedding
           |           |
           |           v
           |       ChromaDB
           |    Semantic Search
           |           |
           v           v
         Retrieve Relevant
             Documents
                 |
                 v
          Display Answer
                 |
                 v
        Ask Another Question
                 |
                 v
               Exit
```

## 5. Example Execution

**Example 1: Short Form Search**

Input:
```text
Ask your question: py
```

Output:
```text
Python is a high-level programming language.
Python is easy to learn and understand.
Python is used in AI, machine learning and web development.
```

**Example 2: AI Search**

Input:
```text
Ask your question: AI
```

Output:
```text
Artificial Intelligence enables machines to perform intelligent tasks.
AI is used in chatbots, robotics and automation.
```

**Example 3: FAISS Search**

Input:
```text
Ask your question: FAISS full form
```

Output:
```text
FAISS stands for Facebook AI Similarity Search.
It is used for efficient similarity search.
It uses indexing techniques to find similar vectors quickly.
```

**Example 4: Continuous Questions**

```text
Ask your question: py
Ask your question: ml
Ask your question: AI
Ask your question: exit
Thank you!
```

## 6. Advantages

- Recognizes short forms and abbreviations.
- Understands the semantic meaning of questions.
- Retrieves topic-related information.
- Supports multiple questions continuously.
- Uses vector embeddings for intelligent information retrieval.
- Stores information in a vector database.

## 7. Applications

- Intelligent question-answering systems.
- Educational information retrieval.
- Document search applications.
- Knowledge management systems.
- AI-powered search applications.

## 8. Conclusion

This project demonstrates how Python, Sentence Transformers, and ChromaDB can be combined to build an intelligent semantic search application.

It supports both topic-based retrieval and semantic similarity search, allowing users to find relevant information using full words, short forms, and natural language questions.
