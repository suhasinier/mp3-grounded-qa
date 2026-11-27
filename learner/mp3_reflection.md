# MP3 Reflection

## Grounding & abstention

The assistant correctly abstained on questions that could not be answered using the available documents. These included the questions about Professor Moriarty, an out-of-domain topic, and the Hound of the Baskervilles, which was not included in the corpus.

However, the assistant also abstained on two answerable questions: the original questions about the Red-Headed League and the Speckled Band. Although the expected source documents were retrieved, the retrieved chunks did not provide sufficient context for the assistant to generate a grounded answer.

During the investigation of the Julia Stoner question, I found that the relevant explanation was present in the corpus but appeared outside the default top-three retrieved chunks. When five chunks were inspected, the relevant explanation was found. The retrieval count and threshold were left unchanged, following the assignment instructions.

I retained the retrieval threshold of 0.3. The evaluation showed that the assistant could correctly reject unsupported questions, although it sometimes refused answerable questions when the retrieved context was insufficient.

## Citations

The purpose of citations is to connect the assistant's answers to the actual document chunks used to generate them. The `format_context` function numbers the retrieved chunks, while `validate_citations` checks whether the citation markers in the answer refer to valid source numbers.

During the selftest, `validate_citations` successfully accepted valid citation markers and identified a fabricated citation marker that did not correspond to an available source.

The evaluation also showed that four out of six answerable questions received grounded and cited answers in Step 5. This demonstrated that the assistant could provide traceable answers when the retrieved context contained sufficient supporting information.

## Reading your eval table

The Step 4 evaluation produced the following results:

- Retrieval hit rate: 1.0
- Grounded and cited rate: 0.5
- Abstention accuracy: 1.0
- Hallucination rate: 0.0

After adding my three learner questions, the Step 5 evaluation produced:

- Retrieval hit rate: 1.0
- Grounded and cited rate: 0.667
- Abstention accuracy: 1.0
- Hallucination rate: 0.0

The retrieval hit rate of 1.0 indicates that the expected source documents were retrieved for all six answerable questions. However, this does not necessarily mean that the retrieved chunks contained all the information required to answer the questions.

The grounded and cited rate improved from 0.5 to 0.667 after adding my questions. Both newly created answerable questions received grounded answers, and the new unanswerable question was correctly rejected.

The abstention accuracy remained at 1.0, and the hallucination rate remained at 0.0 for the should-abstain questions. These results show that the assistant was able to identify questions outside the available knowledge.

The weakest metric was the grounded and cited rate. In future, I would investigate retrieval quality and chunk selection to improve the context supplied to the language model. This could help reduce unnecessary abstentions on answerable questions.

## One surprise

One interesting observation was that retrieving the correct document did not always guarantee that the assistant could answer the question.

In the Julia Stoner question, the relevant explanation existed in the corpus and was stored in Qdrant, but it was not available in the default top-three retrieved chunks. When five chunks were inspected, the relevant explanation appeared.

This helped me understand the difference between retrieving the correct document and retrieving the exact information needed to answer a question.

I also understood the importance of abstention in a RAG system. A reliable assistant should not make up an answer when the available context is insufficient. It should clearly acknowledge when it does not know.

This project helped me understand how citations, abstention and evaluation work together to make a RAG application more trustworthy.

## Optional Step 7 — Threshold tuning

I experimented with three retrieval threshold values: 0.25, 0.30 and 0.35. The original threshold was 0.30.

For all three experiments, the evaluation results remained identical:

- Retrieval hit rate: 1.0
- Grounded and cited rate: 0.667
- Abstention accuracy: 1.0
- Hallucination rate: 0.0

Changing the threshold within this range did not affect the assistant's decisions on the nine evaluation questions. The two original answerable questions continued to be incorrectly rejected, while the other answerable questions received grounded answers and all three should-abstain questions were correctly rejected.

I decided to retain the original threshold of 0.30 because neither 0.25 nor 0.35 demonstrated an improvement in the evaluation results.

This experiment helped me understand that threshold tuning alone cannot solve every retrieval problem. The quality and relevance of the retrieved chunks are also important for producing grounded answers.