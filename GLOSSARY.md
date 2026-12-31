# money-first

Personal finance app that reads bank accounts and cards automatically and answers how much is still free to spend. Each term carries the Portuguese word shown in the interface.

## Language

### Installation

**Instance** (instância):
One installation of money-first, holding the finances of a single person.
_Avoid_: Tenant, workspace

**Holder** (titular):
The person who owns the instance and every account connected to it.
_Avoid_: User, customer

**Demo** (demo):
A public instance filled only with fictional data.
_Avoid_: Sandbox, test environment

### Bank data

**Provider** (provedor):
A source of bank data, such as Pluggy Passport or an OFX file.
_Avoid_: Bank, integration

**Connection** (conexão):
The authorization to read the holder's data at one financial institution through a provider.
_Avoid_: Item, link

**Bank transaction** (transação bancária):
A movement exactly as the provider reported it. The provider may change it, remove it or report it again under another identity.
_Avoid_: Entry, transaction on its own

**Entry** (lançamento):
A movement as money-first knows it, with a lasting identity that carries the holder's edits.
_Avoid_: Transaction, record

**Reconciliation** (conciliação):
Deciding which entry a bank transaction belongs to.
_Avoid_: Sync, import, matching

**Review queue** (revisar):
Bank transactions whose entry is uncertain and that wait for the holder to decide.
_Avoid_: Inbox, errors

**Ledger** (livro-razão):
The permanent double-entry record of every movement of the holder's money.
_Avoid_: Statement, history

### Cards

**Closed bill** (fatura fechada):
A card bill that no longer accepts purchases and has an amount due.
_Avoid_: Invoice, statement

**Open bill** (fatura aberta):
The purchases that will be charged on a card's next closed bill.
_Avoid_: Current invoice, used limit

**Installment plan** (parcelamento):
One purchase charged across several bills.
_Avoid_: Subscription, recurring bill

**Estimated installment** (parcela estimada):
A future installment money-first expects but the bank has not reported yet.
_Avoid_: Pending transaction

**Committed amount** (comprometido):
The sum of installments that fall on bills after the open one.
_Avoid_: Debt, used limit

### Planning

**Free to spend** (posso gastar):
What remains of the account balances until the next salary after subtracting unpaid closed bills, open bills and expected recurring bills.
_Avoid_: Balance, available, budget left

**Set-aside money** (guardado):
Money the holder chose to keep out of free to spend.
_Avoid_: Savings, investment

**Recurring bill** (conta fixa):
An expense expected to repeat, detected by money-first or registered by the holder.
_Avoid_: Subscription, installment

**Transfer** (transferência):
A movement between the holder's own accounts, including paying a card bill. It is never an expense.
_Avoid_: Payment, expense
