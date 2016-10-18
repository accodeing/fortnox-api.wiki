Fortnox API is not perfect. There are a couple of things to take into consideration when using it.

## Good to know
### HouseWorkType
Not all HouseWorkTypes available are possible to use when creating a new `Order` or `Invoice`. For instance, creating an `OrderRow` with `HouseWorkType` set to `COOKING` returns:
> Skattereduktion för en av de valda husarbetestyperna har upphört.

Unfortunately, their documentation does not tell you which types are deprecated... In fact, the deprecated types are simply removed from their documentation, so if you fetch an old `Order`/`Invoice`, you have no clue what HouseWorkType can be set to...

## Types
### Type of attribute DocumentNumber
`Customer` attribute `DocumentNumber` can be both an `Integer` and a `String` according to Fortnox... See [#78](https://github.com/my-codeworks/fortnox-api/issues/78).

### Default values for Date attributes
The default values for date attributes from Fortnox API can be either an empty string or null. Fortnox is working on the issue. See [#79](https://github.com/my-codeworks/fortnox-api/issues/79).

## Strange error messages
### InternalError when creating Order without OrderRows
Creating an `Order` without `OrderRows` returns `InternalError`. Fortnox is working on this issue. See [#84](https://github.com/my-codeworks/fortnox-api/issues/84).

### Kunde inte hitta konto.
If you create an `Order` or `Invoice` with an `OrderRow`/`InvoiceRow` without both `ArticleNumber` and `AccountNumber` Fortnox gives you this splendid message:
> Kunde inte hitta konto.
(I think you can set a default account number for rows.)