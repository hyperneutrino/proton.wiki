Proton types are the same as Python types; in fact, many simple Python and Proton programs will work in the other language.

The datatypes that exist with literals are `sympy.Integer`, `float`, `complex`, `sympy.Rational`, and `str`. With additional syntactical components, there is also `list`, `tuple`, and `dict`. Other Python types exist too - for example, `set([1, 2, 3])` does exactly what it looks like it should.

# `sympy.Integer`
Integers are precise up to very large amounts if not mixed with floats. Use this datatype where floats are not required.

# `float`
Floats are often very imprecise, so `sympy.Rational` is preferred wherever hardcoded values are being used.

# `complex`
`complex` integers are usually quite precise when not mixed with floats. Use this datatype for complex/imaginary calculations or for storing coordinates (they are usually better than tuples of `(x, y)` because you can rotate them easily using exponentiation)

# `sympy.Rational`
Rationals are very precise if not mixed with floats. Use this datatype for floating-point calculations whenever possible to have exact values.

# `str`
A string is a sequence of characters. Use this datatype to store text information.