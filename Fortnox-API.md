Fortnox API is not perfect. There are a couple of things to take into consideration when using it.

## Types
### Type of attribute DocumentNumber
`Customer` attribute `DocumentNumber` can be both an `Integer` and a `String` according to Fortnox... See [#78](https://github.com/my-codeworks/fortnox-api/issues/78).

### Default values for Date attributes
The default values for date attributes from Fortnox API can be either an empty string or null. Fortnox is working on the issue. See [#79](https://github.com/my-codeworks/fortnox-api/issues/79).

## Strange error messages
### InternalError when creating Order without OrderRows
Creating an `Order` without `OrderRows` returns `InternalError`. Fortnox is working on this issue. See [#84](https://github.com/my-codeworks/fortnox-api/issues/84).

### Kunde inte hitta konto.
If you create an `Order` or `Invoice` with an `OrderRow` without both `ArticleNumber` and `AccountNumber` Fortnox gives you this splendid message:
> Kunde inte hitta konto.