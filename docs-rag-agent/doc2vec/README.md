Create a Secret for the OpenAI API Key which is going to be used to create the embeddings:


kubectl create secret generic mcp-secrets \
  --from-literal=OPENAI_API_KEY=<your_openai_api_key> \
  -n kagent
Create a ConfigMap for the Database Configuration:


kubectl create configmap mcp-config \
  --from-literal=SQLITE_DB_DIR=/data \
  --from-literal=PORT=3001 \
  -n kagent