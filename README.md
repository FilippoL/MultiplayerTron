# MultiplayerTron

Based on the game Tron: a two-player 3D game on a custom engine, written in plain OpenGL 3.x with no additional graphics library. The shader pipeline and rendering use HDR and a framebuffer object.

## Status

An old project from 2017, not maintained. The repository holds the C++ sources and shaders only: there is no Visual Studio project file, and the `Media/` folder the code loads (textures, models, music) is not included, so it does not build and run as is.

## Stack

- C++ and GLSL (`Main.vert`, `Main.frag`), Windows
- SDL2 and SDL_image, GLEW, GLM, Assimp (model loading), FMOD (audio)

## Controls

One player uses the arrow keys, the other W A S D. `P`, `Enter` and `Esc` are also read by the input manager.

## Layout

- `Source.cpp` entry point, `Game.*` main loop
- `*State.*` menu, run, pause, game-over and high-score states
- `*Camera*`, `FirstPerson.*`, `ThirdPerson.*`, `TopDown.*`, `ThreeSixty.*` cameras
- `*Manager.*` input, audio, shader, texture, screen and object management

## License

GPL-3.0, see `LICENSE`.
