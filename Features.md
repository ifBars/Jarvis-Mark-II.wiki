# Features

- **Voice Recognition & TTS:**  
  Press and hold the **T** key to activate your microphone; responses are spoken via text-to-speech.

- **Embedded Command Parsing:**  
  Automatically detects and executes specific in-game commands embedded in the AI’s responses.

- **OBS Integration:**  
  Control OBS recording and clip saving via WebSocket.

- **Music Playback:**  
  Play, pause, resume, and skip songs from designated playlists.

- **External Configuration:**  
  All settings (e.g., API keys, OBS info, Vosk model paths) are managed via a single `config.ini` file.

- **Modular Design:**  
  Code is split into modules (e.g. `config.py`, `audio.py`, `chat.py`, `commands.py`, etc.) to simplify contributions and future extensions.