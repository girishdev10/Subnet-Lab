# NetSuite – Subnet Lab

A professional IPv4 subnetting web app in **one HTML file**. No install, no build step, no server, no internet connection needed. Open `netsuite-full-code.html` in any modern browser and it works.

It is built for both students (every result shows the formula behind it) and network engineers (VLSM planning, trade-off tables, CSV export, saved history).

---

## 1. Features at a glance

| Section | Tab | What it does |
|---|---|---|
| Subnet Lab | **Subnet Calculator** | Enter hosts per subnet, number of subnets, or both. Shows subnets and usable hosts together. |
| Subnet Lab | **IP Analyzer** | Full breakdown of any IPv4 address with binary working. |
| Subnet Lab | **VLSM Planner** | Allocates variable-size subnets for named departments, with no overlap. |
| Subnet Lab | **Binary Lab** | 32 clickable bits, a prefix slider and a live AND operation. |
| History | **Saved Calculations** | Reopen, duplicate, delete, export and clear saved work. |

Other features:
- Light theme by default, optional dark theme (remembered between visits).
- Live results: everything recalculates as you type.
- Animations: count-up numbers, growing bars, pop-in chips, shimmering logo, button light sweep.
- Responsive layout: sidebar on desktop, scrollable tab strip on phones.
- Understandable error messages for bad input.

---

## 2. Running the project

1. Download `netsuite-full-code.html`.
2. Double-click it, or drag it into a browser window.

That is all. There are no dependencies, no CDN scripts and no network requests. Everything runs locally and nothing you type leaves your browser.

**Browser requirements:** a current Chrome, Edge, Safari or Firefox (the code uses `color-mix()`, `??`, spread syntax and `localStorage`).

---

## 3. How each part works

### 3.1 The calculation engine

All maths uses 32-bit unsigned integers, the same way routers do it.

| Function | Purpose |
|---|---|
| `i2n(str)` | Converts `192.168.1.10` to a number. Returns `null` if any octet is missing or above 255. |
| `n2i(num)` | Converts a number back to dotted notation. |
| `mk(p)` | Builds the mask for prefix `p`: `(0xFFFFFFFF << (32 - p)) >>> 0`. |
| `m2p(mask)` | Converts a mask like `255.255.255.192` to `26`. Rejects non-contiguous masks such as `255.0.255.0`. |
| `parse(text)` | Accepts `ip/prefix`, `ip mask`, or a bare IP (defaults to /24). Returns an error message if invalid. |
| `info(ip, p)` | Computes network, broadcast, first/last host, totals, usable hosts and wildcard. |
| `sz(hosts)` | Finds the smallest host-bit count `h` where `2^h - 2 >= hosts`. |

Core formulas:

```
mask        = 0xFFFFFFFF << (32 - prefix)
network     = ip AND mask
broadcast   = network OR (NOT mask)
total       = 2^(32 - prefix)
usable      = total - 2        (normal subnets)
            = 2                (/31, RFC 3021 point-to-point)
            = 1                (/32, single host)
first host  = network + 1      last host = broadcast - 1
            (/31: network and broadcast are both usable; /32: the address itself)
```

### 3.2 Subnet Calculator

Inputs: parent network (CIDR), **hosts needed per subnet**, **subnets needed**. Either number can be left empty.

**Two-way auto-adjust.** The two number fields stay in sync as you type, and the field that was changed for you flashes briefly:
- Change **hosts** and **subnets** updates to the maximum number of subnets that size allows. Example: `192.168.1.0/24` with 32 hosts gives /26, so subnets becomes 4.
- Change **subnets** and **hosts** updates to the largest usable host count that still gives that many subnets. Example: 5 subnets borrows 3 bits (/27), so hosts becomes 30.
- Change the parent network and the field you did *not* last edit is recalculated from the one you did.
- If a value cannot fit (for example 100 hosts in a /26 parent), the other field is cleared and an error message explains why.
- Clear one field and the calculator uses just the other one.

**Step 1 – hosts.** Find `h` with `2^h - 2 >= hosts`. The prefix that satisfies the hosts is `32 - h`.

**Step 2 – subnets.** Find `b` with `2^b >= subnets`. The prefix that satisfies the subnet count is `parent prefix + b` (or longer).

**Step 3 – choose the prefix.**
- Hosts only: prefix = `32 - h`.
- Subnets only: prefix = `parent + b`.
- Both: the prefix must be between `parent + b` and `32 - h`. The app picks `32 - h` (the largest subnets that still fit your hosts), which also gives the most subnets. If `parent + b` is longer than `32 - h`, the request is impossible and the app says so and suggests a bigger parent network.

**Step 4 – results.** Subnets available = `2^(prefix - parent prefix)`. Usable hosts = `2^(32 - prefix) - 2`.

**Worked example:** `192.168.1.0/24`, 32 hosts, 4 subnets.

```
Hosts:   2^h - 2 >= 32   ->  h = 6 (2^6 - 2 = 62; 2^5 - 2 = 30 is too small)  ->  /26
Subnets: 2^b >= 4        ->  b = 2                                               ->  /26 or longer
Chosen /26: subnets = 2^(26 - 24) = 4, usable hosts = 2^6 - 2 = 62
```

Result: four /26 subnets (`.0`, `.64`, `.128`, `.192`), each with 62 usable hosts and 30 spare hosts per subnet.

What you see:
- Big tiles: subnets available, usable hosts per subnet, prefix and mask, total hosts.
- The formula working in plain text.
- Extra figures: parent size, addresses in use, unused addresses, spare subnets, spare hosts per subnet, utilisation.
- An interactive coloured **subnet map**: requested subnets are solid, spare ones are faded. Hover a segment to see its subnet number, network/prefix, host range, usable hosts and broadcast in a tooltip. Click a segment to scroll to its row in the "All subnets" table, which flashes so you can see where you landed. The map shows up to 64 subnets.
- A **trade-off table** listing every prefix from the parent down to /30 with subnets, addresses and usable hosts, your chosen prefix highlighted and a "fits" marker for your host requirement.
- A full list of subnets (first 256) with network, mask, first, last, broadcast, total and usable, plus **CSV export**.

Notes and special cases shown automatically:
- 1 host: classic rule gives /30; a /32 host route also fits.
- 2 hosts: /30 classically; /31 also works for point-to-point links.
- /31 and /32 results explain why the "minus 2" rule does not apply.
- Non-power-of-two subnet counts (3, 5, 6...) are rounded up, and the extra subnets are marked as spare.

### 3.3 IP Analyzer

Type `192.168.1.10/24` or `192.168.1.10 255.255.255.0`. It shows: address, mask, CIDR, network, broadcast, first and last host, total and usable addresses, network bits, host bits, wildcard mask, address type, legacy class, and a binary view with the AND operation:

```
IP    11000000.10101000.00000001.00001010
Mask  11111111.11111111.11111111.00000000
AND   11000000.10101000.00000001.00000000  -> network
```

Address type detection: private (RFC 1918), loopback, link-local (169.254/16), CGNAT shared space (100.64/10), multicast/reserved, otherwise public. Legacy class A to E comes from the first octet.

### 3.4 VLSM Planner

Add, rename, edit or remove departments (default: Administration 100, Development 50, Networking 25, CCTV 10, Guest Wi-Fi 5). The algorithm:

1. Sort requirements from largest to smallest.
2. For each one, find the smallest block: `2^h - 2 >= hosts`.
3. Align the allocation cursor to a multiple of the block size (a /26 must start on a 64-address boundary).
4. If the blocks do not fit, the parent network is **automatically expanded** to the nearest larger network that does (see below).
5. Move the cursor past the block and continue.

Example, `192.168.10.0/24`:

| Department | Need | Block | Range |
|---|---|---|---|
| Administration | 100 | /25 | .0 – .127 |
| Development | 50 | /26 | .128 – .191 |
| Networking | 25 | /27 | .192 – .223 |
| CCTV | 10 | /28 | .224 – .239 |
| Guest Wi-Fi | 5 | /29 | .240 – .247 |

Unused: `.248 – .255` (8 addresses). Columns shown: department, need, prefix, mask, network, first, last, broadcast, total, usable and spare hosts. A coloured bar shows how the address space is divided, and results export to CSV.

**Auto-expand when full.** Add a department that no longer fits and the planner does not stop with an error. It finds the smallest prefix whose size covers all blocks and allocates inside that network. With the example above plus a 100-host department, `192.168.10.0/24` becomes `192.168.10.0/23`. A banner explains what changed and a button copies the new network into the input. Remove the department and the original size is used again.

**Spare, network and broadcast.** The table labels each block's **network address** and **broadcast address** (neither can be assigned to a host) and shows **spare hosts** (usable minus requested). Any space left over is listed in an **Unused address space** table, split into valid CIDR blocks that each show their own network and broadcast address.

**Interactive allocation bar** (the same hover and click behaviour is shared with the Subnet Calculator's subnet map). Hover a segment to see the department name, subnet and host range in a tooltip. Click a segment to scroll to its row in the table, which flashes to show where you landed. Hatched segments are free space and jump to the unused-space table.

Because largest-first allocation with boundary alignment is used, subnets never overlap and no space is wasted between blocks except at the end.

### 3.5 Binary Lab

The IP is shown as four octets of clickable bits. Network bits are one colour, host bits another. Click a bit to flip it; drag the slider to move the prefix boundary. The mask, network and broadcast and the AND working update instantly.

### 3.6 History

Click **Save to history** on any result. Each entry stores:

```json
{ "id": "...", "t": "timestamp", "tab": "calc", "type": "Subnet Calculator",
  "inp": "192.168.1.0/24 hosts=32 subnets=4",
  "sum": "4 subnets x 62 hosts (/26)",
  "data": { "a": "192.168.1.0/24", "h": "32", "n": "4" } }
```

- **Reopen** returns to the original tab with the inputs restored.
- **Duplicate** copies the entry with a new timestamp.
- **Delete** and **Clear all** remove entries.
- **Export** to JSON or CSV.

Storage is `localStorage` in your browser (up to 200 entries). Clearing browser data or switching browsers or devices loses it. Entries from older versions of the app cannot be reopened.

### 3.7 Themes

The page starts in light mode. The toggle in the header switches to dark and saves the choice. Light uses a soft pastel gradient with clean cards; dark uses a deep navy background with glowing accents.

---

## 4. Code structure

Everything is in `netsuite-full-code.html`:

| Block | Contents |
|---|---|
| `<style>` | CSS variables for both themes, layout, tables, bars, tiles and animations. |
| Engine | `i2n`, `n2i`, `mk`, `m2p`, `parse`, `info`, `sz`, classification helpers. |
| UI helpers | `card`, `out`, `live`, `kv` (stat grid), `tbl` (table), `toast`, `dl` (file download), `bindSeg` (tooltip on hover and click-to-row for map bars). |
| State | `S` holds the current workspace, tab and data waiting to be restored. |
| `shell()` | Draws the header buttons and sidebar, then calls the active view. |
| Views | `V.calc`, `V.analyzer`, `V.vlsm`, `V.binary`, `V.hist`. |
| History | `hist`, `saveH`, `wire` (hooks up a Save button). |

To add a tab: add an entry to the `WS` object and write a matching `V.name=()=>{...}` function. `live([ids], fn)` re-runs your function whenever those inputs change and shows any thrown error as a message.

---

## 5. Checking the numbers yourself

Expected results to confirm the maths:

| Input | Expected |
|---|---|
| `192.168.1.10/24` | Network .0, broadcast .255, hosts .1–.254, 254 usable |
| `192.168.1.0/26` | 64 addresses, 62 usable, broadcast .63 |
| `192.168.1.0/30` | 4 addresses, 2 usable (.1 and .2) |
| `192.168.1.0/31` | 2 addresses, both usable, no broadcast |
| `192.168.1.5/32` | 1 address, 1 usable |
| `10.0.0.0/8`, 1000 hosts | /22, 1022 usable, 16384 possible subnets |
| `192.168.1.0/24`, 32 hosts + 4 subnets | /26, 4 subnets, 62 hosts each |
| `192.168.1.0/24`, 100 subnets | Error: not enough borrowed bits |
| Mask `255.0.255.0` | Error: invalid mask |

---

## 6. Limitations

- **IPv4 only.** There is no IPv6 calculator yet.
- **No supernetting or route summarisation**, quizzes or lessons, and **no PDF export** (CSV and JSON only).
- The address-type check covers common ranges only; it does not flag every special-purpose block (for example documentation ranges).
- VLSM uses the classic "minus 2" rule, so it never assigns /31 or /32 blocks, even for 1 or 2 hosts.
- No automated unit-test suite is included. The code was checked for syntax errors, and the expected values in section 5 are the manual test list. A proper test suite (for example Python `ipaddress` or JavaScript test files comparing against the engine functions) would be a good next step.
- The earlier router and network-administration features were removed. Reading a computer's real interfaces, routes, ARP or DHCP data is not possible from a web page and would need a separate local backend.

---

## 7. Privacy

No analytics, no accounts, no external requests. Saved history lives only in your browser storage.