Testing Report – Defence AI Assistant

1. Acronym Lookup Testing

- A small dictionary of defence-related acronyms was created.
- Selected acronym lookup examples were tested.
- Four initial context examples passed.
- Additional manual checks were performed for DRDO, AoN, GSQR, ToT, IDDM, RFI and L1.

2. Context Testing

- Simple keyword-based rules were implemented for QR.
- Procurement-related and Quick Response meanings were checked.
- This is a basic rule-based demonstration, not a trained context-understanding model.

3. Document Summarisation Testing

- A public PDF was uploaded and processed.
- Total extracted words: 3,032.
- Selected passage: 1,000 words.
- Generated summary: 60 words.
- The summary satisfies the maximum 120-word length requirement.

4. Evaluation Limitations

- Full factual verification of the generated summary is pending.
- ROUGE and BERTScore have not been calculated.
- A reliable project-wide hallucination rate has not been established.
- The previous 100 checks were prototype smoke checks, not an independent 100-item factual accuracy benchmark.

5. Conclusion

The initial prototype functions have been tested with selected examples. More comprehensive evaluation, independent test data, and offline testing are required for future development.
