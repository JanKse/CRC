# CRC

> **EN:** Desktop tool (Python, PyQt5) for **cyclic redundancy check** coding: encode a bit string with a generator polynomial, decode it and detect transmission errors. Inputs are validated so only bits (and commas for the code) can be entered.

Python CRC skript

# Softwarové požiadavky

**Python > 3.9**

**PyQt5**

```
pip install PyQt5
```

**Numpy**

```bash
pip install numpy
```



## Spustenie

Program sa spúšta pomocou súboru ***crc.pyw***



---



### Validácia vstupov

Na encode a decode vstupy môže uživateľ zadať len 0 a 1. Iné mu program ani nedovolí zadať.

Na vstup Code môžete zadať len čísla od 0-1 a čiarku ",". Iné mu program ani nedovolí zadať.



