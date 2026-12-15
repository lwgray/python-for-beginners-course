# Maintaining this repo

Each Udemy lecture links to a notebook in this repo through an "Open in Colab" URL:

```
https://colab.research.google.com/github/lwgray/python-for-beginners-course/blob/main/<path to notebook>
```

Colab always opens the latest version on the `main` branch. That means:

* **Fixing a notebook needs no Udemy changes.** Edit it, commit, push. Students get the
  fix the next time they click the link.
* **Renaming or moving a notebook breaks its Udemy link.** Avoid it. If you must,
  update the lecture's resource on Udemy too (`course_map.csv` tells you which lectures).
* **Deleting this repo, renaming it, or making it private breaks every link.**

## Images

Every image a notebook shows lives in `images/`, in a folder named after the notebook's
section. Notebooks point to images by their full GitHub address, because Colab can't
follow a relative path like `../images/x.png`:

```
![if statement](https://raw.githubusercontent.com/lwgray/python-for-beginners-course/main/images/09_control_flow/if-statement.png)
```

To add an image:

1. Save it in `images/<section folder>/` with a name that has no spaces. Use PNG for
   diagrams and JPEG for photos, about 800 pixels wide at most; notebooks show them at
   400.
2. Reference it with the address above, commit, and push. It appears in Colab once the
   push is done.

Don't use free image hosts (ImgBB, Imgur and so on). Before this repo existed, the
Control Flow diagrams were on ImgBB and loaded very slowly or not at all for some
students. `tools/update_notebooks.py` warns if any notebook uses an image from outside
this repo, and errors if a referenced image is missing from `images/`. Full-size originals
of the current images are in `_private/images_original/`.

## Files

| File | Purpose |
|---|---|
| `notebooks/` | One folder per Udemy section. These are what students open. |
| `solutions/` | Assignment solutions, in the same section folders. Public on purpose. |
| `course_map.csv` | Which Udemy lecture links to which notebook, including Udemy's lecture and resource IDs. |
| `tools/update_notebooks.py` | Cleans the notebooks, adds the Colab button to each, and rebuilds the tables in `README.md`. |
| `_private/` | Not in git (see `.gitignore`). Import notes and original files stay on your computer. |

## Editing a notebook

1. Open the notebook from the repo in Jupyter or VS Code (or in Colab with
   **File → Save a copy in GitHub**), make the change, and save it.
2. From the repo root, run:

   ```
   python3 tools/update_notebooks.py
   ```

   This removes cell outputs, so students start from a clean notebook, and refreshes
   the Colab button.
3. Commit and push.

## Adding a notebook for a lecture

1. Save it under the right section folder. Use a name with no spaces, for example
   `notebooks/07_methods/03_magic_bag.ipynb`.
2. Add a row for each lecture that uses it to `course_map.csv`.
3. Run `python3 tools/update_notebooks.py`, then commit and push.
4. On Udemy, add the notebook's Colab URL to the lecture as an external-link resource.

## Checking everything

```
python3 tools/update_notebooks.py --check
```

This changes nothing. It exits with an error if a notebook still has outputs, its Colab
button is out of date, or the README tables are stale. It warns about notebooks listed in
`course_map.csv` that don't exist yet, and about code cells that aren't valid Python.
Some lessons contain deliberate errors to show tracebacks, so those warnings can be fine.

## Solutions

Assignment solutions are public, in `solutions/`, so students can see what they got
wrong. They use the same section folders as `notebooks/`. Each solution notebook must
start with a heading `# Solution: <assignment name>`; the tool reads that heading to
build the solution table in `README.md`.

To add a solution, save it as `solutions/<section folder>/NN_<name>.ipynb`, give it that
heading, run `python3 tools/update_notebooks.py`, then commit and push. The same code
is also pasted into each Udemy assignment's answer field.
