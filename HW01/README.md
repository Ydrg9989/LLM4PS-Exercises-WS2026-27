# Homework 1 — read this first

LLMs for Physical Systems · WiSe 2026/27 · groups of three · one submission per
group · due **Sun 22 Nov 2026, 23:59**

This file covers the practical side: what is in this folder, how to get the
notebook running, and how to hand in. The task itself is described in the
notebook.

---

## 1. What you received

In this folder:

    Homework_01_student.ipynb     the homework
    README.md                     this file
    data/p3_tests.csv             the 900 lab tests
    data/hidden_inputs.csv        the 40 tests you predict blind

Separately, as a private message, your group got:

    your group number             e.g. 7
    your OpenRouter API key       sk-or-v1-...
    a budget ($10) and an expiry date

**Keep the notebook next to the `data` folder.** The notebook reads
`data/p3_tests.csv` by a relative path, so moving one without the other is the
most common way to fail in the first minute.

---

## 2. Set up

Use the course environment from the setup check at the start of the semester
(`environment.yml` is in the course folder, `LLM4PS.zip`). If you need it again:

```bash
conda env create -f environment.yml
conda activate llm4ps
jupyter lab
```

Open the notebook and run the Setup cells in order.

**The group number matters.** `GROUP` decides which two regions of the lab (one
temperature region, one recipe region) are removed from your fit data, and
therefore what your out-of-range test sets are. Set it to the number in the
message with your key — not to a number you guessed, and not to the position of
your group in a Teams list. If you are not sure, ask before you start: getting
it wrong means doing the whole homework on the wrong data.

**The key is pasted, not typed into the code.** The Setup cell asks for it with
`getpass`, so it never lands in the file you hand in. Do not put it in a code
cell, do not commit it, and do not give it to another group.

---

## 3. About the budget

Your key has a hard spending cap of $10. One complete run of the reference
solution costs about $1, so the cap leaves plenty of room for trying prompts and
for your own experiment; it is there to catch mistakes, not to limit your work.

Every answer you receive is saved in `llm_cache_hw1.jsonl`. A prompt you have
already sent, to the same model with the same repeat number, is read from that
file and costs nothing. This means:

- re-running the notebook from top to bottom is **free**, and still works after
  your key has expired;
- `spent()` tells you how much you have actually used;
- deleting the cache file is expensive — do not.

If you find yourself approaching the cap, something is looping or a prompt has
grown enormous. Stop and write to me rather than asking for more credit.

Try new prompts with `try_prompt` on the ten trial rows first. It costs a
fraction of a cent and touches neither test split.

---

## 4. Working as a group

Three people cannot edit one `.ipynb` at the same time — Jupyter does not merge
notebooks, and you will lose work. What does work:

- split the tasks, each person works in their own copy, and one of you merges
  the finished cells into the copy you hand in. A natural split:
  Task 1 (classical baselines), Tasks 2–3 (prompting strategies and running
  them), Task 4 (results figure); Tasks 5–7 (when to use the LLM, the 40 hidden
  tests, your own experiment) build on the rest;
- **merge the caches, do not copy them over each other.** Copying a teammate's
  `llm_cache_hw1.jsonl` over yours throws your own answers away. Instead, in the
  copy you will hand in, run

  ```python
  merge_cache("path/to/teammate/llm_cache_hw1.jsonl")
  ```

  once per teammate. It adds their answers and keeps yours. Do this before the
  final run: if the cache is missing someone's answers, the final run asks the
  API for them again — it costs money, and fails once the key has expired.

Start early. If every group runs on the last evening, the API slows down for all
of you at once.

---

## 5. How to hand in

One zip per group, uploaded once, by one person. The last cell of the notebook
builds it.

**In Jupyter**, in the copy you hand in:

1. **Merge your teammates' caches** with `merge_cache(...)`, if you worked in
   separate copies (section 4).
2. **Fill in the first cell**: group number, members, and one line per member
   under *Who did what*.
3. **Rename the notebook** to `Homework_01_group<NN>.ipynb` (File → Rename; your
   group number, two digits — group 7 is `Homework_01_group07.ipynb`).
4. **Kernel → Restart and run all.** Everything comes from the cache, so this is
   free. It must run cleanly from top to bottom — that is how we read your work.
5. **Save** (Ctrl+S). Until you save, the file on disk has none of your results.
6. **Run the last cell again.** It writes `HW01_group<NN>.zip` from the saved
   notebook, `hw1_group<NN>_hidden.csv` and the cache. Hand in when every line of
   the submission check above it says `ok`.

**In Teams:**

7. Open the assignment → **+ Add work** → upload `HW01_group<NN>.zip`
8. Press **Turn in for group**

Only one of you does steps 7 and 8. **Uploading the file does not submit it** —
the assignment counts as handed in only after somebody presses Turn in for
group. You can undo the turn-in and submit again before the deadline if you need
to.

---

## 6. If something breaks

| Symptom | Likely cause |
|---|---|
| `FileNotFoundError: data/p3_tests.csv` | the notebook is not next to the `data` folder |
| `TypeError` in the first data cell | `GROUP` is still `...` — set your group number |
| `401`, or `User not found` | key copied with a line break or a space, or the key has expired |
| `429`, or the run is very slow | many groups are running at once; wait a few minutes and run the cell again — answers already received are cached |
| all predictions are `None` | the model replied without a number; look at the raw answers, and at the `missing` column |
| the zip cell says `no zip written` | the notebook is not renamed or not saved yet (steps 3 and 5), or Task 6 has not written the hidden CSV |
| the final run calls the API again | the cache is missing a teammate's answers — `merge_cache` them in (section 4) |

Anything else, write in the course channel rather than by private message — if
one group hit it, three others are about to.
