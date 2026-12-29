# AskTel-Semantic-FAQ-Search-and-AI-Answer-Layer-for-a-Telecom

# Business problem

NovaTel (a fictional Indian mobile operator) has 40 help-centre FAQs. Customers type questions in their own words, website keyword search often fails, and contact-centre calls keep rising. The head of digital care asks: would semantic search find the right answer more often, by how much, and what would an AI assistant on top of it look like?

# Step	

1)Load FAQs and 80 labelled test queries

2)Prompt lab: zero-shot vs few-shot intent classification	

3)Keyword search: TF-IDF and BM25	

4)Semantic search: embeddings + cosine	

5)Evaluate: recall@1, recall@3, MRR, by query style	

6)Hybrid search with Reciprocal Rank Fusion	

7)Vector database with a metadata filter (ChromaDB, optional)	

8)Structured JSON answers with a human-handoff flag	

9)Function calling for live account data	
