[mailpit-api](../wiki/Home) / MailpitHTMLCheckResponse

# Interface: MailpitHTMLCheckResponse

Defined in: [index.ts:277](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L277)

Response from the [htmlCheck()](../wiki/Class.MailpitClient#htmlcheck) API containing HTML check results.

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="platforms"></a> `Platforms` | `object` | All platforms tested, mainly for the web UI | [index.ts:279](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L279) |
| <a id="total"></a> `Total` | `object` | Total weighted result for all scores | [index.ts:283](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L283) |
| `Total.Nodes` | `number` | Total number of HTML nodes detected in message | [index.ts:285](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L285) |
| `Total.Partial` | `number` | Overall percentage partially supported | [index.ts:287](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L287) |
| `Total.Supported` | `number` | Overall percentage supported | [index.ts:289](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L289) |
| `Total.Tests` | `number` | Total number of tests done | [index.ts:291](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L291) |
| `Total.Unsupported` | `number` | Overall percentage unsupported | [index.ts:293](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L293) |
| <a id="warnings"></a> `Warnings` | `object`[] | List of warnings from tests | [index.ts:296](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L296) |
