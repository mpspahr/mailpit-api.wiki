[mailpit-api](../wiki/Home) / MailpitMessageSummaryResponse

# Interface: MailpitMessageSummaryResponse

Defined in: [index.ts:142](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L142)

Response for the [getMessageSummary()](../wiki/Class.MailpitClient#getmessagesummary) API containing the summary of a message

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="attachments"></a> `Attachments` | [`MailpitAttachmentResponse`](../wiki/Interface.MailpitAttachmentResponse)[] | Message Attachmets | [index.ts:144](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L144) |
| <a id="bcc"></a> `Bcc` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse)[] | BCC addresses | [index.ts:146](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L146) |
| <a id="cc"></a> `Cc` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse)[] | CC addresses | [index.ts:148](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L148) |
| <a id="date"></a> `Date` | `string` | Message date if set, else date received. In ISO format: 1970-01-01T00:00:00.000Z | [index.ts:150](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L150) |
| <a id="from"></a> `From` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse) | sender address | [index.ts:152](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L152) |
| <a id="html"></a> `HTML` | `string` | Message body HTML | [index.ts:154](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L154) |
| <a id="id"></a> `ID` | `string` | Database ID | [index.ts:156](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L156) |
| <a id="inline"></a> `Inline` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse)[] | Inline message attachements | [index.ts:158](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L158) |
| <a id="listunsubscribe"></a> `ListUnsubscribe` | `object` | ListUnsubscribe contains a summary of List-Unsubscribe & List-Unsubscribe-Post headers including validation of the link structure | [index.ts:160](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L160) |
| `ListUnsubscribe.Errors` | `string` | Validation errors (if any) | [index.ts:162](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L162) |
| `ListUnsubscribe.Header` | `string` | List-Unsubscrobe header value | [index.ts:164](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L164) |
| `ListUnsubscribe.HeaderPost` | `string` | List-Unsubscribe-Post valie (if set) | [index.ts:166](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L166) |
| `ListUnsubscribe.Links` | `string`[] | Detected links, maximum one email and one HTTP(S) link | [index.ts:168](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L168) |
| <a id="messageid"></a> `MessageID` | `string` | Message ID | [index.ts:171](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L171) |
| <a id="replyto"></a> `ReplyTo` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse)[] | ReplyTo addresses | [index.ts:173](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L173) |
| <a id="returnpath"></a> `ReturnPath` | `string` | Return-Path | [index.ts:175](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L175) |
| <a id="size"></a> `Size` | `number` | Message size in bytes | [index.ts:177](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L177) |
| <a id="subject"></a> `Subject` | `string` | Message subject | [index.ts:179](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L179) |
| <a id="tags"></a> `Tags` | `string`[] | Messages tags | [index.ts:181](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L181) |
| <a id="text"></a> `Text` | `string` | Message body text | [index.ts:183](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L183) |
| <a id="to"></a> `To` | [`MailpitEmailAddressResponse`](../wiki/Interface.MailpitEmailAddressResponse)[] | To addresses | [index.ts:185](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L185) |
