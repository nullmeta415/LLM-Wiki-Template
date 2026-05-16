# Open Router
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "<your-openrouter-key>",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "nvidia/nemotron-3-super-120b-a12b:free",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "z-ai/glm-4.5-air:free",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "openai/gpt-oss-120b:free",
    "CLAUDE_CODE_SUBAGENT_MODEL": "google/gemma-4-31b-it:free"
  }
}

---

# Hugging Face
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://router.huggingface.co",
    "ANTHROPIC_AUTH_TOKEN": "<your-huggingface-token>",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "moonshotai/Kimi-K2.6:fireworks-ai",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-ai/DeepSeek-V4-Pro:fireworks-ai",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "MiniMaxAI/MiniMax-M2.7:fireworks-ai",
    "CLAUDE_CODE_SUBAGENT_MODEL": "zai-org/GLM-5.1:fireworks-ai"
  }
}

---

# Ollama
ollama launch claude --model qwen3:14b