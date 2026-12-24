> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Create bilingual subtitles from audio and video

## Transcribe first, translate next

1. On Windows, download a [FunASR Subtitle release](https://github.com/rockbenben/funasr-subtitle/releases/latest). The CPU package is a good starting point; full CUDA packages require all parts and the supplied merge process. Download the corresponding model initially for later offline transcription.
2. Drop a short audio or video file and run file transcription. Use auto language detection initially; tune hotwords, line width and punctuation as needed.
3. Review omissions, names and timecodes, then export SRT (VTT, TXT and JSON also available). Export before quitting.
4. Drop the SRT into [Subtitle Translator](https://tools.newzone.top/en/subtitle-translator), select language and bilingual output. See the [guide](/en/guide/translation/subtitle-translator/index.md).
5. Check timing and bilingual order in a player. YouTube Studio accepts UTF-8 SRT; styled subtitles need a supported format and player.

## File versus live transcription

Microphone or computer-audio live transcription requires the separate Chinese Paraformer live model. Choose a shared source with an audio track for computer audio. Live mode does not separate speakers and estimates times by audio blocks; use file transcription for accurate alignment. Do not run both modes simultaneously.

FunASR transcribes locally. If you choose a cloud translation engine, subtitle text goes to the selected service.
