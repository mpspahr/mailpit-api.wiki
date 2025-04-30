[mailpit-api](../wiki/Home) / MailpitConfigurationResponse

# Interface: MailpitConfigurationResponse

Defined in: [index.ts:116](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L116)

Response for the [getConfiguraton()](../wiki/Class.MailpitClient#getconfiguration) API containing configuration for the Mailpit web UI.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="chaosenabled"></a> `ChaosEnabled` | `boolean` | Whether Chaos support is enabled at runtime | [index.ts:118](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L118) |
| <a id="duplicatesignored"></a> `DuplicatesIgnored` | `boolean` | Whether messages with duplicate IDs are ignored | [index.ts:120](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L120) |
| <a id="label"></a> `Label` | `string` | Label to identify this Mailpit instance | [index.ts:122](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L122) |
| <a id="messagerelay"></a> `MessageRelay` | `object` | - | [index.ts:123](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L123) |
| `MessageRelay.AllowedRecipients` | `string` | Only allow relaying to these recipients (regex) | [index.ts:125](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L125) |
| `MessageRelay.BlockedRecipients` | `string` | Block relaying to these recipients (regex) | [index.ts:127](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L127) |
| `MessageRelay.Enabled` | `boolean` | Whether message relaying (release) is enabled | [index.ts:129](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L129) |
| `MessageRelay.OverrideFrom` | `string` | Overrides the "From" address for all relayed messages | [index.ts:131](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L131) |
| `MessageRelay.ReturnPath` | `string` | Enforced Return-Path (if set) for relay bounces | [index.ts:133](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L133) |
| `MessageRelay.SMTPServer` | `string` | The configured SMTP server address | [index.ts:135](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L135) |
| <a id="spamassassin"></a> `SpamAssassin` | `boolean` | Whether SpamAssassin is enabled | [index.ts:138](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L138) |
