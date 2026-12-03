Model Card – Defence AI Assistant

1. Project Name

Defence AI Assistant

2. Model Information

This prototype uses the following pre-trained models:

- DistilGPT-2 – Text generation
- DistilBART CNN (sshleifer/distilbart-cnn-12-6) – Text summarisation

3. Intended Use

The project is designed for educational experiments with publicly available, unclassified Indian defence-related information.

4. Training Information

The models were used in their pre-trained form. No fine-tuning or additional model training was performed.

5. Evaluation

- A small acronym dictionary was tested using selected examples.
- One 1,000-word passage was used for summarisation.
- A 60-word summary was generated.
- Comprehensive factual accuracy and benchmark evaluation are pending.

6. Limitations

- Limited acronym dictionary.
- Simple keyword-based context identification.
- Summary factual accuracy requires further evaluation.
- Offline operation has not been validated.
- Performance on target hardware has not been measured.

7. Safety

The prototype is restricted to public, unclassified information. It must not be used for classified information, operational military decisions, targeting, or weapon-related instructions.

8. Future Improvements

- Expand and verify the acronym dataset.
- Improve context understanding.
- Perform factual evaluation.
- Validate offline operation.
- Add comprehensive safety testing.
