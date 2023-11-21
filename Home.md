Welcome to the llm_science wiki!
Have you seen it? https://www.kaggle.com/competitions/kaggle-llm-science-exam
The competition is over but I'm working on a system that will hopefully improve on the high score.
The highest scoring notebook as of right now uses 2.5TB of reference data and takes 9 hours to complete.  Each of the top 50 teams have a score between 93% and 91%.  They all used top_k and RAG.

I just read https://jxnl.github.io/instructor/blog/2023/11/18/validate-citations/ and I figured I'd reach out in hopes that our interests might align on this project.

I'm still grasping at straws but I think the play right now is to create a dataset for training a model that excels at answering difficult science questions.  This repo gets you started on looking at the data and brainstorming schemas. https://github.com/MeDott29/llm_science

Can we use instructor to create a dataset that teaches a model to find the exact chunk of text a MCQ was generated from?
I see this work as one of the most important areas in the field right now. I believe it promises to unlock an unprecedented degree of dependability and confidence for both parties in the LLM + person partnership.
