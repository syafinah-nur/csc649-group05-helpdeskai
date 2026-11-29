# UFix Custom Dataset

# Dataset Overview

The custom dataset has 48 question and answer pairs about IT helpdesk services for UiTM students and staff. It is the knowledge base for the UFix chatbot.

# Dataset Structure

- File: `it_faq.csv`
- Format: CSV
- Columns:
  - `Question`: a common IT helpdesk question.
  - `Answer`: the matching helpdesk answer.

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

The dataset was built from these official UiTM pages:

1. UiTM Jabatan Digital FAQ
   https://digital.uitm.edu.my/index.php/en/muat-turun/faq-spp
2. UiTM iCEPS UFUTURE User Manual
   https://iceps.uitm.edu.my/images/iceps/manual_guideline/manual_ufuture_2026_11092026.pdf
3. UiTM Student Portal FAQ
   https://simsweb.uitm.edu.my/SPORTAL_APP/SPORTAL_LOGIN/faqStudentPortal.pdf
4. UiTM Jabatan Digital Recover Password (Student)
   https://digital.uitm.edu.my/images/faq/recover_password_pelajar.pdf
5. UiTM Kad UCMS Manual Guideline
   https://kad.uitm.edu.my/docs/UCMS%20Manual%20Guideline.pdf
6. UiTM Jabatan Digital Microsoft Azure FAQ
   https://digital.uitm.edu.my/images/faq/MicrosoftAzure.pdf
7. UiTM Jabatan Digital Google Workspace Manual
   https://digital.uitm.edu.my/images/OnlineApps/MANUALGWorkspace.pdf
8. UiTM Jabatan Digital Software FAQ
   https://digital.uitm.edu.my/images/faq/faq_software2.pdf
9. UiTM Jabatan Digital SIMS Password
   https://digital.uitm.edu.my/images/faq/kata_laluan_sims.pdf
10. UiTM Jabatan Digital SIMS Academic FAQ
    https://digital.uitm.edu.my/images/faq/FAQ_SIMS_AKADEMIK.pdf
11. UiTM Jabatan Digital Cisco Webex Account
    https://digital.uitm.edu.my/images/downloads/info_keeper/Pelbagai/HowToApplyCiscoWebexAccount.pdf
12. UiTM Jabatan Digital Computer Problems FAQ
    https://digital.uitm.edu.my/images/faq/FAQ_MasalahKomputer_Penyelesaiannya.pdf

# Data Preparation

- Collected IT helpdesk questions and answers from official UiTM pages.
- Checked each entry for relevance to the chosen domain.
- Removed duplicates and unsuitable questions.
- Fixed missing values and CSV formatting.
- Rewrote some FAQ questions to improve keyword matching.

# Text Preprocessing

These steps run during retrieval:

- Convert to lowercase.
- Normalise keyword and spelling variations.
- Normalise selected singular and plural words.
- Remove English stop words but keep important negative words.

These steps apply to both FAQ questions and user inputs. The original CSV stays the same.

# Dataset Integration

The dataset is loaded and checked with Pandas. FAQ questions are turned into TF-IDF vectors, and cosine similarity measures how close each FAQ is to the user input.

The closest FAQ entries are retrieved and added to the Gemini prompt as domain knowledge.

For more detail on the retrieval pipeline and chatbot architecture, see the [main project README](../README.md).

# Data Privacy

The dataset holds general IT helpdesk information only. Personal information, student records, passwords, and other sensitive data must not be included.

# Dataset Limitations

- Covers only a small part of UiTM IT services.
- Questions are mostly in English.
- Information may become outdated when UiTM changes its systems or policies.
- Different wording and abbreviations may not match existing FAQ entries.

# Future Improvements

- Expand the dataset to cover more UiTM IT services.
- Add more wording variations for common questions.
- Improve English and Malay language coverage.
- Check and update FAQ answers against official UiTM sources regularly.