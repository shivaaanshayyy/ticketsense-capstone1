## TicketSense — Kartly Order-Desk Assistant
- **Author**: Shivanshi Maheshwari
- **Programme**: Forward Deployed Engineering — IIT Delhi × Varsity
- **Project**: Mini-Capstone 1

TicketSense is an evaluated LLM-powered customer support prototype for a simulated Indian e-commerce order desk. It classifies customer tickets into 12 supported intents or OTHER, uses a tool-driven agent to resolve routine order requests, and routes uncertain or unsupported requests to humans.

Recorded results  
**Metric	Result**
- Classification accuracy (GPT-OSS-20B, 60 held-out tickets)	80.00%
- Classification accuracy (GPT-OSS-120B, 60 held-out tickets)	91.67%
- Agent action accuracy (32 simulated tickets)	87.50%
- Ungrounded facts sent (independent audit)	0  
- Policy violations sent (independent audit)	0  
- Estimates per 1,000 classification tickets — 20B / 120B	$0.0997 / $0.1976
- API tests	5/5 passed  

The selected prompt is zero-shot (v1-zero). GPT-OSS-120B is the selected classification model and agent controller. The safety gate intercepted one problematic agent response. All six case-study success criteria were met in the recorded evaluation.

Costs are estimates using the supplied token prices, not actual billed amounts. The final classification benchmark reused cached responses; its latency is not representative of uncached live inference.  
**How it works**
1. Load the public Bitext customer-support dataset and the provided simulated Kartly order database.
2. Map tickets to the supported intents and create disjoint DEV, TEST and POOL splits.
3. Compare versioned prompts on DEV and validate structured output with Pydantic.
4. Run the selected classifier and tool-using JSON ReAct agent, then verify responses against tool observations and business policy.
5. Evaluate both models on held-out TEST; implement async batching, retries, pacing, timeouts and structured logging.
6. Expose the workflow via FastAPI (GET /healthz, POST /tickets) and test it with TestClient and stand-in models.
   
**Run the notebook**
1. Open ReferenceNotebookForProject.ipynb in Google Colab.
2. Select a CPU runtime; a GPU is not required.
3. Create your own Groq API key and HF_TOKEN and add it to Colab Secrets under the name GROQ_API_KEY and HF_TOKEN respectively. Enable notebook access. Never paste the key into code or commit it.
4. Run the notebook from top to bottom. The first cells install dependencies, load the dataset and connect to Groq. Google Drive mounting may require authorization when persistent response caching is enabled.
5. Review the comparison tables, API tests and final success-criteria summary. Live runs need adequate model quota. Cached reruns reduce repeated API calls; results and timing may differ on a fresh run.
The final notebook demonstrates and tests the API in-process; it does not require a hosted service.

**Limitations and next steps**
- Evaluation sets are small; test on a larger, more representative corpus.
- Improve semantic grounding and ambiguous intent separation.
- Add pre-execution authorization and transactional safeguards for state-changing commands.
- Measure uncached latency and throughput, integrate persistent storage and a real human queue, and add production authentication and monitoring.
**Data and acknowledgments**
- Dataset: Bitext Customer Support LLM Chatbot Training Dataset.
- Case study, starter notebook, simulated Kartly records, business rules and evaluation helpers: provided course materials.
- The reported metrics come from notebook executions, not invented or simulated performance figures (the reliability tests intentionally use stand-ins).
