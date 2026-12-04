# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.3.1)
set(toolchainVersion RISCV_PICO_2_3_1_0)
set(picotoolVersion 2.3.1)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico2 CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)
project(rp_ucosmos C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1
add_executable(rp_ucosmos 
    "main.cpp" 

    "cipher_aes128/aes128_cbc_soft.cpp"
    "cipher_aes128/aes128_ecb_soft.cpp"
    "cipher_aes128/aes128_demo.cpp"
    
    "cipher_sbox/sbox.cpp"
    "cipher_sbox/sbox_demo.cpp"
    
    "crc/crc.cpp"
    "crc/crc_demo.cpp"

    "tools_rp/tools_rp.cpp"

    "uCosmos/commands.cpp"
    "uCosmos/console.cpp"
    "uCosmos/hal.cpp"
    "uCosmos/task.cpp"
    "uCosmos/uCosmos.cpp"
)

pico_set_program_name(rp_ucosmos "rp_ucosmos")
pico_set_program_version(rp_ucosmos "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(rp_ucosmos 0)
pico_enable_stdio_usb(rp_ucosmos 1)

target_compile_definitions(rp_ucosmos PRIVATE
    PICO_AUTO_DETECT_PSRAM=1
#     PICO_PSRAM_CS_PIN=8          # <- wpisz właściwy pin CS (0, 8, 19 lub 47)
#     PICO_PSRAM_SIZE_BYTES=8*1024*1024
)

# Add the standard library to the build
target_link_libraries(rp_ucosmos
    pico_stdlib
)

# Add the standard include files to the build
target_include_directories(rp_ucosmos PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
)

# Add any user requested libraries
target_link_libraries(rp_ucosmos 
    hardware_irq
    hardware_timer
    hardware_psram            # Tylko RP235x
)

pico_add_extra_outputs(rp_ucosmos)
