# OpenRouter Image Gen Skill

A [Copilot CLI / Max](https://github.com/anthropics/max) skill for generating images using [OpenRouter's](https://openrouter.ai/) API. Supports multiple image generation models including Flux, Gemini, and GPT-5 Image.

## Supported Models

| Model | Cost | Best For |
|---|---|---|
| `google/gemini-2.5-flash-image` | Cheapest | General purpose, fast, good quality |
| `google/gemini-3.1-flash-image-preview` | Low | Extended aspect ratios, 0.5K size option |
| `google/gemini-3-pro-image-preview` | Mid | Higher quality Gemini |
| `black-forest-labs/flux.2-pro` | Mid | Photorealistic, artistic |
| `black-forest-labs/flux.2-max` | Mid | Highest quality Flux |
| `openai/gpt-5-image-mini` | Mid-high | GPT-level prompt following |
| `openai/gpt-5-image` | Expensive | Best prompt following + reasoning |
| `bytedance-seed/seedream-4.5` | Mid | ByteDance image gen |

## Installation

Copy the skill file into your Max skills directory:

```bash
mkdir -p ~/.max/skills/openrouter-image-gen
cp SKILL.md ~/.max/skills/openrouter-image-gen/SKILL.md
```

## Setup

You need an OpenRouter API key. Get one at [openrouter.ai/keys](https://openrouter.ai/keys).

Set `OPENROUTER_API_KEY` in your environment. The skill expects it in `~/.max/.env`:

```bash
echo 'OPENROUTER_API_KEY=your-key-here' >> ~/.max/.env
```

## License

MIT
