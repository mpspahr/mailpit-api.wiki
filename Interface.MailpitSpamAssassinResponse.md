[mailpit-api](../wiki/Home) / MailpitSpamAssassinResponse

# Interface: MailpitSpamAssassinResponse

Defined in: [index.ts:344](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L344)

Response from the [spamAssassinCheck()](../wiki/Class.MailpitClient#spamassassincheck) API containing containing SpamAssassin check results.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="errors"></a> `Errors` | `number` | If populated will return an error string | [index.ts:346](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L346) |
| <a id="isspam"></a> `IsSpam` | `boolean` | Whether the message is spam or not | [index.ts:348](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L348) |
| <a id="rules"></a> `Rules` | `object`[] | Spam rules triggered | [index.ts:350](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L350) |
| <a id="score"></a> `Score` | `number` | Total spam score based on triggered rules | [index.ts:359](https://github.com/mpspahr/mailpit-api/blob/0628b3821b19c9ef8b5d255311fd992ec2c465a0/src/index.ts#L359) |
