[mailpit-api](../wiki/Home) / MailpitChaosTriggersResponse

# Interface: MailpitChaosTriggersResponse

Defined in: [index.ts:406](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L406)

Response for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) and [getChaosTriggers()](../wiki/Class.MailpitClient#getchaostriggers) APIs containing the current chaos triggers.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="authentication"></a> `Authentication` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Authentication trigger for Chaos | [index.ts:408](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L408) |
| <a id="recipient"></a> `Recipient` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Recipient trigger for Chaos | [index.ts:410](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L410) |
| <a id="sender"></a> `Sender` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Sender trigger for Chaos | [index.ts:412](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L412) |
