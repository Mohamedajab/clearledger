# Interface design

The interface is organised around payments, accounts and journal entries. Amounts use
tabular numerals so values line up in tables.

- Type: locally served Public Sans, 14px body, 12px supporting text; tabular money.
- Palette: ink `#20313b`, muted `#596b76`, navy `#243f59`, canvas `#f3f5f7`,
  white `#ffffff`, balanced/posted status `#286448`.
- Layout: pale navigation rail, shared balance strip, compact journal check and
  full-width payment rows.
- Mobile navigation collapses; wide tables scroll within their own regions.
- The payment dialog has labelled fields, visible keyboard focus, a focus trap and
  Escape-to-close. Closing it returns focus to the button that opened it.

The [browser demo checks](hosting-demo.md) cover the payment form, keyboard interaction
and mobile overflow. Public Sans is served locally with its OFL licence.
