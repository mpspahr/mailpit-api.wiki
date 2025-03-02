[mailpit-api](../wiki/Home) / MailpitChaosTriggersResponse

# Interface: MailpitChaosTriggersResponse

Defined in: [index.ts:398](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L398)

Response for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) and [getChaosTriggers()](../wiki/Class.MailpitClient#getchaostriggers) APIs containing the current chaos triggers.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="authentication"></a> `Authentication` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Authentication trigger for Chaos | [index.ts:400](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L400) |
| <a id="recipient"></a> `Recipient` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Recipient trigger for Chaos | [index.ts:402](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L402) |
| <a id="sender"></a> `Sender` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Sender trigger for Chaos | [index.ts:404](https://github.com/mpspahr/mailpit-api/blob/7ea748c427f2323dbd18bf2530690ea7e7e99148/src/index.ts#L404) |
