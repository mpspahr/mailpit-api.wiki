[mailpit-api](../wiki/Home) / MailpitHTMLCheckResponse

# Interface: MailpitHTMLCheckResponse

Defined in: [index.ts:266](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L266)

Response from the [htmlCheck()](../wiki/Class.MailpitClient#htmlcheck) API containing HTML check results.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="platforms"></a> `Platforms` | `object` | All platforms tested, mainly for the web UI | [index.ts:268](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L268) |
| <a id="total"></a> `Total` | `object` | Total weighted result for all scores | [index.ts:272](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L272) |
| `Total.Nodes` | `number` | Total number of HTML nodes detected in message | [index.ts:274](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L274) |
| `Total.Partial` | `number` | Overall percentage partially supported | [index.ts:276](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L276) |
| `Total.Supported` | `number` | Overall percentage supported | [index.ts:278](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L278) |
| `Total.Tests` | `number` | Total number of tests done | [index.ts:280](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L280) |
| `Total.Unsupported` | `number` | Overall percentage unsupported | [index.ts:282](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L282) |
| <a id="warnings"></a> `Warnings` | `object`[] | List of warnings from tests | [index.ts:285](https://github.com/mpspahr/mailpit-api/blob/e965bd57f29e9524ca272fd35832a3c36d77868a/src/index.ts#L285) |
