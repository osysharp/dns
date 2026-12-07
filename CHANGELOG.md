# Osysharp.Dns — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AddressRecordsAt(…)` → `DnsRecord.AddressRecordsAt(…)`
  - `IsAddressKind(…)` → `DnsRecord.IsAddressKind(…)`
  - `IsAtOrUnder(…)` → `DnsName.IsAtOrUnder(…)`
  - `KindToPointAt(…)` → `DnsRecord.KindToPointAt(…)`
  - `NormalisedDnsName(…)` → `DnsName.Normalised(…)`
  - `TxtValuesAt(…)` → `DnsRecord.TxtValuesAt(…)`
- No longer public, so a project cannot call them: `IsIpv4Address(…)`, `IsIpv6Address(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Dns@1;`, then the calls above.
