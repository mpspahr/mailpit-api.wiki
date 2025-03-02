[mailpit-api](../wiki/Home) / MailpitAttachmentDataResponse

# Interface: MailpitAttachmentDataResponse

Defined in: [index.ts:408](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L408)

Response for the [getMessageAttachment()](../wiki/Class.MailpitClient#getmessageattachment) and [getAttachmentThumbnail()](../wiki/Class.MailpitClient#getattachmentthumbnail) APIs containing attachment data

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="data"></a> `data` | `ArrayBuffer` | The attachment binary data | [index.ts:410](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L410) |
| <a id="type"></a> `type` | `string` | The attachment MIME type | [index.ts:412](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L412) |
