# AI coursework

Four classic AI projects in Python, from an undergraduate AI course at UMBC. By Peter Ngaba.

| Project | What it does |
|---|---|
| [Naive Bayes](naive_bayes_text/) | Labels movie reviews as positive or negative |
| [Support vector machine](svm_digits/) | Recognizes handwritten digits |
| [Minimax](minimax_alpha_beta/) | Finds the best move in generated game trees, skipping branches that cannot matter |
| [Maze search](search_algorithms/) | Finds a path with depth-first, breadth-first and A* search |

## Run it

    pip install -r requirements.txt
    python3 tests/smoke_minimax.py
    python3 tests/smoke_search.py

## Data

The reviews are a small sample of the IMDB Large Movie Review Dataset (Maas et al., ACL 2011).
