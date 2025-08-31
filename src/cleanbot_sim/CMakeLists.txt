cmake_minimum_required(VERSION 3.8)
project(cleanbot_sim)

find_package(ament_cmake REQUIRED)

# launch/world 설치
install(DIRECTORY launch worlds
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
