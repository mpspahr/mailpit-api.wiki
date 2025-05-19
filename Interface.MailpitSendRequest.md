[mailpit-api](../wiki/Home) / MailpitSendRequest

# Interface: MailpitSendRequest

Defined in: [index.ts:242](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L242)

Request parameters for the [sendMessage()](../wiki/Class.MailpitClient#sendmessage) API.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="attachments"></a> `Attachments?` | [`MailpitAttachmentRequest`](../wiki/Interface.MailpitAttachmentRequest)[] | Attachments | [index.ts:244](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L244) |
| <a id="bcc"></a> `Bcc?` | `string`[] | Bcc recipients email addresses only | [index.ts:246](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L246) |
| <a id="cc"></a> `Cc?` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | CC recipients | [index.ts:248](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L248) |
| <a id="from"></a> `From` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest) | Sender address | [index.ts:250](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L250) |
| <a id="headers"></a> `Headers?` | `object` | Optional message headers | [index.ts:254](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L254) |
| <a id="html"></a> `HTML?` | `string` | Message body (HTML) | [index.ts:252](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L252) |
| <a id="replyto"></a> `ReplyTo?` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | Optional Reply-To recipients | [index.ts:259](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L259) |
| <a id="subject"></a> `Subject?` | `string` | Email message subject | [index.ts:261](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L261) |
| <a id="tags"></a> `Tags?` | `string`[] | Mailpit tags | [index.ts:263](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L263) |
| <a id="text"></a> `Text?` | `string` | Message body (text) | [index.ts:265](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L265) |
| <a id="to"></a> `To` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | To recipients | [index.ts:267](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L267) |
