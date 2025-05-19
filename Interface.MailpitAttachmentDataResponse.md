[mailpit-api](../wiki/Home) / MailpitAttachmentDataResponse

# Interface: MailpitAttachmentDataResponse

Defined in: [index.ts:427](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L427)

Response for the [getMessageAttachment()](../wiki/Class.MailpitClient#getmessageattachment) and [getAttachmentThumbnail()](../wiki/Class.MailpitClient#getattachmentthumbnail) APIs containing attachment data

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="contenttype"></a> `contentType` | `string` | The attachment MIME type | [index.ts:431](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L431) |
| <a id="data"></a> `data` | `ArrayBuffer` | The attachment binary data | [index.ts:429](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L429) |
