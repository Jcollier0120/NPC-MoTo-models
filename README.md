# NPC MoTo's model

The language model behind NPC MoTo, Castellan Software's plugin that gives game characters minds of their own,
running on the player's own PC.

**You don't need to download anything here by hand.** NPC MoTo's **Window > NPC MoTo > Downloads** in Unity fetches the
model from this repository's releases, checks it, and puts it in `StreamingAssets/NpcMoTo/models`.

The model may be used only in games and apps made with NPC MoTo, by people who hold a licence to NPC MoTo: see
[LICENSE.txt](LICENSE.txt). Each is fine-tuned from Qwen3-1.7B (Apache License 2.0): see [NOTICE.txt](NOTICE.txt).

| Release | File | Size |
|---|---|---|
| [lora3](../../releases/tag/lora3) | `npcmind-lora3-qwen3-1.7b-Q4_0.gguf` (4-bit, for llama.cpp), the one NPC MoTo uses | 1.06 GB |
| [lora2](../../releases/tag/lora2) | `npcmind-lora2-qwen3-1.7b-Q4_0.gguf` (4-bit, for llama.cpp), the one before | 1.06 GB |

NPC MoTo checks each file against its SHA-256 before using it.
