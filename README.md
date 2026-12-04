# UFix UiTM IT Helpdesk Assistant

UFix is a chatbot that helps UiTM students and staff find answers to common university IT problems. It uses a custom FAQ dataset, TF-IDF retrieval, and the Google Gemini API.

Course: CSC649 Special Topics in Computer Science
Project: Building a Domain-Specific Chatbot Using a Custom Dataset and an LLM

# Team

- Member 1: [NUR SYAFINAH BINTI JOHARI], [syafinah-nur]
- Member 2: [AMIRATUL NURHANANI BINTI REZUAN], [Hanani-Rezuan]
- Member 3: [AINATUL AQILAH BINTI MOHD RASHID], [ainatulamr]

# Problem Statement and Objectives

Students and staff often need to check several university resources to find IT help. UFix puts common IT FAQs in one chat interface.

Objectives:

- Give relevant answers from a custom UiTM IT knowledge base.
- Find matching FAQs and use them to ground the LLM reply.
- Handle unclear and unsupported questions without guessing.
- Give users a simple interface to reach IT helpdesk information.

# Features

- FAQ search using TF-IDF and cosine similarity.
- Keyword cleanup and service name recognition.
- Clarification with up to four related FAQ suggestions.
- Gemini answers built from the retrieved FAQ.
- Fallback replies for unsupported questions and API failures.
- Streamlit chat interface with session history and a clear button.

# Domain and Dataset

The custom dataset is in `data/it_faq.csv`. It has 48 question and answer pairs in CSV format with two columns: `Question` and `Answer`.

# Domain Coverage

- Campus wifi and network
- iStudent Portal and SIMS
- UFUTURE
- Google Workspace
- Microsoft 365
- Password recovery
- VPN access
- Digital Student ID
- ICT helpdesk and reporting
- University software and licensing
- Digital library and research tools
- Basic computer troubleshooting

# Data Sources

These UiTM pages were used to prepare the dataset:

- UiTM Jabatan Digital FAQ
  https://digital.uitm.edu.my/index.php/en/muat-turun/faq-spp
- UiTM iCEPS UFUTURE User Manual
  https://iceps.uitm.edu.my/images/iceps/manual_guideline/manual_ufuture_2026_11092026.pdf
- UiTM Student Portal FAQ
  https://simsweb.uitm.edu.my/SPORTAL_APP/SPORTAL_LOGIN/faqStudentPortal.pdf
- UiTM Jabatan Digital Recover Password (Student)
  https://digital.uitm.edu.my/images/faq/recover_password_pelajar.pdf
- UiTM Kad UCMS Manual Guideline
  https://kad.uitm.edu.my/docs/UCMS%20Manual%20Guideline.pdf
- UiTM Jabatan Digital Microsoft Azure FAQ
  https://digital.uitm.edu.my/images/faq/MicrosoftAzure.pdf
- UiTM Jabatan Digital Google Workspace Manual
  https://digital.uitm.edu.my/images/OnlineApps/MANUALGWorkspace.pdf
- UiTM Jabatan Digital Software FAQ
  https://digital.uitm.edu.my/images/faq/faq_software2.pdf
- UiTM Jabatan Digital SIMS Password
  https://digital.uitm.edu.my/images/faq/kata_laluan_sims.pdf
- UiTM Jabatan Digital SIMS Academic FAQ
  https://digital.uitm.edu.my/images/faq/FAQ_SIMS_AKADEMIK.pdf
- UiTM Jabatan Digital Cisco Webex Account
  https://digital.uitm.edu.my/images/downloads/info_keeper/Pelbagai/HowToApplyCiscoWebexAccount.pdf
- UiTM Jabatan Digital Computer Problems FAQ
  https://digital.uitm.edu.my/images/faq/FAQ_MasalahKomputer_Penyelesaiannya.pdf

# Data Preparation

- Collected IT questions and answers for the domain.
- Checked each entry for relevance to university IT support.
- Removed duplicates and unsuitable questions.
- Fixed missing values and CSV formatting.
- Rewrote some FAQ questions to improve keyword matching.

# Text Preprocessing

These steps run during retrieval:

- Convert to lowercase.
- Normalise Unicode and punctuation.
- Normalise keyword and spelling variations.
- Normalise selected singular and plural words.
- Remove English stop words but keep important negative words.

These steps apply to both FAQ questions and user inputs. The original CSV stays the same.

# Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    B --> C[Chatbot Backend]
    C --> D[Input validation and normalisation]
    D --> E[TF-IDF retrieval and decision logic]
    F[Custom FAQ dataset] --> E
    E -->|Clear match| G[Prompt with FAQ context]
    G --> H[Google Gemini API]
    H -->|Successful response| I[Display reply]
    H -->|API failure or empty response| J[Original FAQ answer]
    E -->|Ambiguous query| K[Related FAQ suggestions]
    E -->|Unsupported query| L[Fallback response]
    E -->|Greeting or invalid input| M[Direct response]
    J --> I
    K --> I
    L --> I
    M --> I
    I --> B
```

See [Architecture Documentation](docs/architecture.md) for the full workflow.

# Model and Technologies

- Programming language: Python
- Dataset processing: Pandas
- Retrieval: Scikit-learn (TF-IDF and cosine similarity)
- LLM: Google Gemini API
- Frontend: Streamlit
- Environment config: python-dotenv
- Testing: Python unittest and mock

Settings:

- Model identifier: `gemini-3.5-flash`
- Temperature: 0.2
- Maximum output tokens: 1024
- High confidence threshold: 0.45
- Low confidence threshold: 0.25
- Ambiguity margin: 0.10
- Adaptive suggestion factor: 0.6
- Maximum FAQ suggestions: 4

# Repository Structure

```text
csc649-groupnn-helpdeskai/
├── app/
│   └── app.py
├── data/
│   ├── it_faq.csv
│   └── README.md
├── src/
│   ├── chatbot.py
│   ├── prompts.py
│   └── retrieval.py
├── tests/
│   ├── test_chatbot.py
│   ├── test_questions.csv
│   └── test_retrieval.py
├── docs/
│   ├── architecture.md
│   ├── meeting-notes.md
│   └── test-results.md
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

# How to Run

Run these commands from a terminal.

# 1. Clone the repository

```bash
git clone https://github.com/syafinah-nur/csc649-group05-helpdeskai.git
cd csc649-group05-helpdeskai
```

# 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

# 3. Set up the API key

Create a `.env` file in the project root using `.env.example` as a template. Replace the placeholder with your own Gemini API key:

```dotenv
GEMINI_API_KEY=your-api-key
```

Never commit the `.env` file or share the API key. The `.env` file is excluded by `.gitignore`.

# 4. Start the chatbot

From the project root, run:

```bash
python -m streamlit run app/app.py
```

Open the local URL shown in the terminal, usually `http://localhost:8501`.

# Testing and Evaluation

Run the retrieval and chatbot tests from the project root:

```bash
python -m tests.test_retrieval
python -m unittest discover -s tests -p "test_chatbot.py" -v
```

Final results:

- Retrieval test cases: 18 passed, 0 failed, 100 percent
- Automated chatbot test methods: 13 passed, 0 failed, 100 percent
- Total: 31 passed, 0 failed, 100 percent

The chatbot tests mock the Gemini API. These results measure selected retrieval and chatbot behaviours, not the factual accuracy of every live LLM reply.

See [Testing and Evaluation](docs/test-results.md) for experiments, manual testing, and known limitations.

# Demo and Sample Interactions

Demonstration: https://drive.google.com/file/d/1r1p88WSwFr_55G0BcF46e0leHU3D7kDL/view?usp=sharing 

Chatbot screenshot: refer `docs/screenshots/chatbot_response1.png` and `docs/screenshots/chatbot_response2.png`

Sample interactions:

- "What should I do if I forget my UiTM iStudent Portal password?" returned structured password reset steps.
- "pass" returned a fallback because the abbreviation was not recognised.
- "password" asked for clarification and suggested three related FAQ questions.

The first and third show useful replies. The second shows a retrieval limitation.

# Security and Privacy

- API keys are stored in a local `.env` file.
- Users are reminded not to enter passwords or sensitive information.
- The prompt tells the model not to ask for credentials or invent university policies.
- UFix does not access accounts, reset passwords, or change university systems.
- Unsupported IT issues are directed to the UiTM ICT Helpdesk at https://units.uitm.edu.my.

# Limitations

- The dataset has only 48 FAQ entries and may become outdated.
- TF-IDF matches words, not meaning.
- Abbreviations, spelling mistakes, and unusual wording may not be recognised.
- Retrieval is mainly for English questions. Malay support is limited.
- FAQ suggestions can be incomplete or loosely related.
- Chat history is shown but not used as context for later questions.
- The chatbot handles one question at a time.
- The Gemini API may be unavailable. Replies are not guaranteed to be accurate.

# Future Improvements

- Expand and update the FAQ dataset.
- Improve English and Malay retrieval and abbreviation recognition.
- Explore semantic retrieval and session based memory.
- Improve FAQ suggestions and support multiple questions in one message.

# Teamwork Documentation

See [Meeting and Development Notes](docs/meeting-notes.md) for project decisions and progress. 

# GenAI Use

This project follows the CSC649 Tahap 3 (Kolaborasi Hibrid, 31 to 60 percent) GenAI guidelines.

ChatGPT was used to help with code guidance, retrieval design, testing guidance, and documentation drafting. Google Gemini is the chatbot LLM that turns retrieved FAQ context into replies.
