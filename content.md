Hexadecimal (base 16) is a number system that uses 16 symbols to represent values.

# Hex Digits

Hexadecimal digits are:

* 0 to 9 for values 0 through 9
* A to F for values 10 through 15

# Place Values

Each position represents a power of 16, just like each position in base 10 represents a power of 10.

* The rightmost digit is the $16^0$ place
* The next digit is the $16^1$ place
* Then $16^2$, and so on

# Examples

Convert small decimal values to hex by grouping into powers of 16:

<table>
<thead>
<tr>
<th>Decimal</th>
<th>Hex</th>
<th>Powers of 16 breakdown</th>
</tr>
</thead>
<tbody>
<tr>
<td>10</td>
<td>A</td>
<td>$10 \times 16^0$</td>
</tr>
<tr>
<td>15</td>
<td>F</td>
<td>$15 \times 16^0$</td>
</tr>
<tr>
<td>16</td>
<td>10</td>
<td>$1 \times 16^1 + 0 \times 16^0$</td>
</tr>
<tr>
<td>255</td>
<td>FF</td>
<td>$15 \times 16^1 + 15 \times 16^0$</td>
</tr>
<tr>
<td>4096</td>
<td>1000</td>
<td>$1 \times 16^3 + 0 \times 16^2 + 0 \times 16^1 + 0 \times 16^0$</td>
</tr>
</tbody>
</table>

# Why Hex Is Useful

Hexadecimal is a compact way to represent binary values. This is because 16 is a power of 2 ($2^4$), so each hex digit represents exactly 4 bits of binary information. You will see it in memory addresses, colors, and low-level data formats.
