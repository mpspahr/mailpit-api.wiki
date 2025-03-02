[mailpit-api](../wiki/Home) / MailpitAttachmentDataResponse

# Interface: MailpitAttachmentDataResponse

Defined in: [index.ts:408](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L408)

Response for the [getMessageAttachment()](../wiki/Class.MailpitClient#getmessageattachment) and [getAttachmentThumbnail()](../wiki/Class.MailpitClient#getattachmentthumbnail) APIs containing attachment data

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="contenttype"></a> `contentType` | `string` | The attachment MIME type | [index.ts:412](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L412) |
| <a id="data"></a> `data` | `ArrayBuffer` | The attachment binary data | [index.ts:410](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L410) |
