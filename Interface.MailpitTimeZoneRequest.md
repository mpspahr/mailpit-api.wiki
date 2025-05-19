[mailpit-api](../wiki/Home) / MailpitTimeZoneRequest

# Interface: MailpitTimeZoneRequest

Defined in: [index.ts:65](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L65)

Common request parameters for APIs with a search query and time zone option

## Extended by

- [`MailpitSearchRequest`](../wiki/Interface.MailpitSearchRequest)

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="tz"></a> `tz?` | `string` | [Timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) used only for `before:` & `after:` searches (eg: "Pacific/Auckland"). | [index.ts:67](https://github.com/mpspahr/mailpit-api/blob/310c59e4af1faf3e8424963d902178721d2f6d86/src/index.ts#L67) |
