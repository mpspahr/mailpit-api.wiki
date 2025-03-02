[mailpit-api](../wiki/Home) / MailpitSearchMessagesRequest

# Interface: MailpitSearchMessagesRequest

Defined in: [index.ts:372](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L372)

Request parameters for the [searchMessages()](../wiki/Class.MailpitClient#searchmessages) API.

## Extends

- [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest)

## Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="limit"></a> `limit?` | `number` | Limit results | - | [index.ts:376](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L376) |
| <a id="query"></a> `query` | `string` | [Search query](https://mailpit.axllent.org/docs/usage/search-filters/) | [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest).[`query`](../wiki/Interface.MailpitSearchRequest#query) | [index.ts:61](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L61) |
| <a id="start"></a> `start?` | `number` | Pagination offset | - | [index.ts:374](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L374) |
| <a id="tz"></a> `tz?` | `string` | [Timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) used only for `before:` & `after:` searches (eg: "Pacific/Auckland"). | [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest).[`tz`](../wiki/Interface.MailpitSearchRequest#tz) | [index.ts:63](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L63) |
