# Basic Python — coursework archive

Forty short Python scripts written while I was picking up the language in my second year
of B.Tech at GLA University (Sep – Oct 2019).

> **This is a coursework scratchpad, not a project.** It is kept public as a record of
> where I started. Nothing here is intended to be reused. For current work see
> [my portfolio](https://shubham-portfolio-opal.vercel.app).

## What's in it

**Fundamentals** — root directory, 17 scripts

Conditionals and loops (`EvenOrNot`, `GreatestOfThreeNo's`, `Comparison`, `loop`,
`Natural_no`, `PrimeNo`, `Palindrome`), basic maths (`AreaOfCircle`,
`Perimeter_Reactangle`, `Simple_Interest`, `DistanceBtw2Points`,
`Temperature_Conversion`), and first steps with lists (`List`, `DeleteList`,
`MatrixValidation`).

**Second midterm** — [`2ndMid/`](2ndMid), 23 scripts

Tuples (`Tuple`, `UnpackTuple`, `AddAItemInTuple`, `RemoveFromTuple`, `ListInTuple`,
`TupleWithDiffDataType`), dictionaries (`Dictionary`, `RepeatedItem`), functions
(`Function`), and NumPy (`Numpy_array`, `NumpyTranspose`, `ReverseOfNumpyArray`,
`IdentityMatrix`, `NumpyOperation`, `AdditionOfMatrix`, `MatrixMuktiplication`,
`ConversionOfNumpyArray`).

## Running them

Python 3 and NumPy for the `2ndMid/` scripts:

```bash
git clone https://github.com/shubhjain700/Basic_code.git
cd Basic_code
pip install numpy
python3 Palindrome.py
```

## Honest caveats

These were written in a classroom, mid-lecture, in my second year — and it shows:

- Many files have their original exercise **commented out** and replaced with whatever was
  being demonstrated at the time — `Palindrome.py` no longer checks for a palindrome, and
  `Matrix.py` is entirely commented out.
- Filenames carry typos (`MatrixMuktiplication`, `Perimeter_Reactangle`,
  `Initail commit` in the history) and `Rough.py` is exactly what it sounds like.
- There are no functions, tests or error handling in the fundamentals scripts — most read
  input at the top level and print at the bottom.
