# Step-by-Step Walkthrough: MongoDB Vector Search Agent with Azure AI Foundry

This guide walks you through deploying the MongoDB Vector Search Agent from scratch. It addresses the gotchas and gaps in the original README and is designed for first-time users who want to get this running on their first try.

**Estimated time**: 60-90 minutes

## What You'll Build

A hosted AI agent in Azure AI Foundry that answers questions about a movie database using three different query strategies:
- **Direct queries** ("Show me movies from 1994")
- **Aggregations** ("Top 10 highest rated sci-fi movies")
- **Semantic search** ("Find movies about hope and redemption")

## Architecture

```
User → Foundry Agent (gpt-4.1) → ┬→ EmbeddingGenerator (Azure Function → Azure OpenAI)
                                  └→ MongoDB MCP Server (Container App → Atlas)
```

The agent decides which path to take based on the query type.

---

## Prerequisites

Before starting, install or set up:

1. **Azure subscription** with permission to create resources
2. **Azure CLI** — `brew install azure-cli` (macOS) or [download for Windows](https://learn.microsoft.com/cli/azure/install-azure-cli)
3. **Azure Functions Core Tools v4** — `brew tap azure/functions && brew install azure/functions/azure-functions-core-tools@4`
4. **MongoDB Atlas account** — free tier is fine
5. **Python 3.11+** (for the function code)

Verify everything is installed:

```bash
az version
func --version
python3 --version
```

---

## Phase 1: MongoDB Atlas Setup

### 1.1 Create your cluster and load sample data

1. Sign in to [MongoDB Atlas](https://cloud.mongodb.com)
2. Create a free M0 cluster (or use an existing one)
3. From the cluster's three-dot menu, choose **Load Sample Dataset**
4. Wait for the load to complete (~5 minutes)

### 1.2 Allow network access from Azure

> **Why this matters:** Your MCP Server will run in an Azure Container App with a different IP than your laptop. If you don't allowlist Azure, the deployed MCP Server can't connect to Atlas — and the error you'll see is misleading ("invalid connection string").

1. In Atlas, go to **Network Access** → **+ Add IP Address**
2. For demos: choose **Allow access from anywhere** (`0.0.0.0/0`)
3. For production: use specific Azure IP ranges or VNet peering

### 1.3 Create a database user

1. **Database Access** → **+ Add New Database User**
2. Username/password authentication (record these — you'll need them)
3. Built-in role: **Read and write to any database** (or just `readAnyDatabase` for safety)

### 1.4 Create the vector search index

> **Why this matters:** The agent's instructions reference an index called `vector_index`. The index name must match exactly.

1. **Atlas Search** → **Create Search Index**
2. Choose **JSON Editor**
3. Database: `sample_mflix`, collection: `embedded_movies`
4. **Index name**: `vector_index` (exact spelling)
5. Paste this definition:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "plot_embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}
```

6. **Create**. Wait until status shows **Active** (~1-2 minutes).

### 1.5 Get your connection string

1. Click **Connect** on your cluster → **Drivers**
2. Copy the connection string (`mongodb+srv://...`)
3. Replace `<password>` with your actual password
4. Save it somewhere safe — you'll use it in Phase 3

---

## Phase 2: Azure Foundry Setup (Do This Before Anything Else)

> **Why this matters:** The hardest part of this whole setup is getting Azure OpenAI and Foundry into the same compatible region. Doing it first means everything else lines up.

### 2.1 Create the Foundry project (use the New Foundry UI)

1. Go to [ai.azure.com](https://ai.azure.com)
2. **Make sure the "New Foundry" toggle (top right) is ON**
3. Click **+ Create project** (top left where the project name appears)
4. Give it a name like `mongodb-agent-project`
5. Expand **Advanced options**:
   - **Resource group**: create a new one (e.g., `<your-initials>-mongodb-foundry-rg`) so you can clean up easily later. Replace `<your-initials>` with your own — don't reuse anyone else's prefix to avoid collisions.
   - **Location**: **East US 2** (this region is well-supported for the Agent Service)
6. Click **Create**

> **What this creates:** An `AIServices` resource (the new-style Foundry resource that includes Azure OpenAI built in) plus a project on top of it. **Do not** create a separate Azure OpenAI resource — the project's resource includes one.

### 2.2 Deploy the embedding model

1. From your project, navigate to **Models + endpoints** (or **Model catalog**)
2. Click **+ Deploy model** → **Deploy base model**
3. Search for `text-embedding-ada-002`
4. **Deployment name**: `text-embedding-ada-002` (match the model name exactly — the function code uses this as part of the URL path)
5. **Deployment type**: **Global Standard** (best availability)
6. Click **Deploy**

### 2.3 Capture credentials

You'll need these in Phase 4. From your Foundry project home page:

- **Azure OpenAI endpoint**: `https://<your-foundry-resource>.openai.azure.com` (truncated on the home page; click to copy the full value)
- **API key**: copy from the same panel

> **Save both values** in a temporary note. You'll plug them into the Azure Function later.

---

## Phase 3: Deploy the MongoDB MCP Server

### 3.1 Log in to Azure CLI

```bash
az login
az account set --subscription "<your-subscription-name>"
```

### 3.2 Deploy the MCP Server

> **Why we use the same resource group:** It groups everything for easy cleanup later — `az group delete --name <your-resource-group>` removes everything.

```bash
az deployment group create \
  --resource-group <your-resource-group> \
  --template-file deploy/mcp-server/main.bicep \
  --parameters mdbConnectionString="<your-atlas-connection-string>"
```

This takes 1-2 minutes. When it finishes, look at the `outputs` section for `mcpServerUrl`. **Save this URL** — you'll need it for the agent. It looks like:

```
https://mongo-mcp-server.<random>.eastus2.azurecontainerapps.io/mcp
```

### 3.3 Verify the MCP Server is running

The MCP Server speaks **JSON-RPC** over HTTP. Before an AI agent (or you) can call any tools, you have to do a **handshake** called `initialize`. This is the MCP equivalent of "hello, I'm a client."

```bash
curl -s -X POST <your-mcp-server-url> \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "capabilities": {},
      "clientInfo": {"name": "test", "version": "1.0"}
    }
  }'
```

You should see a response containing `"name":"MongoDB MCP Server"`. If you don't, troubleshoot before moving on.

> **Note on the `Accept` header:** The MCP HTTP transport uses **Server-Sent Events (SSE)** for responses, so you must accept both `application/json` and `text/event-stream`. Without that header you'll get a "Not Acceptable" error.

### 3.4 List the available MCP tools

This proves the MCP Server is fully functional and shows you everything an AI agent can do with it. The handshake response includes a session ID in the response headers — you'll need it for subsequent calls.

**Step 1**: Run the initialize call again, but this time capture the response headers with `-D-`:

```bash
curl -s -D- -X POST <your-mcp-server-url> \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "capabilities": {},
      "clientInfo": {"name": "test", "version": "1.0"}
    }
  }'
```

Look for a line in the headers like:

```
mcp-session-id: 2ed6ba77-03e0-4b22-9d72-6e8110ffbf60
```

**Step 2**: Use that session ID to list the tools:

```bash
curl -s -X POST <your-mcp-server-url> \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: <paste-session-id-here>" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }'
```

You should see a response listing 15 tools including `find`, `aggregate`, `count`, `list-databases`, `list-collections`, `connect`, and others. These are the MongoDB operations exposed to the agent.

### 3.5 Run a real query against your Atlas cluster

Verify that the MCP Server can actually query MongoDB. Using the same session ID:

```bash
curl -s -X POST <your-mcp-server-url> \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: <paste-session-id-here>" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "find",
      "arguments": {
        "database": "sample_mflix",
        "collection": "movies",
        "filter": {"title": "The Shawshank Redemption"},
        "projection": {"title": 1, "year": 1, "plot": 1, "imdb.rating": 1}
      }
    }
  }'
```

You should see a response containing The Shawshank Redemption (1994), IMDb rating 9.3.

> **If this fails with "The configured connection string is not valid":** Your Atlas cluster isn't allowing connections from the Container App's IP. Go back to Atlas → Network Access and add `0.0.0.0/0` (Phase 1.2). The MCP Server can run, but it can't reach MongoDB.

> **What this proves:** End-to-end connectivity from your laptop → MCP Server → Atlas. If this works, the agent will work too — any later issues are about agent configuration, not infrastructure.

---

## Phase 4: Deploy the Embedding Function

### 4.1 Create a storage account

> **Note on naming:** Storage account names must be **globally unique** across all of Azure, lowercase, no dashes, max 24 chars. Add your initials and some numbers.

```bash
az storage account create \
  --name <your-unique-storage-name> \
  --resource-group <your-resource-group> \
  --sku Standard_LRS
```

### 4.2 Create the function app

> **Note on naming:** Function app names are also globally unique. Prefix with your initials.

```bash
az functionapp create \
  --name <your-unique-function-name> \
  --resource-group <your-resource-group> \
  --storage-account <your-unique-storage-name> \
  --consumption-plan-location eastus2 \
  --runtime python \
  --runtime-version 3.11 \
  --functions-version 4 \
  --os-type Linux
```

You may see a warning about `vnet_route_all_enabled` — ignore it, it's harmless.

### 4.3 Configure the function app with your Azure OpenAI credentials

Use the **endpoint and key from Phase 2.3** (the Foundry project's built-in Azure OpenAI):

```bash
az functionapp config appsettings set \
  --name <your-unique-function-name> \
  --resource-group <your-resource-group> \
  --settings \
    AZURE_OPENAI_ENDPOINT="https://<your-foundry-resource>.openai.azure.com" \
    AZURE_OPENAI_API_KEY="<your-key>" \
    EMBEDDING_MODEL="text-embedding-ada-002"
```

> **Critical:** This must be the OpenAI resource attached to your Foundry project. Do not point it at a separately-created Azure OpenAI resource — region mismatches will cause 401 errors later.

### 4.4 Deploy the function code

```bash
cd src/embedding-function
func azure functionapp publish <your-unique-function-name>
```

You may see a warning that your local Python version differs from 3.11. Ignore it — the code is simple and works on both.

When it completes, you'll see:
```
generate_embedding - [httpTrigger]
    Invoke url: https://<your-function>.azurewebsites.net/api/embed
```

**Save this URL** — you'll need it for the agent's OpenAPI tool.

### 4.5 Verify the function works

**Step 1: Health check** — confirms the function is running and has its environment variables set:

```bash
curl -s https://<your-function>.azurewebsites.net/api/health
```

Expect:
```json
{"status": "healthy", "model": "text-embedding-ada-002", "endpoint_configured": true}
```

If `endpoint_configured` is `false`, the function app settings (Phase 4.3) didn't take effect. Re-run the `appsettings set` command.

**Step 2: Generate an embedding** — confirms the function can actually call Azure OpenAI:

```bash
curl -s -X POST https://<your-function>.azurewebsites.net/api/embed \
  -H "Content-Type: application/json" \
  -d '{"text": "movies about hope and redemption"}'
```

The raw response has 1536 floats, which is hard to read. Pipe it through Python for a cleaner view:

```bash
curl -s -X POST https://<your-function>.azurewebsites.net/api/embed \
  -H "Content-Type: application/json" \
  -d '{"text": "movies about hope and redemption"}' | python3 -c "
import sys, json
data = json.load(sys.stdin)
if 'error' in data:
    print(f'Error: {data[\"error\"]}')
else:
    print(f'Model: {data[\"model\"]}')
    print(f'Dimensions: {data[\"dimensions\"]}')
    print(f'First 5 values: {data[\"embedding\"][:5]}')
"
```

Expect output like:
```
Model: text-embedding-ada-002
Dimensions: 1536
First 5 values: [0.008120447, -0.043966785, -0.017505763, ...]
```

> **Common errors:**
> - **`HTTP Error 401: PermissionDenied`** — wrong API key, or the key belongs to a different Azure OpenAI resource. Verify Phase 4.3.
> - **`HTTP Error 404: Resource Not Found`** — the `EMBEDDING_MODEL` setting doesn't match the deployment name in Foundry. Both must be exactly `text-embedding-ada-002`.
> - **`HTTP Error 500`** with no clear cause — your Azure OpenAI endpoint URL might have extra path segments. It should be just `https://<resource-name>.openai.azure.com` — the function code appends the rest itself.

---

## Phase 5: Create the Foundry Agent

### 5.1 Create the agent

1. Go back to your Foundry project at [ai.azure.com](https://ai.azure.com)
2. **New Foundry toggle**: ON (verify)
3. Navigate to **Agents** → **+ New agent** (or click **Create agents** from the home page)
4. **Name**: `mongodb-search-agent`
5. **Model**: `gpt-4.1` (or whatever model you have deployed; gpt-4o also works)

### 5.2 Add the instructions

Paste the entire content of [docs/agent-instructions.md](agent-instructions.md) starting from "You are a movie database assistant..." through to the end of the file (skip the first 5 lines of header).

> **Tip:** Add this line at the very top of the instructions to prevent the agent from asking for a connection string:
>
> ```
> IMPORTANT: You are already connected to MongoDB. The MCP Server is pre-configured with a connection string. Do NOT use the connect tool. Do NOT ask the user for a connection string. Just use the find and aggregate tools directly.
> ```

### 5.3 Add the EmbeddingGenerator (OpenAPI tool)

1. In the agent's **Tools** section, click **+ Add** → **OpenAPI tool**
2. Fill in:
   - **Name**: `EmbeddingGenerator`
   - **Description**: `Generates embeddings for semantic search`
   - **Authentication method**: Look for **Anonymous** in the dropdown. If only "Connection" is available, see the workaround below.
3. Paste the OpenAPI schema from [docs/openapi-schema.json](openapi-schema.json), but **change line 10**:
   ```
   "url": "https://<your-function-name>.azurewebsites.net/api"
   ```
4. Save

> **Workaround for "Connection" only:** If the form only allows "Connection" auth, create a new connection with dummy values:
> - **Key**: `x-api-key`
> - **Value**: `anonymous`
>
> The function ignores auth headers since it's deployed anonymously. After the tool is created, you can edit it and switch to "Anonymous" if that option appears.

### 5.4 Add the MongoDB MCP Server tool

1. **+ Add** → **MCP Server** (look in Tools, may also be called "Custom MCP")
2. Fill in:
   - **Name**: `MongoDB`
   - **Remote MCP server endpoint**: `<your-mcp-server-url>` (from Phase 3.2)
   - **Authentication**: **Unauthenticated** (matches the Bicep `MDB_MCP_HTTP_AUTH_MODE: none` setting)
3. Save

### 5.5 Save and test

1. Click **Save** at the top of the agent page
2. In the right-hand chat panel, try a direct query first:
   ```
   Show me movies from 1994
   ```
3. Then a semantic query:
   ```
   Find movies about hope and redemption
   ```

---

## Phase 6: Verify and Troubleshoot

### Check the Traces tab

If something doesn't work, click **Traces** at the top of the agent page. You'll see exactly what tools the agent called and what they returned. This is your best debugging tool.

Look for:
- **`mcp_call: find`** or **`mcp_call: aggregate`** — should have a result with movie data
- **`generateEmbedding`** — should return a 1536-dim vector when doing semantic search
- Any errors in the `output` field

### Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| "Agents is unavailable in the region..." | Foundry project and Azure OpenAI in different regions | Recreate one to match the other (East US 2 recommended) |
| "The configured connection string is not valid" | Atlas Network Access not allowing Azure IPs | Set Atlas Network Access to `0.0.0.0/0` |
| `HTTP Error 401: PermissionDenied` from embedding function | Function app pointing to wrong Azure OpenAI resource | Update function app settings (Phase 4.3) |
| `HTTP Error 404: Resource Not Found` from embedding function | `EMBEDDING_MODEL` setting doesn't match the deployment name | Update setting to match the deployment name in Foundry |
| Agent says "I need a connection string" | Instructions not pasted, or didn't include the "you are already connected" guidance | Re-paste instructions, include the IMPORTANT block |
| Agent uses regex find instead of vector search | Instructions missing or vector index name doesn't match | Re-paste instructions; verify Atlas index is named `vector_index` |
| Vector search returns no results | Index doesn't exist or wrong field name | Verify Atlas index is `vector_index` on `plot_embedding` |
| "Project does not exist" in new Foundry UI | Project was created in classic UI | Recreate the project in the New Foundry UI |

---

## Phase 7: Manual Testing Recipes

When something breaks, the best debugging strategy is to **isolate each layer** and prove it works on its own. The agent layer is the hardest to debug because it sits on top of everything else, so always start at the bottom and work up.

### Layer 1: Test MongoDB Atlas directly

Use `mongosh` or Compass to confirm the data is loaded and the user has access.

```bash
mongosh "<your-atlas-connection-string>" --eval '
  use sample_mflix;
  db.movies.findOne({title: "The Shawshank Redemption"});
  db.embedded_movies.countDocuments();
'
```

Expect to see one movie returned and a count of ~3500 documents.

### Layer 2: Test the MCP Server end-to-end

Save your MCP server URL as a variable for convenience:

```bash
export MCP_URL="https://<your-mcp-server>.eastus2.azurecontainerapps.io/mcp"
```

**Recipe: Initialize a session and capture the session ID**

```bash
SESSION=$(curl -s -D- -X POST $MCP_URL \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' \
  | grep -i "mcp-session-id" | tr -d '\r' | awk '{print $2}')

echo "Session: $SESSION"
```

**Recipe: List all databases (proves connectivity to Atlas)**

```bash
curl -s -X POST $MCP_URL \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: $SESSION" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "list-databases",
      "arguments": {}
    }
  }'
```

You should see a list including `sample_mflix`. **If this fails with "connection string not valid", it's an Atlas network access issue.**

**Recipe: Run a `find` query (the simplest data retrieval)**

```bash
curl -s -X POST $MCP_URL \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: $SESSION" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "find",
      "arguments": {
        "database": "sample_mflix",
        "collection": "movies",
        "filter": {"year": 1994},
        "projection": {"title": 1, "year": 1},
        "limit": 3
      }
    }
  }'
```

Should return 3 movies from 1994.

**Recipe: Run an aggregation (tests the more complex tool path)**

```bash
curl -s -X POST $MCP_URL \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: $SESSION" \
  -d '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "aggregate",
      "arguments": {
        "database": "sample_mflix",
        "collection": "movies",
        "pipeline": [
          {"$match": {"genres": "Action"}},
          {"$sort": {"imdb.rating": -1}},
          {"$limit": 5},
          {"$project": {"title": 1, "year": 1, "imdb.rating": 1}}
        ]
      }
    }
  }'
```

Should return the top 5 highest-rated action movies.

### Layer 3: Test the Embedding Function

Save your function URL as a variable:

```bash
export FUNC_URL="https://<your-function>.azurewebsites.net"
```

**Recipe: Health check**

```bash
curl -s $FUNC_URL/api/health
```

Look for `"endpoint_configured": true`.

**Recipe: Generate a single embedding**

```bash
curl -s -X POST $FUNC_URL/api/embed \
  -H "Content-Type: application/json" \
  -d '{"text": "test"}' | python3 -m json.tool | head -10
```

You should see a JSON object with `embedding`, `dimensions: 1536`, and `model`.

### Layer 4: Test the full pipeline manually

This recipe simulates what the Foundry agent does — first generate an embedding, then use it in a vector search. This is the gold standard test: if this works, your agent will work too.

**Step 1: Generate an embedding for a semantic query**

```bash
EMBEDDING=$(curl -s -X POST $FUNC_URL/api/embed \
  -H "Content-Type: application/json" \
  -d '{"text": "movies about hope and redemption"}' \
  | python3 -c "import sys, json; print(json.dumps(json.load(sys.stdin)['embedding']))")
```

**Step 2: Use the embedding in a vector search via the MCP Server**

```bash
curl -s -X POST $MCP_URL \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: $SESSION" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 5,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"aggregate\",
      \"arguments\": {
        \"database\": \"sample_mflix\",
        \"collection\": \"embedded_movies\",
        \"pipeline\": [
          {
            \"\$vectorSearch\": {
              \"index\": \"vector_index\",
              \"path\": \"plot_embedding\",
              \"queryVector\": $EMBEDDING,
              \"numCandidates\": 100,
              \"limit\": 5
            }
          },
          {\"\$project\": {\"title\": 1, \"plot\": 1, \"year\": 1, \"score\": {\"\$meta\": \"vectorSearchScore\"}}}
        ]
      }
    }
  }"
```

You should see 5 movies with semantic relevance scores around 0.91-0.92, and titles like *The Shawshank Redemption*, *Redeemer*, etc.

> **If steps 1 and 2 work but the agent doesn't:** The infrastructure is fine — the issue is in the agent configuration (instructions, tool wiring, or how the agent is interpreting the user's question). Use the **Traces** tab in Foundry to see exactly what the agent is doing.

### Layer 5: Inspect agent traces

When the agent gives wrong answers, the Traces tab is your best friend.

1. Open your agent in the Foundry portal
2. Click **Traces** at the top
3. Find the most recent run
4. Look at each step in order:
   - For semantic queries, you should see **`generateEmbedding`** (the OpenAPI tool call) followed by **`mcp_call: aggregate`** with `$vectorSearch` in the pipeline
   - For direct queries, you should see only **`mcp_call: find`**
   - For aggregations, you should see **`mcp_call: aggregate`**

**Inspect the `arguments` field** to see what the agent sent. Inspect the `output` field to see what came back. If the output contains an error message, that's your root cause. If the agent skipped a step (e.g., did a `find` with regex instead of vector search), the instructions need to be more explicit.

---

## Cleanup

When you're done:

```bash
az group delete --name <your-resource-group>
```

This removes all Azure resources. You'll still need to manually delete the Foundry project from the portal if it's in a different resource group.

---

## What's Next

- **Customize the agent instructions** to handle your own data — change the database name, collections, and example queries
- **Try other models** — gpt-4o, gpt-4o-mini, or any other supported model
- **Add authentication** — for production, enable Microsoft Entra auth on the MCP Server (`MDB_MCP_HTTP_AUTH_MODE`) and the embedding function
- **Use a private endpoint** — for production, run the MCP Server in a VNet with private connectivity to Atlas
