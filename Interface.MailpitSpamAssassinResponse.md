[mailpit-api](../wiki/Home) / MailpitSpamAssassinResponse

# Interface: MailpitSpamAssassinResponse

Defined in: [index.ts:350](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L350)

Response from the [spamAssassinCheck()](../wiki/Class.MailpitClient#spamassassincheck) API containing containing SpamAssassin check results.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="errors"></a> `Errors` | `number` | If populated will return an error string | [index.ts:352](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L352) |
| <a id="isspam"></a> `IsSpam` | `boolean` | Whether the message is spam or not | [index.ts:354](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L354) |
| <a id="rules"></a> `Rules` | `object`[] | Spam rules triggered | [index.ts:356](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L356) |
| <a id="score"></a> `Score` | `number` | Total spam score based on triggered rules | [index.ts:365](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L365) |
