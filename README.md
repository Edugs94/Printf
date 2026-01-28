# 🖨️ ft_printf
A custom implementation of the standard C printf function

## Description

**ft_printf** is a lightweight version of the standard C library function `printf`. It handles variadic arguments to format and print data to the standard output, mimicking the original behavior without implementing buffer management.

**Return Value:**
The function returns the total number of characters printed upon success. In case of an error, it returns a negative number.

**Supported Format Specifiers:**
The implementation handles the following conversions:
* `%c` : Single character
* `%s` : String
* `%p` : Void pointer (hexadecimal address)
* `%d` / `%i` : Decimal (base 10) integer
* `%u` : Unsigned decimal integer
* `%x` : Hexadecimal number (lowercase)
* `%X` : Hexadecimal number (uppercase)
* `%%` : Percent sign

---

## Usage

### Build
Run command "**make**" to generate the static library `libftprintf.a`:
