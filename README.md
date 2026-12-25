# PRO Detector

A browser-based text stylometry project developed by a team of Computer Science and Engineering students at Nagarjuna College of Engineering and Technology.

PRO Detector explores how observable writing-style features can be combined into an interpretable, heuristic indication of similarity to AI-generated text. It runs entirely in a browser using HTML, CSS, and JavaScript, without an external AI API or server.

## Features

- Paste English text or choose a local `.txt` file.
- Analyze seven stylistic signals: sentence rhythm, vocabulary diversity, common phrases, apostrophe-bearing words, first-person language, average token length, and punctuation.
- View a weighted score, an uncertain category, and a feature-by-feature breakdown.
- Try built-in examples and view sentence and vocabulary statistics.
- Input text is processed locally; no account, API key, or external service is required.

## Getting started

Download or clone the repository and open `index.html` in a modern web browser. Paste at least 20 words, then select **Analyze with PRO Detector**. Longer passages are more useful for exploring the features.

## How it works

1. Tokenize the input and split it into sentence segments.
2. Calculate seven text-style features, including moving-average type-token ratio (MATTR).
3. Normalize each feature and combine them using fixed weights.
4. Map the combined score through a sigmoid and display the result and individual measurements.

## Limitations

This is a rule-based prototype, not a trained or independently validated classifier. The displayed percentage is a heuristic score, not a calibrated probability of AI authorship. The tool is not suitable for determining authorship, academic misconduct, or making hiring decisions. Genre, editing, language background, and passage length affect the results. Built-in examples demonstrate functionality rather than establish accuracy. Corpus-based validation and fairness testing remain future work.

## Team

A collaborative academic project by Amrutha S and her teammates, as credited in the application.

