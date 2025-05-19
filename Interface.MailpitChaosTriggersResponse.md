[mailpit-api](../wiki/Home) / MailpitChaosTriggersResponse

# Interface: MailpitChaosTriggersResponse

Defined in: [index.ts:417](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L417)

Response for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) and [getChaosTriggers()](../wiki/Class.MailpitClient#getchaostriggers) APIs containing the current chaos triggers.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="authentication"></a> `Authentication` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Authentication trigger for Chaos | [index.ts:419](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L419) |
| <a id="recipient"></a> `Recipient` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Recipient trigger for Chaos | [index.ts:421](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L421) |
| <a id="sender"></a> `Sender` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Sender trigger for Chaos | [index.ts:423](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L423) |
