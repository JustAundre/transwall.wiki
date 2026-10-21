# Transwall

**Transwall** - Interactive firewall rule generator for `firewall-cmd` rich rules

## Overview

**Transwall** (FirewallD Rule Generator) is an interactive Bash script that
simplifies the creation of complex firewall rules for Linux systems using `firewall-cmd`.
It provides a user-friendly interface to construct rich firewall rules while providing real-time validation and
plain-English transcriptions of the rules being created.

## Purpose

Firewall rules can be complex and error-prone to construct manually. Transwall addresses this by:

1. **Visual composition**: Shows the rule being built in real-time
2. **Plain-English translation**: Displays what the rule will do in readable language
3. **Live validation**: Checks IP addresses and ports as you type
4. **Interactive editing**: Use arrow keys to navigate between fields
5. **Persistence control**: Choose between persistent (survives reboot) or ephemeral rules

## Dependencies

- `firewalld`
- `iproute2`

## Installation

1. Clone or download the repository
2. Ensure library functions are in `./lib` relative to the script:

   ```
   ./
   └── main.sh
   ./lib/
   └── [library functions]
   ```

3. Make executable:

   ```bash
   chmod +x Transwall/main.sh
   ```

## Usage

### Synopsis

`./main.sh`

### Interactive Session

The script launches an interactive interface with the following workflow:

1. **Select Persistence**: Choose whether the rule is persistent or ephemeral
2. **Configure Fields**: Set each rule parameter
3. **Review**: Confirm the final rule
4. **Execute**: Apply the rule or copy for manual execution

## Fields & Configuration

> [!TIP]
>
> Inputs are case-insensitive, and invalid values are indicated with an `N/A`.

### IP Version

Specifies which IP protocol version the rule applies to:

- `ipv4`: IPv4 addresses
- `ipv6`: IPv6 addresses
- Invalid values show "N/A" in the plain-English description

### IP Address Fields

The source IP or CIDR range for the rule.
Leave blank to match any source.

- `0.0.0.0` - Any address
- `192.168.1.5` - Specific host
- `10.0.0.0/8` - CIDR range
- `2001:db8::/32` - IPv6 range

Uses `ip route get` to for validation.

### Port Fields

The source/destination ports (0-65535). Leave blank for any port.

**Validation**:

- Must be numeric
- Range: 1-65535 (port 0 is reserved)
- Multiple ports not supported in this field

### Protocol

The transport protocol:

- `tcp`: TCP packets
- `udp`: UDP packets

### Action

Valid options:

- `accept`: Allow the packets
- `reject`: Reject the packets and send error reply
- `drop`: Drop the packets silently

## Interface Navigation

### Keyboard Controls

While editing a field:

- **Backspace/Delete**: Remove last character
- **Left Arrow** (`←`): Move to previous field
- **Right Arrow** (`→`): Move to next field
- **Enter** (`↵`): Confirm and apply rule
- **Printable characters**: Add to current field

### Navigation Order

```
[1] IP Version  →  [2] Source IP  →  [3] Source Port
[4] Dest. IP    →  [5] Dest. Port →  [6] Protocol
[7] Action      →  (Execute)
```

Use arrow keys to jump between fields.

## Limitations

1. **IPv6 Support**: IPv6 validation may differ from IPv4
2. **Complex Rules**: Only supports single source/dest combinations
3. **Protocol Limited**: Only tcp and udp; ICMP and others not supported
4. **No MASQUERADE**: Cannot generate NAT/masquerade rules
5. **No Logging**: Generated rules don't include logging directives
6. **Single Zone**: Rules apply to the current firewall zone only
