New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. careerwright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/careerwright
/plugin install careerwright
```

Or clone the repository and run the script directly:

```sh
git clone https://github.com/m4bwav/careerwright.git
python careerwright/scripts/cr.py --help
```

## A first check

Save a job posting as `posting.txt` and your resume as `resume.md`, then:

```sh
python careerwright/scripts/cr.py keywords posting.txt resume.md
```

It lists the posting's terms your resume has and lacks, with a coverage score. Or ask the agent: "what does my resume miss for this posting?". Your tracker and practice logs go in `CAREERWRIGHT_HOME` (default `~/.careerwright`).
