cmake_minimum_required(VERSION 3.5)
project(cleanbot_description)

find_package(ament_cmake REQUIRED)

# urdf/xacro 파일 설치
install(DIRECTORY urdf
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
