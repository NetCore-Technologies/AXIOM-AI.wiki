# Models

AXIOM keeps model inspection local and explicit.

```bash
axiom model list
axiom model add my-model local safetensors
axiom model inspect ./models/my-model
axiom model search llama --path models
```

For published Hugging Face metadata:

```bash
axiom model info org/model
axiom model analyze org/model
axiom model pull org/model
```

Local inspection does not download weights. Metadata and pull commands require
network access, and private or gated repositories require an appropriate
Hugging Face login.
