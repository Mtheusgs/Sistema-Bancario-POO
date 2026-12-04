# Bank system (OOP)

Bank account model in Python, built for the OOP course (DCC305) at UFRR.

## Classes

All in `BANCO-POO/oo/conta.py`:

| Class | Role |
|---|---|
| `Cliente` | Account holder: first name, last name, CPF |
| `Data` | Account opening date |
| `Historico` | Records every operation and its amount |
| `Conta` | Account with balance and limit: `depositar`, `saca`, `extrato`, `transfere_para` |

## Run

```sh
cd BANCO-POO/oo
python main.py
```

`main.py` creates two sample accounts; uncomment the calls in it to try deposits, withdrawals, statements and transfers.
