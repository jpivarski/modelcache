# modelcache
A simple tool to manage cached AI models, so I know what I can safely delete.

It's written in Python, using curses.

```
 modelcache  3 models, 36.6G  sort: size                                       
    Source     Name                  Size   Accessed  Downloaded  Note
  M llama.cpp  unsloth/Qwen3.6…     21.5G     2h ago  2026-12-14  shadow-llm bi
  M llama.cpp  unsloth/Qwen3.5…      7.8G     1h ago  2026-12-14  shadow-llm sm
  M hf         TheBloke/Llama-…      7.3G    11h ago  2026-11-18  ai-in-5-demos




───────────────────────────────────────────────────────────────────────────────
 /home/jpivarski/.cache/llama.cpp/models--unsloth--Qwen3.6-35B-A3B-GGUF
 1 revision(s), 2 file(s), refs: main; downloaded 2026-12-14, last accessed 202
   shadow-llm big model



space mark  n note  d delete  s sort  / filter  r rescan  q quit              
```
