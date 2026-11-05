# Keywords

<!--toc:start-->
- [Keywords](#keywords)
  - [Programming language](#programming-language)
    - [C/C++](#cc)
  - [software engineering](#software-engineering)
    - [Concept](#concept)
    - [embedded programming](#embedded-programming)
  - [Math](#math)
    - [ML](#ml)
  - [ICS](#ics)
    - [sensor protocol](#sensor-protocol)
    - [Clock/Reset](#clockreset)
  - [board design](#board-design)
  - [tool/software](#toolsoftware)
    - [web](#web)
  - [Website](#website)
    - [For fun](#for-fun)
      - [Hardware](#hardware)
<!--toc:end-->

## Programming language

### C/C++

- enum class: scoped enum, namespace-ed enum
- designated initializer: valid for struct, invalid for array c++20 onward
- concurrency
  - `std::mutext`
    - `std::lock_guard`
    - `std::unique_lock`
  - `std::atomic`
  - `std::condition_variable`
- [cdecl](https://cdecl.org/?q=float+%28*+input%29%5B2%5D)

## software engineering

- treesitter query config
- Canonical LR parser
- penpot: design in codes
- Grokking system design
- ddia: Designing Data-intensive Applications
- ffi: foreign function interface
- build system
  - pypa/hatch
  - bazel
- hardware development
  - usbipd
- address thread sanitizer
  - valgrind
- build system
  - pcons
- ui
  - c++
    - imgui
  - python
    - [gradio](https://gradio.app/)
- git-lfs: large file git versioning

### Concept

- discriminated union
- bit proxy
- exception safety:
  fully success or failure, no intermediate state, no skipped clean up
  code causing resource leakage

### embedded programming

- newlib: embedded c library

## Math

- stochastic process
- Hough transform
- householder transformation
- ransac

### ML

- LLM rank collapse
- clip llava

## ICS

- merged physical register file
- verification plan/vplan

### sensor protocol

- DPI: parallel signals
- SDI: SCLKO, SDOUT
- LVDS: differential pair

### Clock/Reset

- async reset with synced release
- clock tree:
  - external oscillator
  - internal oscillator: circuit, ring oscillator
  - PLL
  - clock divider
- PAD
  - pin mux
  - external pin for power-on register initialization
    - cpu auto boot up
    - master clock select

## board design

- pull up resistor: I2C, UART
- component placement
- 0Ohm resistor: configurable connection
- power measurement jumper
- power hierarchy: easier power measurement
- signal level shifter
<!--- TODO: make this into a chapter -->
- debug:
  - check 0ohm resistor configuration
  - voltage check with multimeter
  - control signals check with LA
    - I2C
      - nack
        - stable nack: slave may not be working at all
        - unstable nack:
          - oversampling frequency too slow: master uses slow clock
          - i2c transmission speed too fast
  - signals check with oscilloscope
    - clock
      - toggling
      - frequency
      - voltage level

## tool/software

- Hardware testing
  - 串口調適助手
  - Joulscope
  - TravelLogic Logic Analyzer
- lnav
- whisper.cpp
- in-memory filesystem
  - tmpfs
- koharu: manga translator
- tauri: desktop app backend framework in rust
- faster-whisper: faster speech recognition
  - CTranslate2: fast transformer inference engine
- clang-tidy
- [obs studio scripting](https://docs.obsproject.com/scripting)

### web

- URL-encoded form data

## Website

### For fun

#### Hardware

- [hackseter](https://www.hackster.io/)
