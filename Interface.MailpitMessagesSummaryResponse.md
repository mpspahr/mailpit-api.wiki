[mailpit-api](../wiki/Home) / MailpitMessagesSummaryResponse

# Interface: MailpitMessagesSummaryResponse

Defined in: [index.ts:178](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L178)

Response for the [listMessages()](../wiki/Class.MailpitClient#listmessages) API containing the summary of multiple messages.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="messages"></a> `messages` | `object`[] | Messages | [index.ts:180](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L180) |
| <a id="messages_count"></a> `messages_count` | `number` | Total number of messages matching the current query | [index.ts:211](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L211) |
| <a id="messages_unread"></a> `messages_unread` | `number` | Total number of unread messages matching current query | [index.ts:213](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L213) |
| <a id="start"></a> `start` | `number` | Pagination offset | [index.ts:215](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L215) |
| <a id="tags"></a> `tags` | `string`[] | All current tags | [index.ts:217](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L217) |
| <a id="total"></a> `total` | `number` | Total number of messages in mailbox | [index.ts:219](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L219) |
| <a id="unread"></a> `unread` | `number` | Total number of unread messages in mailbox | [index.ts:221](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L221) |
