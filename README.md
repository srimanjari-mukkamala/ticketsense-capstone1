TicketSense

An LLM system that sorts customer support tickets for Kartly, a fictional online store. It handles simple order requests and passes uncertain cases to a human.

What it does
Classifies tickets into 12 intents or OTHER
Looks up, tracks and cancels mock orders
Checks replies before sending them
Provides a FastAPI service
Results

Measure	Result:
Intent accuracy (gpt-oss-20b, 60 tickets)	0.983
Agent action accuracy (gpt-oss-120b, 32 tickets)	0.906
Unverified facts sent	0
Policy violations	0
API tests	5/5 passed

How to run:
Open the notebook in Google Colab.
Add your Groq API key to Colab Secrets as GROQ_API_KEY.
Run the cells from top to bottom.

The free plan's limits may mean a full run takes more than one day.

Note:
This is a learning project with small test sets and mock orders. It isn't ready for production.
