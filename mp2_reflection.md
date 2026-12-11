# MP2 Mini-Project Reflection – Sherlock Holmes RAG

## 1. What worked well

I was able to build a small RAG application using Python, OpenAI and Qdrant. I used five Sherlock Holmes story summaries and successfully divided them into smaller chunks. I stored 72 chunks in Qdrant.

I was happy to see that the application could answer questions about the stories and show which story and section the information came from. All five of my test questions retrieved the correct story.

## 2. What did not work well

At the beginning, I faced some problems with the Qdrant code because the version I installed did not support the old search method. I had to update the code to use a different method.

I also had an issue with my learner questions file because it contained some template instructions that were not valid JSON. After removing those lines, the validation worked.

Another problem was that some answers did not include all the important facts, even though the correct story was retrieved.

## 3. What I would improve

If I had more time, I would improve the instructions given to the AI so that it includes more relevant details in its answers.

I would also experiment with different chunk sizes and the number of retrieved chunks to see whether this improves the answers. I would test more questions from different stories as well.

## 4. One surprising thing I learned

One thing that surprised me was that the system could find the correct story but still miss important details in its answer.

This helped me understand that finding the right information and generating a complete answer are two different parts of a RAG application.

Overall, this project helped me understand how embeddings, vector databases and language models work together to answer questions using documents.