[mailpit-api](../wiki/Home) / MailpitSearchMessagesRequest

# Interface: MailpitSearchMessagesRequest

Defined in: [index.ts:391](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L391)

Request parameters for the [searchMessages()](../wiki/Class.MailpitClient#searchmessages) API.

## Extends

- [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest)

## Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="limit"></a> `limit?` | `number` | Limit results | - | [index.ts:395](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L395) |
| <a id="query"></a> `query` | `string` | [Search query](https://mailpit.axllent.org/docs/usage/search-filters/) | [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest).[`query`](../wiki/Interface.MailpitSearchRequest#query) | [index.ts:61](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L61) |
| <a id="start"></a> `start?` | `number` | Pagination offset | - | [index.ts:393](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L393) |
| <a id="tz"></a> `tz?` | `string` | [Timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) used only for `before:` & `after:` searches (eg: "Pacific/Auckland"). | [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest).[`tz`](../wiki/Interface.MailpitSearchRequest#tz) | [index.ts:67](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L67) |
