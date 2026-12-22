# Upstream synchronization

dgo is an independent hard fork, but upstream discordgo changes are reviewed
deliberately rather than ignored or merged wholesale.

## Review policy

Maintainers perform an upstream review before every release and at least once
per month:

1. Fetch `upstream/master` and list commits not reachable from the dgo release
   branch.
2. Classify every commit as `cherry-pick`, `equivalent`, `superseded`, or
   `rejected`.
3. Record the decision and the dgo commit or test that provides equivalent
   behavior. A rejection must include a compatibility or security rationale.
4. Run root and nested-module tests, race tests, `go vet`, `staticcheck`, and
   `govulncheck` before release.

Security fixes are reviewed immediately. Protocol changes require fixtures or
interoperability tests; documentation-only equivalence is not sufficient.

## 2026-07-29 reconciliation

The five upstream-only commits identified by the audit have equivalent dgo
implementations:

| Upstream commit | Capability | dgo disposition |
| --- | --- | --- |
| `f43dd94` | Select menu and text input `required` fields | Equivalent in `ca2c130`, including current modal validation tests |
| `9f6aa81` | File upload component | Superseded by the broader component implementation in `ca2c130` |
| `547840c` | Guild role member counts | Equivalent REST model and endpoint in `23013e5` |
| `0dcdfb7` | Reaction-remove-emoji event | Equivalent typed event and fixture in `7b520b8` |
| `54ae40d` | AES-256-GCM voice transport | Already supported by `4a0c009`, with transport selection and packet tests retained on this branch |

Future reconciliations should append a dated section instead of rewriting past
decisions. This preserves an auditable compatibility history.

## 2026-12-22 dgo port

discord.go's root package was copied from dgo, so Discord API additions made in
dgo are ported here rather than reimplemented. This port brings over
[dgo#5](https://github.com/darui3018823/dgo/pull/5) (merged 2026-12-20), which
compared dgo with the official
[Discord API documentation](https://github.com/discord/discord-api-docs)
through 2026-12-18, and the CDN work in
[dgo#7](https://github.com/darui3018823/dgo/pull/7):

| Discord change | discord.go addition |
| --- | --- |
| Overflow Menu, Menu Action Item, Collapsible, Color Picker components; Thumbnail `size` (2026-12-17) | `OverflowMenu`, `MenuActionItem`, `Collapsible`, `ColorPicker`, `Thumbnail.Size`, modal validation for Color Picker, and `bot.ModalContext.Color` |
| `actor` on bot join messages (2026-11-30) | `Message.Actor` |
| Audio link previews (2026-11-23) | `EmbedTypeAudio`, `MessageEmbed.Audio` |
| Channel obfuscation (2026-08-12, live 2026-11-16) | `ChannelFlagObfuscated`, `Channel.IsObfuscated`, `ObfuscatedChannelName` |
| Member and role permission endpoints (2026-10-30) | `GuildMemberPermissions`, `GuildRolePermissions`, `ChannelMemberPermissions`, `ChannelRolePermissions` |
| Channel and role position audit log events (2026-10-29) | `AuditLogActionChannelPositionUpdate`, `AuditLogActionRolePositionUpdate` |
| Content scanning flags (2026-10-28) | Attachment, embed and unfurled media item flags, `ContentScanMetadata` |
| Component embeds (2026-10-05) | `EmbedTypeComponents`, `MessageEmbed.Components` |
| Invite target user endpoints (2026-09-18) | `ChannelInviteCreateComplex`, `InviteTargetUserAdd`, `InviteTargetUserRemove`, `InviteTargetUsersBulkAdd`, `InviteTargetUsersBulkDelete` |
| `shard` param for Get Current User Guilds (2026-09-15) | `UserGuildsComplex` with `UserGuildsParams.Shard` |
| `PRUNE_REQUIRES_ADMIN` and other guild features (2026-08-27) | `GuildFeaturePruneRequiresAdmin`, `GuildFeatureEnhancedRoleColors`, `GuildFeatureGuildTags`, `GuildFeatureGuestsEnabled` |
| File type filtering (2026-08-05) | `FileUpload.FileTypes`, `ApplicationCommandOption.FileTypes` |
| Attachment editing and `is_spoiler` (2026-06-24) | `MessageAttachment.Description`, `MessageAttachment.IsSpoiler`, `MessageSend.Attachments` |
| AVIF and WebP CDN formats, animated WebP and AVIF with `animated=true` | `ImageFormat` and `AvatarURLWithFormat`, `BannerURLWithFormat` and `IconURLWithFormat` on `User`, `Member`, `Guild`, `GuildPreview` and `Role` |
| Avatar decoration images in PNG, JPEG, WebP and AVIF | `EndpointAvatarDecoration`, `EndpointCDNAvatarDecorations`, `AvatarDecorationData.URL` |

Not added: Identify `capabilities` (Discord documents no capability values
yet) and Social SDK client releases (not part of the bot API).
