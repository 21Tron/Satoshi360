# SATOSHI TERMINAL

### Bitcoin Market Dashboard for Xbox 360

**Bitcoin meets the Xbox 360.**

SATOSHI TERMINAL is a native homebrew application for the Microsoft Xbox 360, developed for RGH/JTAG-modified consoles.

It brings Bitcoin market information directly to the Xbox 360 with a custom dashboard, live BTC/USD prices, and graphical market visualizations.

Built with C17 and the Xbox 360 XSDK toolchain.

---

## Features

- Native Xbox 360 homebrew application
- Bitcoin BTC/USD market data
- Coinbase market data integration
- Live price information
- 24-hour high and low statistics
- Bitcoin price charts
- Line chart visualization
- Candlestick visualization
- Custom GPU-rendered interface
- Dark dashboard with gold accents
- Xbox 360 controller support
- 1280 × 720 display design

*Features may vary between development versions.*

---

## Requirements

### Xbox 360

- Xbox 360 console
- RGH or JTAG modification
- Aurora, XeXMenu, or another XEX file manager
- USB drive or internal hard drive
- Working internet connection

### Development

- Linux / CachyOS
- Xbox 360 XSDK
- PowerPC GCC cross-compiler
- CMake
- Ninja
- Git

---

# Installation on Xbox 360

## 1. Download

Download the latest available version from the GitHub Releases section.

You need these two files:

- `SATOSHI.xex`
- `cacert.pem`

**Both files are required for the intended installation.** The certificate bundle is used for HTTPS certificate verification if configured by the application.

## 2. Prepare the installation folder

Create a folder named `SATOSHI` on your USB drive.

Copy both files into it.

```text
USB:/
└── SATOSHI/
    ├── SATOSHI.xex
    └── cacert.pem
```

Alternatively, you can install it on the internal hard drive:

```text
HDD1:/
└── Apps/
    └── SATOSHI/
        ├── SATOSHI.xex
        └── cacert.pem
```

## 3. Copy to Xbox 360

1. Connect the USB drive to your Xbox 360.
2. Launch XeXMenu or another file manager.
3. Open the USB drive.
4. Navigate to the `SATOSHI` folder.
5. Make sure both files are present.

## 4. Launch the application

1. Select `SATOSHI.xex`.
2. Press A to launch it.
3. Wait for the application to initialize.

The application is designed for RGH/JTAG-modified Xbox 360 consoles.

## 5. Internet connection

A working internet connection is required to access online Bitcoin market data.

Make sure your console can access the internet.

---

# SSL Certificate Bundle

SATOSHI TERMINAL uses HTTPS for online market data.

The `cacert.pem` file contains trusted Certificate Authority certificates used to verify HTTPS server certificates.

### Important

- Keep the filename exactly as `cacert.pem`.
- Place it in the same directory as `SATOSHI.xex`.
- Do not modify the certificate file.
- Keep the certificate bundle up to date.

---


---

# SATOSHI TERMINAL
### Bitcoin Market Dashboard for Xbox 360

**Bitcoin meets the Xbox 360.**

SATOSHI TERMINAL is a native homebrew application for the Microsoft Xbox 360, designed for RGH/JTAG modified consoles.

It brings Bitcoin market information directly to the Xbox 360 with a custom dashboard, live BTC/USD prices and graphical market visualizations.

Built with C17 and the Xbox 360 XSDK toolchain.

---

## Features

- Native Xbox 360 homebrew application
- Bitcoin BTC/USD market data
- Coinbase market data integration
- Live price information
- 24-hour high and low statistics
- Bitcoin price charts
- Line chart visualization
- Candlestick visualization
- Custom GPU-rendered interface
- Dark dashboard with gold accents
- Xbox 360 controller support
- 1280 × 720 display design

*Features may vary between development versions.*

---

## Requirements

### Xbox 360

- Xbox 360 console
- RGH or JTAG modification
- Aurora, XeXMenu or another XEX file manager
- USB drive or internal HDD
- Working internet connection

### Development

- Linux / CachyOS
- Xbox 360 XSDK
- PowerPC GCC cross-compiler
- CMake
- Ninja
- Git

---

# Installation on Xbox 360

## 1. Download

Download the latest available release from the GitHub Releases section.

You need these two files:

- `SATOSHI.xex`
- `cacert.pem`

**Both files are required for the intended installation.** The certificate bundle is used for HTTPS certificate verification when configured by the application.

## 2. Prepare the installation folder

Create a folder named `SATOSHI` on your USB drive.

Copy both files into it.

```text
USB:/
└── SATOSHI/
    ├── SATOSHI.xex
    └── cacert.pem
```

Alternatively, install it on the internal HDD:

```text
HDD1:/
└── Apps/
    └── SATOSHI/
        ├── SATOSHI.xex
        └── cacert.pem
```

## 3. Copy to Xbox 360

1. Connect the USB drive to your Xbox 360.
2. Start XeXMenu or another file manager.
3. Open the USB drive.
4. Navigate to the `SATOSHI` folder.
5. Make sure both files are present.

## 4. Launch the application

1. Select `SATOSHI.xex`.
2. Press A to launch.
3. Wait for the application to initialize.

The application is designed for Xbox 360 consoles with RGH/JTAG.

## 5. Internet connection

A working internet connection is required for online Bitcoin market information.

Make sure your console can access the internet.

---

# SSL Certificate Bundle

SATOSHI TERMINAL uses HTTPS for online market data.

The `cacert.pem` file contains trusted Certificate Authority certificates used to verify HTTPS server certificates.

### Important

- Keep the filename exactly `cacert.pem`.
- Place it in the same directory as `SATOSHI.xex`.
- Do not modify the certificate file.
- Keep
