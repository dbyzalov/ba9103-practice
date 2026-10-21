# BA 9103 practice sets

Ungraded practice sets for BA 9103 Economic Theory of Choice (Fox School, Temple University), served with GitHub Pages.

- `index.html`: the landing page that lists the sets.
- `preview/`: drafts for proofreading (PS1–PS6), not linked from the landing page. Move a set up to the top level when it is ready.
- `ps7/`, `ps8/`, `ps9/`: compiled Numbas exams, one folder per set. Link students to a folder, e.g. `https://dbyzalov.github.io/ba9103-practice/ps7/`.

These folders are build output; do not edit them by hand. The sources (`build_psN.py` and the `.exam` files) live in the private course repository. To update a set, rebuild its `.exam` and compile it with the Numbas compiler into the matching folder here:

    python3 bin/numbas.py -p . -o /path/to/ba9103-practice/ps7 "PS7 Perfect competition.exam"

Hosting: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
