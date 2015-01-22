##Examples

- sample serves as a guide for how to build and manage your game project in a fully multi-platform way with all the code in one place and shared across all projects
  - http://www.monogame.net/2014/04/17/new-breed-of-samples-for-monogame/

##Installation

###Windows & Visual Studio

1) Install MonoGame 3.2 for Visual Studio - http://www.monogame.net/2014/04/07/monogame-3-2/
2) Load Visual Studio
3) New Project
4) Templates->Visual C#>MonoGame
5) For Windows either:
  - MonoGame Windows OpenGL Project
    - uses OpenGL for rendering
    - I would recommend this as it's OpenGL that will be used on other platforms and if you do want to get into the lower level, you're familiar with OpenGL
  - MonoGame Windows Project - uses DirectX for rendering
6) Hit F5, and build
  - should show a blank blue window