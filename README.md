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


**Status:** all five engines run on the developer's Linux machine with NVIDIA; Chatterbox through MLX
(`chatterbox-mlx`) ran on an Apple Silicon Mac (~3 s for 5 s of speech). Not tried: the PyTorch engines on a Mac or
without a GPU. OmniVoice's weights are for non-commercial use only.
