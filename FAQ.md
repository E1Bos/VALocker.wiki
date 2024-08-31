### 1. Why am I getting a ctypes.COMError when I run the program?

VALocker screenshots your screen by duplicating it, as you would when screen sharing. The `_ctypes.COMError: (-2005270524, 'The specified device interface or feature level is not supported on this system.', (None, None, None, 0, None))` error happens when screen duplication is attempted on the dedicated GPU of computers with two GPUs.

If you're using a nVIDIA GPU, the easiest fix is to open the NVIDIA control panel and under `Manage 3D settings`, set `Preferred Graphics Processor` to `Auto-Select`.

### 2. What is `Safe Mode`

Safe Mode slows and randomizes the pauses between clicks and mouse movements to appear more human. VALocker is still faster than any normal human, but less "blatant". The different strengths change the total amount of time to lock an agent. Low: 300-500ms, Medium: 500-800ms, High: 800-1000ms. VALocker should still be able to beat any human at a strength of Low. Beware, using higher strengths, while unlikely, may be slower than some humans.

### 3. Do I need to keep `VALocker` or `VALORANT` open

VALocker can be minimized and will still work in the background. However, VALocker uses your current screen to determine when you are in a game, so VALORANT must be opened as you would normally.

### 4. `Anti-Afk` doesn't do anything

Anti-Afk and other tools are only enabled when VALocker is not in the process of trying to lock your agent (in the `Waiting` stage). It will press keyboard keys to move you around and will disable as soon as you touch your keyboard, to not interfere with your movement once you're back.

Enable the feature and queue for a game. VALocker will take care of the rest.