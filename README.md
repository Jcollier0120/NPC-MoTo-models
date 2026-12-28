# The models of NPCs with a Mind of Their Own

The language models behind NPCs with a Mind of Their Own, Castellan Software's plugin that gives game characters minds
of their own, running on the player's own PC.

**You don't need to download anything here by hand.** The plugin's **Window > NPC MoTo > Downloads** in Unity fetches the
models from this repository's releases, checks them, and puts them in `StreamingAssets/NpcMoTo/models`.

The models may be used only in games and apps made with the plugin, by people who hold a license to it: see
[LICENSE.txt](LICENSE.txt). They are fine-tuned from Qwen3-1.7B and Qwen3-4B-Instruct-2507 (both Apache License 2.0): see [NOTICE.txt](NOTICE.txt).

Copyright (c) 2026 Jeremy Collier (Castellan Software)

| Release | File | Size |
|---|---|---|
| [lora4](../../releases/tag/lora4) | `npcmind-lora4-qwen3-1.7b-Q4_0.gguf` (4-bit, for llama.cpp), the one the plugin uses | 1.06 GB |
| [lora4](../../releases/tag/lora4) | `npcmind-lora2-qwen3-4b-2507-Q4_0-00001-of-00002.gguf` and `...-00002-of-00002.gguf`, the larger one (optional, both files together) | 2.4 GB |
| [lora3](../../releases/tag/lora3) | `npcmind-lora3-qwen3-1.7b-Q4_0.gguf`, the one before | 1.06 GB |
| [lora2](../../releases/tag/lora2) | `npcmind-lora2-qwen3-1.7b-Q4_0.gguf`, an earlier one | 1.06 GB |

The plugin checks each file against its SHA-256 before using it.
