[mailpit-api](../wiki/Home) / MailpitInfoResponse

# Interface: MailpitInfoResponse

Defined in: [index.ts:78](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L78)

Response for the [getInfo()](../wiki/Class.MailpitClient#getinfo) API containing information about the Mailpit instance.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="database"></a> `Database` | `string` | Database path | [index.ts:80](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L80) |
| <a id="databasesize"></a> `DatabaseSize` | `number` | Datacase size in bytes | [index.ts:82](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L82) |
| <a id="latestversion"></a> `LatestVersion` | `string` | Latest Mailpit version | [index.ts:84](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L84) |
| <a id="messages"></a> `Messages` | `number` | Total number of messages in the database | [index.ts:86](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L86) |
| <a id="runtimestats"></a> `RuntimeStats` | `object` | Runtime statistics | [index.ts:88](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L88) |
| `RuntimeStats.Memory` | `number` | Current memory usage in bytes | [index.ts:90](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L90) |
| `RuntimeStats.MessagesDeleted` | `number` | Database runtime messages deleted | [index.ts:92](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L92) |
| `RuntimeStats.SMTPAccepted` | `number` | Accepted runtime SMTP messages | [index.ts:94](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L94) |
| `RuntimeStats.SMTPAcceptedSize` | `number` | Total runtime accepted messages size in bytes | [index.ts:96](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L96) |
| `RuntimeStats.SMTPIgnored` | `number` | Ignored runtime SMTP messages (when using --ignore-duplicate-ids) | [index.ts:98](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L98) |
| `RuntimeStats.SMTPRejected` | `number` | Rejected runtime SMTP messages | [index.ts:100](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L100) |
| `RuntimeStats.Uptime` | `number` | Mailpit server uptime in seconds | [index.ts:102](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L102) |
| <a id="tags"></a> `Tags` | `object` | Tag information | [index.ts:105](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L105) |
| <a id="unread"></a> `Unread` | `number` | Total number of messages in the database | [index.ts:110](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L110) |
| <a id="version"></a> `Version` | `string` | Current Mailpit version | [index.ts:112](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L112) |
