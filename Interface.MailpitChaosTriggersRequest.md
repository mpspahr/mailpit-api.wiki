[mailpit-api](../wiki/Home) / MailpitChaosTriggersRequest

# Interface: MailpitChaosTriggersRequest

Defined in: [index.ts:396](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L396)

Request parameters for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) API.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="authentication"></a> `Authentication?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Authentication trigger for Chaos | [index.ts:398](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L398) |
| <a id="recipient"></a> `Recipient?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Recipient trigger for Chaos | [index.ts:400](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L400) |
| <a id="sender"></a> `Sender?` | [`MailpitChaosTrigger`](../wiki/Interface.MailpitChaosTrigger) | Optional Sender trigger for Chaos | [index.ts:402](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L402) |
