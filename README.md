# InstantCentral.pm

Custom PacketFence switch module for Aruba Instant APs managed through Aruba Central.

## Overview

`InstantCentral.pm` provides custom RADIUS Change of Authorization and Disconnect handling for Aruba Instant APs.

The module package is:

```text
pf::Switch::Aruba::InstantCentral
```

The PacketFence switch type is:

```text
Aruba::InstantCentral
```

The module inherits from:

```text
pf::Switch::Aruba
```

It overrides `radiusDisconnect()` so PacketFence can send Aruba dynamic authorization requests containing information from the client’s active RADIUS accounting session.

It also retains support for Aruba external captive portal requests that may arrive without a preceding RADIUS MAC Authentication request.

## Why This Module Exists

PacketFence’s standard Aruba Instant handling did not provide enough session information for the Aruba Instant cluster to identify an active wireless client during a RADIUS CoA or Disconnect request.

Aruba rejected the requests with:

```text
Session-Context-Not-Found
```

The working request requires values that match the active RADIUS accounting session:

```text
Calling-Station-Id
User-Name
Acct-Session-Id
NAS-IP-Address
```

This module retrieves the active accounting session using:

```perl
node_accounting_dynauth_attr()
```

It then adds the accounting username and `Acct-Session-Id` to the outgoing CoA or Disconnect request.

For role or VLAN changes, it also sends:

```text
Tunnel-Type
Tunnel-Medium-Type
Tunnel-Private-Group-Id
```

Testing showed that including the active accounting username and session ID stopped Aruba from returning `Session-Context-Not-Found`.

## Calling-Station-Id Format

The module preserves the client MAC address in colon-delimited format for `Calling-Station-Id`:

```text
aa:bb:cc:dd:ee:ff
```

It also creates a non-delimited MAC address as the fallback `User-Name`:

```text
aabbccddeeff
```

When an active accounting session exists, the accounting username replaces the fallback username.

Example sanitized request:

```text
Calling-Station-Id = aa:bb:cc:dd:ee:ff
User-Name = example-device
Acct-Session-Id = EXAMPLE-ACCOUNTING-SESSION-ID
NAS-IP-Address = 192.0.2.10
```

`192.0.2.10` is a documentation-only address and is not a production controller address.

## Why Use a Separate Module

PacketFence package updates may overwrite files included with PacketFence.

Editing the stock Aruba Instant module directly could cause custom changes to be silently removed during an update.

This module uses its own package and filename:

```text
/usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

```text
pf::Switch::Aruba::InstantCentral
```

PacketFence updates should not directly overwrite this file. However, updates may change parent methods or internal APIs, so the module should be reviewed and tested after every PacketFence upgrade.

## Requirements

The following must be configured:

- PacketFence RADIUS accounting is enabled
- Aruba sends Accounting Start packets
- Aruba sends Interim-Update packets
- PacketFence has an active session in the `radacct` table
- Aruba RFC 3576 dynamic authorization is enabled
- The PacketFence and Aruba RADIUS shared secrets match
- The CoA port matches on Aruba and PacketFence
- PacketFence is configured with the correct Virtual Controller or controller IP
- PacketFence can reach the Aruba CoA listener over UDP

Without an active accounting session, PacketFence may not have the correct username or `Acct-Session-Id` needed for Aruba to locate the client session.

## Tested Environment

Tested with:

- PacketFence 15.1.0
- Aruba Instant APs managed through Aruba Central
- Aruba AOS 8.13.1.0_93688 LSR
- Dynamic Aruba Virtual Controller IP
- RADIUS CoA over UDP port 5999
- WPA3-Enterprise EAP-TLS in Transition Mode
- Dynamic VLAN assignment using PacketFence roles

Site-specific IP addresses, shared secrets, SSIDs, usernames, device identities, and network names are intentionally omitted.

## Installation

Copy the module into the PacketFence Aruba switch module directory:

```bash
sudo cp InstantCentral.pm \
  /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

Set ownership and permissions:

```bash
sudo chown root:root \
  /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm

sudo chmod 644 \
  /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

## PacketFence Configuration

Configure the relevant Aruba network device to use:

```text
Aruba::InstantCentral
```

This can be selected in the PacketFence network device configuration or set in `switches.conf`.

Sanitized example:

```ini
[192.0.2.10]
type=Aruba::InstantCentral
```

The complete switch configuration will include site-specific values such as the RADIUS secret, controller IP, roles, VLAN mappings, and CoA port. Do not publish those values.

## Validate the Module

Check the Perl syntax before restarting PacketFence:

```bash
sudo perl \
  -I/usr/local/pf/lib \
  -I/usr/local/pf/lib_perl/lib/perl5 \
  -c /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

Expected result:

```text
/usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm syntax OK
```

Check the embedded POD documentation:

```bash
sudo podchecker \
  /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

Expected result:

```text
/usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm pod syntax OK
```

## Apply the Module to PacketFence Services

PacketFence services do not all load Perl modules directly from the host filesystem.

The `pfqueue-backend` service uses the module from:

```text
/usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

The `httpd.aaa` authorization service runs in a container. After installing or updating the module, rebuild the local `httpd.aaa` container image so the module is included inside it:

```bash
sudo /usr/local/pf/addons/dev-helpers/build-local-container.sh httpd.aaa
```

After the build completes, reload PacketFence and restart the affected services:

```bash
sudo /usr/local/pf/bin/pfcmd configreload hard
sudo /usr/local/pf/bin/pfcmd service httpd.aaa restart
sudo /usr/local/pf/bin/pfcmd service pfqueue-backend restart
```

Verify that the module exists inside the running authorization container:

```bash
sudo docker exec httpd.aaa \
  head -1 /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

Expected result:

```perl
package pf::Switch::Aruba::InstantCentral;
```

Verify that Perl can load the module inside the container:

```bash
sudo docker exec httpd.aaa \
  perl \
    -I/usr/local/pf/lib \
    -I/usr/local/pf/lib_perl/lib/perl5 \
    -Mpf::Switch::Aruba::InstantCentral \
    -e 'print "InstantCentral loaded successfully\n"'
```

Expected result:

```text
InstantCentral loaded successfully
```

Without rebuilding the container, RADIUS authorization may fail with errors such as:

```text
Failed to load module pf::Switch::Aruba::InstantCentral
Can not load perl module for switch
Switch is not managed by PacketFence
```

The locally rebuilt container image survives normal service and container restarts. A PacketFence upgrade or maintenance operation may replace the image, so rebuild it again after PacketFence upgrades.

## Testing CoA

Watch the PacketFence log:

```bash
sudo tail -f /usr/local/pf/logs/packetfence.log
```

Trigger a role or VLAN change for an active Aruba wireless client.

A successful test should:

1. Cause the client to reauthenticate
2. Avoid `Session-Context-Not-Found`
3. Avoid `CoA-NAK`
4. Avoid `Disconnect-NAK`
5. Return the expected role or VLAN during reauthentication

The log should show the custom module being used:

```text
pf::Switch::Aruba::InstantCentral::radiusDisconnect
```

After the dynamic authorization request, the client should perform a new RADIUS authentication.

Before sharing logs publicly, redact:

```text
MAC addresses
Usernames
Device names
IP addresses
RADIUS shared secrets
Accounting session IDs
Certificate subjects
Internal domain names
SSID names
```

## Verify the Active Accounting Session

Check the current accounting session for a client:

```bash
sudo mysql pf -e "
SELECT
    username,
    acctsessionid,
    callingstationid,
    nasipaddress,
    acctstarttime,
    acctupdatetime,
    acctstoptime
FROM radacct
WHERE callingstationid = 'aa:bb:cc:dd:ee:ff'
ORDER BY radacctid DESC
LIMIT 5;
"
```

Replace the example MAC address locally before running the query.

An active session should normally have:

```text
acctstoptime = NULL
```

The active row should contain valid values for:

```text
username
acctsessionid
callingstationid
nasipaddress
```

The module obtains the dynamic authorization attributes using:

```perl
node_accounting_dynauth_attr($mac)
```

## Troubleshooting

### Session-Context-Not-Found

If Aruba returns:

```text
Session-Context-Not-Found
```

Confirm that an active accounting session exists:

```bash
sudo mysql pf -e "
SELECT
    username,
    acctsessionid,
    callingstationid,
    nasipaddress,
    acctstarttime,
    acctstoptime
FROM radacct
WHERE callingstationid = 'aa:bb:cc:dd:ee:ff'
ORDER BY radacctid DESC
LIMIT 5;
"
```

Also confirm:

- Aruba accounting is enabled for the SSID
- Accounting packets are reaching PacketFence
- The active row contains the correct Aruba NAS IP
- The accounting username matches the active Aruba session
- `Acct-Session-Id` is populated
- The Aruba CoA shared secret is correct
- The request is sent to the current Virtual Controller IP
- The configured CoA ports match

### Client Reauthenticates but Receives the Wrong VLAN

A successful CoA causes Aruba and PacketFence to reevaluate the client.

The VLAN returned during the new authentication is determined by PacketFence policy, including:

- Node status
- Bypass role
- Authentication source rules
- Security events
- Provisioner checks
- Registration status
- Role-to-VLAN mappings

A client receiving the registration VLAN after a successful CoA is a policy or node-status issue, not necessarily a CoA failure.

### Client Changes from Registered to Pending

PacketFence provisioner checks may change a device from `reg` to `pending`.

Look for messages similar to:

```text
Device is no longer authorized by its provisioner. Setting node to pending.
```

This behavior is separate from this switch module. Investigate the applicable connection profile, provisioner, and security event configuration.

### radius_audit_log Incorrect String Warning

PacketFence may log a database warning similar to:

```text
Incorrect string value for column radius_audit_log.radius_reply
```

This warning was observed during successful CoA testing and did not prevent Aruba from accepting the request.

It appears to involve binary RADIUS response data being written into the audit log and is separate from the Aruba session-matching problem.

## External Captive Portal Support

The module retains `parseExternalPortalRequest()` support for Aruba external captive portal requests.

Some Aruba WebAuth implementations redirect users directly to the PacketFence portal without first sending a RADIUS request.

For this reason, the module sets:

```perl
synchronize_locationlog => $TRUE
```

Related PacketFence issue:

```text
https://github.com/inverse-inc/packetfence/issues/6387
```

## Maintenance

After every PacketFence update:

1. Confirm the custom module still exists
2. Review changes to `pf::Switch::Aruba`
3. Review changes to the stock Aruba Instant module
4. Confirm `node_accounting_dynauth_attr()` still exists
5. Validate the Perl syntax
6. Validate the POD documentation
7. Confirm RADIUS accounting is still populating `radacct`
8. Perform a live CoA test
9. Confirm the client reauthenticates without a NAK
10. Confirm the expected role or VLAN is returned
11. Rebuild the local `httpd.aaa` container image after reinstalling or updating the module
    
Useful comparison command:

```bash
diff -u \
  /usr/local/pf/lib/pf/Switch/Aruba/Instant.pm \
  /usr/local/pf/lib/pf/Switch/Aruba/InstantCentral.pm
```

The modules do not have the same inheritance or implementation, so differences are expected. This comparison is intended to identify changes to method signatures or PacketFence behavior that may require updating the custom module.

## Future Work

Possible improvements include:

- Reimplementing the module as a PacketFence switch template
- Adding automated tests for CoA and Disconnect attribute generation
- Submitting the behavior as an upstream PacketFence improvement
- Removing the custom module if PacketFence adds equivalent supported functionality

## License

This module is distributed under the GNU General Public License, version 2 or later, consistent with the license included in the source file.
