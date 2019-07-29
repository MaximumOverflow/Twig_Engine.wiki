## Including and linking the required dependencies
Due to the pre-release nature of the engine, setting it up will require you to manually add its dependencies to the CMake file.

Here's a list of the required dependencies:
- GLEW
- GLFW3
- The Vulkan SDK
- GLM
- The docking branch of ImGui (included in the "Externals" folder)
----------------------------------------------------------------------------------------------------------------
## Creating an application

Once all the dependencies have been set up, you'll need to include "TwigEngine.h", create an application class deriving from TE::Application and define the TE::SetupApplication function as shown below:

```
class DemoApplication : public TE::Application
{
public:
    void Start() override {}

    void Run() override {}

    ~DemoApplication() override {}
}

TE::Application* TE::SetupApplication() {
    return new TwigTest();
}
```