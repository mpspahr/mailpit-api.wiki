[mailpit-api](../wiki/Home) / MailpitSendRequest

# Interface: MailpitSendRequest

Defined in: [index.ts:231](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L231)

Request parameters for the [sendMessage()](../wiki/Class.MailpitClient#sendmessage) API.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="attachments"></a> `Attachments?` | [`MailpitAttachmentRequest`](../wiki/Interface.MailpitAttachmentRequest)[] | Attachments | [index.ts:233](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L233) |
| <a id="bcc"></a> `Bcc?` | `string`[] | Bcc recipients email addresses only | [index.ts:235](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L235) |
| <a id="cc"></a> `Cc?` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | CC recipients | [index.ts:237](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L237) |
| <a id="from"></a> `From` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest) | Sender address | [index.ts:239](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L239) |
| <a id="headers"></a> `Headers?` | `object` | Optional message headers | [index.ts:243](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L243) |
| <a id="html"></a> `HTML?` | `string` | Message body (HTML) | [index.ts:241](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L241) |
| <a id="replyto"></a> `ReplyTo?` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | Optional Reply-To recipients | [index.ts:248](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L248) |
| <a id="subject"></a> `Subject?` | `string` | Email message subject | [index.ts:250](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L250) |
| <a id="tags"></a> `Tags?` | `string`[] | Mailpit tags | [index.ts:252](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L252) |
| <a id="text"></a> `Text?` | `string` | Message body (text) | [index.ts:254](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L254) |
| <a id="to"></a> `To` | [`MailpitEmailAddressRequest`](../wiki/Interface.MailpitEmailAddressRequest)[] | To recipients | [index.ts:256](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L256) |
