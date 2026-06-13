# Aula 8 — Reconhecimento de Fala e Comandos de Áudio

Captura e transcrição de áudio para acionar comandos por voz, integrando o modelo
**Whisper** da OpenAI.

## Tópicos abordados
- Gravação e processamento de áudio em tempo real
- Transcrição automática de fala em texto (Speech-to-Text)
- Classificação e execução de comandos por linguagem natural
- Reconhecimento de padrões e processamento de intenções

## Tecnologias
- `sounddevice` e `scipy.io.wavfile` para captura de áudio
- `openai-whisper` para transcrição
- Manipulação de strings para classificação de comandos

## Arquivos
- `aula8.ipynb` — notebook da aula
- `audio.wav` — áudio de exemplo para transcrição

## Como executar
```bash
pip install openai-whisper sounddevice scipy
jupyter notebook aula8.ipynb
```
> Requer o [FFmpeg](https://ffmpeg.org/) instalado no sistema para processar áudio.
