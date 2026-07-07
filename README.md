# InstantGTRA.pm

Custom PacketFence switch module for Aruba Instant APs, used by GT/RA school districts.

## Why this exists
PacketFence's stock `pf::Switch::Aruba::Instant` module strips colons from the MAC address before sending a RADIUS CoA (Change of Authorization) request, specifically for Aruba Instant APs managed through Aruba Central. Aruba requires colon-delimited format in `Calling-Station-Id` to match the session. Without colons, Aruba returns CoA-NAK and the device never gets moved off the registration VLAN without a manual disconnect/reconnect.

This module inherits from `Aruba::Instant` and overrides only `radiusDisconnect` to restore colons in the MAC before the CoA request goes out.

## Why a separate file instead of editing Instant.pm directly

PacketFence package updates overwrite `Instant.pm`. A direct edit gets silently lost on the next update with no error. This module lives under its own name and package (`pf::Switch::Aruba::InstantGTRA`), so it is untouched by PacketFence updates.

## Installation

1. Copy `InstantGTRA.pm` to `/usr/local/pf/lib/pf/Switch/Aruba/`
2. In `switches.conf`, set `type=Aruba::InstantGTRA` for the relevant switch entries
3. Restart the RADIUS service: `sudo systemctl restart packetfence-radiusd-acct`
4. Test a CoA and confirm `radius.log` shows colon-delimited `Calling-Station-Id` and a CoA-ACK

## Maintenance note

If a future PacketFence release changes `Aruba::Instant.pm`, diff it against this file to check whether the `radiusDisconnect` override still matches the parent's method signature.


## Related custom fixes (not code, documentation only)

### NDES abandoned, PacketFence used as SCEP endpoint
Windows Server 2025 NDES with static challenge password mode never worked despite meeting every documented precondition. Event 50 never fired and mscep_admin kept issuing single-use passwords. Workaround: use PacketFence's internal PKI as the SCEP endpoint for Google's Certificate Connector instead of NDES. Note the containerized PacketFence SCEP URL is not the one in the public docs. It requires an undocumented `/api/v1` prefix: `https://<packetfence-fqdn>/scep/<template>/pkiclient.exe` routes through haproxy's pki backend at that path.

### Chromebook EAP-TLS failing before association
Chromebooks failed to connect with no entries in radius.log and no entries in Aruba AP debug traces, meaning the failure was before any RF association. Root cause found via ChromeOS shill logs: the EAP Identity field in the Google Admin network policy was empty. Populating it resolved the issue. Worth checking first on any future EAP-TLS Chromebook failure that never reaches RADIUS.
