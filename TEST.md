# How this entry was checked

## Compile

```bash
python3 -m py_compile main.py
```

Finishes silently, with no errors.

## Run twice, compare bytes

```bash
rm -rf /tmp/out-phone-1 /tmp/out-phone-2
PYTHONDONTWRITEBYTECODE=1 MAKEFUN_OUTPUT_DIR=/tmp/out-phone-1 python3 main.py
PYTHONDONTWRITEBYTECODE=1 MAKEFUN_OUTPUT_DIR=/tmp/out-phone-2 python3 main.py
cmp /tmp/out-phone-1/entry.txt /tmp/out-phone-2/entry.txt
```

Both runs printed `wrote /tmp/out-phone-N/entry.txt (116 characters)`.
`cmp` stays quiet: the two outputs are byte-identical. `main.py`
writes a fixed string only — no clock, no random numbers, no
downloads — so the same source always yields the same text. After
writing, `main.py` reads the file back, compares it with the entry
byte for byte, re-checks the gate (one line, 1–200 characters, not
only white space) on the stored text, and verifies the phone is
still speaking in the first person, failing loudly if anything
differs.

## Gate

```bash
python3 -c "t=open('/tmp/out-phone-1/entry.txt',encoding='utf-8').read(); print(len(t), repr(t))"
wc -c /tmp/out-phone-1/entry.txt
```

Output: `116 'I have watched you type "I am 5 minutes away" for 40 minutes, so I stopped believing you before your own mother did.'`, 116 bytes. One line, 116 characters, inside the 1–200 character gate, valid UTF-8, not only white space. The phone speaks in its own voice, one clear joke: it has caught its owner lying about being 5 minutes away.
