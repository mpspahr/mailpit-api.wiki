[mailpit-api](../wiki/Home) / MailpitChaosTriggersRequest

# Interface: MailpitChaosTriggersRequest

Defined in: [index.ts:407](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L407)

Request parameters for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) API.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="authentication"></a> `Authentication?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Authentication trigger for Chaos | [index.ts:409](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L409) |
| <a id="recipient"></a> `Recipient?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Recipient trigger for Chaos | [index.ts:411](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L411) |
| <a id="sender"></a> `Sender?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Sender trigger for Chaos | [index.ts:413](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L413) |
