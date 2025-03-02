[mailpit-api](../wiki/Home) / MailpitReadStatusRequest

# Interface: MailpitReadStatusRequest

Defined in: [index.ts:363](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L363)

Request parameters for the [setReadStatus()](../wiki/Class.MailpitClient#setreadstatus) API.

## Extends

- [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest)

## Properties

| Property | Type | Default value | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="ids"></a> `IDs?` | `string`[] | `undefined` | Array of message database IDs | [`MailpitDatabaseIDsRequest`](../wiki/Interface.MailpitDatabaseIDsRequest).[`IDs`](../wiki/Interface.MailpitDatabaseIDsRequest#ids) | [index.ts:69](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L69) |
| <a id="read"></a> `Read?` | `boolean` | `false` | Read status | - | [index.ts:368](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L368) |
