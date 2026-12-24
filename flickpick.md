> built 2026-12-24 02:15 UTC from a99e3f2 (main) · flickpick 0.0.16. Details: build_info.json

# index.html.md

# flickpick

A personal movie recommender you can run in a browser, built so that AI agents can pick movies for you. It learns from your own ratings, scores the whole catalogue client-side, lets you ask for a mood (“slow-burn melancholic sci-fi, nothing gory”), and shows where a film streams and how the public rated it. A “for scientists” page compares your taste with the population’s and measures how well the recommender does on your own history.

## Try it in two commands

```bash
pip install "flickpick[embed]"
python -m flickpick build --sample --out ./artifacts          # a small artifact set from MovieLens ml-latest-small
python -m flickpick recommend --artifacts ./artifacts --ratings my_ratings.csv --mood "slow-burn melancholic sci-fi" --exclude-genre Horror
```

`my_ratings.csv` can be a Letterboxd, IMDb or MovieLens export, or flickpick’s own format (see `flickpick/data/examples/movie_ratings_various.csv`). Drop `--sample` to build from MovieLens ml-32m (about 10,000 films; a few minutes). Drop `[embed]` and add `--no-embeddings` if you do not want mood search.

The same core exists in TypeScript (`js/`, npm `flickpick`) and runs in the browser; the web app is in `web/`. From a fresh clone (Node 20 or later):

```bash
cd js && npm ci && npm test && npm run build      # the TypeScript core; CLI: node dist/cli.js recommend --artifacts ../tests/fixtures/artifacts_small --ratings <csv>
cd web && npm install && npm run dev              # the web app; dev, build and test build ../js first when it is missing or stale
```

## How it works

- **Offline build (Python).** MovieLens ratings train an EASE item-item model (a closed-form linear recommender that matches or beats most neural models on this kind of data), sparsified to the top neighbours per film. Each film’s genres and community tags are embedded with a small sentence-embedding model. Everything is written as plain typed-array files plus JSON (`docs/artifact-format.md`).
- **Scoring (TypeScript in the browser, or Python).** Your liked films select rows of the item-item matrix; their sum is your collaborative score for every film. A mood is embedded on the fly and compared with every film by cosine. Structured filters apply, the components are rank-normalised and combined, and each result carries its reasons (“because you liked …”, “close to …”).
- **The LLM, when you add one, parses and explains. It never ranks.** The ranking is deterministic and inspectable.
- **Science.** Hold-out evaluation of the recommender on your own ratings with confidence intervals; agreement statistics between your scores and the population’s; cross-validated fits.

The design decisions and the research behind them are in `docs/architecture.md` and `docs/research/` (start with the synthesis).

## Data and licensing

Shipped artifacts are built only from openly usable sources: MovieLens (research, non-commercial, share-alike on transformations), Wikidata (CC0) and Wikipedia (CC BY-SA) in later versions. Posters, overviews, certifications and streaming availability come live from TMDB (and JustWatch through TMDB) with **your own API key**, are shown for display only, are cached locally for at most six months, and are never fed to the recommender or to an LLM, because TMDB’s API terms exclude ML/AI applications. This product uses the TMDB API but is not endorsed or certified by TMDB.

Your ratings stay in your browser (or in the file you point the CLI at) unless you export them.

## Layout

| Path         | What                                                                                                       |
|--------------|------------------------------------------------------------------------------------------------------------|
| `flickpick/` | Python package: build pipeline, EASE, scorer, importers, science, CLI (`python -m flickpick`)              |
| `js/`        | TypeScript core (npm `flickpick`): the same scorer, importers and science for browser and Node, with a CLI |
| `web/`       | Vite + React web app over `js/`                                                                            |
| `tests/`     | Python tests and the small fixture artifact set                                                            |
| `docs/`      | architecture, artifact format, core contract, research                                                     |

## Status

v1: Python and TypeScript cores with parity tests, CLI on both, the web app, MovieLens-only catalogue. Next: Wikidata and Wikipedia catalogue, LLM “vibe profiles”, MCP server and in-app assistant, remote MCP for claude.ai connectors, int8 artifacts, a published data package.


# api.html.md

# API reference

| [`flickpick`](_autosummary/flickpick.html.md#module-flickpick)   | flickpick: a personal movie recommender (Python half: build pipeline and scorer).   |
|-------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|


# _autosummary/flickpick.html.md

# flickpick

flickpick: a personal movie recommender (Python half: build pipeline and scorer).

Build an artifact set, then recommend from a ratings export:

```pycon
>>> from flickpick import read_artifacts, read_ratings, recommend, Query
>>> a = read_artifacts('path/to/artifacts')
>>> recommend(a, read_ratings('my_ratings.csv'), Query(mood='slow-burn sci-fi'))
```

From the shell: `python -m flickpick build --sample` then
`python -m flickpick recommend --ratings my_ratings.csv --mood "..."`.
The formats and the scoring contract are in `docs/artifact-format.md` and
`docs/core-contract.md`.

`import flickpick` stays light (numpy only): the names from `build`, `ease` and
`science`, which pull in pandas and scipy, are imported on first access.

### Functions

| [`read_artifacts`](_autosummary/flickpick.html.md#flickpick.read_artifacts)(source)                             | Load and validate the artifact set in directory `source`.                                                                              |
|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| [`validate_artifacts`](_autosummary/flickpick.html.md#flickpick.validate_artifacts)(a)                              | Raise `ArtifactFormatError` unless every shape and the catalogue agree.                                                                |
| [`write_artifacts`](_autosummary/flickpick.html.md#flickpick.write_artifacts)(a, out_dir)                        | Write `a` to `out_dir` (created if needed) and return the directory path.                                                              |
| [`build_artifacts`](_autosummary/flickpick.html.md#flickpick.build_artifacts)(ml, \*[, n_items, topk, lam, ...]) | Build an in-memory artifact set from MovieLens tables.                                                                                 |
| [`ease_dense`](_autosummary/flickpick.html.md#flickpick.ease_dense)(X, \*[, lam, dtype])                    | The dense EASE weight matrix B for a (sparse or dense) binary matrix X.                                                                |
| [`fit_ease`](_autosummary/flickpick.html.md#flickpick.fit_ease)(X, \*[, lam, topk, n_items])              | Fit sparse EASE on X restricted to its `n_items` most-rated columns (None: all).                                                       |
| [`sparsify_topk`](_autosummary/flickpick.html.md#flickpick.sparsify_topk)(B, \*[, topk])                       | Keep each row's `topk` largest positive weights, sorted descending, as CSR.                                                            |
| [`detect_format`](_autosummary/flickpick.html.md#flickpick.detect_format)(csv_text)                            | The name of the export format of `csv_text` (a key of `SIGNATURES`).                                                                   |
| [`parse_flickpick`](_autosummary/flickpick.html.md#flickpick.parse_flickpick)(csv_text)                          | The flickpick CSV (the example file's columns) -> ratings (already 0-100).                                                             |
| [`parse_imdb`](_autosummary/flickpick.html.md#flickpick.parse_imdb)(csv_text)                               | IMDb ratings export -> ratings (a row whose `Const` is blank or 0 has no id and is matched by title).                                  |
| [`parse_letterboxd`](_autosummary/flickpick.html.md#flickpick.parse_letterboxd)(csv_text)                         | Letterboxd `ratings.csv` -> ratings (unrated rows are skipped).                                                                        |
| [`parse_movielens`](_autosummary/flickpick.html.md#flickpick.parse_movielens)(csv_text, \*[, user_id])           | MovieLens `ratings.csv` -> ratings of one user.                                                                                        |
| [`parse_ratings`](_autosummary/flickpick.html.md#flickpick.parse_ratings)(csv_text, \*[, format])              | Parse `csv_text` with the parser for `format` (detected when None).                                                                    |
| [`read_ratings`](_autosummary/flickpick.html.md#flickpick.read_ratings)(path, \*[, format, encoding])         | Read and parse a ratings CSV file.                                                                                                     |
| [`resolve_ratings`](_autosummary/flickpick.html.md#flickpick.resolve_ratings)(catalog, ratings)                  | Pair each rating with its catalogue `idx`, dropping the ones not found.                                                                |
| [`agreement`](_autosummary/flickpick.html.md#flickpick.agreement)(ratings, catalog, \*[, min_points])      | Pearson, Spearman (average ranks) and the OLS line of the user's score on `mean_rating`, over the rated catalogue items that have one. |
| [`cross_validated_fit`](_autosummary/flickpick.html.md#flickpick.cross_validated_fit)(ratings, catalog, \*[, ...])   | K-fold RMSE/MAE of a linear fit on `mean_rating` vs the user-mean baseline.                                                            |
| [`holdout_evaluate`](_autosummary/flickpick.html.md#flickpick.holdout_evaluate)(artifacts, ratings, \*[, ...])    | K-fold holdout of the user's liked items, scored over the full catalogue.                                                              |
| [`ranking_metrics`](_autosummary/flickpick.html.md#flickpick.ranking_metrics)(recommended_idx, held_out_idx, k)  | Ranking metrics at `k` of one recommendation list against held-out items.                                                              |
| [`embed_query`](_autosummary/flickpick.html.md#flickpick.embed_query)(text, embedding)                       | L2-normalised `float32[dim]` embedding of `query_prefix + text`.                                                                       |
| [`format_recommendations`](_autosummary/flickpick.html.md#flickpick.format_recommendations)(recs)                       | One line per item: <br/><br/>```<br/>``<br/>```<br/><br/>rank.                                                                         |
| [`recommend`](_autosummary/flickpick.html.md#flickpick.recommend)(artifacts, ratings[, query, ...])        | The top `query.k` unrated items for this user and query, explained.                                                                    |
| [`score_cf`](_autosummary/flickpick.html.md#flickpick.score_cf)(artifacts, ratings)                       | EASE scores `float32[n_items]`; the user's rated items are `-inf`.                                                                     |
| [`score_semantic`](_autosummary/flickpick.html.md#flickpick.score_semantic)(artifacts, query_embedding)         | Cosine similarity `float32[n_items]` of every item to the query embedding.                                                             |

### Classes

| [`CF`](_autosummary/flickpick.html.md#flickpick.CF)(indptr, indices, values)                    | The sparsified EASE item-item matrix B in CSR form (rows = source items).     |
|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`Artifacts`](_autosummary/flickpick.html.md#flickpick.Artifacts)(manifest, catalog, cf[, embeddings]) | One loaded artifact set: manifest, catalogue, CF matrix, optional embeddings. |
| [`Defaults`](_autosummary/flickpick.html.md#flickpick.Defaults)([ease_lambda, topk, n_items, ...])    | Every tunable number in one place (see the docs cited on each field).         |
| [`Rating`](_autosummary/flickpick.html.md#flickpick.Rating)(item_id, score[, rated_at, title, ...]) | One user rating on the canonical 0-100 scale.                                 |
| [`Query`](_autosummary/flickpick.html.md#flickpick.Query)([mood, like_ids, include_genres, ...])   | What the user asks for, beyond their ratings (all fields optional).           |
| [`Recommendation`](_autosummary/flickpick.html.md#flickpick.Recommendation)(item_id, idx, title, year, ...) | One recommended item, its fused score, its raw component scores, and why.     |
| [`Weights`](_autosummary/flickpick.html.md#flickpick.Weights)([cf, semantic, popularity])            | Fusion weights of the percentile-ranked components.                           |

### Exceptions

| [`ArtifactFormatError`](_autosummary/flickpick.html.md#flickpick.ArtifactFormatError)   | An artifact set does not match `docs/artifact-format.md`.   |
|------------------------------------------------------------------------|-------------------------------------------------------------|

### *exception* flickpick.ArtifactFormatError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

An artifact set does not match `docs/artifact-format.md`.

### *class* flickpick.Artifacts(manifest, catalog, cf, embeddings=None)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One loaded artifact set: manifest, catalogue, CF matrix, optional embeddings.

#### *property* imdb_to_idx *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [int](https://docs.python.org/3/builtins/functions.html#int)]*

IMDb id -> row index.

#### *property* n_items *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of items (rows of every file).

#### *property* n_ratings *: ndarray*

Population rating counts, as an array in `idx` order.

### *class* flickpick.CF(indptr, indices, values)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The sparsified EASE item-item matrix B in CSR form (rows = source items).

#### to_scipy(n_items)

The same matrix as a `scipy.sparse.csr_matrix` of shape (n, n).

### *class* flickpick.Defaults(ease_lambda=500.0, topk=100, n_items=10000, like_threshold=70.0, min_ratings_for_median=5, normalisation='percentile_rank', w_cf=1.0, w_semantic=1.0, w_popularity=0.1, k=10, n_because=3, embedding_model='BAAI/bge-small-en-v1.5', embedding_dim=384, query_prefix='', embed_batch_size=64, max_tags=50, folds=5, seed=0, n_bootstrap=1000, ci_level=0.95, min_folds_for_fold_ci=10, min_agreement_points=3)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Every tunable number in one place (see the docs cited on each field).

#### ease_lambda *: [float](https://docs.python.org/3/builtins/functions.html#float)* *= 500.0*

L2 regularisation; the recsys report’s probe found 200, 500 and 1000 tie on
[NDCG@100](mailto:NDCG@100) for MovieLens 32M (docs/research/recsys-methods-libraries-evaluation.md §3)

#### like_threshold *: [float](https://docs.python.org/3/builtins/functions.html#float)* *= 70.0*

a population rating counts as a “like” at or above this, on the 0-100 scale
(3.5 stars)

#### max_tags *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 50*

cap on the distinct user tags appended to semantic_text (most frequent first)

#### min_agreement_points *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 3*

below this many paired items, agreement’s statistics are NaN (core contract, Science)

#### min_folds_for_fold_ci *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 10*

hit_rate is a per-fold quantity; below this many folds its bootstrap interval
(over folds) is too coarse to report (core contract, Science)

#### min_ratings_for_median *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 5*

with fewer ratings than this, the fixed like_threshold replaces the median

#### n_because *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 3*

number of liked items named in “because you liked …”

#### n_items *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 10000*

number of most-rated items in the CF artifact (they carry ~97% of ratings)

#### normalisation *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= 'percentile_rank'*

how each component is normalised over the candidate set before the weighted
sum (core contract: “Defaults that are not seams”); the only value is
“percentile_rank” (average ranks scaled to [0, 1])

#### topk *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 100*

kept neighbours per item row (98% of dense [NDCG@100](mailto:NDCG@100) in the same probe)

### *class* flickpick.Query(mood=None, like_ids=(), include_genres=(), exclude_genres=(), year_min=None, year_max=None, min_ratings=None, exclude_ids=(), k=10, weights=Weights())

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

What the user asks for, beyond their ratings (all fields optional).

### *class* flickpick.Rating(item_id, score, rated_at=None, title=None, alt_ids=())

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One user rating on the canonical 0-100 scale.

#### alt_ids *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]* *= ()*

the source’s other ids for the same film (`ml:<id>`, `tmdb:<id>`), tried after
`item_id` when it misses the catalogue (#15)

### *class* flickpick.Recommendation(item_id, idx, title, year, score, cf_score, semantic_score, popularity_score, reasons, because_of)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One recommended item, its fused score, its raw component scores, and why.

#### to_dict()

A JSON-able dict.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### *class* flickpick.Weights(cf=1.0, semantic=1.0, popularity=0.1)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Fusion weights of the percentile-ranked components.

### flickpick.agreement(ratings, catalog, `*`, min_points=3)

Pearson, Spearman (average ranks) and the OLS line of the user’s score on
`mean_rating`, over the rated catalogue items that have one.

Never refuses: with fewer than `min_points` paired items every statistic but `n`
is `nan`, and so is any that is undefined for lack of spread. The TypeScript
`agreement` follows the same rule (#7), so both CLIs report the same numbers.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.build_artifacts(ml, `*`, n_items=10000, topk=100, lam=500.0, like_threshold=70.0, embeddings=True, embedding_model='BAAI/bge-small-en-v1.5', embed=None, max_tags=50)

Build an in-memory artifact set from MovieLens tables.

`embed` (texts -> L2-normalised float32 array) replaces the default encoder,
which is `embed_texts` with `embedding_model`.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.cross_validated_fit(ratings, catalog, `*`, folds=5, seed=0)

K-fold RMSE/MAE of a linear fit on `mean_rating` vs the user-mean baseline.

The folds are the shared split of `docs/core-contract.md` (Science): the paired
items sorted by `imdb_id`, shuffled with `mulberry32(seed)`, position `p` in
fold `p mod folds`, so the TypeScript `crossValidatedFit` gives the same numbers
for the same seed (#3). A training fold with no spread in `mean_rating` predicts
the baseline.

It needs at least `folds` paired items, one per held-out fold, as the TypeScript
core does (#4): below that a fold would be empty. Small inputs are not refused
beyond that, because a training fold too small to fit a line predicts the baseline
and the result reports its `n`. `folds` below `MIN_FOLDS` is refused (#7).

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.detect_format(csv_text)

The name of the export format of `csv_text` (a key of `SIGNATURES`).

* **Return type:**
  [`str`](https://docs.python.org/3/builtins/stdtypes.html#str)

### flickpick.ease_dense(X, \*, lam=500.0, dtype=<class 'numpy.float64'>)

The dense EASE weight matrix B for a (sparse or dense) binary matrix X.

* **Return type:**
  `ndarray`

### flickpick.embed_query(text, embedding)

L2-normalised `float32[dim]` embedding of `query_prefix + text`.

`embedding` is `manifest["embedding"]`; this is the only place a model runs at
query time.

* **Return type:**
  `ndarray`

### flickpick.fit_ease(X, `*`, lam=500.0, topk=100, n_items=10000)

Fit sparse EASE on X restricted to its `n_items` most-rated columns (None: all).

Returns `(cf, item_cols)`: the CSR matrix over the kept items, and the original
column index of each kept item (row `r` of `cf` is column `item_cols[r]`).

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`CF`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.CF), `ndarray`]

### flickpick.format_recommendations(recs)

One line per item: `rank. title (year)  score=...  because: ...`.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]

### flickpick.holdout_evaluate(artifacts, ratings, \*, folds=5, k=10, seed=0, scorer=<function ease_scorer>, n_boot=1000, ci_level=0.95, min_folds_for_fold_ci=10)

K-fold holdout of the user’s liked items, scored over the full catalogue.

The algorithm (steps a-f of `docs/core-contract.md`, Science): restrict the
ratings to the catalogue; liked = at or above the like threshold of that restricted
set; sort the liked `imdb_id``s, shuffle them with ``mulberry32(seed)` and deal
them round-robin into folds; per fold, score with `scorer(artifacts, train)` and
rank every item outside the training ratings. `ci95` is a bootstrap over held-out
items for recall, NDCG and precision; `hit_rate`’s is over folds, and `None`
(see `note`) with fewer than `min_folds_for_fold_ci` folds.

Returns `{folds, k, n_liked, n_rated, per_fold, mean, ci95, note}`.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.parse_flickpick(csv_text)

The flickpick CSV (the example file’s columns) -> ratings (already 0-100).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.parse_imdb(csv_text)

IMDb ratings export -> ratings (a row whose `Const` is blank or 0 has no id and
is matched by title).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.parse_letterboxd(csv_text)

Letterboxd `ratings.csv` -> ratings (unrated rows are skipped).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.parse_movielens(csv_text, `*`, user_id=None)

MovieLens `ratings.csv` -> ratings of one user.

The id is `imdbId` when the file has it (`ml:<movieId>` then is an alternate),
else `ml:<movieId>`; `title` is kept for matching a row with neither. `userId`
is optional; a file holding several users needs `user_id`.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.parse_ratings(csv_text, `*`, format=None)

Parse `csv_text` with the parser for `format` (detected when None).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.ranking_metrics(recommended_idx, held_out_idx, k)

Ranking metrics at `k` of one recommendation list against held-out items.

```pycon
>>> ranking_metrics([5, 1, 7], [1, 9], 3)['recall']
0.5
```

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.read_artifacts(source)

Load and validate the artifact set in directory `source`.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.read_ratings(path, `*`, format=None, encoding='utf-8')

Read and parse a ratings CSV file.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.recommend(artifacts, ratings, query=None, \*, embed_query=<function embed_query>, n_because=3)

The top `query.k` unrated items for this user and query, explained.

Refuses `k` below 1 and a negative `min_ratings` with the TypeScript messages.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Recommendation`](_autosummary/flickpick.score.html.md#flickpick.score.Recommendation)]

### flickpick.resolve_ratings(catalog, ratings)

Pair each rating with its catalogue `idx`, dropping the ones not found.

A later rating of the same item replaces an earlier one.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`int`](https://docs.python.org/3/builtins/functions.html#int), [`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]]

### flickpick.score_cf(artifacts, ratings)

EASE scores `float32[n_items]`; the user’s rated items are `-inf`.

* **Return type:**
  `ndarray`

### flickpick.score_semantic(artifacts, query_embedding)

Cosine similarity `float32[n_items]` of every item to the query embedding.

* **Return type:**
  `ndarray`

### flickpick.sparsify_topk(B, `*`, topk=100)

Keep each row’s `topk` largest positive weights, sorted descending, as CSR.

* **Return type:**
  [`CF`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.CF)

### flickpick.validate_artifacts(a)

Raise `ArtifactFormatError` unless every shape and the catalogue agree.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.write_artifacts(a, out_dir)

Write `a` to `out_dir` (created if needed) and return the directory path.

The manifest’s `files` entry is (re)computed from the arrays.

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

### Modules

| [`artifacts`](_autosummary/flickpick.artifacts.html.md#module-flickpick.artifacts)   | Write and read an artifact set as specified in `docs/artifact-format.md`.           |
|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [`build`](_autosummary/flickpick.build.html.md#module-flickpick.build)           | The build pipeline: MovieLens tables -> catalogue, sparse EASE matrix, embeddings.  |
| [`checks`](_autosummary/flickpick.checks.html.md#module-flickpick.checks)         | Argument checks shared by the cores, with the messages of `js/src/checks.ts`.       |
| [`data`](_autosummary/flickpick.data.html.md#module-flickpick.data)             | Download (with a cache) and parse the MovieLens datasets the build uses.            |
| [`defaults`](_autosummary/flickpick.defaults.html.md#module-flickpick.defaults)     | Named defaults shared by the build pipeline, the scorer and the CLI.                |
| [`ease`](_autosummary/flickpick.ease.html.md#module-flickpick.ease)             | EASE (Steck 2019): a closed-form linear item-item model, sparsified to top-k.       |
| [`embedding`](_autosummary/flickpick.embedding.html.md#module-flickpick.embedding)   | Sentence embeddings of catalogue text and of mood queries.                          |
| [`importers`](_autosummary/flickpick.importers.html.md#module-flickpick.importers)   | Parse ratings exports into `Rating` lists on the canonical 0-100 scale.             |
| [`ratings`](_autosummary/flickpick.ratings.html.md#module-flickpick.ratings)       | The canonical `Rating` type, and how ratings are joined to a catalogue.             |
| [`science`](_autosummary/flickpick.science.html.md#module-flickpick.science)       | Personal evaluation and agreement statistics ("for scientists").                    |
| [`score`](_autosummary/flickpick.score.html.md#module-flickpick.score)           | Score and recommend over an artifact set (`docs/core-contract.md`).                 |
| [`tools`](_autosummary/flickpick.tools.html.md#module-flickpick.tools)           | The command surface: plain functions returning JSON-able values (SSOT for the CLI). |


# _autosummary/flickpick.artifacts.html.md

# flickpick.artifacts

Write and read an artifact set as specified in `docs/artifact-format.md`.

An artifact set is one directory: `manifest.json`, `catalog.json`, the sparse EASE
matrix as three CSR arrays (`cf_indptr.i32`, `cf_indices.i32`, `cf_values.f32`)
and, optionally, `embeddings.f32`. Binaries are little-endian, row-major, headerless;
their shapes are recorded in `manifest["files"]` and checked on read.

```pycon
>>> import numpy as np, tempfile
>>> rows = [{**dict.fromkeys(CATALOG_FIELDS), 'idx': i, 'imdb_id': f'tt000000{i}',
...          'title': f'Film {i}', 'genres': [], 'n_ratings': 1} for i in range(2)]
>>> a = Artifacts(
...     manifest=mk_manifest(name='toy', n_items=2, sources=[], cf={'method': 'ease'}),
...     catalog=rows,
...     cf=CF(np.array([0, 1, 1]), np.array([1]), np.array([0.5])),
... )
>>> d = tempfile.mkdtemp()
>>> _ = write_artifacts(a, d)
>>> read_artifacts(d).cf.values.tolist()
[0.5]
```

### Module Attributes

| [`BINARY_FILES`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.BINARY_FILES)   | name in `manifest["files"]` -> (file name, numpy little-endian dtype, dtype label)   |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------|

### Functions

| [`mk_manifest`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.mk_manifest)(\*, name, n_items, sources, cf[, ...])   | A manifest without `files` (`write_artifacts` fills that in).             |
|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`read_artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.read_artifacts)(source)                               | Load and validate the artifact set in directory `source`.                 |
| [`validate_artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.validate_artifacts)(a)                                | Raise `ArtifactFormatError` unless every shape and the catalogue agree.   |
| [`write_artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.write_artifacts)(a, out_dir)                          | Write `a` to `out_dir` (created if needed) and return the directory path. |

### Classes

| [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)(manifest, catalog, cf[, embeddings])   | One loaded artifact set: manifest, catalogue, CF matrix, optional embeddings.   |
|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [`CF`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.CF)(indptr, indices, values)                      | The sparsified EASE item-item matrix B in CSR form (rows = source items).       |

### Exceptions

| [`ArtifactFormatError`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.ArtifactFormatError)   | An artifact set does not match `docs/artifact-format.md`.   |
|------------------------------------------------------------------------|-------------------------------------------------------------|

### *exception* flickpick.artifacts.ArtifactFormatError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

An artifact set does not match `docs/artifact-format.md`.

### *class* flickpick.artifacts.Artifacts(manifest, catalog, cf, embeddings=None)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One loaded artifact set: manifest, catalogue, CF matrix, optional embeddings.

#### *property* imdb_to_idx *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [int](https://docs.python.org/3/builtins/functions.html#int)]*

IMDb id -> row index.

#### *property* n_items *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of items (rows of every file).

#### *property* n_ratings *: ndarray*

Population rating counts, as an array in `idx` order.

### flickpick.artifacts.BINARY_FILES *= {'cf_indices': ('cf_indices.i32', '<i4', 'int32'), 'cf_indptr': ('cf_indptr.i32', '<i4', 'int32'), 'cf_values': ('cf_values.f32', '<f4', 'float32'), 'embeddings': ('embeddings.f32', '<f4', 'float32')}*

name in `manifest["files"]` -> (file name, numpy little-endian dtype, dtype label)

### *class* flickpick.artifacts.CF(indptr, indices, values)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The sparsified EASE item-item matrix B in CSR form (rows = source items).

#### to_scipy(n_items)

The same matrix as a `scipy.sparse.csr_matrix` of shape (n, n).

### flickpick.artifacts.mk_manifest(`*`, name, n_items, sources, cf, embedding=None, built_at=None)

A manifest without `files` (`write_artifacts` fills that in).

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.artifacts.read_artifacts(source)

Load and validate the artifact set in directory `source`.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.artifacts.validate_artifacts(a)

Raise `ArtifactFormatError` unless every shape and the catalogue agree.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.artifacts.write_artifacts(a, out_dir)

Write `a` to `out_dir` (created if needed) and return the directory path.

The manifest’s `files` entry is (re)computed from the arrays.

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)


# _autosummary/flickpick.build.html.md

# flickpick.build

The build pipeline: MovieLens tables -> catalogue, sparse EASE matrix, embeddings.

`build_artifacts` is pure (tables in, `Artifacts` out; the only side effect is
running the embedding model). `tools.build` adds the download and the write.

The CF set is the `n_items` most-rated films that have an IMDb id; `idx` orders them
by rating count (descending, ties by MovieLens id). EASE is trained on ratings at or
above `like_threshold` (on the 0-100 scale; 70 = 3.5 stars), binarised.

### Functions

| [`build_artifacts`](_autosummary/flickpick.build.html.md#flickpick.build.build_artifacts)(ml, \*[, n_items, topk, lam, ...])   | Build an in-memory artifact set from MovieLens tables.                         |
|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`catalog_rows`](_autosummary/flickpick.build.html.md#flickpick.build.catalog_rows)(items, tags_by_movie)                   | Catalogue rows (`docs/artifact-format.md`) in `idx` order.                     |
| [`clean_title`](_autosummary/flickpick.build.html.md#flickpick.build.clean_title)(ml_title)                                | MovieLens `"Matrix, The (1999)"` -> `("The Matrix", 1999)`.                    |
| [`like_matrix`](_autosummary/flickpick.build.html.md#flickpick.build.like_matrix)(ratings, movie_ids, \*[, ...])           | Binary users x items matrix of likes, columns in the order of `movie_ids`.     |
| [`movie_tags`](_autosummary/flickpick.build.html.md#flickpick.build.movie_tags)(tags, \*[, max_tags])                     | movieId -> its distinct user tags (lower-cased), most applied first.           |
| [`parse_genres`](_autosummary/flickpick.build.html.md#flickpick.build.parse_genres)(text)                                   | `"Action|Sci-Fi"` -> `["Action", "Sci-Fi"]`; `"(no genres listed)"` -> [].     |
| [`select_items`](_autosummary/flickpick.build.html.md#flickpick.build.select_items)(ml, \*, n_items)                        | One row per CF item (movieId, imdbId, tmdbId, title, genres, n_ratings, mean). |

### flickpick.build.build_artifacts(ml, `*`, n_items=10000, topk=100, lam=500.0, like_threshold=70.0, embeddings=True, embedding_model='BAAI/bge-small-en-v1.5', embed=None, max_tags=50)

Build an in-memory artifact set from MovieLens tables.

`embed` (texts -> L2-normalised float32 array) replaces the default encoder,
which is `embed_texts` with `embedding_model`.

* **Return type:**
  [`Artifacts`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.Artifacts)

### flickpick.build.catalog_rows(items, tags_by_movie)

Catalogue rows (`docs/artifact-format.md`) in `idx` order.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)]

### flickpick.build.clean_title(ml_title)

MovieLens `"Matrix, The (1999)"` -> `("The Matrix", 1999)`.

Parenthesised alternate titles are kept (they help match other services’ titles),
with their articles moved to the front too.

```pycon
>>> clean_title('Seven (a.k.a. Se7en) (1995)')
('Seven (a.k.a. Se7en)', 1995)
>>> clean_title('Shawshank Redemption, The (1994)')
('The Shawshank Redemption', 1994)
```

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str), [`int`](https://docs.python.org/3/builtins/functions.html#int) | [`None`](https://docs.python.org/3/builtins/constants.html#None)]

### flickpick.build.like_matrix(ratings, movie_ids, `*`, like_threshold=70.0)

Binary users x items matrix of likes, columns in the order of `movie_ids`.

* **Return type:**
  `csr_matrix`

### flickpick.build.movie_tags(tags, `*`, max_tags=50)

movieId -> its distinct user tags (lower-cased), most applied first.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)[[`int`](https://docs.python.org/3/builtins/functions.html#int), [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)]

### flickpick.build.parse_genres(text)

`"Action|Sci-Fi"` -> `["Action", "Sci-Fi"]`; `"(no genres listed)"` -> [].

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]

### flickpick.build.select_items(ml, `*`, n_items)

One row per CF item (movieId, imdbId, tmdbId, title, genres, n_ratings, mean).

* **Return type:**
  `DataFrame`


# _autosummary/flickpick.checks.html.md

# flickpick.checks

Argument checks shared by the cores, with the messages of `js/src/checks.ts`.

A refusal here is a `ValueError` whose text is the same in both languages (core
contract), so the two CLIs print the same `flickpick: <message>` line.

### Module Attributes

| [`MAX_COUNT`](_autosummary/flickpick.checks.html.md#flickpick.checks.MAX_COUNT)   | the largest integer both languages hold exactly (`Number.MAX_SAFE_INTEGER`, 2^53 - 1)   |
|--------------------------------------------------------------|-----------------------------------------------------------------------------------------|

### Functions

| [`check_count`](_autosummary/flickpick.checks.html.md#flickpick.checks.check_count)(name, value, minimum)   | `value` as an `int`, or a `ValueError` with the message of the TypeScript `checkCount` when it is not a whole number of at least `minimum` (a whole float such as `2.0` passes, as it must in JavaScript, where it is the number 2).   |
|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### flickpick.checks.MAX_COUNT *= 9007199254740991*

the largest integer both languages hold exactly (`Number.MAX_SAFE_INTEGER`, 2^53 - 1)

### flickpick.checks.check_count(name, value, minimum)

`value` as an `int`, or a `ValueError` with the message of the TypeScript
`checkCount` when it is not a whole number of at least `minimum` (a whole float
such as `2.0` passes, as it must in JavaScript, where it is the number 2).

Beyond [`MAX_COUNT`](_autosummary/flickpick.checks.html.md#flickpick.checks.MAX_COUNT) the refusal names no value: JavaScript cannot print such an
integer exactly, and the message must be the same in both languages (#13).

```pycon
>>> check_count("folds", 1, 2)
Traceback (most recent call last):
  ...
ValueError: folds must be an integer of at least 2; got 1
>>> check_count("k", 10**20, 1)
Traceback (most recent call last):
  ...
ValueError: k must be an integer of at most 9007199254740991 in absolute value
```

* **Return type:**
  [`int`](https://docs.python.org/3/builtins/functions.html#int)


# _autosummary/flickpick.data.html.md

# flickpick.data

Download (with a cache) and parse the MovieLens datasets the build uses.

Zips are cached under `<data home>/raw/` – `~/.local/share/flickpick/raw/` unless
the `FLICKPICK_DATA_HOME` environment variable says otherwise – through the `graze`
URL cache when it is installed, else plain `urllib`. CSVs are streamed out of the
zip with `zipfile`, so the 900 MB `ratings.csv` of ml-32m is never held as bytes.

MovieLens licence: research and non-commercial use, and redistributed transformations
carry the same conditions ([https://grouplens.org/datasets/movielens/](https://grouplens.org/datasets/movielens/)).

### Functions

| [`data_home`](_autosummary/flickpick.data.html.md#flickpick.data.data_home)()                          | The package's data folder (`$FLICKPICK_DATA_HOME` or `~/.local/share/flickpick`).   |
|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [`fetch_dataset`](_autosummary/flickpick.data.html.md#flickpick.data.fetch_dataset)([name, cache_dir])     | Path to the cached zip of MovieLens dataset `name`, downloading it if needed.       |
| [`load_movielens`](_autosummary/flickpick.data.html.md#flickpick.data.load_movielens)([name, cache_dir])    | Fetch (cached) and parse MovieLens dataset `name`.                                  |
| [`movielens_source`](_autosummary/flickpick.data.html.md#flickpick.data.movielens_source)(name)               | The manifest `sources` entry for a MovieLens dataset.                               |
| [`raw_dir`](_autosummary/flickpick.data.html.md#flickpick.data.raw_dir)()                            | Where downloaded source archives are cached.                                        |
| [`read_movielens`](_autosummary/flickpick.data.html.md#flickpick.data.read_movielens)(zip_path, \*[, name]) | Parse ratings, movies, links and tags out of a MovieLens zip.                       |

### Classes

| [`MovieLens`](_autosummary/flickpick.data.html.md#flickpick.data.MovieLens)(name, ratings, movies, links, tags)   | The four MovieLens tables used by the build, as DataFrames.   |
|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------|

### *class* flickpick.data.MovieLens(name, ratings, movies, links, tags)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The four MovieLens tables used by the build, as DataFrames.

### flickpick.data.data_home()

The package’s data folder (`$FLICKPICK_DATA_HOME` or `~/.local/share/flickpick`).

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

### flickpick.data.fetch_dataset(name='ml-latest-small', `*`, cache_dir=None)

Path to the cached zip of MovieLens dataset `name`, downloading it if needed.

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

### flickpick.data.load_movielens(name='ml-latest-small', `*`, cache_dir=None)

Fetch (cached) and parse MovieLens dataset `name`.

* **Return type:**
  [`MovieLens`](_autosummary/flickpick.data.html.md#flickpick.data.MovieLens)

### flickpick.data.movielens_source(name)

The manifest `sources` entry for a MovieLens dataset.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.data.raw_dir()

Where downloaded source archives are cached.

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

### flickpick.data.read_movielens(zip_path, `*`, name=None)

Parse ratings, movies, links and tags out of a MovieLens zip.

* **Return type:**
  [`MovieLens`](_autosummary/flickpick.data.html.md#flickpick.data.MovieLens)


# _autosummary/flickpick.defaults.html.md

# flickpick.defaults

Named defaults shared by the build pipeline, the scorer and the CLI.

One frozen dataclass, `DFLT`, is the single source of truth for every number the
core contract (`docs/core-contract.md`) and the artifact format
(`docs/artifact-format.md`) fix. Functions take these as keyword-only defaults, so a
caller can override any of them without touching this module.

### Module Attributes

| [`STARS_TO_100`](_autosummary/flickpick.defaults.html.md#flickpick.defaults.STARS_TO_100)   | The canonical ratings scale is 0-100; these convert from each source's scale.   |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------|

### Classes

| [`Defaults`](_autosummary/flickpick.defaults.html.md#flickpick.defaults.Defaults)([ease_lambda, topk, n_items, ...])   | Every tunable number in one place (see the docs cited on each field).   |
|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|

### *class* flickpick.defaults.Defaults(ease_lambda=500.0, topk=100, n_items=10000, like_threshold=70.0, min_ratings_for_median=5, normalisation='percentile_rank', w_cf=1.0, w_semantic=1.0, w_popularity=0.1, k=10, n_because=3, embedding_model='BAAI/bge-small-en-v1.5', embedding_dim=384, query_prefix='', embed_batch_size=64, max_tags=50, folds=5, seed=0, n_bootstrap=1000, ci_level=0.95, min_folds_for_fold_ci=10, min_agreement_points=3)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Every tunable number in one place (see the docs cited on each field).

#### ease_lambda *: [float](https://docs.python.org/3/builtins/functions.html#float)* *= 500.0*

L2 regularisation; the recsys report’s probe found 200, 500 and 1000 tie on
[NDCG@100](mailto:NDCG@100) for MovieLens 32M (docs/research/recsys-methods-libraries-evaluation.md §3)

#### like_threshold *: [float](https://docs.python.org/3/builtins/functions.html#float)* *= 70.0*

a population rating counts as a “like” at or above this, on the 0-100 scale
(3.5 stars)

#### max_tags *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 50*

cap on the distinct user tags appended to semantic_text (most frequent first)

#### min_agreement_points *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 3*

below this many paired items, agreement’s statistics are NaN (core contract, Science)

#### min_folds_for_fold_ci *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 10*

hit_rate is a per-fold quantity; below this many folds its bootstrap interval
(over folds) is too coarse to report (core contract, Science)

#### min_ratings_for_median *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 5*

with fewer ratings than this, the fixed like_threshold replaces the median

#### n_because *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 3*

number of liked items named in “because you liked …”

#### n_items *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 10000*

number of most-rated items in the CF artifact (they carry ~97% of ratings)

#### normalisation *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= 'percentile_rank'*

how each component is normalised over the candidate set before the weighted
sum (core contract: “Defaults that are not seams”); the only value is
“percentile_rank” (average ranks scaled to [0, 1])

#### topk *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 100*

kept neighbours per item row (98% of dense [NDCG@100](mailto:NDCG@100) in the same probe)

### flickpick.defaults.STARS_TO_100 *= 20*

The canonical ratings scale is 0-100; these convert from each source’s scale.


# _autosummary/flickpick.ease.html.md

# flickpick.ease

EASE (Steck 2019): a closed-form linear item-item model, sparsified to top-k.

Given a binary user x item matrix X:

> G = X^T X + lambda I;   P = G^-1;   B = -P / diag(P) (column-wise);   diag(B) = 0

A user’s score vector is then `x B`. `B` is dense, so each source row keeps only its
`topk` largest positive weights (the recsys report, section 3, measured 98% of dense
[NDCG@100](mailto:NDCG@100) at top-100 on MovieLens 32M). Rows of the result are source items, columns
target items, and each row’s entries are sorted by descending weight, which is the
order `docs/artifact-format.md` requires.

### Module Attributes

| [`SPARSIFY_CHUNK_ROWS`](_autosummary/flickpick.ease.html.md#flickpick.ease.SPARSIFY_CHUNK_ROWS)   | rows processed at a time when sparsifying a dense B (bounds peak memory)   |
|------------------------------------------------------------------------|----------------------------------------------------------------------------|

### Functions

| [`ease_dense`](_autosummary/flickpick.ease.html.md#flickpick.ease.ease_dense)(X, \*[, lam, dtype])       | The dense EASE weight matrix B for a (sparse or dense) binary matrix X.          |
|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| [`fit_ease`](_autosummary/flickpick.ease.html.md#flickpick.ease.fit_ease)(X, \*[, lam, topk, n_items]) | Fit sparse EASE on X restricted to its `n_items` most-rated columns (None: all). |
| [`most_rated_items`](_autosummary/flickpick.ease.html.md#flickpick.ease.most_rated_items)(X, \*[, n_items])    | Column indices of the `n_items` columns of `X` with most nonzeros.               |
| [`sparsify_topk`](_autosummary/flickpick.ease.html.md#flickpick.ease.sparsify_topk)(B, \*[, topk])          | Keep each row's `topk` largest positive weights, sorted descending, as CSR.      |

### flickpick.ease.SPARSIFY_CHUNK_ROWS *= 1024*

rows processed at a time when sparsifying a dense B (bounds peak memory)

### flickpick.ease.ease_dense(X, \*, lam=500.0, dtype=<class 'numpy.float64'>)

The dense EASE weight matrix B for a (sparse or dense) binary matrix X.

* **Return type:**
  `ndarray`

### flickpick.ease.fit_ease(X, `*`, lam=500.0, topk=100, n_items=10000)

Fit sparse EASE on X restricted to its `n_items` most-rated columns (None: all).

Returns `(cf, item_cols)`: the CSR matrix over the kept items, and the original
column index of each kept item (row `r` of `cf` is column `item_cols[r]`).

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`CF`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.CF), `ndarray`]

### flickpick.ease.most_rated_items(X, `*`, n_items=10000)

Column indices of the `n_items` columns of `X` with most nonzeros.

Ties are broken by column index, so the result is deterministic.

* **Return type:**
  `ndarray`

### flickpick.ease.sparsify_topk(B, `*`, topk=100)

Keep each row’s `topk` largest positive weights, sorted descending, as CSR.

* **Return type:**
  [`CF`](_autosummary/flickpick.artifacts.html.md#flickpick.artifacts.CF)


# _autosummary/flickpick.embedding.html.md

# flickpick.embedding

Sentence embeddings of catalogue text and of mood queries.

The model is fixed per artifact set (`manifest["embedding"]["model"]`, by default
`BAAI/bge-small-en-v1.5`, 384-d). Encoding goes through the in-house `ef` package’s
sentence-transformers adapter when `ef` is importable, else through
`sentence-transformers` directly; either way it needs the optional `[embed]` extra
(`pip install 'flickpick[embed]'`). Vectors are always returned L2-normalised float32.

### Functions

| [`embed_texts`](_autosummary/flickpick.embedding.html.md#flickpick.embedding.embed_texts)(texts, \*[, model, prefix])        | L2-normalised float32 embeddings of `prefix + text` for each text.    |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`embedding_spec`](_autosummary/flickpick.embedding.html.md#flickpick.embedding.embedding_spec)(\*[, model, dim, query_prefix]) | The manifest `embedding` entry for vectors of `semantic_text`.        |
| [`get_encoder`](_autosummary/flickpick.embedding.html.md#flickpick.embedding.get_encoder)([model, batch_size])               | A batch text encoder `texts -> array(n, dim)` for `model` (cached).   |
| [`l2_normalise`](_autosummary/flickpick.embedding.html.md#flickpick.embedding.l2_normalise)(x)                                | Rows of `x` scaled to unit L2 norm (zero rows stay zero), as float32. |

### flickpick.embedding.embed_texts(texts, `*`, model='BAAI/bge-small-en-v1.5', prefix='')

L2-normalised float32 embeddings of `prefix + text` for each text.

* **Return type:**
  `ndarray`

### flickpick.embedding.embedding_spec(`*`, model='BAAI/bge-small-en-v1.5', dim=384, query_prefix='')

The manifest `embedding` entry for vectors of `semantic_text`.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.embedding.get_encoder(model='BAAI/bge-small-en-v1.5', `*`, batch_size=64)

A batch text encoder `texts -> array(n, dim)` for `model` (cached).

* **Return type:**
  [`Callable`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[`Sequence`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]], `ndarray`]

### flickpick.embedding.l2_normalise(x)

Rows of `x` scaled to unit L2 norm (zero rows stay zero), as float32.

* **Return type:**
  `ndarray`


# _autosummary/flickpick.importers.html.md

# flickpick.importers

Parse ratings exports into `Rating` lists on the canonical 0-100 scale.

Formats (detected from the header by [`detect_format()`](_autosummary/flickpick.importers.html.md#flickpick.importers.detect_format); header cells are trimmed
and matched case-insensitively, and the first format whose required columns are all
present wins, in this order – the rules of `docs/core-contract.md`, Importers):

- **imdb** – IMDb’s ratings export (requires `Const`, `Your Rating`; 1-10, x10).
- **flickpick** – `movie_id,imdb_id,tmdb_id,rating,average_rating,title` (requires
  `movie_id`, `imdb_id`, `rating`) with `rating` already 0-100 and `imdb_id`
  numeric or `tt`-prefixed.
- **letterboxd** – `ratings.csv` or `diary.csv` from Letterboxd’s data export
  (requires `Name`, `Year`, `Rating`; `Date` and `Letterboxd URI` optional;
  0.5-5 stars, x20). No IMDb id: the rating carries `"Name (Year)"` as its title and
  is matched by title.
- **movielens** – a MovieLens `ratings.csv` (requires `movieId`, `rating`;
  `userId`, `timestamp`, `imdbId` and `title` optional; x20). Items are the
  `imdbId` (with `ml:<movieId>` as an alternate) or `ml:<movieId>`; a file
  holding several users needs `user_id=`.

An id cell is ASCII digits (an IMDb one may be `tt`-prefixed); blank or 0 names no
film and the row is matched by title; anything else is refused, naming the row and
column (core contract, Importers).

```pycon
>>> parse_ratings("Const,Your Rating,Title,Year\ntt0114369,9,Se7en,1995\n")
[Rating(item_id='tt0114369', score=90.0, rated_at=None, title='Se7en (1995)', alt_ids=())]
```

### Module Attributes

| [`SIGNATURES`](_autosummary/flickpick.importers.html.md#flickpick.importers.SIGNATURES)   | format -> lower-cased columns whose presence identifies it (checked in this order; the same table as the TypeScript `SIGNATURES`)   |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|

### Functions

| [`detect_format`](_autosummary/flickpick.importers.html.md#flickpick.importers.detect_format)(csv_text)                    | The name of the export format of `csv_text` (a key of `SIGNATURES`).                                  |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [`parse_flickpick`](_autosummary/flickpick.importers.html.md#flickpick.importers.parse_flickpick)(csv_text)                  | The flickpick CSV (the example file's columns) -> ratings (already 0-100).                            |
| [`parse_imdb`](_autosummary/flickpick.importers.html.md#flickpick.importers.parse_imdb)(csv_text)                       | IMDb ratings export -> ratings (a row whose `Const` is blank or 0 has no id and is matched by title). |
| [`parse_letterboxd`](_autosummary/flickpick.importers.html.md#flickpick.importers.parse_letterboxd)(csv_text)                 | Letterboxd `ratings.csv` -> ratings (unrated rows are skipped).                                       |
| [`parse_movielens`](_autosummary/flickpick.importers.html.md#flickpick.importers.parse_movielens)(csv_text, \*[, user_id])   | MovieLens `ratings.csv` -> ratings of one user.                                                       |
| [`parse_ratings`](_autosummary/flickpick.importers.html.md#flickpick.importers.parse_ratings)(csv_text, \*[, format])      | Parse `csv_text` with the parser for `format` (detected when None).                                   |
| [`read_ratings`](_autosummary/flickpick.importers.html.md#flickpick.importers.read_ratings)(path, \*[, format, encoding]) | Read and parse a ratings CSV file.                                                                    |

### flickpick.importers.SIGNATURES *= {'flickpick': {'imdb_id', 'movie_id', 'rating'}, 'imdb': {'const', 'your rating'}, 'letterboxd': {'name', 'rating', 'year'}, 'movielens': {'movieid', 'rating'}}*

format -> lower-cased columns whose presence identifies it (checked in this order;
the same table as the TypeScript `SIGNATURES`)

### flickpick.importers.detect_format(csv_text)

The name of the export format of `csv_text` (a key of `SIGNATURES`).

* **Return type:**
  [`str`](https://docs.python.org/3/builtins/stdtypes.html#str)

### flickpick.importers.parse_flickpick(csv_text)

The flickpick CSV (the example file’s columns) -> ratings (already 0-100).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.importers.parse_imdb(csv_text)

IMDb ratings export -> ratings (a row whose `Const` is blank or 0 has no id and
is matched by title).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.importers.parse_letterboxd(csv_text)

Letterboxd `ratings.csv` -> ratings (unrated rows are skipped).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.importers.parse_movielens(csv_text, `*`, user_id=None)

MovieLens `ratings.csv` -> ratings of one user.

The id is `imdbId` when the file has it (`ml:<movieId>` then is an alternate),
else `ml:<movieId>`; `title` is kept for matching a row with neither. `userId`
is optional; a file holding several users needs `user_id`.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.importers.parse_ratings(csv_text, `*`, format=None)

Parse `csv_text` with the parser for `format` (detected when None).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]

### flickpick.importers.read_ratings(path, `*`, format=None, encoding='utf-8')

Read and parse a ratings CSV file.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]


# _autosummary/flickpick.ratings.html.md

# flickpick.ratings

The canonical `Rating` type, and how ratings are joined to a catalogue.

A rating’s `item_id` is an IMDb id (`tt0114369`) whenever the source knows it. Sources
that do not (Letterboxd, MovieLens) emit a prefixed reference instead – `ml:<movieId>`,
`tmdb:<id>`, or no id at all with a `"Title (Year)"` title – and
[`resolve_ratings()`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.resolve_ratings) maps each to a catalogue row index.

### Functions

| [`as_rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.as_rating)(x)                                  | Coerce a `Rating` or a mapping with the same keys into a `Rating`.                                                                                 |
|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| [`catalog_lookup`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.catalog_lookup)(catalog)                       | Map every way a rating can name an item to its catalogue `idx`.                                                                                    |
| [`count_matched`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.count_matched)(catalog, ratings)               | `(matched, total)`: how many of `ratings` name a catalogue item, counting repeats, as the Node CLI's `note: <matched> of <total> ratings matched`. |
| [`imdb_id`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.imdb_id)(value)                                | Normalise an IMDb id given as `114369`, `'114369'` or `'tt0114369'`.                                                                               |
| [`like_threshold`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.like_threshold)(scores, \*[, min_n, fallback]) | The user's median score, or `fallback` when they have fewer than `min_n`.                                                                          |
| [`resolve_ratings`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.resolve_ratings)(catalog, ratings)             | Pair each rating with its catalogue `idx`, dropping the ones not found.                                                                            |
| [`split_title_year`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.split_title_year)(text)                        | Split `"Toy Story (1995)"` into `("Toy Story", 1995)`.                                                                                             |
| [`title_keys`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.title_keys)(title, year)                       | Matching keys `"normalised title|year"` for a title and its alternates.                                                                            |
| [`title_variants`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.title_variants)(title)                         | The primary title plus any parenthesised alternates, normalised for matching.                                                                      |

### Classes

| [`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)(item_id, score[, rated_at, title, ...])   | One user rating on the canonical 0-100 scale.   |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------|

### *class* flickpick.ratings.Rating(item_id, score, rated_at=None, title=None, alt_ids=())

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One user rating on the canonical 0-100 scale.

#### alt_ids *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]* *= ()*

the source’s other ids for the same film (`ml:<id>`, `tmdb:<id>`), tried after
`item_id` when it misses the catalogue (#15)

### flickpick.ratings.as_rating(x)

Coerce a `Rating` or a mapping with the same keys into a `Rating`.

* **Return type:**
  [`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)

### flickpick.ratings.catalog_lookup(catalog)

Map every way a rating can name an item to its catalogue `idx`.

Keys: the IMDb id, `ml:<id>`, `tmdb:<id>` and title keys. An earlier (more
popular) row wins a title-key collision.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str), [`int`](https://docs.python.org/3/builtins/functions.html#int)]

### flickpick.ratings.count_matched(catalog, ratings)

`(matched, total)`: how many of `ratings` name a catalogue item, counting
repeats, as the Node CLI’s `note: <matched> of <total> ratings matched`.

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`int`](https://docs.python.org/3/builtins/functions.html#int), [`int`](https://docs.python.org/3/builtins/functions.html#int)]

### flickpick.ratings.imdb_id(value)

Normalise an IMDb id given as `114369`, `'114369'` or `'tt0114369'`.

`0` names no film and gives `None`, as the TypeScript `normalizeImdbId`.

```pycon
>>> imdb_id(114369), imdb_id('tt0114369'), imdb_id(''), imdb_id(12345678), imdb_id(0)
('tt0114369', 'tt0114369', None, 'tt12345678', None)
```

* **Return type:**
  [`str`](https://docs.python.org/3/builtins/stdtypes.html#str) | [`None`](https://docs.python.org/3/builtins/constants.html#None)

### flickpick.ratings.like_threshold(scores, `*`, min_n=5, fallback=70.0)

The user’s median score, or `fallback` when they have fewer than `min_n`.

```pycon
>>> like_threshold([90, 50, 70, 80, 60])
70
>>> like_threshold([90, 50])
70.0
```

* **Return type:**
  [`float`](https://docs.python.org/3/builtins/functions.html#float)

### flickpick.ratings.resolve_ratings(catalog, ratings)

Pair each rating with its catalogue `idx`, dropping the ones not found.

A later rating of the same item replaces an earlier one.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`int`](https://docs.python.org/3/builtins/functions.html#int), [`Rating`](_autosummary/flickpick.ratings.html.md#flickpick.ratings.Rating)]]

### flickpick.ratings.split_title_year(text)

Split `"Toy Story (1995)"` into `("Toy Story", 1995)`.

```pycon
>>> split_title_year('Toy Story (1995) ')
('Toy Story', 1995)
>>> split_title_year('Babylon 5')
('Babylon 5', None)
```

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str), [`int`](https://docs.python.org/3/builtins/functions.html#int) | [`None`](https://docs.python.org/3/builtins/constants.html#None)]

### flickpick.ratings.title_keys(title, year)

Matching keys `"normalised title|year"` for a title and its alternates.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]

### flickpick.ratings.title_variants(title)

The primary title plus any parenthesised alternates, normalised for matching.

```pycon
>>> title_variants('Seven (a.k.a. Se7en)')
['seven', 'se7en']
```

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]


# _autosummary/flickpick.science.html.md

# flickpick.science

Personal evaluation and agreement statistics (“for scientists”).

- [`ranking_metrics()`](_autosummary/flickpick.science.html.md#flickpick.science.ranking_metrics): hit rate, recall, NDCG and precision at k for one ranked list
  against a held-out set (binary relevance; recall = hits / 

  ```
  |held out|
  ```

  ; NDCG’s ideal
  DCG puts `min(k, |held out|)` hits first; gains discounted by `log2(rank + 1)`).
- [`holdout_evaluate()`](_autosummary/flickpick.science.html.md#flickpick.science.holdout_evaluate): k-fold over the user’s liked items, full-catalogue ranking
  (never sampled negatives), with a bootstrap 95% interval over held-out items. The
  algorithm is specified step by step in `docs/core-contract.md` (Science) and is
  implemented identically by the TypeScript `holdoutEvaluate`; a parity fixture
  (`tests/fixtures/parity/expected_evaluate.json`) holds the two together.
- [`agreement()`](_autosummary/flickpick.science.html.md#flickpick.science.agreement): correlation and regression of the user’s scores against the
  population `mean_rating`; `NaN` where undefined (too few points, no spread), as
  the TypeScript `agreement`.
- [`cross_validated_fit()`](_autosummary/flickpick.science.html.md#flickpick.science.cross_validated_fit): how well `mean_rating` predicts the user’s score
  (linear fit) versus always predicting the user’s mean.

Randomness comes from [`mulberry32()`](_autosummary/flickpick.science.html.md#flickpick.science.mulberry32), a 32-bit generator small enough to specify in
a line and implement bit-for-bit in both languages (`random.Random` and numpy’s
generators have no TypeScript twin). `scipy` is imported only by [`agreement()`](_autosummary/flickpick.science.html.md#flickpick.science.agreement).

### Module Attributes

| [`ITEM_METRICS`](_autosummary/flickpick.science.html.md#flickpick.science.ITEM_METRICS)   | metrics that are a mean of per-held-out-item contributions (bootstrapped per item); `hit_rate` is a per-fold "any hit" and is bootstrapped over folds, if at all   |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`MIN_FOLDS`](_autosummary/flickpick.science.html.md#flickpick.science.MIN_FOLDS)      | a k-fold split needs a training fold besides the held-out one (core contract, Science)                                                                             |
| [`MIN_K`](_autosummary/flickpick.science.html.md#flickpick.science.MIN_K)          | the ranking metrics are at a cutoff of at least one item                                                                                                           |

### Functions

| [`agreement`](_autosummary/flickpick.science.html.md#flickpick.science.agreement)(ratings, catalog, \*[, min_points])     | Pearson, Spearman (average ranks) and the OLS line of the user's score on `mean_rating`, over the rated catalogue items that have one.          |
|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| [`bootstrap_ci`](_autosummary/flickpick.science.html.md#flickpick.science.bootstrap_ci)(values, \*[, n_boot, level, seed])   | Percentile bootstrap interval of the mean of `values` (linear-interpolated quantiles; same draws as the TypeScript `bootstrapMeanCi`).          |
| [`check_folds`](_autosummary/flickpick.science.html.md#flickpick.science.check_folds)(folds)                                | `folds` as an `int`, refused below [`MIN_FOLDS`](_autosummary/flickpick.science.html.md#flickpick.science.MIN_FOLDS) (#7).                                             |
| [`cross_validated_fit`](_autosummary/flickpick.science.html.md#flickpick.science.cross_validated_fit)(ratings, catalog, \*[, ...])  | K-fold RMSE/MAE of a linear fit on `mean_rating` vs the user-mean baseline.                                                                     |
| [`ease_scorer`](_autosummary/flickpick.science.html.md#flickpick.science.ease_scorer)(artifacts, ratings)                   | The EASE row sum ([`flickpick.score.score_cf()`](_autosummary/flickpick.score.html.md#flickpick.score.score_cf)), the default scorer.    |
| [`holdout_evaluate`](_autosummary/flickpick.science.html.md#flickpick.science.holdout_evaluate)(artifacts, ratings, \*[, ...])   | K-fold holdout of the user's liked items, scored over the full catalogue.                                                                       |
| [`mulberry32`](_autosummary/flickpick.science.html.md#flickpick.science.mulberry32)(seed)                                  | Seeded PRNG returning floats in `[0, 1)`; bit-identical to the TypeScript one.                                                                  |
| [`mulberry32_floats`](_autosummary/flickpick.science.html.md#flickpick.science.mulberry32_floats)(seed, n, \*[, start])           | Outputs <br/><br/>```<br/>``<br/>```<br/><br/>start .                                                                                           |
| [`popularity_scorer`](_autosummary/flickpick.science.html.md#flickpick.science.popularity_scorer)(artifacts, ratings)             | `log1p(n_ratings)`: the baseline every personal scorer should beat.                                                                             |
| [`rank_unrated`](_autosummary/flickpick.science.html.md#flickpick.science.rank_unrated)(artifacts, scores, exclude, k)       | Top `k` rows by `scores`, skipping `exclude` and non-finite scores.                                                                             |
| [`ranking_metrics`](_autosummary/flickpick.science.html.md#flickpick.science.ranking_metrics)(recommended_idx, held_out_idx, k) | Ranking metrics at `k` of one recommendation list against held-out items.                                                                       |
| [`shuffled`](_autosummary/flickpick.science.html.md#flickpick.science.shuffled)(items, random)                           | Fisher-Yates shuffle into a new list: `i` from `n - 1` down to 1 swaps `i` with `j = floor(random() * (i + 1))` (as the TypeScript `shuffled`). |

### flickpick.science.ITEM_METRICS *= ('recall', 'ndcg', 'precision')*

metrics that are a mean of per-held-out-item contributions (bootstrapped per item);
`hit_rate` is a per-fold “any hit” and is bootstrapped over folds, if at all

### flickpick.science.MIN_FOLDS *= 2*

a k-fold split needs a training fold besides the held-out one (core contract, Science)

### flickpick.science.MIN_K *= 1*

the ranking metrics are at a cutoff of at least one item

### flickpick.science.agreement(ratings, catalog, `*`, min_points=3)

Pearson, Spearman (average ranks) and the OLS line of the user’s score on
`mean_rating`, over the rated catalogue items that have one.

Never refuses: with fewer than `min_points` paired items every statistic but `n`
is `nan`, and so is any that is undefined for lack of spread. The TypeScript
`agreement` follows the same rule (#7), so both CLIs report the same numbers.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.science.bootstrap_ci(values, `*`, n_boot=1000, level=0.95, seed=0)

Percentile bootstrap interval of the mean of `values` (linear-interpolated
quantiles; same draws as the TypeScript `bootstrapMeanCi`).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`float`](https://docs.python.org/3/builtins/functions.html#float)]

### flickpick.science.check_folds(folds)

`folds` as an `int`, refused below [`MIN_FOLDS`](_autosummary/flickpick.science.html.md#flickpick.science.MIN_FOLDS) (#7).

* **Return type:**
  [`int`](https://docs.python.org/3/builtins/functions.html#int)

### flickpick.science.cross_validated_fit(ratings, catalog, `*`, folds=5, seed=0)

K-fold RMSE/MAE of a linear fit on `mean_rating` vs the user-mean baseline.

The folds are the shared split of `docs/core-contract.md` (Science): the paired
items sorted by `imdb_id`, shuffled with `mulberry32(seed)`, position `p` in
fold `p mod folds`, so the TypeScript `crossValidatedFit` gives the same numbers
for the same seed (#3). A training fold with no spread in `mean_rating` predicts
the baseline.

It needs at least `folds` paired items, one per held-out fold, as the TypeScript
core does (#4): below that a fold would be empty. Small inputs are not refused
beyond that, because a training fold too small to fit a line predicts the baseline
and the result reports its `n`. `folds` below [`MIN_FOLDS`](_autosummary/flickpick.science.html.md#flickpick.science.MIN_FOLDS) is refused (#7).

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.science.ease_scorer(artifacts, ratings)

The EASE row sum ([`flickpick.score.score_cf()`](_autosummary/flickpick.score.html.md#flickpick.score.score_cf)), the default scorer.

* **Return type:**
  `ndarray`

### flickpick.science.holdout_evaluate(artifacts, ratings, \*, folds=5, k=10, seed=0, scorer=<function ease_scorer>, n_boot=1000, ci_level=0.95, min_folds_for_fold_ci=10)

K-fold holdout of the user’s liked items, scored over the full catalogue.

The algorithm (steps a-f of `docs/core-contract.md`, Science): restrict the
ratings to the catalogue; liked = at or above the like threshold of that restricted
set; sort the liked `imdb_id``s, shuffle them with ``mulberry32(seed)` and deal
them round-robin into folds; per fold, score with `scorer(artifacts, train)` and
rank every item outside the training ratings. `ci95` is a bootstrap over held-out
items for recall, NDCG and precision; `hit_rate`’s is over folds, and `None`
(see `note`) with fewer than `min_folds_for_fold_ci` folds.

Returns `{folds, k, n_liked, n_rated, per_fold, mean, ci95, note}`.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.science.mulberry32(seed)

Seeded PRNG returning floats in `[0, 1)`; bit-identical to the TypeScript one.

```pycon
>>> r = mulberry32(42); [round(r(), 6) for _ in range(3)]
[0.601104, 0.448291, 0.852466]
```

* **Return type:**
  [`Callable`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[], [`float`](https://docs.python.org/3/builtins/functions.html#float)]

### flickpick.science.mulberry32_floats(seed, n, `*`, start=0)

Outputs `start .. start + n - 1` of [`mulberry32()`](_autosummary/flickpick.science.html.md#flickpick.science.mulberry32) (vectorised).

mulberry32 is counter-based: output `i` depends only on
`a_i = seed + (i + 1) * 0x6D2B79F5 (mod 2**32)`, so a block can be computed at once.

```pycon
>>> mulberry32_floats(42, 3).tolist() == [f() for f in [mulberry32(42)] for _ in range(3)]
True
```

* **Return type:**
  `ndarray`

### flickpick.science.popularity_scorer(artifacts, ratings)

`log1p(n_ratings)`: the baseline every personal scorer should beat.

* **Return type:**
  `ndarray`

### flickpick.science.rank_unrated(artifacts, scores, exclude, k)

Top `k` rows by `scores`, skipping `exclude` and non-finite scores.

Ties: more `n_ratings` first, then lower `idx` (the `recommend` tie-break).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`int`](https://docs.python.org/3/builtins/functions.html#int)]

### flickpick.science.ranking_metrics(recommended_idx, held_out_idx, k)

Ranking metrics at `k` of one recommendation list against held-out items.

```pycon
>>> ranking_metrics([5, 1, 7], [1, 9], 3)['recall']
0.5
```

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.science.shuffled(items, random)

Fisher-Yates shuffle into a new list: `i` from `n - 1` down to 1 swaps
`i` with `j = floor(random() * (i + 1))` (as the TypeScript `shuffled`).

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)


# _autosummary/flickpick.score.html.md

# flickpick.score

Score and recommend over an artifact set (`docs/core-contract.md`).

The TypeScript core implements the same functions with the same defaults; a parity
test runs both on the example ratings. Scores per component:

- **cf**: `s_j = sum_{i in L} B[i, j]` over the user’s liked set L (scores at or above
  their median, or the fixed like threshold with fewer than 5 ratings); rated items get
  `-inf`.
- **semantic**: cosine between the mood query’s embedding and each item’s.
- **popularity**: `log1p(n_ratings)`.

`recommend` filters candidates by the structured fields, turns each available
component into percentile ranks over the candidates (`percentile_rank`: average
ranks 0..n-1 of the finite values, ties sharing their mean rank, divided by
`max(n - 1, 1)`; non-finite values get 0), adds them with `query.weights`, sorts
(ties: more ratings first, then lower `idx`), and explains the top `k`. Ranks, not
z-scores, because EASE scores are heavy-tailed: their z-scores reach ~15 against ~3 for
the cosine, which drowned the mood.

### Functions

| [`score_cf`](_autosummary/flickpick.score.html.md#flickpick.score.score_cf)(artifacts, ratings)                    | EASE scores `float32[n_items]`; the user's rated items are `-inf`.           |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [`score_semantic`](_autosummary/flickpick.score.html.md#flickpick.score.score_semantic)(artifacts, query_embedding)      | Cosine similarity `float32[n_items]` of every item to the query embedding.   |
| [`embed_query`](_autosummary/flickpick.score.html.md#flickpick.score.embed_query)(text, embedding)                    | L2-normalised `float32[dim]` embedding of `query_prefix + text`.             |
| [`recommend`](_autosummary/flickpick.score.html.md#flickpick.score.recommend)(artifacts, ratings[, query, ...])     | The top `query.k` unrated items for this user and query, explained.          |
| [`format_recommendations`](_autosummary/flickpick.score.html.md#flickpick.score.format_recommendations)(recs)                    | One line per item: <br/><br/>```<br/>``<br/>```<br/><br/>rank.               |
| [`liked_indices`](_autosummary/flickpick.score.html.md#flickpick.score.liked_indices)(artifacts, ratings)               | `(liked_idx, rated_idx)`: catalogue rows the user liked, and all rated rows. |
| [`candidate_mask`](_autosummary/flickpick.score.html.md#flickpick.score.candidate_mask)(artifacts, query, \*[, exclude]) | Boolean mask of items that pass the query's structured filters.              |
| [`zscore`](_autosummary/flickpick.score.html.md#flickpick.score.zscore)(x)                                       | `(x - mean) / std` (population std); all zeros when `x` is constant.         |
| [`percentile_rank`](_autosummary/flickpick.score.html.md#flickpick.score.percentile_rank)(x)                              | Average ranks of `x` scaled to `[0, 1]`: `rank / max(n - 1, 1)`.             |
| [`fuse`](_autosummary/flickpick.score.html.md#flickpick.score.fuse)(components, candidates, weights)           | Fused score per candidate: `sum(weight * percentile_rank)` over components.  |

### Classes

| [`Weights`](_autosummary/flickpick.score.html.md#flickpick.score.Weights)([cf, semantic, popularity])            | Fusion weights of the percentile-ranked components.                       |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`Query`](_autosummary/flickpick.score.html.md#flickpick.score.Query)([mood, like_ids, include_genres, ...])   | What the user asks for, beyond their ratings (all fields optional).       |
| [`Recommendation`](_autosummary/flickpick.score.html.md#flickpick.score.Recommendation)(item_id, idx, title, year, ...) | One recommended item, its fused score, its raw component scores, and why. |
| [`Rating`](_autosummary/flickpick.score.html.md#flickpick.score.Rating)(item_id, score[, rated_at, title, ...]) | One user rating on the canonical 0-100 scale.                             |

### *class* flickpick.score.Query(mood=None, like_ids=(), include_genres=(), exclude_genres=(), year_min=None, year_max=None, min_ratings=None, exclude_ids=(), k=10, weights=Weights())

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

What the user asks for, beyond their ratings (all fields optional).

### *class* flickpick.score.Rating(item_id, score, rated_at=None, title=None, alt_ids=())

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One user rating on the canonical 0-100 scale.

#### alt_ids *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]* *= ()*

the source’s other ids for the same film (`ml:<id>`, `tmdb:<id>`), tried after
`item_id` when it misses the catalogue (#15)

### *class* flickpick.score.Recommendation(item_id, idx, title, year, score, cf_score, semantic_score, popularity_score, reasons, because_of)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One recommended item, its fused score, its raw component scores, and why.

#### to_dict()

A JSON-able dict.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### *class* flickpick.score.Weights(cf=1.0, semantic=1.0, popularity=0.1)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Fusion weights of the percentile-ranked components.

### flickpick.score.candidate_mask(artifacts, query, `*`, exclude=())

Boolean mask of items that pass the query’s structured filters.

Genres match case-insensitively: `include_genres` keeps items with any of them,
`exclude_genres` drops items with any of them. A year bound drops items with no
year.

* **Return type:**
  `ndarray`

### flickpick.score.embed_query(text, embedding)

L2-normalised `float32[dim]` embedding of `query_prefix + text`.

`embedding` is `manifest["embedding"]`; this is the only place a model runs at
query time.

* **Return type:**
  `ndarray`

### flickpick.score.format_recommendations(recs)

One line per item: `rank. title (year)  score=...  because: ...`.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`str`](https://docs.python.org/3/builtins/stdtypes.html#str)]

### flickpick.score.fuse(components, candidates, weights)

Fused score per candidate: `sum(weight * percentile_rank)` over components.

`components` maps a `Weights` field to a full-catalogue score array, or `None`
when absent (it contributes 0). Components are added in `Weights` field order,
skipping zero weights, exactly as the TypeScript `fuse` does, so that the float
sums (and therefore exact ties, broken by `n_ratings`) agree across the two.

* **Return type:**
  `ndarray`

### flickpick.score.liked_indices(artifacts, ratings)

`(liked_idx, rated_idx)`: catalogue rows the user liked, and all rated rows.

The threshold is computed over all of the user’s ratings, found in the catalogue
or not.

* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`int`](https://docs.python.org/3/builtins/functions.html#int)], [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`int`](https://docs.python.org/3/builtins/functions.html#int)]]

### flickpick.score.percentile_rank(x)

Average ranks of `x` scaled to `[0, 1]`: `rank / max(n - 1, 1)`.

Ranks run 0..n-1 over the finite values (ascending); tied values share their mean
rank; non-finite values (e.g. `-inf` for rated items) are dropped before ranking
and get 0.

* **Return type:**
  `ndarray`

### flickpick.score.recommend(artifacts, ratings, query=None, \*, embed_query=<function embed_query>, n_because=3)

The top `query.k` unrated items for this user and query, explained.

Refuses `k` below 1 and a negative `min_ratings` with the TypeScript messages.

* **Return type:**
  [`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`Recommendation`](_autosummary/flickpick.score.html.md#flickpick.score.Recommendation)]

### flickpick.score.score_cf(artifacts, ratings)

EASE scores `float32[n_items]`; the user’s rated items are `-inf`.

* **Return type:**
  `ndarray`

### flickpick.score.score_semantic(artifacts, query_embedding)

Cosine similarity `float32[n_items]` of every item to the query embedding.

* **Return type:**
  `ndarray`

### flickpick.score.zscore(x)

`(x - mean) / std` (population std); all zeros when `x` is constant.

* **Return type:**
  `ndarray`


# _autosummary/flickpick.tools.html.md

# flickpick.tools

The command surface: plain functions returning JSON-able values (SSOT for the CLI).

`python -m flickpick <command> --help` lists each command’s options; the same list,
`CLI_FUNCS`, is what any later surface (MCP, HTTP) should project.

```pycon
>>> [f.__name__ for f in CLI_FUNCS]
['build', 'recommend', 'evaluate']
```

### Module Attributes

| [`CLI_CONFIG`](_autosummary/flickpick.tools.html.md#flickpick.tools.CLI_CONFIG)   | per-parameter argparse settings (help texts; repeatable genre options; --embeddings/--no-embeddings)   |
|---------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|

### Functions

| [`build`](_autosummary/flickpick.tools.html.md#flickpick.tools.build)([out, sample, topk, n_items, embeddings])   | Build an artifact set from MovieLens (ml-32m, or ml-latest-small with --sample).                      |
|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [`cli_egress`](_autosummary/flickpick.tools.html.md#flickpick.tools.cli_egress)(result, \*[, out, err])                | Print a list one item per line, a string as is, anything else as JSON (with `NaN` written as `null`). |
| [`default_artifacts_dir`](_autosummary/flickpick.tools.html.md#flickpick.tools.default_artifacts_dir)(\*[, sample])               | Where `build` writes by default: `<data home>/artifacts/<dataset>`.                                   |
| [`evaluate`](_autosummary/flickpick.tools.html.md#flickpick.tools.evaluate)([artifacts, ratings, folds, k, seed])    | Personal benchmark: k-fold holdout metrics, agreement and a cross-validated fit.                      |
| [`recommend`](_autosummary/flickpick.tools.html.md#flickpick.tools.recommend)([artifacts, ratings, mood, ...])        | Recommend `k` unrated films for the ratings in a CSV (any supported export).                          |

### Exceptions

| [`UsageError`](_autosummary/flickpick.tools.html.md#flickpick.tools.UsageError)   | A command line that cannot run (a missing option): exit 2, as the Node CLI.   |
|---------------------------------------------------------------|-------------------------------------------------------------------------------|

### flickpick.tools.CLI_CONFIG *= {'build': {'embeddings': {'action': <class 'argparse.BooleanOptionalAction'>, 'help': 'embed semantic_text (needs flickpick[embed])'}, 'n_items': {'help': 'number of most-rated films in the artifact set'}, 'out': {'help': 'output directory (default: <data home>/artifacts/<dataset>)'}, 'sample': {'help': 'build from ml-latest-small instead of ml-32m'}, 'topk': {'help': 'neighbours kept per item in the EASE matrix'}}, 'evaluate': {'artifacts': {'help': 'artifact set directory (default: the latest one built in the data home)'}, 'folds': {'help': 'number of holdout folds'}, 'k': {'help': 'cutoff for the ranking metrics'}, 'ratings': {'help': 'ratings CSV: Letterboxd, IMDb, MovieLens or flickpick export'}, 'seed': {'help': 'seed of the fold shuffle and the bootstrap (mulberry32)'}}, 'recommend': {'artifacts': {'help': 'artifact set directory (default: the latest one built in the data home)'}, 'exclude_genres': {'action': 'append', 'help': 'drop films with any of these genres (repeatable)', 'metavar': 'GENRE'}, 'include_genres': {'action': 'append', 'help': 'keep films with any of these genres (repeatable)', 'metavar': 'GENRE'}, 'json': {'help': 'print full records as JSON'}, 'k': {'help': 'number of recommendations'}, 'mood': {'help': 'free-text mood, matched against the embeddings'}, 'ratings': {'help': 'ratings CSV: Letterboxd, IMDb, MovieLens or flickpick export'}, 'year_max': {'help': 'latest release year'}, 'year_min': {'help': 'earliest release year'}}}*

per-parameter argparse settings (help texts; repeatable genre options;
–embeddings/–no-embeddings)

### *exception* flickpick.tools.UsageError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

A command line that cannot run (a missing option): exit 2, as the Node CLI.

### flickpick.tools.build(out=None, `*`, sample=False, topk=100, n_items=10000, embeddings=True)

Build an artifact set from MovieLens (ml-32m, or ml-latest-small with –sample).

Writes to `out` (default: the data home). Returns a summary of what was built.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.tools.cli_egress(result, `*`, out=None, err=None)

Print a list one item per line, a string as is, anything else as JSON (with
`NaN` written as `null`).

* **Return type:**
  [`int`](https://docs.python.org/3/builtins/functions.html#int)

### flickpick.tools.default_artifacts_dir(`*`, sample=False)

Where `build` writes by default: `<data home>/artifacts/<dataset>`.

* **Return type:**
  [`Path`](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

### flickpick.tools.evaluate(artifacts=None, ratings=None, `*`, folds=5, k=10, seed=0)

Personal benchmark: k-fold holdout metrics, agreement and a cross-validated fit.

* **Return type:**
  [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)

### flickpick.tools.recommend(artifacts=None, ratings=None, `*`, mood=None, include_genres=None, exclude_genres=None, year_min=None, year_max=None, k=10, json=False)

Recommend `k` unrated films for the ratings in a CSV (any supported export).

Returns one line per film (`rank. title (year)  score=...  because: ...`), or,
with `json`, a dict holding the full `Recommendation` records.


# ai-agents.html.md

# For AI agents

`flickpick` ships artifacts for coding agents alongside its code. This page lists
them, says where each lives in the repository, and points at the
machine-readable copies of this documentation.

## Instruction files

Files agents read before working in this repository.

- [`.claude/CLAUDE.md`](https://github.com/thorwhalen/flickpick/tree/HEAD/.claude/CLAUDE.md): read by Claude Code

## Machine-readable documentation

This site publishes the same documentation in forms that fit an agent’s context window:

- [`llms.txt`](https://thorwhalen.github.io/flickpick/llms.txt): an index of every page with a one-line description ([llms.txt](https://llmstxt.org) format)
- [`flickpick.md`](https://thorwhalen.github.io/flickpick/flickpick.md): the whole documentation as one Markdown file
- `<page>.html.md`: a rendered Markdown twin of every page, advertised from each page’s `<head>` with `<link rel="alternate" type="text/markdown">`
- [`objects.inv`](https://thorwhalen.github.io/flickpick/objects.inv): the Sphinx inventory: a symbol-to-URL index (`sphobjinv convert plain objects.inv -`)


# about-this-build.html.md

# About this build

This documentation was built on **2026-12-24 02:15 UTC** from commit a99e3f2 on branch main, for **flickpick 0.0.16** (from pyproject.toml).

#### WARNING
The documentation and the package may be misaligned:

- The documented version (0.0.16) is behind the latest release on PyPI (0.0.17): `pip install flickpick` gives newer code than these docs describe.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | a99e3f23e5b836b6884b02af04f32c37fb668013 |
| Branch              | main                                     |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/thorwhalen/flickpick  |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | thorwhalen/flickpick                                                          |
| Run          | 51489514847                                                                   |
| Ref          | refs/heads/main                                                               |
| Event commit | a99e3f23e5b836b6884b02af04f32c37fb668013 (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                                         |
|---------------|-----------------------------------------|
| theme         | auto (Sphinx theme pydata_sphinx_theme) |
| accent        | #4c6200                                 |
| api_generator | autosummary                             |
| ignore        | tests/, scrap/, examples/               |
| agent_outputs | true                                    |
| aggregates    | md                                      |
| ai_artifacts  | true                                    |

## Package on PyPI

Latest release: 0.0.17, newer than the documented version (0.0.16).

## Reproduce

```bash
git clone https://github.com/thorwhalen/flickpick && cd flickpick
git checkout a99e3f23e5b836b6884b02af04f32c37fb668013
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).


