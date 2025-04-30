# mailpit-api

## Classes

| Class | Description |
| ------ | ------ |
| [MailpitClient](../wiki/Class.MailpitClient) | Client for interacting with the [Mailpit API](https://mailpit.axllent.org/docs/api-v1/). |

## Interfaces

| Interface | Description |
| ------ | ------ |
| [MailpitAttachmentDataResponse](../wiki/Interface.MailpitAttachmentDataResponse) | Response for the [getMessageAttachment()](../wiki/Class.MailpitClient#getmessageattachment) and [getAttachmentThumbnail()](../wiki/Class.MailpitClient#getattachmentthumbnail) APIs containing attachment data |
| [MailpitAttachmentRequest](../wiki/Interface.MailpitAttachmentRequest) | Represents an attachment for a request. |
| [MailpitAttachmentResponse](../wiki/Interface.MailpitAttachmentResponse) | Represents an attachment from a response. |
| [MailpitChaosTrigger](../wiki/Interface.MailpitChaosTrigger) | Represents information about a Chaos trigger |
| [MailpitChaosTriggersRequest](../wiki/Interface.MailpitChaosTriggersRequest) | Request parameters for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) API. |
| [MailpitChaosTriggersResponse](../wiki/Interface.MailpitChaosTriggersResponse) | Response for the [setChaosTriggers()](../wiki/Class.MailpitClient#setchaostriggers) and [getChaosTriggers()](../wiki/Class.MailpitClient#getchaostriggers) APIs containing the current chaos triggers. |
| [MailpitConfigurationResponse](../wiki/Interface.MailpitConfigurationResponse) | Response for the [getConfiguraton()](../wiki/Class.MailpitClient#getconfiguration) API containing configuration for the Mailpit web UI. |
| [MailpitDatabaseIDsRequest](../wiki/Interface.MailpitDatabaseIDsRequest) | Common request parameters for APIs requiring a list of message database IDs |
| [MailpitEmailAddressRequest](../wiki/Interface.MailpitEmailAddressRequest) | Represents a name and email address for a request. |
| [MailpitEmailAddressResponse](../wiki/Interface.MailpitEmailAddressResponse) | Represents a name and email address from a response. |
| [MailpitHTMLCheckResponse](../wiki/Interface.MailpitHTMLCheckResponse) | Response from the [htmlCheck()](../wiki/Class.MailpitClient#htmlcheck) API containing HTML check results. |
| [MailpitInfoResponse](../wiki/Interface.MailpitInfoResponse) | Response for the [getInfo()](../wiki/Class.MailpitClient#getinfo) API containing information about the Mailpit instance. |
| [MailpitLinkCheckResponse](../wiki/Interface.MailpitLinkCheckResponse) | Response from the [linkCheck()](../wiki/Class.MailpitClient#linkcheck) API containing link check results. |
| [MailpitMessageHeadersResponse](../wiki/Interface.MailpitMessageHeadersResponse) | Response for the [getMessageHeaders()](../wiki/Class.MailpitClient#getmessageheaders) API containing message headers |
| [MailpitMessagesSummaryResponse](../wiki/Interface.MailpitMessagesSummaryResponse) | Response for the [listMessages()](../wiki/Class.MailpitClient#listmessages) API containing the summary of multiple messages. |
| [MailpitMessageSummaryResponse](../wiki/Interface.MailpitMessageSummaryResponse) | Response for the [getMessageSummary()](../wiki/Class.MailpitClient#getmessagesummary) API containing the summary of a message |
| [MailpitReadStatusRequest](../wiki/Interface.MailpitReadStatusRequest) | Request parameters for the [setReadStatus()](../wiki/Class.MailpitClient#setreadstatus) API. |
| [MailpitSearchMessagesRequest](../wiki/Interface.MailpitSearchMessagesRequest) | Request parameters for the [searchMessages()](../wiki/Class.MailpitClient#searchmessages) API. |
| [MailpitSearchRequest](../wiki/Interface.MailpitSearchRequest) | Common request parameters for APIs with a search query |
| [MailpitSendMessageConfirmationResponse](../wiki/Interface.MailpitSendMessageConfirmationResponse) | Response for the [sendMessage()](../wiki/Class.MailpitClient#sendmessage) API containing confirmation identifier. |
| [MailpitSendRequest](../wiki/Interface.MailpitSendRequest) | Request parameters for the [sendMessage()](../wiki/Class.MailpitClient#sendmessage) API. |
| [MailpitSetTagsRequest](../wiki/Interface.MailpitSetTagsRequest) | Request parameters for the [setTags()](../wiki/Class.MailpitClient#settags) API. |
| [MailpitSpamAssassinResponse](../wiki/Interface.MailpitSpamAssassinResponse) | Response from the [spamAssassinCheck()](../wiki/Class.MailpitClient#spamassassincheck) API containing containing SpamAssassin check results. |
| [MailpitTimeZoneRequest](../wiki/Interface.MailpitTimeZoneRequest) | Common request parameters for APIs with a search query and time zone option |
