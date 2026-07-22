# e_commerce_assistant_agent
```
Customer message
       ↓
Structured intent router
       ├── General conversation
       │        ↓
       │   LangChain response agent
       │
       ├── Product search
       │        ↓
       │   Product agent with search tools
       │
       ├── Product recommendation
       │        ↓
       │   Recommendation agent
       │
       ├── FAQ
       │        ↓
       │   Retrieval tool + answer model
       │
       └── Order status
                ↓
          Deterministic verification
                ↓
          Order API call
                ↓
          Response model
```
