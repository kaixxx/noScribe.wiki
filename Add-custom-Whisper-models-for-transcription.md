NoScribe comes with two preinstalled whisper models for transcription (precise/fast), both based on whisper V3 turbo. If you prefer to use the older whisper V2 model, or want to install a fine-tuned model specialized on a particular language, you can do that now. 

- Custom models are installed in the user config directory (on Windows: `C:\Users\<username>\AppData\Local\noScribe\noScribe\whisper_models\`; on Mac: `~/Library/Application Support/noscribe/whisper_models/`). In noScribe, click on 'Model > Add AI model...' to open this folder.
- Create a subfolder for each model. The name of the subfolder will show up as the name of the model in the noScribe user interface.
- Only models in the ["Faster Whisper"](https://github.com/SYSTRAN/faster-whisper) format will work. They are sometimes also called "CTranslate2"-models, which refers to the technical foundation faster whisper is build on. 
- Models in the original format from OpenAI (transformer based) [can be converted](https://github.com/SYSTRAN/faster-whisper?tab=readme-ov-file#model-conversion).
- Models you can try: 
  - All models from the official faster-whisper repository: https://huggingface.co/Systran Here, you will find the original whsiper v2 model that was the standard up until noScribe version 0.5. The English-only models (suffix `en`) are also interesting because they can give a significant speed bump.
   