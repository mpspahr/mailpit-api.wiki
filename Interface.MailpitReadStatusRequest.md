[mailpit-api](../wiki/Home) / MailpitReadStatusRequest

# Interface: MailpitReadStatusRequest

Defined in: [index.ts:369](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L369)

Request parameters for the [setReadStatus()](../wiki/Class.MailpitClient#setreadstatus) API.

## Extends

- [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest)

## Properties

| Property | Type | Default value | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="ids"></a> `IDs?` | `string`[] | `undefined` | Array of message database IDs | [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest).[`IDs`](../wiki/Interface.MailpitDatabaseIDsRequest#ids) | [index.ts:73](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L73) |
| <a id="read"></a> `Read?` | `boolean` | `false` | Read status | - | [index.ts:374](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L374) |
| <a id="search"></a> `Search?` | `string` | `undefined` | [Search filter](https://mailpit.axllent.org/docs/usage/search-filters/) | - | [index.ts:376](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L376) |
