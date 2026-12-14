# Database server: a MariaDB lab inventory with limited accounts, backups and an index

**Status (2026-12-14):** built and tested on 2026-12-09 to 2026-12-11. A new virtual machine, `db01`, runs MariaDB 10.11.14. On it I designed and loaded a small database, `lab_inventory`, that records this lab's machines and IP addresses. I then added two limited accounts, made a backup that I restored as a test, proved the database port is closed from my PC, and added an index after reading query plans.

Caveats up front: the addresses of `dc01` and `glpi01` were read only from the modem's device list. The OS version of `labtest01` comes from my notes (that VM was shut down). Backups are copied by hand, not on a schedule. Three unidentified devices on the home network are left out on purpose. More in [Limits](#limits).

## What this is

I built a separate database server VM and designed my own small database on it, instead of loading a public sample. The database holds the real facts from my network documentation: the networks, the machines and VMs, and which address each one uses. I chose to design it myself so I could practise the whole cycle: designing tables with keys and rules, loading data, writing joins and totals, creating accounts with limited permissions, making and restoring a backup, closing the database port, and reading query plans.

I wrote every SQL statement myself (the first table was a worked example) and had each one checked before I ran it. The full list of commands is in [commands.md](commands.md).

One of the questions the database was built to answer comes from my network documentation: **is any fixed address inside the modem's DHCP pool without a reservation?** (In an earlier project, the Proxmox server's address `.100` was in that gap.)

## At a glance

| Part | Setting |
|---|---|
| Server | `db01`, VM 106 on the Proxmox server `pve`: 1 socket, 2 cores, 2 GiB RAM, 32 GiB disk on the `vmdata` storage, VirtIO network on `vmbr0` |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Address | 192.168.1.45/24, fixed, set in the installer. Outside the modem's DHCP pool (`.64` to `.253`), so no reservation was needed |
| Database software | MariaDB 10.11.14 from Ubuntu's repository (the same version as `glpi01`) |
| Firewall | `ufw` on, only SSH allowed in |
| MariaDB listens on | `127.0.0.1:3306` only (the machine itself) |
| Database | `lab_inventory`: 3 tables, 3 networks, 11 hosts, 13 addresses |
| Accounts | `lab_admin` (all privileges on `lab_inventory` only) and `lab_report` (read only), both `@'localhost'` |
| Backups | `mariadb-dump` files, copied to my PC, restore tested |
| Snapshots | 7 Proxmox snapshots, from `after_install` to `after_index` |

## The design

```
 networks (3 rows)          addresses (13 rows)            hosts (11 rows)
 -----------------          -------------------            ---------------
 network_id  PK  <--------  network_id  FK                 host_id   PK
 name        unique         host_id     FK  ----------->   name      unique
 cidr                       address_id  PK                 kind      hardware | vm
 dhcp_start                 ip_address  (INET4)            os
 dhcp_end                   assignment  static | dhcp      ram_mb
 purpose                    reserved    0 | 1              disk_gb
                            notes                          role
```

Every address belongs to one host and one network. The choices I made, and why:

- **`INET4` for addresses.** MariaDB's address type stores an IPv4 address in 4 bytes and shows it as normal dotted text. It sorts and compares by real address value (checked below). It only exists in MariaDB, so the database is not portable to MySQL or PostgreSQL as written.
- **`UNIQUE (network_id, ip_address)`.** The same address can't be used twice on one network, but it can appear on different networks.
- **`host_id` is not unique.** One machine can have several addresses (`opnsense01` and `BananaCream` have two each).
- **`reserved`** means "has a DHCP reservation on the modem". I kept it as a yes/no column instead of a separate history table.
- **`ENUM` columns** (`kind`, `assignment`) accept only the listed values.
- **RAM in MB**, because the VM sizes are values like 2048.

Questions the database answers:

| Question | How | Answer today |
|---|---|---|
| Which fixed addresses sit inside a DHCP pool without a reservation? | `JOIN` plus `BETWEEN`, filtered on `reserved = 0` | None (`pve` at `.100` is reserved) |
| How much RAM is promised to VMs? | `SUM(ram_mb)` where `kind = 'vm'` | 28672 MB (28 GiB) |
| How many machines are on each network? | `COUNT(DISTINCT host_id)` with `GROUP BY` | `home` 10, `lab` 2, `wireguard` 1 |

## Build steps

### Part 1: The server

**1. Create the VM.** In Proxmox I created VM 106, `db01`, with the settings in the table above. I kept its disk on the `vmdata` storage, not on the small boot SSD.

[![db01 VM settings as created](https://github.com/CMDoumn/homelab/raw/main/database-server/images/db01-vm-confirm.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/db01-vm-confirm.png)

*The settings as created. The install disc (`ide2`) was ejected later.*

**2. Install Ubuntu Server.** I chose the normal (not minimized) install, set the address by hand (192.168.1.45/24, gateway and DNS 192.168.1.254, the modem, so `db01` does not depend on the Pi-hole), used the whole disk with LVM, and installed the OpenSSH server. The installer's guided layout gave `/` only 14.996 GiB of the 29.996 GiB volume group and left 15 GiB free. That is Ubuntu's design for mid-size volume groups, not a mistake, and the free space can be used later.

[![Installer storage layout](https://github.com/CMDoumn/homelab/raw/main/database-server/images/db01-installer-storage.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/db01-installer-storage.png)

*`/` gets about half of the volume group, and 15 GiB stays free.*

**3. First boot, SSH and updates.** After a problem on the first reboot (see [What went wrong](#what-went-wrong)), I logged in over SSH, checked the name, version and address (`hostname`, `lsb_release -d`, `ip -4 -br addr`), ran `sudo apt update` and `sudo apt upgrade` (33 packages, no reboot needed), and took snapshots `after_install` and `after_update`.

**4. Firewall.** `sudo ufw allow OpenSSH` first, then `sudo ufw enable`. I opened a second SSH window afterwards to prove I had not locked myself out. Only SSH is allowed in. The database port is not opened.

**5. Install and secure MariaDB.** `sudo apt install mariadb-server` (version 10.11.14), then `sudo mariadb-secure-installation`. Afterwards the only accounts were `mariadb.sys`, `mysql` and `root` (all `@localhost`). Root logs in through the local socket (`sudo mariadb`), with no password to steal. Snapshots `before_mariadb` and `after_mariadb`.

**6. Check where MariaDB listens.** `sudo ss -tlnp` shows `mariadbd` on `127.0.0.1:3306` only, so it can't be reached from the network.

[![Listening ports on db01](https://github.com/CMDoumn/homelab/raw/main/database-server/images/listening-ports.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/listening-ports.png)

*`mariadbd` listens on `127.0.0.1:3306`. `sshd` is on port 22.*

### Part 2: The database

**7. Create the database and tables.** `CREATE DATABASE lab_inventory CHARACTER SET utf8mb4;`, then three `CREATE TABLE` statements (`networks`, `hosts`, `addresses`). The full statements are in [commands.md](commands.md). This is the final definition of `addresses`, including the index added later in step 16:

[![SHOW CREATE TABLE addresses](https://github.com/CMDoumn/homelab/raw/main/database-server/images/show-create-table.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/show-create-table.png)

*The primary key, the `UNIQUE KEY` on `network_id` and `ip_address`, the two foreign keys and the extra index.*

**8. Load the data.** Three `INSERT` statements for `networks`, two for `hosts` (hardware first, then the 7 VMs, with RAM and disk as allotted in Proxmox) and two for `addresses`. Text and `ENUM` values are quoted, numbers and `NULL` are not, and `host_id` and `network_id` are typed as numbers from the other tables. After the load: 3 networks, 11 hosts, 13 addresses. Snapshot `after_data_load`.

**9. Read the data with joins.** Two `JOIN`s turn the ids into names:

```sql
SELECT hosts.name AS host, networks.name AS network, ip_address, assignment, reserved
FROM addresses
JOIN hosts ON addresses.host_id = hosts.host_id
JOIN networks ON addresses.network_id = networks.network_id
ORDER BY networks.name, ip_address;
```

[![Readable inventory list](https://github.com/CMDoumn/homelab/raw/main/database-server/images/join-list.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/join-list.png)

*13 rows. In the `home` group `.100` comes after `.60`, so `INET4` sorts by real address value, not as text.*

**10. Find fixed addresses inside a DHCP pool.** The same joins, with a `WHERE` that keeps only `static` addresses between the network's `dhcp_start` and `dhcp_end`:

```sql
WHERE assignment = 'static'
  AND ip_address BETWEEN networks.dhcp_start AND networks.dhcp_end
```

[![Fixed addresses inside the DHCP pool](https://github.com/CMDoumn/homelab/raw/main/database-server/images/fixed-in-pool.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/fixed-in-pool.png)

*One row: `pve` at 192.168.1.100, inside the pool (`.64` to `.253`), with `reserved` = 1.*

Adding `AND reserved = 0` returned `Empty set`: no fixed address is unprotected. That result could also mean a broken query, so I tested it. Inside a transaction I set `reserved` to 0 for `pve` (`START TRANSACTION;`, `UPDATE addresses SET reserved = 0 WHERE address_id = 1;`), and the query caught it. Then I ran `ROLLBACK;` and the real data went back to `reserved` = 1.

[![The gap finder catching pve](https://github.com/CMDoumn/homelab/raw/main/database-server/images/gap-finder-proof.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/gap-finder-proof.png)

*The test, inside a transaction that was rolled back: with the reservation pretend-removed, the query finds `pve`.*

Two more results from the same data:

```
SELECT SUM(ram_mb) AS vm_ram_mb FROM hosts WHERE kind = 'vm';
vm_ram_mb = 28672           (28 GiB of about 31 GiB usable on the server, if all 7 VMs run)

SELECT networks.name AS network, COUNT(DISTINCT host_id) AS machines ... GROUP BY networks.name;
home 10   lab 2   wireguard 1
```

**11. Break the rules on purpose.** Each test broke exactly one rule, so the error shows which rule fired:

| Test | Result |
|---|---|
| The same address twice on `home` | `ERROR 1062 (23000): Duplicate entry '1-192.168.1.100' for key 'network_id'` (the composite `UNIQUE`) |
| An address for `host_id` 99, which doesn't exist | `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (...addresses_ibfk_1...)` |
| A host with `kind` = `'router'` | `ERROR 1265 (01000): Data truncated for column 'kind' at row 1` (`ENUM`; strict mode is on) |
| Deleting `opnsense01` while it still has addresses | `ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (...addresses_ibfk_1...)` |

The row counts afterwards were still 11 hosts and 13 addresses. The failed inserts still used up `AUTO_INCREMENT` numbers, so the next address id is 16, not 14.

### Part 3: Administration

**12. Accounts with limited permissions.** Two accounts, both `@'localhost'`, each with its own password from my password manager:

```sql
CREATE USER 'lab_admin'@'localhost' IDENTIFIED BY 'PASSWORD_HERE';
CREATE USER 'lab_report'@'localhost' IDENTIFIED BY 'PASSWORD_HERE';
GRANT SELECT ON lab_inventory.* TO 'lab_report'@'localhost';
GRANT ALL PRIVILEGES ON lab_inventory.* TO 'lab_admin'@'localhost';
```

`SHOW GRANTS` confirmed the permissions (`GRANT SELECT ON lab_inventory.*` for the reporting account and `GRANT ALL PRIVILEGES ON lab_inventory.*` for the admin account, plus a login-only line that contains a password hash, which I left out of this write-up). Logged in as `lab_report`, a read worked (`SELECT COUNT(*) FROM addresses;` gave 13) and a write was refused: `ERROR 1142 (42000): UPDATE command denied to user 'lab_report'@'localhost' for table 'lab_inventory'.'hosts'`. Logged in as `lab_admin`, `SHOW DATABASES;` lists only two databases, because the account has no rights anywhere else:

[![lab_admin sees only two databases](https://github.com/CMDoumn/homelab/raw/main/database-server/images/admin-databases.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/admin-databases.png)

*`information_schema` and `lab_inventory` only: no `mysql`, `sys` or `performance_schema`.*

**13. Back up and copy off the machine.** On `db01`, in a folder only I can open (`mkdir -m 700 ~/backups`):

```
mariadb-dump -u lab_admin -p --single-transaction lab_inventory > ~/backups/lab_inventory_first.sql
```

The file (6,439 bytes) has 3 `CREATE TABLE` and 3 `INSERT INTO` lines, so it holds the structure as well as the data. I copied it to my PC with `scp`, and the size matched. The backup does **not** include the accounts and permissions (they live in MariaDB's own `mysql` database); those are rebuilt with the `CREATE USER` and `GRANT` statements above.

**14. Restore test.** A backup is only a hope until it has been restored. As root I created a scratch database, `lab_restore_test`, and ran `sudo mariadb lab_restore_test < ~/backups/lab_inventory_first.sql`. It printed nothing. The scratch copy had the same 3 tables and the same counts (13, 11 and 3 rows), and `SHOW CREATE TABLE` showed the `UNIQUE` rule and both foreign keys had come back. Then I dropped the scratch database. The real `lab_inventory` was never touched.

**15. Prove the database port is closed.** From my PC I tested port 22 (open) and port 3306 (the database):

[![Port test from the PC](https://github.com/CMDoumn/homelab/raw/main/database-server/images/port-test.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/port-test.png)

*Port 22 succeeds, so the test method works. Port 3306 fails, although the machine answers ping. It is closed for two reasons: MariaDB listens on `127.0.0.1` only, and the firewall allows only SSH.*

**16. Read query plans and add an index.** `EXPLAIN` in front of a `SELECT` shows how MariaDB finds the rows. A search on `network_id` and `ip_address` together uses the `UNIQUE` index (`const`, 1 row). A search on `host_id` uses the foreign key's index (`ref`, 2 rows, the two addresses of `opnsense01`). A search on `ip_address` alone reads the whole table, because the `UNIQUE` index starts with `network_id` (a phone book sorted by last name can't look up a first name):

[![Full table scan](https://github.com/CMDoumn/homelab/raw/main/database-server/images/explain-before-index.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/explain-before-index.png)

*`type` = `ALL`, `key` = `NULL`: every row is read.*

"Which machine owns this address, on any network?" is a realistic question, so I added an index: `CREATE INDEX idx_ip_address ON addresses (ip_address);`.

[![Index lookup](https://github.com/CMDoumn/homelab/raw/main/database-server/images/explain-after-index.png)](https://github.com/CMDoumn/homelab/blob/main/database-server/images/explain-after-index.png)

*`type` = `ref`, `key` = `idx_ip_address`, about 1 row.*

| Index on `addresses` | Columns | Duplicates allowed? | Where it came from |
|---|---|---|---|
| `PRIMARY` | `address_id` | No | the primary key |
| `network_id` | `network_id`, then `ip_address` | No | the `UNIQUE` rule |
| `host_id` | `host_id` | Yes | made automatically for the foreign key |
| `idx_ip_address` | `ip_address` | Yes | added by me |

An index costs disk space and makes inserts slightly slower, so it's worth adding only for queries that are really run. The tables here are tiny, so this exercise shows how to read a plan, not real speed.

**17. Final backup and snapshot.** Because the first backup was made before the index existed, I made a second one with the date in its name (`lab_inventory_$(date +%F).sql`, 6,478 bytes; the 39 extra bytes are the index line), checked that the index is in it, and copied it to my PC. Snapshots `after_accounts_backup` and `after_index` close the build.

## Checks

| What I checked | Result |
|---|---|
| Tables, keys and rules match the design | Yes (`DESCRIBE`, `SHOW CREATE TABLE`) |
| Data survives leaving and logging in again | Yes (`SHOW TABLES`) |
| `INET4` sorts and compares by real address value | Yes (order in the list, `BETWEEN` result) |
| The four rules refuse bad data | Yes (errors 1062, 1452, 1265, 1451) |
| The gap-finder query really works | Yes (caught `pve` in the rolled-back test) |
| The read-only account cannot write | Yes (error 1142) |
| The admin account is limited to one database | Yes (`SHOW DATABASES` lists two) |
| The backup holds structure and data | Yes (3 `CREATE TABLE`, 3 `INSERT INTO`) |
| The backup restores into a scratch database | Yes (same tables, counts and rules) |
| The database port is not reachable from my PC | Yes (port 3306 failed, port 22 worked) |
| The index is used after it is added | Yes (`EXPLAIN` changed from `ALL` to `ref`) |

## What went wrong

- **The first reboot looked frozen.** I ejected the install disc (Hardware, CD/DVD Drive, Do not use any media) before pressing Reboot Now. Afterwards the console showed only a blinking cursor for over eight minutes, although ping answered and SSH first said "Connection reset" and then "Connection refused". Shutting down from Proxmox did not work, so I used Stop (a hard power-off; the install had finished) and Start. It then booted to a login prompt in about 39 seconds. The first-boot messages (SSH host key fingerprints) printed over the prompt, which looked like another freeze. My best explanation is that ejecting the disc early upset the installer's shutdown, so the VM never restarted from its new disk. **That is a guess; I did not prove it.** Next time I will eject the disc when the installer says "Please remove the installation medium".
- **SSH closed the connection once.** The first SSH login showed the fingerprint, which matched the console, and then said `Connection closed by 192.168.1.45 port 22` before asking for a password. After I logged in on the Proxmox console, SSH worked. I don't know why it closed, and I can't say the console login was what fixed it.
- **Mistakes I caught before running anything.** A `DELETE` aimed at `addresses` instead of `hosts` (it would have succeeded and removed two rows); accounts created without `@'localhost'` (which would have made them allowed from any host); apostrophes inside quoted notes (which end the text early); a `JOIN` without a proper `ON` condition; and a test insert that broke two rules at once, so the error would not have shown which one. Having every statement checked before it ran is why none of them reached the database.
- **A prediction that was wrong.** I expected `ANALYZE TABLE addresses;` to correct the index statistics. It reported `OK` and the numbers did not change (`network_id` stayed at 6 and `host_id` at 13, while the exact counts are 3 and 11). I don't know why. The lesson is that `Cardinality` and the `rows` column in `EXPLAIN` are estimates, so I checked the real numbers with `COUNT(DISTINCT ...)`.

## Limits

- **`hosts.disk_gb` can't describe `pve`'s two drives**, so it is empty for `pve`. A separate `disks` table would fix that.
- **No column links a VM to the machine it runs on**, and there is no history of changes.
- **Some values are secondhand.** `dc01` and `glpi01` addresses were read only from the modem's device list. `labtest01`'s OS version is from my notes. `BananaCream`'s 512 MB is the maker's figure (the device shows about 424 MiB usable), and `pve`'s 32768 MB is the installed RAM (Proxmox shows 31.24 GiB usable). The VM roles are short descriptions I accepted.
- **Three unidentified devices** on the home network (`.16`, `.46`, `.54`) are not in the database, and household devices are left out on purpose.
- **Backups are manual and local.** I copy them by hand to one place, my PC. There is no schedule and no second copy.
- **Snapshots are not backups.** They live on the same drive as the VM.
- **SSH uses a password**, not a key, and there is no encryption between client and server because the database is local only.
- **RAM is tight.** The VMs are allotted 28 GiB of about 31 GiB usable, so `labtest01` stays shut down unless needed.
- **The server clock is in UTC** (file times are 7 hours ahead of Vancouver). This was not verified with `timedatectl`.
- **The query plans come from tiny tables** (13 rows), so they show how to read a plan, not real performance.

## Not done

- A scheduled nightly backup (it needs a stored password file and an automatic copy off the machine).
- A second backup copy on the USB drive.
- The Qemu guest agent, and starting the VM at boot.
- A GLPI database copy for SQL reporting, and a reporting script. These are the next database projects.
- The public Employees sample database for a performance exercise.

## Sources

Found by search; not every page was opened in full.

- Ubuntu Server installation, storage: https://ubuntu.com/server/docs/install/storage
- Why the guided layout leaves space free (Launchpad bug, marked "by design"): https://bugs.launchpad.net/subiquity/+bug/1907128
- A forum post quoting the sizing rule (the numbers come from the forum, not the official docs): https://discourse.ubuntu.com/t/how-is-the-size-of-the-lvm-container-decided/24608
- MariaDB, making backups with `mariadb-dump`: https://mariadb.com/kb/en/making-backups-with-mysqldump/
- `mariadb-dump` manual page: https://manpages.debian.org/trixie/mariadb-client/mysqldump.1.en.html

## Related projects

- [Proxmox server](../server/README.md): the host that runs `db01`.
- [Network documentation](../network-documentation/README.md): the IP plan this database holds.
- [OPNsense](../opnsense/README.md): the firewall and lab network recorded in the database.
- [Help desk](../help-desk/README.md): GLPI, whose database copy will be the next SQL reporting project.
