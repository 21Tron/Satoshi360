SATOSHI TERMINAL

A Bitcoin market dashboard for the Xbox 360.

SATOSHI TERMINAL is a native homebrew application for the Xbox 360, designed for RGH/JTAG consoles. It brings Bitcoin market data and a dedicated trading-style dashboard to the Xbox 360.

The project is written in C and built with the Xbox 360 XSDK toolchain.

Features

Native Xbox 360 application

Bitcoin BTC/USD market data

Coinbase market data integration

Live price display

24-hour market statistics

Bitcoin price chart

Line chart and candlestick visualization

Controller-based navigation (in development)

Custom dark interface with gold accents

GPU-accelerated rendering using the XSDK

Screenshots

Screenshots will be added here.

Requirements

Hardware

Xbox 360

RGH or JTAG modification

Storage device (USB or internal HDD)

Development

Linux (CachyOS tested)

Xbox 360 XSDK

PowerPC XSDK GCC toolchain

CMake

Ninja

Build

Clone the repository:

git clone https://github.com/YOUR_USERNAME/SATOSHI.git
cd SATOSHI

Configure the project:

cmake -S . -B build -G Ninja

Build:

cmake --build build

The resulting executable should be located at:

build/SATOSHI.xex

Installation

Build the project.

Copy SATOSHI.xex to your Xbox 360.

Launch the executable using XeXMenu, Aurora or a file manager.

Make sure your console has an internet connection for market data.

Technology

C17

Xbox 360 XSDK

PowerPC GCC

CMake

Ninja

Coinbase market data API

Custom GPU rendering

Project Status

Experimental / Active Development

SATOSHI TERMINAL is currently under development. Features, rendering, market connectivity and controller support may change between builds.

The application is designed for Xbox 360 RGH/JTAG consoles.

Disclaimer

SATOSHI TERMINAL is an informational Bitcoin market dashboard.

It is not a trading platform and does not provide financial advice. Market data may be delayed, unavailable or inaccurate.

Bitcoin investments involve risk.

License

License information will be added.

Contributions

Suggestions, bug reports and contributions are welcome.

If you find a bug, please open a GitHub Issue and include:

Xbox 360 model

RGH/JTAG configuration

Application version

satoshi.log

Description of the issue

SATOSHI TERMINAL — Bitcoin on Xbox 360.
