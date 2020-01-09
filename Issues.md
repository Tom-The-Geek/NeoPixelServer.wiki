# Problems I had to solve
## Hardware
- Had an issue with LEDs flickering on my development Pi;
Found a fix [here](https://github.com/rpi-ws281x/rpi-ws281x-java/issues/11#issuecomment-525508313)
## Software
1. Implementing a consistent FPS/update speed.
Did research on common implementations; found info [here](https://gamedev.stackexchange.com/questions/111741/calculating-delta-time)
2. Had to do research on sockets in Java. [found info here](https://www.geeksforgeeks.org/socket-programming-in-java/)
3. Fix problems sending data over the sockets.
4. Had to do research into calling static methods using reflections. [here](https://stackoverflow.com/a/2467563)
5. Had issues interacting with LEDs on development Pi. Created local build of library to use.
6. Fixed problems with auto-building
7. Fixed issues relating to problems with remote NeoPixel strips (over network connection).
8. Made my code follow more Java style conventions.
### Commit references 
List of commits that each software issue was fixed/added in
1. [Here](https://github.com/Geek202/NeoPixelServer/commit/cb4ab7e1358b62bb92d78f256c7b7e0828f4e8bb)
2. [Here](https://github.com/Geek202/NeoPixelServer/commit/c51c34062e6bd78a767231ec4b7229219eb88bd8)
3. [Here](https://github.com/Geek202/NeoPixelServer/commit/6405639c135983ce250b9363fa34b51221cb8bd5) and [here](https://github.com/Geek202/NeoPixelServer/commit/2441e359f9756d63a02d72a7cb5503d719a97786)
4. [Here](https://github.com/Geek202/NeoPixelServer/commit/6405639c135983ce250b9363fa34b51221cb8bd5#diff-1b5b068a523bbad1e07c4d2e05b8ef02L100)
5. [Here](https://github.com/Geek202/NeoPixelServer/commit/18995c21e45220fc5cd8bd50d80aa377e108fc9a)
6. [Here](https://github.com/Geek202/NeoPixelServer/commit/97b4f4a2670ac55e1ef8b579555120416c2baee2)
7. [Here](https://github.com/Geek202/NeoPixelServer/commit/87bb62fc83ec77b6fa7f63ef74e702aeeb9c6c51)
8. [Here](https://github.com/Geek202/NeoPixelServer/commit/48c7bc6d447882c46a6a20606e426e1cc8fbe0c0)