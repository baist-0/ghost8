# ghost8

ghost8 is an ultra-portable, deterministic, completely isolated, software-rendered game engine written in Rust, designed specifically to operate in a no_std environment.

The engine is completely abstracted from the operating system and underlying hardware. It relies exclusively on CPU computing power and raw memory (stack/heap). This architecture allows it to run seamlessly as a custom OS kernel, on microcontrollers, retro consoles, inside WebAssembly, or on a standard PC.
