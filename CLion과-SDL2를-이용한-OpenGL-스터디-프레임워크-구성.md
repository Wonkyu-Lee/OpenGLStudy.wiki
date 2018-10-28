# 목표
CLion에서 Mac용으로 OpenGL 예제를 돌려볼 프레임워크를 구성한다.

# 같이 할 것들
- 새 예제의 추가가 쉽다.
- OpenGL을 사용한 프로그래밍의 디버깅을 돕는다.
- 모던 C++을 활용한다.

# 사용한 라이브러리들
- [SDL](https://www.libsdl.org/)
- [OpenGL](https://www.opengl.org/)
- [GLM](https://glm.g-truc.net/0.9.9/index.html): OpenGL Mathematics
- [Catch2](https://github.com/catchorg/Catch2): C++ header only test framework
- CMakeLists.txt
  ```cmake
  ...
  find_package(SDL2 REQUIRED)
  find_package(OPENGL REQUIRED)
  find_package(GLM REQUIRED)
  ...
  target_include_directories(target PUBLIC ${SDL2_INCLUDE_DIRS})
  target_include_directories(target PUBLIC ${OPENGL_INCLUDE_DIR})
  target_include_directories(target PUBLIC ${GLM_INCLUDE_DIR})
  ```

# Trouble Shooting
특별히 까다로웠던 것은 Mac에서 지원하는 OpenGL을 어떻게 사용할 지였다.
Mac에서 제공하는 GL 버전은 4.1이고, GLSL은 4.10이다.
```cpp
const GLubyte* glVersion = glGetString(GL_VERSION);
cout << "GL Version: " << glVersion  << endl;

const GLubyte* glslVersion = glGetString(GL_SHADING_LANGUAGE_VERSION);
cout << "GLSL Version: " << glslVersion  << endl;
```
[결과]
```
GL Version: 4.1 INTEL-12.0.34
GLSL Version: 4.10
```
GL 헤더가 여러가지가 있다.
Mac에서 제공하는 GL 4.1을 사용하기 위해 gl3.h를 사용했다.
코어 프로파일만 사용하려면 이것으로도 충분한 것 같다. glext.h는 사용하지 않았다.
SDL에서 제공하는 gl header들도 있는데 이것저것 삽질하는 중에 어떻게 동작하는 지 기록하지 않아서 패스~

# Overview
Application을 상속 받은 BlankApp을 만들고 Driver로 Application을 실행한다.
실제로 아래와 같은 형태로 사용된다. Driver가 GL 컨텍스트를 만든 뒤, BlankApp을 실행시켜 준다.
인자로 타이틀과 width, height를 넣는다.
```cpp
Driver::run<BlankApp>("blank", 512, 512);
```

## Application class
앱의 life-cycle을 정의한다.
```cpp
class Application {
public:
    const std::string& name() const { return _name; }
    int width() const { return _width; }
    int height() const { return _height; }

    Application(
            std::string name,
            int width, int height):
            _name(std::move(name)),
            _width(width),
            _height(height) {}

    virtual ~Application() = default;
    virtual void onCreate() {}
    virtual void onAcquireContext() {}
    virtual void onResize(int width, int height) {}
    virtual bool onUpdate() { return false; }
    virtual void onDraw() {}
    virtual void onReleaseContext() {}
    virtual void onTerminate() {}

private:
    std::string _name;
    int _width;
    int _height;
};
```

## Driver class
Driver 클래스를 상속 받은 DriverSdl 클래스는 SDL을 사용해서 시스템 윈도우를 얻고 GL 컨텍스트를 생성해준다.
Mac에서 EGL을 사용해보고 싶었지만 마땅한 구현을 찾을 수 없었다.
```cpp
class Driver {
public:
    // unique_ptr로 애플리케이션을 생성해서 driver를 통해 실행한다.
    template<typename T, class... Args>
    static bool run(Args&&... args) {
        auto ptr = std::unique_ptr<T>(new T(std::forward<Args>(args)...));
        return Driver::create()->runApplication(*ptr);
    }

    virtual ~Driver() = default;

private:
    static std::unique_ptr<Driver> create();
    virtual bool runApplication(Application& application) = 0;
};
```

## 키 입력에 따라 배경색을 바꾸는 BlankApp을 만들어 보자.
Application을 상속 받아서 필요한 메소드들만 override했다.
```cpp
void BlankApp::onAcquireContext() {
    glClearColor(0.0f, 0.0f, 0.0f, 1.0f);
}

void BlankApp::onResize(int width, int height) {
    glViewport(0, 0, width, height);
}

bool BlankApp::onUpdate() {
    SDL_Event event;
    bool quit = false;
    while (SDL_PollEvent(&event)) {
        if (event.type == SDL_QUIT)
            quit = true;

        if (event.type == SDL_KEYDOWN) {
            switch (event.key.keysym.sym) {
                case SDLK_ESCAPE:
                    quit = true;
                    break;
                case SDLK_r:
                    glClearColor(1.0, 0.0, 0.0, 1.0);
                    break;
                case SDLK_g:
                    glClearColor(0.0, 1.0, 0.0, 1.0);
                    break;
                case SDLK_b:
                    glClearColor(0.0, 0.0, 1.0, 1.0);
                    break;
                default:
                    break;
            }
        }
    }

    return quit;
}

void BlankApp::onDraw() {
    glClear(GL_COLOR_BUFFER_BIT);
}

// 이 부분이 Driver를 사용해서 BlankApp을 실행한다.
// CLion에서는 TEST_CASE에서 우클릭한 뒤, Run 'Blank'로 실행할 수 있다.
TEST_CASE("Blank", "[blank]") {
    Driver::run<BlankApp>("blank", 512, 512);
}
```

## Catch를 활용해서 예제 독립 실행 환경을 만든다.
Catch 라이브러리는 c++ 유닛 테스트를 위한 라이브러리이다.
각 example마다 executable을 만들기가 귀찮아서 Catch를 이용해서 이를 대신하게 했다.
CLion에서 Catch에 대한 support를 잘 하고 있어서 TEST_CAST에 우클릭하여 편하게 실행할 수 있다.
이를 위해서는 main 함수를 다음과 같이 작성해주면 된다.
```cpp
#define CATCH_CONFIG_RUNNER
#include <catch2/catch.hpp>

int main( int argc, char* argv[] )
{
    int result = Catch::Session().run( argc, argv );
    return ( result < 0xff ? result : 0xff );
}
```

## Catch와 SDL을 이용한 Driver
SDL을 사용해서 스크린과 GL 컨텍스트를 만들고, Application의 life-cycle 콜백들을 호출해준다.

```cpp
class DriverSdl : public Driver {
private:
    bool runApplication(Application& application) override {
        if (SDL_Init(SDL_INIT_VIDEO) < 0) {
            cerr << "Failed to init SDL" << endl;
            return false;
        }

        SDL_Window* window = SDL_CreateWindow(
                application.name().c_str(),
                SDL_WINDOWPOS_CENTERED, SDL_WINDOWPOS_CENTERED,
                application.width(), application.height(),
                SDL_WINDOW_OPENGL);

        if (!window) {
            cerr << "Unable to create window" << endl;
            exitIfErrorOccurs(__LINE__);
            return false;
        }

        SDL_GL_SetAttribute(SDL_GL_CONTEXT_PROFILE_MASK, SDL_GL_CONTEXT_PROFILE_CORE);
        SDL_GL_SetAttribute(SDL_GL_CONTEXT_MAJOR_VERSION, 4);
        SDL_GL_SetAttribute(SDL_GL_CONTEXT_MINOR_VERSION, 1);
        SDL_GL_SetAttribute(SDL_GL_DEPTH_SIZE, 16);
        SDL_GL_SetSwapInterval(1);

        SDL_GLContext context = SDL_GL_CreateContext(window);

        const GLubyte* glVersion = glGetString(GL_VERSION);
        cout << "GL Version: " << glVersion  << endl;

        const GLubyte* glslVersion = glGetString(GL_SHADING_LANGUAGE_VERSION);
        cout << "GLSL Version: " << glslVersion  << endl;

        application.onCreate();
        application.onAcquireContext();
        application.onResize(application.width(), application.height());

        bool quit = false;
        while (!quit) {
            quit = application.onUpdate();
            application.onDraw();
            SDL_GL_SwapWindow(window);
        }

        application.onReleaseContext();
        application.onTerminate();

        SDL_GL_DeleteContext(context);
        SDL_DestroyWindow(window);
        SDL_Quit();

        return true;
    }

    void exitIfErrorOccurs(int line) {
        auto* error = SDL_GetError();
        if (error) {
            cerr << "Line: " << line << endl;
            cerr << error << endl;
            exit(1);
        }
    }
};
```