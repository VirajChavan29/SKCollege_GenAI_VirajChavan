# Insurance Document Q&A Assistant using RAG

**Academic Project -- Generative AI Internship**\
**Student:** Viraj Chavan\
**Class:** TYDS\
**Department:** Data Science\
**Project Repository:** `SKCollege_GenAI_VirajChavan`

## 1. Project Overview

The **Insurance Document Q&A Assistant** is an AI-powered application
that allows users to upload an insurance policy PDF and ask questions
about its contents.

The application uses **Retrieval-Augmented Generation (RAG)** to find
relevant information in the uploaded document and generate answers based
on the retrieved policy text. It is designed to make insurance documents
easier to understand.

## 2. Objectives

-   Upload and process insurance policy PDF files.
-   Extract text from PDF documents.
-   Divide extracted text into smaller chunks.
-   Convert text chunks into vector embeddings.
-   Store and search embeddings using FAISS.
-   Retrieve relevant policy sections for a user's question.
-   Generate clear answers using the Gemini API.
-   Display answers and retrieved policy passages in a Gradio interface.
-   Indicate when the requested information cannot be found in the
    uploaded document.

## 3. Technologies Used

  Technology              Purpose
  ----------------------- -----------------------------------------
  Python                  Main programming language
  Google Colab            Development environment
  PyMuPDF (`fitz`)        Extract text from PDF files
  Sentence Transformers   Generate text embeddings
  `all-MiniLM-L6-v2`      Embedding model
  FAISS                   Store and search vector embeddings
  Google Gemini API       Generate answers from retrieved context
  Gradio                  Build the interactive web interface
  NumPy                   Handle embedding arrays

## 4. How the System Works

1.  **PDF Upload:** The user uploads an insurance policy PDF.
2.  **Text Extraction:** PyMuPDF extracts selectable text from the PDF.
3.  **Text Chunking:** The extracted text is divided into smaller
    overlapping chunks.
4.  **Embedding Generation:** Sentence Transformers converts each chunk
    into a numerical vector.
5.  **Vector Storage:** FAISS stores the vectors for similarity search.
6.  **Question Retrieval:** The user's question is embedded and compared
    with stored vectors. Relevant chunks are retrieved.
7.  **Answer Generation:** The retrieved text and question are sent to
    Gemini with instructions to answer only from the supplied policy
    context.
8.  **Answer Display:** Gradio displays the answer and the retrieved
    policy information.

## 5. Project Structure

A suggested folder structure for submission is:

``` text
SKCollege_GenAI_VirajChavan/
│
├── Insurance_Document_QA_Assistant.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── sample_documents/
│   └── sample_insurance_policy.pdf
│
└── screenshots/
    ├── home_page.png
    ├── pdf_upload.png
    └── question_answer.png
```

Keep only files you actually include. Add screenshots and a sample PDF
only if you are permitted to share them.

## 6. Installation and Setup

### Option A: Run in Google Colab

1.  Open the project notebook in Google Colab.
2.  Run the installation cell:

``` python
!pip install -q pymupdf sentence-transformers faiss-cpu google-genai gradio
```

3.  Run the notebook cells in order, starting with imports and API
    setup.
4.  When prompted, enter your Gemini API key.
5.  Run the backend cells to load the embedding model and define the PDF
    processing, retrieval, and question-answering functions.
6.  Run the Gradio interface cell.
7.  Upload an insurance policy PDF and ask a question.

### Option B: Run Locally

1.  Install Python (a compatible recent Python version is recommended).
2.  Download or clone the project folder.
3.  Open a terminal in the project directory.
4.  Install the dependencies:

``` bash
pip install -r requirements.txt
```

5.  Open the notebook in Jupyter, or adapt the notebook cells to a
    Python script.
6.  Configure your Gemini API key securely before running the
    application.

> The notebook may contain Google Colab-specific features. If running
> locally, replace those features with suitable local equivalents.

## 7. Requirements

Create a `requirements.txt` file with:

``` text
pymupdf
sentence-transformers
faiss-cpu
google-genai
gradio
numpy
```

For a reproducible submission, record the versions that work in your
environment after testing.

## 8. Gemini API Key Configuration

The application requires a valid Gemini API key.

-   Create or obtain an API key through Google AI Studio.
-   Do not publish the key in the notebook, README, screenshots, GitHub
    repository, or ZIP file.
-   In Colab, use a secure prompt such as `getpass` to enter the key at
    runtime, or use Colab Secrets.
-   Check that the selected Gemini model is available to your API key
    and supported by the installed SDK.

Example:

``` python
from getpass import getpass
from google import genai

API_KEY = getpass("Enter your Gemini API key: ")
client = genai.Client(api_key=API_KEY)
```

Set the model name to a currently supported Gemini model in your
application code.

## 9. How to Use the Application

1.  Start the Gradio application.
2.  Upload an insurance policy PDF using the upload section.
3.  Select **Upload & Process PDF**.
4.  Wait for the processing status to confirm that the document is
    ready.
5.  Enter a question, for example:
    -   What are the major benefits covered under this policy?
    -   Is hospitalization covered?
    -   What is the waiting period?
    -   What are the exclusions?
    -   What documents are required for claim settlement?
    -   How can I make a cashless claim?
6.  Select **Ask AI Assistant**.
7.  Read the generated answer and review the retrieved policy passages
    and page references.

## 10. Expected Behaviour and Limitations

-   Answers should be based on the text retrieved from the uploaded
    policy.
-   If relevant information is not found, the application should say
    that it could not find the information in the uploaded policy.
-   The PDF must contain selectable text for the basic PyMuPDF
    extraction workflow. Scanned PDFs may require an OCR step.
-   Retrieval quality depends on PDF text quality, chunk size, embedding
    quality, and similarity thresholds.
-   Gemini API access, model availability, quotas, and internet
    connectivity can affect answer generation.
-   The assistant can make mistakes. Always verify important coverage,
    exclusions, waiting periods, and claim decisions against the
    original policy and the insurer.

## 11. Testing

Test the application with questions whose answers can be checked in the
uploaded policy.

  ------------------------------------------------------------------------
                           No. Test question         Expected result
  ---------------------------- --------------------- ---------------------
                             1 What are the benefits Relevant benefits
                               covered?              from the policy

                             2 Is hospitalization    Coverage details, if
                               covered?              stated

                             3 What is the waiting   Waiting-period
                               period?               details, if stated

                             4 What are the          Relevant exclusions,
                               exclusions?           if stated

                             5 What documents are    Listed claim
                               needed for a claim?   documents, if stated

                             6 How do I make a       Procedure, if stated
                               cashless claim?       

                             7 Who is eligible for   Eligibility
                               this policy?          conditions, if stated

                             8 What is the policy    Policy-period
                               period?               details, if stated

                             9 Ask about a detail    A not-found response
                               not mentioned in the  
                               PDF                   
  ------------------------------------------------------------------------

**Important:** Replace this table with your actual test results and
observations after running the application. Do not report a test as
successful unless you have performed it.

## 12. Future Enhancements

-   Add OCR support for scanned insurance documents.
-   Support multiple PDF uploads and document comparison.
-   Display clickable page references or highlighted source passages.
-   Add conversation history.
-   Improve retrieval with metadata filtering and reranking.
-   Add user authentication and secure document handling.
-   Add automated evaluation for retrieval accuracy and answer quality.

## 13. Academic Disclaimer

This project is developed for academic and learning purposes. It is an
informational assistant and does not provide official insurance, legal,
or financial decisions. Users should consult the insurer and refer to
the complete policy wording for authoritative information.

## 14. Author

**Viraj Chavan**\
**Class:** TYDS\
**Department:** Data Science\
**Project:** Insurance Document Q&A Assistant using Retrieval-Augmented
Generation (RAG)
