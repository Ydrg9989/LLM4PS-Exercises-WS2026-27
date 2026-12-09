# Homework 2 — read this first

LLMs for Physical Systems · WiSe 2026/27 · **individual work** · due **Sun 20 Dec 2026, 23:59**

This file covers the practical side: what is in this folder, where to run the notebook, and how to
hand in. The tasks themselves are described in the notebook. **No API key and no cost.**

---

## 1. What you received

    Homework_02_student_colab.ipynb   the homework, for Google Colab (recommended)
    Homework_02_student.ipynb         the same homework, for your own computer
    README.md                         this file
    data/lab_tests.csv                the Rubber Lab of Exercises 1 to 6, one row per test (900 tests)
    data/archive_tests.csv            the lab's archive: 11 280 tests of the ten years before, the same columns
    data/lab_reports.jsonl            reports and comparisons written from these tests

**Keep the notebook in the `HW02` folder, next to `data/`.** The notebook downloads SmolLM2-135M
(269 MB) from Hugging Face the first time it runs.

---

## 2. Where to run it: Google Colab with a GPU

You fine-tune a language model of 135 million parameters. That needs a GPU: on Colab the free T4,
or an L4. On a laptop it runs too, but about 30 times slower, so the model learns much less in the same
time. So:

1. Unzip `HW02.zip`.
2. In [Google Drive](https://drive.google.com): make a folder `LLM4PS` in My Drive and upload the whole
   `HW02` folder into it (New → Folder upload). You should then have
   `My Drive/LLM4PS/HW02/data/archive_tests.csv` (and two more files next to it).
3. Double-click `Homework_02_student_colab.ipynb` in Drive → *Open with Google Colaboratory*.
4. **Runtime → Change runtime type → T4 GPU** (or **L4 GPU**, if your Colab offers it).
5. Run the cells from the top. The first installs the packages; the second connects your Drive (allow
   the access when Google asks).

Working from Drive means: your edits are saved in the notebook in your Drive, and everything the
notebook produces (the fine-tuned model, results) goes to `HW02/out/` in your Drive, so it survives
when Colab disconnects.

**Colab's limits.** Free GPU time is limited per day, and Colab disconnects after about 90 minutes
without activity. Plan for it:

- the fine-tuned model of Task 4 is saved; after a disconnect, run the cells above it again
  (Runtime → Run before) and use `model, history = load_run("main")` instead of training again;
- the variants of Task 7 are kept in `out/experiments.json` and are not trained again;
- if your GPU time is used up for the day, continue the next day, or write code and answers on the CPU
  runtime in the meantime.

**On your own computer instead** (only with an NVIDIA GPU, or to try code): use
`Homework_02_student.ipynb` in the course environment (`torch` and `transformers`, both in the course
`requirements.txt`).

---

## 3. How to hand in

One zip, uploaded to the Teams assignment. The last cell of the notebook builds it.

1. Fill in your name in the first cell (`STUDENT`).
2. Rename the notebook to `Homework_02_<YourLastName>.ipynb`, letters A–Z only (Müller: `Homework_02_Mller.ipynb`).
3. Run it from top to bottom (Colab: Runtime → Run all).
4. Save it (Colab: File → Save).
5. Run the last two cells: every line of `check_submission()` must say `ok`; `make_zip()` writes
   `HW02_<YourLastName>.zip` next to the notebook (in Colab: in your Drive folder `HW02`; download it from there).
6. Teams: open the assignment → **+ Add work** → upload the zip → **Turn in**.

Uploading alone does not submit; you must press Turn in.

**Points:** 10, graded leniently: a notebook that runs and passes its own check gets full points.
The three homeworks together count up to 20 % bonus on the exam.

---

## 4. If something breaks

| Symptom | Likely cause |
| --- | --- |
| `FileNotFoundError: data/lab_tests.csv` or `data/archive_tests.csv` | Colab: "Step 2: connect your Google Drive" has not run in this session (run it again after every restart), or your Drive has no folder with these files: upload the whole `HW02` folder, or type its path into `HW02_FOLDER` in Step 2. Own computer: the notebook is not in the `HW02` folder |
| `device: cpu` on Colab | the runtime has no GPU: Runtime → Change runtime type → T4 GPU (or L4 GPU), then run from the top |
| "Not connected to a runtime" | Colab has no machine yet, or lost it: click **Connect** at the top right, wait for the green check mark, then run again. If it stays, reload the page |
| "Cannot connect to GPU backend" | your free GPU time is used up for today: try later |
| `load_state_dict` names a missing or unexpected key | a name in your classes of Task 2 differs from the given one |
| `fast attention = your three lines: False` | your attention lines in Task 2 (b): compare with Exercise 5 |
| the loss does not fall during training | the todo lines of the training loop in Task 4 are still `...` |
| "Failed to assign a backend: no backend with GPU available" | Colab has no free GPU for you right now (many users, or you used a GPU for long today). Click **Cancel** and try again after some minutes, or later in the day. **Connect** gives a machine without GPU: the notebook runs there too, but the model reads far fewer texts in the training time and your numbers will be weaker than the checkpoints |
| "Your session crashed after using all available RAM" | the runtime has no GPU (the first cell printed `GPU: NONE`), or an old copy of the notebook: choose the T4 GPU (or L4 GPU) and run from the top |
| `CUDA out of memory` | another notebook holds the GPU: Runtime → Restart session |
| the zip cell says `no zip written` | the notebook is not renamed or not saved yet (steps 2 and 4) |

Anything else: write in the course channel — if one person hit it, others are about to.
