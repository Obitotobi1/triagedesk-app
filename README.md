# TriageDesk app

**Contract source in this repo:** [`triagedesk.py`](triagedesk.py) is the Intelligent Contract (GenVM v0.4) that this app calls: `create_desk`, `submit_ticket`, `triage`, `close_desk` and the read methods. The validator logic is the `triage` method (equivalence principle `prompt_comparative`, with an evidence-must-appear-in-the-ticket check). `index.html` is the app. Deployed at `0x565b939685b2Eee890a50bE892cda6d5dB0191B8` on GenLayer Studio.



A web app for [TriageDesk](https://github.com/Obitotobi1/triagedesk), an Intelligent Contract on GenLayer (GenVM v0.4). Open a desk for your project, let people send tickets, and have GenLayer validators sort each one into **BUG**, **FEATURE**, **QUESTION** or **SPAM**.

Live app: https://obitotobi1.github.io/triagedesk-app/

Contract (GenLayer Studio): `0x565b939685b2Eee890a50bE892cda6d5dB0191B8`

## What you can do

- **Open a desk** with a name and a short description.
- **Send a ticket** (10-400 characters, 3 per wallet per desk).
- **Sort with validators.** Validators must agree on the category and quote a phrase from the ticket. If they can't back it with a quote, the ticket stays NEW and you can try again.
- **Read the queues:** counts per category and every ticket with its evidence.
- **Close a desk** (owner only).

## Honest results

Every write is checked three ways before the app says it worked: the wallet confirmation, the execution result of the transaction (a transaction can be accepted and still fail inside), and a read-back from the contract. If the change was not stored, the Activity box says so instead of showing a success message.

Since Studio v0.123 every write needs a fee. The app estimates it with the SDK (`estimateTransactionFeesForWrite`) and passes it with the transaction.

## Use it

1. Install MetaMask and get test GEN: open https://studio.genlayer.com and use the drop icon next to your balance.
2. Open the live app and press **Connect wallet**.
3. Open a desk, send a ticket, press **Sort with validators** and wait about a minute.

## Run it yourself

It is a single `index.html`. Open it in a browser or host it on GitHub Pages. It loads `genlayer-js` 2.x from esm.sh. To use another deployment of the contract, paste its address in the box at the top and press "Use this address".

## Tests

The app was tested in a real browser against a stand-in for the SDK that rejects writes without a fee. The cases: empty state, validation, wallet required, create desk, submit ticket, sort to BUG with evidence, ticket that stays NEW, accepted-but-not-stored, contract error, close desk, HTML in names stays text (no script injection), and no horizontal scroll at phone width.
