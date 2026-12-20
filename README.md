# Energy recovery ledger

Where does the car waste recovered energy or run short on deployment?

Rows follow the car through a lap. Capacity and initial charge repeat as scenario constants in megajoules. Each segment harvests before deployment. Excess charge spills, and demand above available charge is unmet. Split segments to reverse that order. This simplified store ignores conversion losses and sporting limits.

## Try it

Use Python 3.10 or later. All calculations run locally with the standard library.

```sh
python ers_ledger.py
python ers_ledger.py example.csv
python -m unittest -v
```

Copy [example.csv](example.csv) to try another scenario. Pass its path as the first argument.
The parser accepts UTF-8 CSV, ignores extra named columns and rejects duplicate headers,
missing measurements and non-finite numbers. Input errors go to stderr with exit code 2.

## Input

| Column | Accepted values |
| --- | --- |
| `segment` | non-empty text |
| `capacity_mj` | positive number |
| `initial_mj` | zero or more |
| `harvest_mj` | zero or more |
| `request_mj` | zero or more |

## Example result

```json
{
  "trace": [
    {
      "segment": "T1",
      "charge_mj": 3.2,
      "spill_mj": 0.5,
      "unmet_mj": 0.0
    },
    {
      "segment": "Straight",
      "charge_mj": 0.0,
      "spill_mj": 0.0,
      "unmet_mj": 0.3
    },
    {
      "segment": "T2",
      "charge_mj": 0.7,
      "spill_mj": 0.0,
      "unmet_mj": 0.0
    }
  ],
  "finish_mj": 0.7
}
```

The example uses synthetic data. This independent F1 engineering exercise makes no claim about an actual team or race.
