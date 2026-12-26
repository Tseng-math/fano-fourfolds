# Deformation classification of smooth Fano fourfolds of Picard number at least two

**Tseng**

[Paper (PDF)](main.pdf) · [LaTeX source](main.tex) · [Supplement (ZIP)](supplement.zip)

## Main results

There are exactly 1,648 deformation classes of smooth complex Fano fourfolds of Picard number at least two. The catalogue lists 465 classes in rank two, 631 in rank three, 377 in rank four and 175 in higher ranks.

Every smooth complex Fano fourfold of Picard number at least four admits a rational contraction onto a surface or a threefold. If the Picard number is at least five, the target can always be taken to be a surface.

## Building the paper

The LaTeX source includes the tables and bibliography. The PDF was built with Tectonic 0.17.0.

```sh
tectonic --untrusted main.tex
```

## Reproducing the calculations

With a Python 3.12 virtual environment active, run the following commands from the repository root.

```sh
unzip supplement.zip
python3 -m pip install -r supplement/requirements.txt
python3 -B supplement/verify.py
```

The guide in `supplement/README.md` describes the catalogue and the individual calculations.

## AI disclosure

The author selected the research problem. Artificial intelligence carried out the mathematical derivations and computations and wrote the manuscript.
