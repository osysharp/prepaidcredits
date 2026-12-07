# Osysharp.PrepaidCredits — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AdjustCredits(pack, …)` → `pack.Adjust(…)`
  - `CountIn(view, …)` → `view.Counted(…)`
  - `CreditLiabilities()` → `CreditLedger.Liabilities()`
  - `CreditPacksOf(…)` → `CreditLedger.PacksOf(…)`
  - `CreditSpendsOf(…)` → `CreditLedger.SpendsOf(…)`
  - `CreditStatementOf(…)` → `CreditLedger.StatementOf(…)`
  - `CreditUnits()` → `CreditLedger.Units()`
  - `CreditsExpiringWithin(…)` → `CreditLedger.ExpiringWithin(…)`
  - `CreditsLeft(…)` → `CreditLedger.Left(…)`
  - `CreditsViewOf(…)` → `CreditsView.ForHolder(…)`
  - `EraseCreditsOf(…)` → `CreditLedger.Erase(…)`
  - `ExpireCreditPack(pack)` → `pack.Lapse()`
  - `ExpireCredits(pack, …)` → `pack.Expire(…)`
  - `ExtendCredits(pack, …)` → `pack.Extend(…)`
  - `FindCreditHolders(…)` → `CreditsView.FindHolders(…)`
  - `GrantCredits(…)` → `CreditLedger.Grant(…)`
  - `MyCreditsView()` → `CreditsView.Mine()`
  - `RefundSpend(spend, …)` → `spend.Refund(…)`
  - `SpendCredit(…)` → `CreditLedger.SpendOne(…)`
  - `SpendCredits(…)` → `CreditLedger.Spend(…)`
  - `TransferCredits(pack, …)` → `pack.Transfer(…)`
  - `VoidCredits(pack, …)` → `pack.Void(…)`
- No longer public, so a project cannot call them: `CreditCount(…)`, `CreditHolderName(…)`, `CreditsRunBySystem()`, `UntilCreditExpiry(…)`, `UntilCreditNotice(…)`, `UsableCreditPacks(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.PrepaidCredits@1;`, then the calls above.
