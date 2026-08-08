# Product Specification

## Product Goal

Build a multi-user personal expense application that makes monthly obligations and actual payments easy to record and understand.

The first version focuses on regular monthly expenses, paid one-time expenses, payment sources, currencies, and a useful monthly dashboard. Deferred ideas are listed in [BACKLOG.md](BACKLOG.md).

## Core Expense Approach

The application prioritizes actual payment tracking while still showing regular obligations before they are paid.

- A regular expense belongs to its due month and can be pending or paid.
- Paying a regular expense records the actual payment date without moving it out of its due month.
- An irregular expense is recorded only after payment and belongs to its payment month.
- The dashboard shows the selected month's total expenses whether its regular expenses are paid or pending.

## Users and Authentication

- v1 supports multiple users with email-and-password authentication.
- Every user can access only their own data.
- Categories, payment sources, templates, and expenses are owned by a user.
- All users have the same capabilities in v1; there are no roles or permission tiers.

## Categories

- Users create and manage their own categories.
- A category can be renamed and deactivated.
- Expenses and regular-expense templates reference a category.

## Payment Sources

- Users create and manage the sources used to pay expenses.
- v1 payment-source types are bank account, digital wallet, and cash. Credit cards are deferred.
- A payment source has a user-defined name, type, currency, and active or inactive state.
- v1 does not track payment-source balances.
- A regular-expense template can define a default payment source.
- A generated regular expense inherits the default source but it can be changed when payment is confirmed.
- An irregular expense requires a payment source.

## Regular Expense Templates

- A regular expense repeats monthly and is represented by a template.
- A template stores a name, default amount, currency, category, default payment source, due day, and whether payment is expected by automatic debit.
- A template is active or inactive.
- v1 uses an active/inactive control instead of an automatic end date.
- Editing a template affects only future generations.
- Deactivating or editing a template never changes historical expenses.

## Monthly Generation

- The user manually generates regular expenses for a selected month.
- Only active templates generate expenses.
- A generated expense begins as pending.
- Generating the same month more than once must not create duplicates.
- Generated expenses copy their template values as a historical snapshot.
- The snapshot includes whether payment is expected by automatic debit.
- A generated expense can be edited independently without modifying its template.

## Regular Expense Lifecycle

- A regular expense belongs to the month containing its due date.
- Marking it paid records the actual payment date.
- A payment made after the due date remains in the due month and shows that it was paid late and on which date.
- Automatic-debit expenses remain pending until the user confirms that payment occurred.
- The actual payment source can be selected or corrected when confirming payment.

## Irregular Expenses

- An irregular expense is a paid, one-time expense such as buying an appliance, repairing a room, or purchasing an instrument.
- It is entered only after it has been paid; v1 does not support pending irregular expenses.
- It requires a name or description, amount, original currency, payment date, category, and payment source.
- It belongs to the month of its payment date.

## Currency and Exchange

- v1 supports ARS and USD.
- Amounts remain stored in their original currency.
- Dashboard totals are displayed separately by currency.
- When the expense and payment-source currencies match, no exchange rate is required.
- A USD expense paid from a USD account therefore requires no conversion.
- When the currencies differ, the user manually enters the actual exchange rate used.
- The applied rate and converted amount are stored as a historical snapshot.

## Monthly Dashboard

- The user selects a month to review.
- The dashboard shows total, paid, and pending expenses separately.
- Every total is separated by currency.
- Regular expenses are included according to their due month.
- Irregular expenses are included according to their payment month.
- Category totals are separated by currency.
- The main total is labelled `Total del mes`, not `Flujo real`.
