# Hi, I'm Manjeet Kaur

**B.Tech in Computer Science and Engineering · Bennett University · Class of 2028**

I'm interested in how machine learning models make decisions when different signals disagree. What happens when a resume describes the right experience but uses different words from the job description? What if an image and its caption tell different stories?

I'm looking for **2027 internships in data science, NLP and applied machine learning** in India and abroad.

## Featured projects

### [Multimodal Fake News Detection](https://github.com/Manjeet-13/multimodal-fake-news-detection)

How much does fine-tuning help a vision-language model classify image and headline pairs? On 994 Fakeddit test posts, our team’s Qwen2.5-VL model reached **88.43% accuracy** after one epoch of QLoRA fine-tuning. The CLIP + RoBERTa baseline scored 84.51%. The tuned model corrected 88 baseline mistakes but missed 49 posts the baseline got right.

[Explore the training notebook](https://github.com/Manjeet-13/multimodal-fake-news-detection/blob/main/qwen_qlora.ipynb) · [See the results and error analysis](https://github.com/Manjeet-13/multimodal-fake-news-detection#results)

### [AI Resume Screening System](https://github.com/Manjeet-13/AI-Resume-Screening-System)

This team project compares a resume with a job description. It looks at the meaning of the text, shared keywords, skills, resume structure and experience. You can inspect the individual scores to see why two resumes might rank differently.

**How does the score work?** Here's a hypothetical example using the scoring formula when the sentence embedding model is available.

| Signal | Example score out of 100 | Weight | Points |
| :--- | ---: | ---: | ---: |
| Similarity in meaning | 80 | 35% | 28 |
| Keyword overlap | 60 | 20% | 12 |
| Skills matched | 80 | 25% | 20 |
| Resume structure | 90 | 10% | 9 |
| Experience | 70 | 10% | 7 |
| **Total** | | **100%** | **76** |

The **76/100** describes how closely the resume matches the job description under these weights. It doesn't predict whether the person will succeed in the job.

[Explore the matching code](https://github.com/Manjeet-13/AI-Resume-Screening-System/blob/main/app/matcher.py) · [View the project setup](https://github.com/Manjeet-13/AI-Resume-Screening-System#readme)

## What I'm learning

- **Python** — writing small programs with lists, conditions and functions, then testing how the output changes with different inputs.
- **Model evaluation** — comparing predictions from text and image models and investigating the cases where they disagree.

[Connect with me on LinkedIn](https://www.linkedin.com/in/manjeet-kaur-410685326/)
