# Learning Studio course catalog

Official catalog repository: https://github.com/learning-studio-app/catalog
(raw HTTPS URL: `https://raw.githubusercontent.com/learning-studio-app/catalog/main/catalog.json`)
Official plugin repository: https://github.com/learning-studio-app/learning-studio
Flagship course repository: https://github.com/learning-studio-app/course-llm-research-engineer

Publish this directory as a standalone repository. Learning Studio reads
[catalog.json](catalog.json) to show course excerpts, lecture counts and concept
maps **before** a learner installs a course. Each course lives in its own Git
repository. The parent catalog holds no lessons, learner state or credentials.

For example, open the robotics preview and select **Robot trajectory**. Follow
its **Jacobian matrix** prerequisite to see how a joint velocity predicts tool
motion. No robot course checkout is required. Once a course is installed, Studio
uses its local graph and the learner’s progress instead of the preview.

## Publish and connect

1.  Create an empty repository on your Git host. Place this README,
    [catalog.json](catalog.json) and
    [schemas/catalog.schema.json](schemas/catalog.schema.json) at their current
    relative paths on the default branch. Commit and publish only these files,
    not a learner repository or the entire plugin.
2.  Copy the raw HTTPS URL for the JSON file, not the repository’s web page or
    clone URL. These are templates; substitute your own owner, repo and ref:

    -   Official Learning Studio catalog: `https://raw.githubusercontent.com/learning-studio-app/catalog/main/catalog.json`
    -   GitHub template: `https://raw.githubusercontent.com/OWNER/REPO/main/catalog.json`
    -   GitLab template: `https://gitlab.com/GROUP/REPO/-/raw/main/catalog.json`
    -   Static HTTPS host: `https://courses.example.org/catalog.json`

    Use a branch for updates or a commit ID for a fixed snapshot. The URL must
    serve UTF-8 JSON directly without login, redirects, credentials, query
    parameters or fragments. Never put a token in the URL.
3.  In **Explore → Course Catalog**, expand **Connect Remote Catalog**, enter
    that address, and connect. Verify that Studio shows the remote source and
    expected courses. Refresh after publishing changes. Clear the URL and
    reconnect to return to the offline snapshot shipped inside the plugin. If
    the host is blocked, offline, or returns invalid data, check the source
    indicator: Studio can still browse its offline snapshot.

Connecting a catalog does not clone, update or activate any course. Review the
course repository separately before choosing to mount it as a submodule.

## Add a course series

1.  Copy a course object in the `courses` array. Choose a unique, stable
    `series_id` for the submodule: 1–64 lowercase letters, digits, `_` or `-`,
    starting with a letter or digit. Match `course_id` to the curriculum
    manifest. Do not reuse another course’s series ID to inherit its progress.
2.  Provide a title, subtitle and two- or three-sentence excerpt describing what
    learners build. Fill in the level, stack, tags, highlights and phases.
    Distinguish authored lectures from roadmap entries. Both the sum of these
    counts and the sum of the phase counts must equal `lecture_count`. Set
    `estimated_hours` to the core in-class hours (`48` for the flagship
    series). Optional designated homework totals (e.g. `20.9` h / 1,255 min)
    belong in the series repository's `course.json` (`homework_hours`), not in
    `catalog.json`, whose schema keeps `estimated_hours` as the sole duration
    field.
3.  Set `status` to `preview` while the series is planned. Use `git_url: null`
    for an unpublished preview. For a published course, set `git_url` to its
    actual HTTPS Git clone URL, for example
    `https://github.com/learning-studio-app/course-llm-research-engineer.git`
    (the flagship series in this catalog). Mark it `available` when
    learners can start it. Because the default Learning Studio plugin ships
    course-free, do **not** use `git_url: "bundled"` in a published catalog
    (that sentinel is accepted only when a plugin was built with the optional
    offline-demo `--include-bundled-course` / `--include-course` flag for
    `llm-research-engineer-2027`).
4.  Copy each concept’s ID, title, tier and prerequisites into
    `concept_graph_preview.nodes` and write a short `summary`. Use unique IDs
    within the series, resolve all prerequisites locally and avoid cycles. For
    every prerequisite `p` of concept `c`, include exactly one edge
    `{"from": "p", "to": "c"}`. For example, `math.jacobian` points to
    `robot.trajectory`, not the other way around. Count nodes, edges and nodes
    per tier in `concept_graph_summary`. Include keys `"1"` through `"5"`, using
    zero for empty tiers.
5.  Update `updated_at` in UTC, validate and publish the change. Keep the file
    within 2 MiB, with 1–100 courses. Each graph can contain 1–500 concepts, up
    to 5,000 edges and at most 32 prerequisites per concept.

## Validate before publishing

Use a Draft 2020-12 validator with the
[catalog schema](schemas/catalog.schema.json). For example, with Python 3.9+ and
`jsonschema` 4.18+ already available, run these schema and consistency checks
from the repository root:

```shell
python3 - <<'PY'
import json
from collections import Counter
from graphlib import TopologicalSorter
from pathlib import Path
from jsonschema import Draft202012Validator

raw = Path('catalog.json').read_bytes()
assert len(raw) <= 2 * 1024 * 1024
catalog = json.loads(raw.decode('utf-8'))
schema = json.loads(Path('schemas/catalog.schema.json').read_bytes())
Draft202012Validator.check_schema(schema)
checker = Draft202012Validator.FORMAT_CHECKER
Draft202012Validator(schema, format_checker=checker).validate(catalog)

courses = catalog['courses']
assert len({c['series_id'] for c in courses}) == len(courses)
for c in courses:
    total = c['lecture_count']
    assert total == c['authored_lectures'] + c['roadmap_lectures']
    assert total == sum(p['lecture_count'] for p in c['phases_preview'])
    graph = c['concept_graph_preview']
    nodes = graph['nodes']
    deps = {n['concept_id']: n['prerequisites'] for n in nodes}
    assert len(deps) == len(nodes)
    assert set(TopologicalSorter(deps).static_order()) == set(deps)
    edges = {(p, k) for k in deps for p in deps[k]}
    assert edges == {(e['from'], e['to']) for e in graph['edges']}
    assert len(edges) == len(graph['edges'])
    counts = Counter(str(n['tier']) for n in nodes)
    summary = c['concept_graph_summary']
    assert summary['concept_count'] == len(nodes)
    assert summary['edge_count'] == len(edges)
    assert all(counts[t] == n for t, n in summary['tier_counts'].items())
    print(c['series_id'], 'OK')
PY
```

Each course should print `OK`. Refresh Studio and open the new graph before
announcing the catalog. Keep `schema_version` at `1` for compatible changes.
