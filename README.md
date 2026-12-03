Defence AI Assistant

Project Overview

Defence AI Assistant is a beginner-level Python prototype developed to explore the use of Small Language Models (SLMs) for understanding publicly available Indian defence-related information.

The project provides basic acronym lookup, context-based acronym identification, text generation, and document summarisation.

Features

- Defence Acronym Assistant: Identifies selected defence acronyms and displays their full forms.
- Context-Based Identification: Uses simple Python keyword rules to identify different meanings of QR.
- Text Generation: Uses the pre-trained DistilGPT-2 model.
- Document Summarisation: Uses the DistilBART model to generate short summaries.
- PDF Text Extraction: Extracts text from public PDF documents using Python.

Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- DistilGPT-2
- DistilBART CNN
- PyPDF

Project Files

- "Defence_SLM_Assistant.ipynb" – Python implementation and experiments.
- "Defence_AI_Assistant_Progress_Report_4_Dec_2026.pdf" – Project progress report.

Current Status

The basic prototype and initial experiments have been completed. The summarisation model generated a 60-word summary from a selected 1,000-word passage.

The models were used in pre-trained form. No fine-tuning was performed.

Limitations

- The acronym dictionary contains a limited number of entries.
- Context identification uses simple keyword-based rules.
- Full factual evaluation of generated summaries is pending.
- Offline operation has not yet been validated.
- Comprehensive benchmark and safety testing remain future work.

Future Scope

- Expand the defence acronym dataset.
- Improve context-aware understanding.
- Perform factual accuracy evaluation.
- Test offline model execution.
- Improve safety and refusal mechanisms.

Disclaimer

This project is intended only for educational purposes and publicly available, unclassified defence information. It is not designed for classified information or operational military use.
