cmake_minimum_required(VERSION 3.16)
project(SymptomCheckerGUI LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Make sure auto-uic/moc are enabled
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 COMPONENTS Widgets REQUIRED)

set(SOURCES
    main.cpp
    mainwindow.cpp
    diseasecheckerbackend.cpp
)

set(HEADERS
    mainwindow.h
    diseasecheckerbackend.h
)

# <-- IMPORTANT: .ui is in the project root in your case
set(UI_FILES
    mainwindow.ui
)

qt_add_executable(${PROJECT_NAME}
    ${SOURCES}
    ${HEADERS}
    ${UI_FILES}   # AUTOUIC will process this and generate ui_mainwindow.h
)

target_link_libraries(${PROJECT_NAME} PRIVATE Qt6::Widgets)
