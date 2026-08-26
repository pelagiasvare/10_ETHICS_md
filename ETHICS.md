# ETHICS.md — Ethical Considerations for the AI Document Assistant

## 1. AI Feature Description
The application uses two AI capabilities:
1. **Retrieval-augmented generation (RAG):** answers questions from a user's uploaded documents.
2. **Text summarization:** condenses long inputs into short summaries.
Both are powered by third-party LLM APIs (OpenAI).

## 2. Potential Biases (3+)
1. **Retrieval bias** — If the uploaded documents themselves are biased or unrepresentative, answers will reflect those biases.
2. **Language bias** — Models perform best in English and support fewer languages well, disadvantaging non-English users.
3. **Undertrained-topic bias** — For niche or uncommon topics the model may rely on generic priors instead of the provided context.
4. **Population bias** — Training data over-represents certain demographics; outputs may encode stereotypes.

## 3. Mitigation Strategies
1. **For retrieval bias:** Answers are strictly restricted to retrieved context; show source citations so users can verify.
2. **For language bias:** Document supported languages; set expectations; log out-of-scope requests.
3. **For undertrained topics:** Add a low-similarity threshold that triggers "I don't know" rather than guessing.
4. **For population bias:** Periodic review of sample outputs; allow user feedback on wrong answers.

## 4. Transparency
- Users are told the assistant is AI-generated and may be imperfect.
- The UI labels AI answers as "AI-generated" and shows which document chunks were used.
- This document is linked from the app's About/Help page.

## 5. Data Privacy
- User documents and conversations belong to the user and are never used to train models.
- Secrets (API keys) are loaded from `.env`, never committed.
- Passwords are hashed with bcrypt; access requires JWT authentication.
- Users can delete documents and conversations at any time (cascade delete).
- Data in transit is protected by HTTPS; the vector index is stored locally or in the user's chosen storage.