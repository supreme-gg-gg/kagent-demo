# Kagent @ CNCF Toronto

This repo contains a demo code for Kagent presented at CNCF Toronto on Dec 9, 2025. Kagent is a CNCF sandbox project that bridges AI Agents with Kubernetes, bringing the best practices of cloud native into the AI agent ecosystem.

Slides: Will add them as soon as they're done

## Acknoweldgements

Would love to give thanks to:

- My mentor Lin Sun for reviewing the talk with me, her book on building AI agents in kubernetes was a huge help, and her demo with AI Reliability Engineer agent was used in this talk

- My mentor Eitan Yarmush, for giving feedback on talk structure, and sharing with me several past presentations and slides from CNCF events

- The rest of Kagent community for building contributing demo such as `doc2vec` which I used in the talk

## Requirements

- Kubernetes Cluster (I will use Kind for the demo), kubectl
- Docker if you're building images locally
- Kagent CLI installed, see https://kagent.dev/docs/quickstart
- OpenAI or Google Gemini API Key, alternatively Ollama
- Jaeger (optional, for tracing)
- GitHub API key for AIRE agent (optional)
- Kgateway, agentgateway (optional)
- Istio (optional)
- Kiali, Prometheus, Grafana (optional)
