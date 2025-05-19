[mailpit-api](../wiki/Home) / MailpitSearchRequest

# Interface: MailpitSearchRequest

Defined in: [index.ts:59](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L59)

Common request parameters for APIs with a search query

## Extends

- [`MailpitTimeZoneRequest`](../wiki/Interface.MailpitTimeZoneRequest)

## Extended by

- [`MailpitSearchMessagesRequest`](../wiki/Interface.MailpitSearchMessagesRequest)

## Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="query"></a> `query` | `string` | [Search query](https://mailpit.axllent.org/docs/usage/search-filters/) | - | [index.ts:61](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L61) |
| <a id="tz"></a> `tz?` | `string` | [Timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) used only for `before:` & `after:` searches (eg: "Pacific/Auckland"). | [`MailpitTimeZoneRequest`](../wiki/Interface.MailpitTimeZoneRequest).[`tz`](../wiki/Interface.MailpitTimeZoneRequest#tz) | [index.ts:67](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L67) |
