# LLMs for Physical Systems: programming exercises

Exercise notebooks of the course **LLMs for Physical Systems (LLM4PS)**, Saarland University,
winter semester 2026/27.

All exercises work on one running example, a small rubber lab: compounds, tensile tests and
stress–strain curves, plus Treloar's classic uniaxial data.

| Folder | Topic |
|---|---|
| [`00_setup_check.ipynb`](00_setup_check.ipynb) | Set up and check the course environment (run once) |
| [`E01`](E01) | The LLM reads the lab notebook |
| [`E02`](E02) | The LLM as predictor |
| [`E03`](E03) | The predictor at scale |
| [`E04`](E04) | How the model sees our data |
| [`E05`](E05) | How the model combines what it sees |
| [`E06`](E06) | Inside a transformer block (laptop and Google Colab versions of both notebooks) |
| [`E07`](E07) | Give the model hands: tool use |
| [`E08`](E08) | Give the model a library: retrieval (RAG); student notebook only for now |
| [`HW01`](HW01) | Homework 1: the LLM as predictor, in and out of range |
| [`HW02`](HW02) | Homework 2: teach SmolLM2 our lab (fine-tuning; laptop and Google Colab versions, see its README); student notebooks only for now |

Each folder holds the student notebook (`*_student.ipynb`), its worked solution
(`*_solution.ipynb`) and the data both read. Try the student notebook first; the solution shows
one way to do each task, with the numbers of the tutor's run for comparison. Keep the notebooks
next to their `data/` folder. Some folders also hold `*_board_visuals.html`, the sketches of the short
mini-lecture; open them in a browser.

## Setup

Python 3.12 (3.13 and 3.14 also work). With pip:

```bash
python -m venv .venv
# activate the environment, then:
pip install -r requirements.txt
```

With conda:

```bash
conda env create -f environment.yml
conda activate llm4ps
```

Then run [`00_setup_check.ipynb`](00_setup_check.ipynb).

Exercises that call a hosted LLM use the [OpenRouter](https://openrouter.ai) API and need an API key.
In the course every student received one; to run them on your own, use your own key.

## License

The code in this repository is released under the [MIT License](LICENSE). The text and figures of
the notebooks and of the `*_board_visuals.html` pages are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Treloar data are from
L. R. G. Treloar, *Trans. Faraday Soc.* 40, 59 (1944).
