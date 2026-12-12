configure_file(version.h.in ${CMAKE_CURRENT_SOURCE_DIR}/version.h @ONLY)

find_package(QT NAMES Qt6 Qt5 COMPONENTS Core Gui Widgets REQUIRED)

set(QT_COMPONENTS Core Gui Widgets)
if (ENABLE_SYNC_FEATURE)
    list(APPEND QT_COMPONENTS Network WebSockets)
endif ()
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS ${QT_COMPONENTS})
list(TRANSFORM QT_COMPONENTS PREPEND "Qt${QT_VERSION_MAJOR}::" OUTPUT_VARIABLE QT_LIBRARIES)

get_target_property(QmakeExecutable Qt${QT_VERSION_MAJOR}::qmake IMPORTED_LOCATION)
get_filename_component(QtBinDir "${QmakeExecutable}" DIRECTORY)
find_program(DEPLOY_QT_EXECUTABLE windeployqt macdeployqt HINTS "${QtBinDir}")

set(SRC_FILES
        main.cpp
        Clipboard.cpp Clipboard.h
        Item.cpp Item.h Item.ui
        AboutDialog.cpp AboutDialog.h AboutDialog.ui
        SettingDialog.cpp SettingDialog.h SettingDialog.ui
        CustomToolTip.cpp CustomToolTip.h CustomToolTip.ui
        CustomMessageBox.cpp CustomMessageBox.h CustomMessageBox.ui
        SwitchButton.cpp SwitchButton.h
)

add_executable(${PROJECT_NAME}
        ${SRC_FILES}
        Clipboard.qrc
)

target_include_directories(${PROJECT_NAME} PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")

if (ENABLE_SYNC_FEATURE)
    add_subdirectory(net)
endif ()
add_subdirectory(utils)

set(APP_DESCRIPTION "Floward")
set(APP_COPYRIGHT "Copyright 2025-2077 The Floward Steam.")
set(COMPANY_NAME "Floward")

if (WIN32)
    
    # PROJECT_VERSION has four components for Windows VERSIONINFO.
    string(REPLACE "." "," RC_VERSION "${PROJECT_VERSION}")
    set(WIN_RES_PATH "${CMAKE_CURRENT_SOURCE_DIR}/resources/win")
    set(PRODUCT_ICON "${WIN_RES_PATH}/icon.ico")
    configure_file("${WIN_RES_PATH}/app.rc.in" "${WIN_RES_PATH}/app.rc" @ONLY)
    target_sources(${PROJECT_NAME} PRIVATE "${WIN_RES_PATH}/app.rc")

    if (CMAKE_BUILD_TYPE STREQUAL "Release")
        set_target_properties(${PROJECT_NAME} PROPERTIES WIN32_EXECUTABLE TRUE)
    endif ()
elseif (APPLE)
    set(MAC_RES_PATH "${CMAKE_CURRENT_SOURCE_DIR}/resources/mac")
    set(MAC_ICON "${MAC_RES_PATH}/icon.icns")
    set(MAC_VERSION "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}.${PROJECT_VERSION_PATCH}")
    target_sources(${PROJECT_NAME} PRIVATE "${MAC_ICON}")
    set_source_files_properties("${MAC_ICON}" PROPERTIES MACOSX_PACKAGE_LOCATION "Resources")

    set_target_properties(${PROJECT_NAME} PROPERTIES
            MACOSX_BUNDLE TRUE
            MACOSX_BUNDLE_EXECUTABLE_NAME "${PROJECT_NAME}"
            MACOSX_BUNDLE_ICON_FILE "icon.icns"
            MACOSX_BUNDLE_GUI_IDENTIFIER "com.Floward.Floward"
            MACOSX_BUNDLE_INFO_STRING "${APP_DESCRIPTION}"
            MACOSX_BUNDLE_BUNDLE_VERSION "${MAC_VERSION}"
            MACOSX_BUNDLE_SHORT_VERSION_STRING "${MAC_VERSION}"
            MACOSX_BUNDLE_COPYRIGHT "${APP_COPYRIGHT}"
            MACOSX_BUNDLE_INFO_PLIST "${MAC_RES_PATH}/Info.plist.in"
    )
elseif (UNIX)
    set(LINUX_RES_PATH "${CMAKE_CURRENT_SOURCE_DIR}/resources/linux")
    configure_file("${LINUX_RES_PATH}/Floward.desktop.in" "${LINUX_RES_PATH}/Floward.desktop" @ONLY)
    set_target_properties(${PROJECT_NAME} PROPERTIES
            INSTALL_RPATH "$ORIGIN:$ORIGIN.:$ORIGIN/lib"
            BUILD_WITH_INSTALL_RPATH TRUE
    )
endif ()

# for SingleApplication
set(QAPPLICATION_CLASS QApplication CACHE STRING "Inheritance class for SingleApplication")

include(FetchContent)
FetchContent_Declare(QHotkey
        GIT_REPOSITORY https://github.com/Skycoder42/QHotkey
        GIT_TAG 4e3a244d87f1f7e741e1395f2ffe825f3a8ada45
)
FetchContent_Declare(SingleApplication
        URL https://github.com/itay-grudev/SingleApplication/archive/refs/tags/v3.5.6.tar.gz
)
FetchContent_Declare(magic_enum
        GIT_REPOSITORY https://github.com/Neargye/magic_enum
        GIT_TAG v0.9.8
        GIT_SHALLOW ON
        GIT_PROGRESS ON
)
FetchContent_Declare(json
        URL https://github.com/nlohmann/json/releases/download/v3.12.0/json.tar.xz
)
FetchContent_Declare(spdlog
        GIT_REPOSITORY https://github.com/gabime/spdlog
        GIT_TAG v1.17.0
        GIT_SHALLOW ON
        GIT_PROGRESS ON
)

FetchContent_MakeAvailable(QHotkey SingleApplication magic_enum json spdlog)

target_link_libraries(${PROJECT_NAME}
        ${QT_LIBRARIES}
        QHotkey::QHotkey
        SingleApplication::SingleApplication
        magic_enum::magic_enum
        nlohmann_json::nlohmann_json
        spdlog::spdlog_header_only
)

if (APPLE)
    target_link_libraries(${PROJECT_NAME}
            "-framework AppKit"
            "-framework ApplicationServices"
    )
endif ()

# Deploy the Qt Application
if (WIN32)
    add_custom_command(TARGET ${PROJECT_NAME}
            POST_BUILD
            COMMAND ${DEPLOY_QT_EXECUTABLE}
            --no-translations
            # --no-compiler-runtime
            $<TARGET_FILE:${PROJECT_NAME}>
    )
elseif (APPLE)
    add_custom_command(TARGET ${PROJECT_NAME}
            POST_BUILD
            COMMAND ${DEPLOY_QT_EXECUTABLE}
            "$<TARGET_BUNDLE_DIR:${PROJECT_NAME}>"
            # -dmg
    )
endif ()