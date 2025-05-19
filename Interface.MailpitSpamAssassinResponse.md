[mailpit-api](../wiki/Home) / MailpitSpamAssassinResponse

# Interface: MailpitSpamAssassinResponse

Defined in: [index.ts:361](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L361)

Response from the [spamAssassinCheck()](../wiki/Class.MailpitClient#spamassassincheck) API containing containing SpamAssassin check results.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="errors"></a> `Errors` | `number` | If populated will return an error string | [index.ts:363](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L363) |
| <a id="isspam"></a> `IsSpam` | `boolean` | Whether the message is spam or not | [index.ts:365](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L365) |
| <a id="rules"></a> `Rules` | `object`[] | Spam rules triggered | [index.ts:367](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L367) |
| <a id="score"></a> `Score` | `number` | Total spam score based on triggered rules | [index.ts:376](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L376) |
