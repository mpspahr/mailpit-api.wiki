[mailpit-api](../wiki/Home) / MailpitReadStatusRequest

# Interface: MailpitReadStatusRequest

Defined in: [index.ts:380](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L380)

Request parameters for the [setReadStatus()](../wiki/Class.MailpitClient#setreadstatus) API.

## Extends

- [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest)

## Properties

| Property | Type | Default value | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="ids"></a> `IDs?` | `string`[] | `undefined` | Array of message database IDs | [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest).[`IDs`](../wiki/Interface.MailpitDatabaseIDsRequest#ids) | [index.ts:73](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L73) |
| <a id="read"></a> `Read?` | `boolean` | `false` | Read status | - | [index.ts:385](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L385) |
| <a id="search"></a> `Search?` | `string` | `undefined` | [Search filter](https://mailpit.axllent.org/docs/usage/search-filters/) | - | [index.ts:387](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L387) |
