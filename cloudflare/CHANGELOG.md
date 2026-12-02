# Osysharp.Dns.Cloudflare — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `CloudflareError` → `CloudflareDns.Error` (a class)
  - `CloudflarePage` → `CloudflareDns.PageInfo` (a class)
  - `CloudflareRecord` → `CloudflareDns.HeldRecord` (a class)
  - `CloudflareRecordList` → `CloudflareDns.RecordList` (a class)
  - `CloudflareRecordWrite` → `CloudflareDns.RecordWrite` (a class)
  - `CloudflareWriteAnswer` → `CloudflareDns.WriteAnswer` (a class)
  - `CloudflareZone` → `CloudflareDns.Zone` (a class)
  - `CloudflareZoneList` → `CloudflareDns.ZoneList` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Dns.Cloudflare@1;`, then the calls above.
