# EntitySyncConfig


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `inbound`                                                        | *Optional[bool]*                                                 | :heavy_minus_sign:                                               | Inbound from external provider to FlexPrice                      |
| `outbound`                                                       | *Optional[bool]*                                                 | :heavy_minus_sign:                                               | Outbound from FlexPrice to external provider                     |
| `outbound_options`                                               | [Optional[models.OutboundOptions]](../models/outboundoptions.md) | :heavy_minus_sign:                                               | N/A                                                              |