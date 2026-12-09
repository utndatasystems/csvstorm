# CSVStorm

**A benchmark for robust and agentic CSV loading.**

CSVStorm evaluates CSV ingestion systems on syntactic irregularities,
semantic irregularities, and combinations of both. Traditional CSV
benchmarks mainly test whether a parser can infer a dialect or avoid
crashing. CSVStorm asks a stricter question:

> Did the system reconstruct the table that a human reader would infer
> from the file?

The dataset is also available on the Hugging Face Hub:
[csvstorm/csvstorm](https://huggingface.co/datasets/csvstorm/csvstorm).

## Contents

The current release contains **69 cases**: one unpolluted source file and
68 polluted variants derived from it (62 with a single error, 4 with two
interacting errors, and 2 with three interacting errors).

The errors cover these families:

- dialect and lexical syntax (delimiters, quoting, escaping, line endings);
- record shape and alignment (extra or missing values, jagged rows);
- file segmentation and table boundaries (preambles, footnotes, empty rows);
- header and schema layout (moved, multi-line, or missing headers);
- value interpretation (dates, numbers, formulas);
- scale stressors (very large or very wide files).

## Layout

A case is identified by the same file name in every folder:

```text
csv/
  <case>.csv                      # polluted input for the system under test
parameters/
  <case>.csv_parameters.json      # dialect and structure of the input
ground_truth/
  <case>.csv/
    manifest.json                 # accepted interpretations of the case
    primary.csv                   # canonical expected table
    <alternative>.csv             # further accepted tables, if any
```

- **`csv/`** holds the files a parser receives. They deliberately contain
  malformed content, unusual dialects, and mixed line endings.
- **`parameters/`** describes the intended dialect and structure: encoding,
  delimiter, quote and escape characters, row delimiter, number of header,
  preamble and footnote lines, column names, and, for combined cases, the list
  of applied pollutions.
- **`ground_truth/`** is the evaluation target. Each `manifest.json` names the
  canonical interpretation and lists every accepted alternative together with
  the table files it uses. 60 cases have one accepted interpretation; 9 cases
  are ambiguous and have two. Always read the manifest instead of assuming
  that `primary.csv` is the only valid answer.

## Usage

Clone the repository:

```bash
git clone https://github.com/utndatasystems/csvstorm.git
```

**Do not pre-process the inputs.** Pass the files in `csv/` to the system under
test as raw bytes. Reading and rewriting them (for example with
`pandas.read_csv()`) can normalize exactly the delimiter, quoting, encoding,
line endings, or malformed rows that a case is meant to test. The ground-truth
tables are regular CSV files and can be parsed normally.

Resolve the accepted outputs of one case:

```python
import json
from pathlib import Path

root = Path("csvstorm")
case = "file_field_delimiter_0x3B.csv"

polluted_input = root / "csv" / case
parameters = json.loads((root / "parameters" / f"{case}_parameters.json").read_text())
manifest = json.loads((root / "ground_truth" / case / "manifest.json").read_text())

accepted = {
    alt["id"]: [root / "ground_truth" / case / manifest["tables"][t]["path"]
                for t in alt["tables"]]
    for alt in manifest["alternatives"]
}
print("canonical:", manifest["canonical"])
print(accepted)
```

## Evaluation

The main metric is **strict whole-file accuracy**: a case counts as correct only
if the system's output matches one of the accepted interpretations exactly. A
single wrongly reconstructed row fails the file. Pollock's header-, record-,
and cell-level precision, recall, and F1 can be reported as well, to locate and
characterize errors.

The evaluation code, the systems compared in the paper, and the scripts that
generate CSVStorm are in
[utndatasystems/agentic-parsing](https://github.com/utndatasystems/agentic-parsing).

## Citation


If you use CSVStorm, please cite:

```bibtex
@inproceedings{neubauer_agentic_parsing_2027,
  author    = {Neubauer, Luisa and Sternberg, Robin and Kossmann, Jan and
               Stoian, Mihail and Zimmerer, Andreas and Horn, Dominik and
               Pfeil, Pascal and Pandey, Varun and Th{\"u}rauf, Johannes and
               van Renen, Alexander and Kipf, Andreas},
  title     = {Agentic Parsing: Reading {CSV} Files the Way Humans Do},
  booktitle = {Proceedings of the 17th Conference on Innovative
               Data Systems Research (CIDR)},
  year      = {2027},
  address   = {Amsterdam, The Netherlands},
  publisher = {www.cidrdb.org}
}
```

## License

CSVStorm is released under the [MIT License](LICENSE).
