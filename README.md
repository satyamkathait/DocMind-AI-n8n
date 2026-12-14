# DocMind AI

Ask questions about one PDF in an n8n chat. A separate upload form indexes the document once, so each question only needs a search and an answer. This is a retrieval-augmented generation (RAG) demo for non-confidential documents.

**Try it** · Upload [the fictional travel policy](sample_policy.pdf) and ask “How long do I have to file a travel claim?” The policy gives employees **12 calendar days after returning**.

## How it works

```mermaid
flowchart TD
    A[PDF form] --> B[Load pages and split text]
    B --> C[Embed chunks]
    C -->|Replace| D[(docmind_ai)]
    E[Chat question] --> F[Embed question]
    F --> G[Vector Store Retriever]
    D -->|Up to 3 chunks| G
    G --> H[Question and Answer Chain]
    E --> H
    H --> I[GPT-4o mini answer]
```

The diagram shows data flow. The two triggers run independently. Both Simple Vector Store nodes use the same memory key, so no canvas connection is needed between branches.

| Component | Configuration |
| --- | --- |
| Form | One required PDF in the binary field `document` |
| Default Data Loader | Split by page, attach source filename and sample labels |
| Recursive Character Text Splitter | 200-character overlap, chunk size follows the node default |
| Embeddings OpenAI | Same model on both branches, model follows node defaults unless set manually |
| Vector Store Retriever | Top 3 results |
| Question and Answer Chain | GPT-4o mini with retrieved context and a fallback for missing information |

## Run the demo

1. Download [DocMind_AI.json](DocMind_AI.json). Create a blank workflow in n8n and import the JSON from the workflow menu. Keep it unpublished for testing.
2. Select an OpenAI credential in **both Embeddings OpenAI nodes** and **OpenAI Chat Model**. Provider usage may incur charges. Confirm your credential supports the selected models.
3. Choose the same embedding model on both branches. For reproducibility, you can explicitly set both to `text-embedding-3-small` and the splitter size to 1,000 characters. Re-index whenever you change the embedding model.
4. Before uploading, set **both** memory keys to the same unused value, for example `docmind_demo_42`. The supplied key is `docmind_ai`. **Clear Store is enabled**, so an upload replaces content under that key.
5. Run **On form submission** in test mode and submit the sample PDF. Confirm the insert finishes. Inspect the loader output for readable text and the source filename.
6. Open the chat in the editor and ask the sample question. Use [the evaluation checklist](evaluation.md) to compare the answer with the document.

## Troubleshooting

- **Empty results** — Check both memory keys, embedding models and the insert execution. In-memory data can disappear. Upload again if needed.
- **Incorrect answer** — Inspect the retriever output first. If the supporting text is missing, investigate page extraction and chunking. If it is present, review the prompt and answer.
- **Missing filename** — Check that the form returns a binary property named `document`. The loader reads `$binary.document.fileName`.

## Scope and limitations

The repository contains an inactive workflow template. Credentials, live endpoints and stored vectors are excluded. The sample company, department and document type are fixed labels. Edit them for your documents.

Use a private test instance and fictional data. A memory key does not enforce access control. Protect the upload form before publishing and restrict chat access. A prompt alone cannot guarantee grounded answers or prevent prompt injection. For long-term use, add persistent storage, authenticated access, document isolation and regression tests.

## Portfolio summary

Built an 11-node n8n RAG workflow with separate PDF ingestion and chat triggers, page-aware document processing, OpenAI embeddings and top-three semantic retrieval for document Q&A.
