# Frobenius certificates and joint periods of Dwork quintic threefolds

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/dwork-quintic-periods)

The paper studies the full 204-dimensional middle cohomology of the Dwork quintic threefold

$$
x_1^5+x_2^5+x_3^5+x_4^5+x_5^5=5t x_1x_2x_3x_4x_5.
$$

For every integer $t=-2+560651m$, the period field has transcendence degree 23. The four fibres with $m=0,19,-116,-97$ together give transcendence degree 89. They begin a sequence in which every choice of $r$ distinct fibres gives transcendence degree $22r+1$.

The period argument uses the affine embedding in Section 2 of [Smooth affine cubics and tests for motivic periods](https://github.com/LabmemJiang/math/blob/main/affine-cubic-periods/main.pdf).

## Reproduce the finite computations

Run the [certificate](verify.py) with Python 3.9 or later. It uses only the standard library.

```sh
python -B -I verify.py
```

The program recomputes finite-field counts and Frobenius traces and checks the congruences that distinguish the four fibres.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
