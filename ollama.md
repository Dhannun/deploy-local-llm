# Ollama API Reference

> Internal reference for interacting with the self-hosted Ollama instance.

---

## Base URL

| Environment | URL |
|-------------|-----|
| Local (server) | `http://127.0.0.1:11434` |
| Production | `https://ollama.yourdomain.com` |

---

## Authentication

All requests to the production endpoint **must** include the API key in the request header:

```
X-API-Key: your-secret-api-key-here
```

> Local access does not require an API key.

---

## Available Models

| Model | Purpose |
|-------|---------|
| `llama3.2:3b` | LLM — text generation, summarization, chat |
| `mxbai-embed-large` | Embeddings — converts text to vectors |

---

## Endpoints

### `POST /api/generate`
Single prompt inference. Best for summarization and one-shot tasks.

#### Required Body Fields

| Field | Type | Description |
|-------|------|-------------|
| `model` | string | Model to use |
| `prompt` | string | Input text |

#### Optional Body Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `stream` | boolean | `true` | Set to `false` for a single complete response |
| `system` | string | `null` | System prompt to set the model's behavior |
| `context` | array | `null` | Context from previous response for conversation continuity |
| `temperature` | number | `0.8` | Creativity level — lower is more focused, higher is more creative |
| `max_tokens` | number | model default | Maximum response length |

#### Minimum Request
```json
{
  "model": "llama3.2:3b",
  "prompt": "Your text here"
}
```

#### Recommended Request (Document Summarization)
```json
{
  "model": "llama3.2:3b",
  "prompt": "Summarize this document in 3 bullet points.",
  "system": "You are a helpful document summarization assistant.",
  "stream": false,
  "temperature": 0.3
}
```

#### Example cURL
```bash
curl https://ollama.yourdomain.com/api/generate \
  -H "X-API-Key: your-secret-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:3b",
    "prompt": "Summarize this document in 3 bullet points.",
    "system": "You are a helpful document summarization assistant.",
    "stream": false,
    "temperature": 0.3
  }'
```

#### Response
```json
{
  "model": "llama3.2:3b",
  "response": "Here is the summary...",
  "done": true,
  "context": [1, 2, 3],
  "total_duration": 5000000000,
  "prompt_eval_count": 20,
  "eval_count": 150
}
```

---

### `POST /api/chat`
Multi-turn conversation. Best for back-and-forth interactions.

#### Required Body Fields

| Field | Type | Description |
|-------|------|-------------|
| `model` | string | Model to use |
| `messages` | array | Array of message objects with `role` and `content` |

#### Message Roles

| Role | Description |
|------|-------------|
| `system` | Sets model behavior/persona |
| `user` | The human's message |
| `assistant` | The model's previous response |

#### Example cURL
```bash
curl https://ollama.yourdomain.com/api/chat \
  -H "X-API-Key: your-secret-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:3b",
    "stream": false,
    "messages": [
      { "role": "system", "content": "You are a helpful assistant." },
      { "role": "user", "content": "What is the capital of France?" },
      { "role": "assistant", "content": "The capital of France is Paris." },
      { "role": "user", "content": "What is it known for?" }
    ]
  }'
```

#### Response
```json
{
  "model": "llama3.2:3b",
  "message": {
    "role": "assistant",
    "content": "Paris is known for..."
  },
  "done": true
}
```

---

### `POST /api/embed`
Generate vector embeddings from text.

#### Required Body Fields

| Field | Type | Description |
|-------|------|-------------|
| `model` | string | Must be `mxbai-embed-large` |
| `input` | string | Text to embed |

#### Example cURL
```bash
curl https://ollama.yourdomain.com/api/embed \
  -H "X-API-Key: your-secret-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mxbai-embed-large",
    "input": "The document text you want to embed"
  }'
```

#### Response
```json
{
  "embeddings": [[0.123, 0.456, 0.789, ...]],
  "model": "mxbai-embed-large"
}
```

---

### `GET /api/tags`
List all available models on the Ollama instance.

#### Example cURL
```bash
curl https://ollama.yourdomain.com/api/tags \
  -H "X-API-Key: your-secret-api-key-here"
```

#### Response
```json
{
  "models": [
    { "name": "llama3.2:3b", "size": 2000000000 },
    { "name": "mxbai-embed-large", "size": 670000000 }
  ]
}
```

---

## Code Examples

### Python
```python
import httpx

OLLAMA_URL = "https://ollama.yourdomain.com"
API_KEY = "your-secret-api-key-here"
HEADERS = {
    "X-API-Key": API_KEY,
    "Content-Type": "application/json"
}

# LLM inference
def generate(prompt: str, system: str = None) -> str:
    payload = {
        "model": "llama3.2:3b",
        "prompt": prompt,
        "stream": False,
        "temperature": 0.3
    }
    if system:
        payload["system"] = system

    response = httpx.post(
        f"{OLLAMA_URL}/api/generate",
        headers=HEADERS,
        json=payload,
        timeout=300
    )
    return response.json()["response"]

# Embeddings
def embed(text: str) -> list[float]:
    response = httpx.post(
        f"{OLLAMA_URL}/api/embed",
        headers=HEADERS,
        json={
            "model": "mxbai-embed-large",
            "input": text
        },
        timeout=60
    )
    return response.json()["embeddings"][0]
```

### JavaScript / Node.js
```javascript
const OLLAMA_URL = "https://ollama.yourdomain.com";
const API_KEY = "your-secret-api-key-here";
const HEADERS = {
  "X-API-Key": API_KEY,
  "Content-Type": "application/json"
};

// LLM inference
async function generate(prompt, system = null) {
  const body = {
    model: "llama3.2:3b",
    prompt,
    stream: false,
    temperature: 0.3
  };
  if (system) body.system = system;

  const res = await fetch(`${OLLAMA_URL}/api/generate`, {
    method: "POST",
    headers: HEADERS,
    body: JSON.stringify(body)
  });
  const data = await res.json();
  return data.response;
}

// Embeddings
async function embed(text) {
  const res = await fetch(`${OLLAMA_URL}/api/embed`, {
    method: "POST",
    headers: HEADERS,
    body: JSON.stringify({
      model: "mxbai-embed-large",
      input: text
    })
  });
  const data = await res.json();
  return data.embeddings[0];
}
```

---

## Local Testing (on the server)

```bash
# Verify Ollama is running
curl http://127.0.0.1:11434/api/tags

# Quick LLM test
curl http://127.0.0.1:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:3b",
    "prompt": "Say hello!",
    "stream": false
  }'

# Quick embed test
curl http://127.0.0.1:11434/api/embed \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mxbai-embed-large",
    "input": "Hello world"
  }'
```

---

## Docker Management

```bash
# Start Ollama
docker compose up -d

# Stop Ollama
docker compose down

# View logs
docker logs ollama -f

# Pull a new model
docker exec ollama ollama pull <model-name>

# List loaded models
docker exec ollama ollama list

# Remove a model
docker exec ollama ollama rm <model-name>
```

---

## Notes

- Always set `stream: false` unless your client explicitly handles streaming chunks.
- Use a low `temperature` (0.2–0.4) for document summarization to get consistent, focused responses.
- The `context` field returned by `/api/generate` can be passed back in the next request to maintain conversation history without using `/api/chat`.
- Model files persist in the `ollama_data` Docker volume — pulling models only needs to be done once.
- Production timeout is set to **300 seconds** in Nginx — keep prompts and documents within reason to avoid timeouts.
