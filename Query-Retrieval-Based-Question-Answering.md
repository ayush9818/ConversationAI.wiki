![FlowChart](https://miro.medium.com/max/1400/1*bO2SPS9O1f8vhZosAhK7Xg.webp)

# **Problem Statement**
Given a database of frequently asked Question Answers, map the input query with the most relevant Question in the database and fetch the answer.

# Approach for finding Answer to an input Query
1. Encode all the questions using a Bert Variation Model. (Use msmarco-distilbert-base-dot-prod-v3 for large queries and distilbert-base-nli-stsb-mean-tokens for small queries). This Bert model has been trained to bring similar queries close to each other and dissimilar queries far from each other. There when we encode the query using this model, they are semantically closer to similar queries or documents which are present in the database. More Details on Models can be found here [https://www.sbert.net/docs/pretrained_models.html](Model)
2. Index the encoded documents using Faiss or Elastic Search for getting similarity score b/w query vector and the encoded documents.
3. Given an input query, encode the query using model mentioned above, and find the most similar question from faiss indexed database. Map the question with its answer.

# Finetuning on our own custom dataset
To finetune the distilbert model on our own dataset, we need sample generated queries from a given document so that they serve as a pair while training the model. So, first we have to generate synthetic queries for the documents and then use them to finetune the network.

### Synthetic Query Generation
For generating synthetic, a T5 Transformer has been used to generate 5 queries per paragraph or document. 

### Model Finetuning
The distilbert model is finetuned using the queries generated above.

# Code and Documentation
* [Code Link](https://github.com/ayush9818/ConversationAI/tree/main/query_retrieval)
* [Documentation Link](https://github.com/ayush9818/ConversationAI/blob/main/query_retrieval/docs.md)



