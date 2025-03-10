# Common Installation Issues

1. **No module named audioop**  
   - This error typically occurs with Python 3.13 or later since `audioop` was removed. If you encounter this error, install [audioop-lts](https://pypi.org/project/audioop-lts/) via pip.

2. **No module named pynput**  
   - Ensure that you have run `setup.bat` before starting Jarvis. If the error persists, please consult the Discord channel with screenshots of your error, the Jarvis folder, and `config.ini`.

3. **No such file or directory**  
   - This error often indicates that the `base_dir` in `config.ini` is not set correctly. Try running `setup.bat` again or set the `base_dir` manually.

4. **Could not find a version that satisfies the requirement audioop-lts**  
   - If you’re running Python 3.12 or earlier, you do not need `audioop-lts`. This error signifies that the requirement is unnecessary for your Python version.