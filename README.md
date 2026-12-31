# Erasure Receipt Tracker

Reconcile a deletion request with system acknowledgements. Last status per system wins. Report missing and unresolved confirmations without deleting anything.

Use synthetic or approved local data. Keep real logs, identifiers and credentials out of version control. This is a focused review aid, and its results require human verification.

## Run locally

Use Python 3.11 or newer. All dependencies are in the standard library.

~~~sh
python main.py
python main.py example.json
python test_main.py
~~~

Copy the sample to a file outside this repository to try your own values. Pass its path to the program or use `python main.py -` to read JSON from standard input. The program writes its result to standard output. It makes no network calls.

## Example input

~~~json
{
  "systems": [
    "crm",
    "mail",
    "logs"
  ],
  "receipts": [
    [
      "crm",
      "done"
    ],
    [
      "mail",
      "queued"
    ]
  ]
}
~~~

## Expected output

~~~json
{
  "missing": [
    "logs"
  ],
  "unresolved": {
    "mail": "queued"
  }
}
~~~

## Second case

For this input

~~~json
{
  "systems": [
    "a"
  ],
  "receipts": [
    [
      "a",
      "queued"
    ],
    [
      "a",
      "done"
    ]
  ]
}
~~~

the result is

~~~json
{
  "missing": [],
  "unresolved": {}
}
~~~

## Reuse

Import `analyze` from `main.py` to call the same logic on a decoded JSON value. Match the field names, types and units in the examples. The tests check both cases above. The examples use illustrative data.
