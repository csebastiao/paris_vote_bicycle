# Right-wing Votes Relate to Delays in Bicycle Network Development
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://github.com/pre-commit/pre-commit)

This is the source code for the scientific paper/project [*Right-wing Votes Relate to Delays in Bicycle Network Development*](https://doi.org/10.32866/001c.163938) by [Clément Sebastiao](https://csebastiao.github.io/), and [Michael Szell](https://michael.szell.net/).


## Installation
First clone the repository:

```
git clone https://github.com/csebastiao/paris_vote_bicycle.git
```

Go to the cloned folder and create a new virtual environment. 

### Installation with pixi

Installation with [`pixi`](https://pixi.prefix.dev/latest/) is fastest and most stable. Setup a new virtual environment using `install`:

```
pixi install
```

## Repository structure

```
├── data
│   ├── processed           <- Modified data
│   └── raw                 <- Original, immutable data
├── plots                   <- Generated figures
├── scripts                 <- Scripts to execute
├── .gitignore              <- Files and folders ignored by git
├── .pre-commit-config.yaml <- Pre-commit hooks used
├── CITATION.cff            <- Citation file (template)
├── README.md
├── pyproject.toml          <- Environment file to set up the environment using pixi
```

## Credits

Please cite as: 
>Sebastiao, Clément, and Michael Szell. "Right-wing Votes Relate to Delays in Bicycle Network Development." Findings (2026). https://doi.org/10.32866/001c.163938

Development of was supported by EU Horizon Project JUST STREETS (Grant ID: [101104240](https://cordis.europa.eu/project/id/101104240))


