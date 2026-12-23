<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `cr.py` 0.3.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`keywords`](#keywords) | posting terms present in or missing from a resume |
| [`lint`](#lint) | ATS-safety checks on a resume (.md, .txt, .docx) |
| [`render`](#render) | JSON Resume to single-column markdown |
| [`track`](#track) | application tracker |
| [`interview`](#interview) | STAR mock-interview questions for askwright |
| [`score`](#score) | rough STAR rubric for a written answer |
| [`weak`](#weak) | STAR parts and question types with the lowest mean score |

## keywords

Posting terms present in or missing from a resume

<details><summary>Usage and options</summary>

```text
usage: cr.py keywords [-h] [--top TOP] [--min-count MIN_COUNT] [--json] posting resume

positional arguments:
  posting
  resume

options:
  -h, --help            show this help message and exit
  --top TOP
  --min-count MIN_COUNT
  --json
```

</details>

## lint

ATS-safety checks on a resume (.md, .txt, .docx)

<details><summary>Usage and options</summary>

```text
usage: cr.py lint [-h] [--json] resume

positional arguments:
  resume

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## render

JSON Resume to single-column markdown

<details><summary>Usage and options</summary>

```text
usage: cr.py render [-h] [--out OUT] resume

positional arguments:
  resume

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## track

Application tracker

<details><summary>Usage and options</summary>

```text
usage: cr.py track [-h] [--company COMPANY] [--title TITLE] [--link LINK]
                   [--stage {wishlist,applied,screen,interview,offer,accepted,rejected,withdrawn,archived}]
                   [--note NOTE] [--follow-up FOLLOW_UP] [--days DAYS] [--stale STALE] [--all]
                   [--json] [--file FILE]
                   {add,move,list,due,import-leads} [id]

positional arguments:
  {add,move,list,due,import-leads}
  id                    application id (move) or leads file (import-leads)

options:
  -h, --help            show this help message and exit
  --company COMPANY
  --title TITLE
  --link LINK
  --stage {wishlist,applied,screen,interview,offer,accepted,rejected,withdrawn,archived}
  --note NOTE
  --follow-up FOLLOW_UP
  --days DAYS
  --stale STALE
  --all
  --json
  --file FILE           tracker JSON (default CAREERWRIGHT_HOME/applications.json)
```

</details>

## interview

STAR mock-interview questions for askwright

<details><summary>Usage and options</summary>

```text
usage: cr.py interview [-h] [--role ROLE] [--posting POSTING] [--count COUNT] [--tech TECH]
                       [--focus-weak] [--out OUT]

options:
  -h, --help         show this help message and exit
  --role ROLE
  --posting POSTING
  --count COUNT      behavioural questions
  --tech TECH        questions on the posting's named technologies
  --focus-weak       weakest logged question type first
  --out OUT
```

</details>

## score

Rough STAR rubric for a written answer

<details><summary>Usage and options</summary>

```text
usage: cr.py score [-h] [--json] [--log] [--type TYPE] [--app APP] answer

positional arguments:
  answer

options:
  -h, --help   show this help message and exit
  --json
  --log        append the score to CAREERWRIGHT_HOME/practice.jsonl
  --type TYPE  question id from cr.py interview (e.g. conflict, tech-kafka): logged, and failure
               or tradeoff also checks for a look back
  --app APP    application id for the log
```

</details>

## weak

STAR parts and question types with the lowest mean score

<details><summary>Usage and options</summary>

```text
usage: cr.py weak [-h] [--last LAST] [--json]

options:
  -h, --help   show this help message and exit
  --last LAST  only the last N logged answers
  --json
```

</details>
