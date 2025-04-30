[mailpit-api](../wiki/Home) / MailpitAttachmentDataResponse

# Interface: MailpitAttachmentDataResponse

Defined in: [index.ts:416](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L416)

Response for the [getMessageAttachment()](../wiki/Class.MailpitClient#getmessageattachment) and [getAttachmentThumbnail()](../wiki/Class.MailpitClient#getattachmentthumbnail) APIs containing attachment data

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="contenttype"></a> `contentType` | `string` | The attachment MIME type | [index.ts:420](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L420) |
| <a id="data"></a> `data` | `ArrayBuffer` | The attachment binary data | [index.ts:418](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L418) |
