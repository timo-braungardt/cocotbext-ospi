# OSPI Interface for Cocotb

> [!WARNING]
> This is work in progress - may not work as intended.

Fork of the SPI-package to add support for OSPI simulation.  
For some more information check out the [original project](https://github.com/schang412/cocotbext-spi).  

## Installation

Installation from pip:

```bash
pip install git+https://github.com/timo-braungardt/cocotbext-ospi.git
```

Installation for development:
```bash
git clone <...>
cd cocotbext-ospi
python3 -m venv ./.venv
source .venv/bin/activate
pip install -e . --group dev
```
If the last commands fails, then try upgrading pip `pip install --upgrade pip`.

After that you should be able to run the tests with `pytest`.
