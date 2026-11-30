# NLP

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Natural language processing (NLP)** is the area of computer science that helps computers interpret and produce the language people speak and write. A translation app uses NLP when it turns an English message into a Spanish one.

## How can a computer tell whether a diner liked the soup?

A restaurant could use NLP to group written reviews by the opinion each diner expresses. This task is called **sentiment analysis**. Follow each review to its predicted label. Both diners use the word “good,” but adding “not” changes the opinion.

![Two soup reviews with opposite predicted labels (soup-review-sentiment.svg)](images/soup-review-sentiment.svg)

One way to teach a program this task is to show it reviews that people have already labeled. It learns which words and phrases tend to go with each label, then uses those patterns to predict a label for a new review.

## How is NLP different from a large language model?

**NLP is the field. A large language model (LLM) is one kind of tool used in that field.** An LLM learns patterns from vast amounts of text. In a chatbot, it builds a reply by predicting one small piece of text at a time.

For the soup reviews, a program can learn how strongly a phrase like “not good” points to a negative review and use those clues to choose a label. One method for doing this, **logistic regression**, works without an LLM. You could also give an LLM the same reviews and ask it to label each one as positive or negative. Both approaches perform the same NLP task.

LLMs power chatbots that answer questions and help people write. Specialized models also remain in use. For example, Google Cloud Translation lets developers translate the same English review into Spanish using either its standard Neural Machine Translation model or its Translation LLM.

## Who uses NLP in 2026, and what for?

- **Amazon shoppers read review highlights.** Amazon uses traditional machine learning to identify features such as a TV’s picture quality and whether buyers liked them. It then uses a smaller, specialized LLM to write the summary shoppers see.
- **Google Meet participants read live captions.** Speech recognition turns a speaker’s words into text in the same language. Google describes how it recognizes speech but does not specify whether an LLM helps produce these captions.
- **Wikipedia editors translate articles.** The method depends on the translation service they choose. For Spanish to Catalan, **Apertium works without an LLM**. It applies language rules to draft a translation, which the editor checks against the original before publishing.
- **Clinicians at Hertfordshire Community NHS Trust draft visit notes with Accurx Scribe.** The tool transcribes the conversation. Tandem’s LLM-powered scribe then turns the transcript into a draft note, which the clinician checks and approves before adding it to the patient’s record.

# Sources

- [IBM — What is natural language processing?](https://www.ibm.com/think/topics/natural-language-processing)
- [Jurafsky and Martin — What is a large language model?](https://web.stanford.edu/~jurafsky/slp3/1.pdf)
- [Jurafsky and Martin — Logistic Regression and Text Classification, §4.1](https://web.stanford.edu/~jurafsky/slp3/4.pdf#page=2)
- [Google Cloud — Translation models in the Advanced edition](https://docs.cloud.google.com/translate/docs/api-overview)
- [Amazon Web Services — How Amazon builds customer review highlights](https://aws.amazon.com/blogs/machine-learning/going-beyond-ai-assistants-examples-from-amazon-com-reinventing-industries-with-generative-ai/)
- [Google Workspace — How speech recognition produces Meet captions](https://workspace.google.com/blog/customer-stories/captions-world-without-sound)
- [MediaWiki — Translation services, Apertium’s language rules, and editor review](https://www.mediawiki.org/wiki/Content_translation/Machine_Translation)
- [Hertfordshire Community NHS Trust — Drafting notes from patient consultations](https://www.hct.nhs.uk/news-and-events/aipowered-technology-to-be-used-in-patient-consultations-5609)
- [Tandem Health CEO Lukas Saari on the LLMs behind its medical assistant](https://tech.eu/2026/05/12/very-difficult-for-us-competitors-in-europe-says-boss-of-healthtech-tandem-health/)
