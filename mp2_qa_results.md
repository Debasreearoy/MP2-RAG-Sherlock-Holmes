# Result after excution and ask the questions 

 python mp2_rag.py ask
Mini-RAG over the Sherlock Holmes corpus.
Type your question. Empty line or Ctrl-C to exit.

? How did Sherlock Holmes discover where Irene Adler kept the photograph, and how did she ultimately outsmart him?

Sherlock Holmes discovered where Irene Adler kept the photograph by observing her actions during a staged incident. He disguised himself as a clergyman and created a distraction that caused a commotion, allowing him to see Adler retrieve the photograph from a sliding panel above the bell-pull in her sitting room. 

However, Irene Adler ultimately outsmarted Holmes by recognizing him in his disguise. After he left, she replaced the photograph with another picture of herself and left a letter addressed to Holmes, indicating that she was aware of his plan and had taken the photograph with her when she left the country. 

This sequence of events is detailed in "A Scandal in Bohemia" (Sections 11, 12, and 14).

  Sources:
    - A Scandal in Bohemia — Section 11
    - A Scandal in Bohemia — Section 14
    - A Scandal in Bohemia — Section 12
  Latency: 3799ms

? 
Exception ignored in: <function QdrantClient.__del__ at 0x7ef5b1cb32e0>
Traceback (most recent call last):
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/qdrant_client.py", line 172, in __del__
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/qdrant_client.py", line 181, in close
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/local/qdrant_local.py", line 113, in close
ImportError: sys.meta_path is None, Python is likely shutting down
labsuser@vscode:~/learner$ python mp2_rag.py validate

  Validating 2 questions from predefined_questions.jsonl…

  ✓ q1_red_headed_league_assistant
      Q: Who was the assistant working at Jabez Wilson's pawnshop, and what was his real identity?
      Cited: 01_red_headed_league.txt
      Expected: 01_red_headed_league.txt
      Facts matched: 1/5
      Latency: 2638ms

  ✓ q2_speckled_band_murder_weapon
      Q: What killed Julia Stoner at Stoke Moran, and how was the method discovered?
      Cited: 02_speckled_band.txt
      Expected: 02_speckled_band.txt
      Facts matched: 2/6
      Latency: 2333ms

  Source-match: 2/2

  Validating 3 questions from learner_questions.jsonl…

  ✓ q3_red_headed_league_bank_robbery
      Q: How did John Clay use the Red-Headed League to plan the bank robbery, and what clues allowed Holmes to discover the scheme?
      Cited: 01_red_headed_league.txt
      Expected: 01_red_headed_league.txt
      Facts matched: 1/6
      Latency: 3571ms

  ✓ q4_speckled_band_roy_lott_plan
      Q: Why did Doctor Roylott target Julia and Helen, and how did the unusual features of Julia's bedroom help him carry out his plan?
      Cited: 02_speckled_band.txt
      Expected: 02_speckled_band.txt
      Facts matched: 1/7
      Latency: 2737ms

  ✓ q5_scandal_in_bohemia_irene_adler
      Q: How did Sherlock Holmes discover where Irene Adler kept the photograph, and how did she ultimately outsmart him?
      Cited: 05_scandal_in_bohemia.txt
      Expected: 05_scandal_in_bohemia.txt
      Facts matched: 0/8
      Latency: 3186ms

  Source-match: 3/3
Exception ignored in: <function QdrantClient.__del__ at 0x7eba2d1972e0>
Traceback (most recent call last):
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/qdrant_client.py", line 172, in __del__
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/qdrant_client.py", line 181, in close
  File "/voc/work/.local/lib/python3.10/site-packages/qdrant_client/local/qdrant_local.py", line 113, in close
ImportError: sys.meta_path is None, Python is likely shutting down
labsuser@vscode:~/learner$ python mp2_rag.py ask
Mini-RAG over the Sherlock Holmes corpus.
Type your question. Empty line or Ctrl-C to exit.

? Who was the assistant working at Jabez Wilson's pawnshop, and what was his real identity?

The assistant working at Jabez Wilson's pawnshop was Vincent Spaulding. His real identity was not explicitly stated in the excerpts, but he was described as small, quick, and clever, with a fondness for photography. He managed the pawnshop while Wilson was occupied with the Red-Headed League. (Source: The Red-Headed League — Section 6 and Section 4)

  Sources:
    - The Red-Headed League — Section 6
    - The Red-Headed League — Section 1
    - The Red-Headed League — Section 4
  Latency: 2869ms

? What killed Julia Stoner at Stoke Moran, and how did Sherlock Holmes discover the method used?

Julia Stoner was killed by a snake, specifically a "speckled band," which was a venomous snake that Doctor Roylott had trained to kill her. Sherlock Holmes discovered the method used by examining the room where Julia died and noticing the peculiarities, including a bell-rope that was not functional and the presence of a ventilator that connected to Doctor Roylott's room. This led him to deduce that the snake was used as the murder weapon. 

(Source: The Adventure of the Speckled Band — Section 4 and Section 9)

  Sources:
    - The Adventure of the Speckled Band — Section 8
    - The Adventure of the Speckled Band — Section 9
    - The Adventure of the Speckled Band — Section 4
  Latency: 2649ms

? How did John Clay use the Red-Headed League to plan the bank robbery, and what clues allowed Holmes to discover the scheme?

John Clay used the Red-Headed League as a ruse to ensure that Jabez Wilson would be out of his shop for four hours each day, allowing Clay to tunnel from Wilson's cellar to the vault of the City and Suburban Bank. Holmes deduced this scheme by observing that the League was an elaborate device to facilitate Wilson's absence. 

Holmes discovered the scheme through several clues: he recognized Spaulding as John Clay, noted the recent shipment of gold to the bank, and observed Spaulding's frequent disappearances to the cellar. Additionally, the condition of Clay's trousers, which had white patches from digging, and the thumping of the pavement helped Holmes determine the direction of the tunnel leading to the bank vault (Source: The Red-Headed League — Sections 8, 9, and 11).

  Sources:
    - The Red-Headed League — Section 9
    - The Red-Headed League — Section 8
    - The Red-Headed League — Section 11
  Latency: 3438ms

? Why did Doctor Roylott target Julia and Helen, and how did the unusual features of Julia's bedroom help him carry out his plan?

Doctor Roylott targeted Julia and Helen because he wanted to eliminate them to secure his inheritance from their mother. The unusual features of Julia's bedroom, such as the dummy bell-rope that connected to the ventilator leading into Doctor Roylott's room and the bolted bed, facilitated his plan by allowing him to use a snake as a murder weapon without being detected. The bell-rope was a crucial part of his scheme, as it was designed to mislead Julia into thinking it was functional while it actually served as a means for the snake to enter her room. 

(Source: The Adventure of the Speckled Band — Sections 5 and 10)

  Sources:
    - The Adventure of the Speckled Band — Section 10
    - The Adventure of the Speckled Band — Section 5
    - The Adventure of the Speckled Band — Section 7
  Latency: 2753ms

? How did Sherlock Holmes discover where Irene Adler kept the photograph, and how did she ultimately outsmart him?

Sherlock Holmes discovered where Irene Adler kept the photograph by observing her actions during a staged incident. He disguised himself as a clergyman and, during a commotion, was carried into her house. Inside, he witnessed Adler dash to a sliding panel above the bell-pull, retrieve the photograph, and then replace it after realizing the fire alarm was false. This allowed Holmes to identify the location of the photograph.

However, Irene Adler ultimately outsmarted Holmes by recognizing him in his disguise. When he returned to her house the next day, he found that the photograph was gone and in its place was a letter addressed to him, indicating that she had anticipated his actions and had left the country with the photograph. 

(Source: A Scandal in Bohemia — Sections 11, 12, and 14)

  Sources:
    - A Scandal in Bohemia — Section 11
    - A Scandal in Bohemia — Section 14
    - A Scandal in Bohemia — Section 12
  Latency: 2877ms


# Result ovservation

  # MP2 – My RAG Question and Answer Results

I tested my RAG application with five questions. Two questions came from the assignment, and the other three were questions I created myself.

Below are the answers produced by my application and the story sections it used.

## Question 1 – The Red-Headed League

**Question:** Who was the assistant working at Jabez Wilson's pawnshop, and what was his real identity?

**Answer from my application:**

The assistant working at Jabez Wilson's pawnshop was Vincent Spaulding. The answer described him as a clever person who managed the pawnshop while Wilson was busy with the Red-Headed League. However, it did not identify his real identity as John Clay.

**Sources used:**
- The Red-Headed League — Sections 6, 1 and 4

## Question 2 – The Speckled Band

**Question:** What killed Julia Stoner at Stoke Moran, and how did Sherlock Holmes discover the method used?

**Answer from my application:**

Julia Stoner was killed by a poisonous snake known as the speckled band. Doctor Roylott had trained the snake to attack her. Holmes worked out what had happened by examining her room. He noticed that the bell-rope was not working and that the ventilator connected to Doctor Roylott's room.

**Sources used:**
- The Adventure of the Speckled Band — Sections 8, 9 and 4

## Question 3 – The Red-Headed League

**Question:** How did John Clay use the Red-Headed League to plan the bank robbery, and what clues allowed Holmes to discover the scheme?

**Answer from my application:**

John Clay used the Red-Headed League to keep Jabez Wilson away from his shop for four hours every day. This gave him time to dig a tunnel from the cellar to the bank vault.

Holmes worked out the plan by noticing that the League was really a distraction. He also recognised Spaulding as John Clay, noticed that he often went down to the cellar, and saw the white marks on his trousers from digging. These clues helped Holmes understand what was happening.

**Sources used:**
- The Red-Headed League — Sections 9, 8 and 11

## Question 4 – The Speckled Band

**Question:** Why did Doctor Roylott target Julia and Helen, and how did the unusual features of Julia's bedroom help him carry out his plan?

**Answer from my application:**

Doctor Roylott wanted to protect his inheritance, so he planned to get rid of Julia and Helen. He used the unusual layout of Julia's bedroom to carry out his plan. The dummy bell-rope and ventilator gave the snake a way into the room from his bedroom. The bed was also fixed to the floor, keeping it in the same position.

**Sources used:**
- The Adventure of the Speckled Band — Sections 10, 5 and 7

## Question 5 – A Scandal in Bohemia

**Question:** How did Sherlock Holmes discover where Irene Adler kept the photograph, and how did she ultimately outsmart him?

**Answer from my application:**

Holmes discovered where Irene Adler kept the photograph by disguising himself as a clergyman and creating a false alarm. During the confusion, he saw Irene go to a sliding panel above the bell-pull, where the photograph was hidden.

However, Irene recognised Holmes despite his disguise. She realised what he was trying to do and left the country with the photograph before he could get it. She also left him a letter and a photograph of herself.

**Sources used:**
- A Scandal in Bohemia — Sections 11, 14 and 12

## What I noticed 

The application usually found the correct story, but some answers missed important details. For example, it did not identify John Clay correctly in Question 1. This showed me that finding the right document does not always mean the AI will give a complete answer.