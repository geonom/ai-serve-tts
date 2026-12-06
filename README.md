# ai-serve-tts -- speech output (tts-serve)

Local TTS server: OmniVoice, CosyVoice 3, Chatterbox Multilingual, VoxCPM2 and Qwen3-TTS behind one API, each engine in its own provider folder with its own venv. Workers start on demand and unload when idle.

```bash
./run.sh                                   # 127.0.0.1:8050
curl -s localhost:8050/v1/engines
curl -s localhost:8050/v1/generate -H 'Content-Type: application/json' \
     -d '{"engine": "chatterbox", "text": "Hallo!", "language": "de", "response_format": "wav"}' -o out.wav
```

Set up an engine: `providers/<id>/setup.sh`, or *Downloads* in ai-serve's dashboard or Playground.

## Install in ai-serve

From the dashboard (*Compute & models → Plugins → Speech (TTS) → Install*: you see what its setup will do first), from
the Playground page that needs it, with the setup offer (`./ai-serve setup --offers tts-chatterbox`), or at the terminal:

```bash
./ai-serve plugin add https://github.com/geonom/ai-serve-tts   # clones into plugins/, runs setup.sh after you confirm
```


## Example

Made on 2026-12-06 through ai-serve's gateway on a Linux machine with an RTX 3090. Kernweiß, a vegan cheesecake bakery, is made up (it is the company in the tasks of ai-serve's benchmark). Times are from request to answer, loading the model included where it wasn't loaded yet.

Chatterbox with the synthetic German voice `synthetic:crisp-professional-female` (designed, never recorded): *"Guten
Morgen, hier ist Kernweiß! Heute frisch aus dem Ofen: Zitrone-Mohn und Blaubeere."* (68.5 s with loading):

https://github.com/user-attachments/assets/651fc35c-8e89-43d4-a753-316531feed2b

(as audio: [tts-chatterbox.mp3](docs/examples/tts-chatterbox.mp3))

## Status

- **Linux (NVIDIA):** all five engines run on the developer's machine; Chatterbox from a fresh clone through the setup
  offer, without a Hugging Face token: first call ~43 s with loading, then ~2 s.
- **Mac (Apple Silicon, M5 Pro 24 GB):** Chatterbox through MLX (`chatterbox-mlx`, offered there instead of the
  PyTorch one): ~3 s for 5 s of speech, first load ~30 s; from a fresh copy 23 s with loading, then 1 s.
- **Not tried:** the PyTorch engines on a Mac, any engine without a GPU.

OmniVoice's weights are for non-commercial use only.
