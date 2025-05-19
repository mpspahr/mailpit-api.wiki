[mailpit-api](../wiki/Home) / MailpitMessagesSummaryResponse

# Interface: MailpitMessagesSummaryResponse

Defined in: [index.ts:189](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L189)

Response for the [listMessages()](../wiki/Class.MailpitClient#listmessages) API containing the summary of multiple messages.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="messages"></a> `messages` | `object`[] | Messages | [index.ts:191](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L191) |
| <a id="messages_count"></a> `messages_count` | `number` | Total number of messages matching the current query | [index.ts:222](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L222) |
| <a id="messages_unread"></a> `messages_unread` | `number` | Total number of unread messages matching current query | [index.ts:224](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L224) |
| <a id="start"></a> `start` | `number` | Pagination offset | [index.ts:226](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L226) |
| <a id="tags"></a> `tags` | `string`[] | All current tags | [index.ts:228](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L228) |
| <a id="total"></a> `total` | `number` | Total number of messages in mailbox | [index.ts:230](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L230) |
| <a id="unread"></a> `unread` | `number` | Total number of unread messages in mailbox | [index.ts:232](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L232) |
