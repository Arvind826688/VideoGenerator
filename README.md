# VideoGenerator

A PyQt5 desktop application for automated AI tutorial script generation, text-to-speech narration, Stable Diffusion image generation, and MP4 video assembly.

**Status:** Prototype (requires CUDA GPU for GPT-2 and Stable Diffusion v1.5)

## Key Capabilities

- **PyQt5 Desktop UI** (`main.py`): Topic input form with status feedback.
- **AI Video Pipeline** (`video_generation.py`):
  - Script generation via Hugging Face `gpt2`
  - Sentence segmentation via `spaCy` (`en_core_web_sm`)
  - Narration via `gTTS`
  - Frame generation via `diffusers` (`runwayml/stable-diffusion-v1-5`)
  - Video assembly via `moviepy`

## Architecture

```mermaid
flowchart LR
    UI["PyQt5 UI (main.py)"] --> Script["GPT-2 Script (video_generation.py)"]
    Script --> TTS["gTTS Audio (audio.mp3)"]
    Script --> NLP["spaCy Prompts"] --> SD["Stable Diffusion v1.5"]
    TTS --> MoviePy["MoviePy Video Assembly (tutorial_video.mp4)"]
    SD --> MoviePy
```

## Quick Start

```bash
pip install PyQt5 transformers gtts moviepy diffusers spacy torch
python -m spacy download en_core_web_sm
python main.py
```

## Tech Stack
- Python 3, PyQt5, Hugging Face `transformers` (`gpt2`), `diffusers`, `spaCy`, `gTTS`, `MoviePy`.

## License
No license file is currently present in this repository.