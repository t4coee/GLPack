cmake_minimum_required(VERSION 3.25)
project(GLPack VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 의존성 패키지 찾기
find_package(glad CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(SDL3 CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

# 소스 파일 및 헤더 파일
file(GLOB_RECURSE SOURCES "src/*.cpp")
file(GLOB_RECURSE HEADERS "include/*.h")

# 실행 파일 생성
add_executable(${PROJECT_NAME} main.cpp ${SOURCES})

# Include 디렉토리 설정
target_include_directories(${PROJECT_NAME} PRIVATE include)

# 라이브러리 링크
target_link_libraries(${PROJECT_NAME} PRIVATE
    glad::glad
    glm::glm
    SDL3::SDL3
    imgui::imgui
    OpenGL::GL
)