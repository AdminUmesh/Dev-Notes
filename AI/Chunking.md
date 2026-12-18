# Chunking in RAG (Retrieval-Augmented Generation)

## 1. What is Chunking?

**Chunking** is the process of dividing a large document into smaller, meaningful pieces of text called *chunks*.

For example, instead of storing a 1,000-line product document as one large piece, we can divide it into smaller sections:

- Chunk 1: Laptop details
- Chunk 2: Mobile details
- Chunk 3: Printer details

Each chunk contains a smaller part of the original document.

### Example

Original document:

```text
Product: Laptop
Price: ₹50,000
RAM: 16GB
Storage: 512GB SSD

Product: Mobile
Price: ₹20,000
RAM: 8GB
Storage: 128GB
```

After chunking:

**Chunk 1**
```text
Product: Laptop
Price: ₹50,000
RAM: 16GB
Storage: 512GB SSD
```

**Chunk 2**
```text
Product: Mobile
Price: ₹20,000
RAM: 8GB
Storage: 128GB
```

---

## 2. Why divide documents into smaller pieces?

Chunking is useful in RAG for several reasons:

1. **Better search results:** The system can retrieve the specific section relevant to a user's question instead of returning an entire document.
2. **Relevant context for the LLM:** The model receives focused information rather than lots of unrelated text.
3. **Potentially better answer quality:** Less irrelevant information can make it easier for the model to answer using the right context.
4. **Efficient retrieval:** A vector database can search individual chunks and return the most relevant ones.

---

## 3. What is Chunk Size?

**Chunk size** is the amount of text contained in one chunk. It can be measured in characters, words, or tokens. Token-based chunk sizes are commonly used in RAG.

Example: Suppose a document contains 1,000 tokens.

| Chunk size | Approximate number of chunks |
|---|---:|
| 100 tokens | 10 |
| 200 tokens | 5 |
| 500 tokens | 2 |

The actual number can vary depending on the splitting method and whether overlap is used.

### Small vs. Large Chunk Size

| Small chunks | Large chunks |
|---|---|
| More precise retrieval in some cases | More surrounding context |
| Less unrelated information | May contain unrelated information |
| Can split related sentences or facts | Can preserve complete topics |
| More chunks to search and store | Fewer chunks to search and store |

### Practical starting point

For a first RAG experiment, try:

- **Chunk size:** 500 tokens
- **Chunk overlap:** 50–100 tokens

These are starting values, not universal rules. Tune them using your own documents and retrieval tests.

---

## 4. What is Chunk Overlap?

**Chunk overlap** means repeating some text from the end of one chunk at the beginning of the next chunk.

Overlap helps preserve context when related information or a sentence is split across chunk boundaries.

### Example without overlap

**Chunk 1**
```text
The product name is Laptop.
Its price is ₹50,000.
```

**Chunk 2**
```text
It comes with 16GB RAM.
It has a 512GB SSD.
It comes with a 2-year warranty.
```

### Example with overlap

**Chunk 1**
```text
The product name is Laptop.
Its price is ₹50,000.
```

**Chunk 2**
```text
Its price is ₹50,000.
It comes with 16GB RAM and a 512GB SSD.
```

The sentence “Its price is ₹50,000” is repeated in both chunks. This is overlap.

### Chunk size vs. chunk overlap

| Setting | Meaning |
|---|---|
| Chunk size = 500 | Each chunk contains approximately 500 tokens |
| Chunk overlap = 50 | Approximately 50 tokens are repeated between consecutive chunks |

**Important:** Too much overlap creates duplicate content and increases storage and processing. Use enough overlap to preserve context, but not so much that chunks become mostly duplicates.

---

## 5. How Chunking fits into the RAG process

A typical document-ingestion flow looks like this:

1. **Document loading:** Read a PDF, Word file, TXT file, or another source.
2. **Text extraction:** Extract the document's text.
3. **Chunking:** Divide the text into smaller pieces.
4. **Embedding:** Convert each chunk into a numerical vector using an embedding model.
5. **Vector storage:** Store the vectors along with the original chunk text and useful metadata in a vector database.

When a user asks a question, the application converts the question into an embedding, searches for similar stored vectors, retrieves relevant chunks, and supplies them to the LLM as context.

---

## 6. Interview Questions and Answers

### Q1. What is chunking?

Chunking is the process of dividing large documents into smaller, meaningful pieces so that a RAG application can efficiently search and retrieve relevant information.

### Q2. Why do we use chunking in RAG?

We use chunking to improve retrieval relevance, reduce unnecessary context, and provide the LLM with focused information.

### Q3. What is chunk overlap?

Chunk overlap means repeating some tokens from the previous chunk in the next chunk to help preserve context.

### Q4. What happens if chunk size is too small?

Related information can be separated, so the retrieved chunk may not contain enough context to answer the question.

### Q5. What happens if chunk size is too large?

A chunk may contain unrelated information, which can make retrieval less precise and use more of the LLM's context window.

---

## 7. Key Terms to Remember

| Term | Simple meaning |
|---|---|
| Document | The original source, such as a PDF or text file |
| Chunk | A smaller piece of the document |
| Chunk size | How much text is in one chunk |
| Chunk overlap | Text repeated between neighboring chunks |
| Token | A unit of text processed by a language model |
| Embedding | A numerical representation of text |

---

## 8. What to Learn Next

A useful learning sequence for building a RAG application is:

1. Chunking
2. Embeddings — how text is converted into vectors
3. Vector databases — where embeddings and associated text are stored
4. Similarity search — how relevant chunks are found
5. RAG implementation using C# and ASP.NET Core

**Next topic: Embeddings.** Learn how an embedding model such as `nomic-embed-text` converts document chunks into numerical vectors.
