# Commands used: db01 and the lab_inventory database

Every command below was run for real on `db01` (VM 106, Ubuntu Server 24.04.5, MariaDB 10.11.14), on the Proxmox server or on my PC, in the order I used them. This is the reference list for the [database server README](README.md).

**Where each command runs**
- **pve shell:** the shell on the Proxmox server.
- **PC Command Prompt:** Windows Command Prompt on my admin PC (not PowerShell, except where noted).
- **db01 shell:** the Linux prompt on `db01`, reached over SSH.
- **MariaDB client:** the SQL prompt. SQL statements end with a semicolon.

**Passwords are never in this list.** `PASSWORD_HERE` is a placeholder. Real passwords live in a password manager.

---

## 1. Checks before the build

| Where | Command | What it does |
|---|---|---|
| pve shell | `qm list` | Lists the virtual machines, whether they run, their memory and disk size. |
| pve shell | `free -h` | Shows memory used and free, in human-readable units. |
| pve shell | `ping -c 3 192.168.1.45` | Sends 3 test packets to see if an address is in use. |
| PC Command Prompt | `ping -n 3 192.168.1.45` | The Windows version (`-n 3` = three). |

## 2. First connection and live checks

| Where | Command | What it does |
|---|---|---|
| PC Command Prompt | `ssh labadmin@192.168.1.45` | Logs in to `db01` over SSH. The first time it shows the server's fingerprint to compare with the console. |
| db01 shell | `hostname` | Prints the machine name. |
| db01 shell | `lsb_release -d` | Prints the Ubuntu version. |
| db01 shell | `ip -4 -br addr` | Shows the IPv4 addresses in brief form. |

## 3. Updates and firewall

| Where | Command | What it does |
|---|---|---|
| db01 shell | `sudo apt update` | Refreshes the list of available package versions. |
| db01 shell | `sudo apt upgrade` | Installs the available updates (33 packages). |
| db01 shell | `cat /var/run/reboot-required` | Shows whether a reboot is needed ("No such file" means not needed). |
| db01 shell | `sudo ufw status` | Shows the firewall state (it began as inactive). |
| db01 shell | `sudo ufw allow OpenSSH` | Allows SSH through the firewall. Always before enabling. |
| db01 shell | `sudo ufw enable` | Turns the firewall on. Only SSH is allowed in. |

## 4. Installing and securing MariaDB

| Where | Command | What it does |
|---|---|---|
| db01 shell | `sudo apt install mariadb-server` | Installs MariaDB (10.11.14 from Ubuntu's repository). |
| db01 shell | `mariadb --version` | Prints the installed version. |
| db01 shell | `systemctl status mariadb` | Shows whether the service is running and enabled at boot. |
| db01 shell | `sudo mariadb-secure-installation` | Walks through hardening a new install. |
| db01 shell | `sudo mariadb -e "SELECT user, host FROM mysql.user; SHOW DATABASES;"` | Runs two SQL statements without opening the client. |
| db01 shell | `sudo ss -tlnp` | Lists programs listening on network ports. MariaDB was on `127.0.0.1:3306` only. |

## 5. Opening and leaving the MariaDB client

| Where | Command | What it does |
|---|---|---|
| db01 shell | `sudo mariadb` | Opens the client as the database root through the local socket. |
| db01 shell | `sudo mariadb lab_inventory` | Same, starting inside the database. |
| db01 shell | `mariadb -u lab_report -p lab_inventory` | Logs in as the read-only account. `-u` is the user, `-p` asks for the password, the last word is the database. |
| db01 shell | `mariadb -u lab_admin -p lab_inventory` | Logs in as the admin account the same way. |
| MariaDB client | `exit` | Leaves the client. |
| MariaDB client | `\c` | Clears a half-typed statement. |
| MariaDB client | `\G` (instead of `;`) | Prints one row per block, easier to read for wide output. |

## 6. Creating the database and tables

```sql
CREATE DATABASE lab_inventory CHARACTER SET utf8mb4;
SHOW DATABASES;
USE lab_inventory;
SELECT DATABASE();
```

```sql
CREATE TABLE networks (
  network_id INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50)  NOT NULL UNIQUE,
  cidr       VARCHAR(18)  NOT NULL,
  dhcp_start INET4        NULL,
  dhcp_end   INET4        NULL,
  purpose    VARCHAR(200) NULL
);

CREATE TABLE hosts (
  host_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE,
  kind ENUM('hardware', 'vm') NOT NULL,
  os VARCHAR(60) NULL,
  ram_mb INT UNSIGNED NULL,
  disk_gb INT UNSIGNED NULL,
  role VARCHAR(100) NULL
);

CREATE TABLE addresses (
  address_id INT AUTO_INCREMENT PRIMARY KEY,
  host_id INT NOT NULL,
  FOREIGN KEY (host_id) REFERENCES hosts(host_id),
  network_id INT NOT NULL,
  FOREIGN KEY (network_id) REFERENCES networks(network_id),
  ip_address INET4 NOT NULL,
  UNIQUE(network_id, ip_address),
  assignment ENUM('static', 'dhcp') NOT NULL,
  reserved BOOLEAN DEFAULT 0 NOT NULL,
  notes VARCHAR(200) NULL
);
```

`addresses` ties the other two together: each row points to one host and one network (foreign keys), and the same address cannot be used twice on one network (the composite `UNIQUE`). `INET4` stores an IPv4 address in 4 bytes and shows it as dotted text. `reserved` means "has a DHCP reservation on the modem".

| Command | What it does |
|---|---|
| `DESCRIBE networks;` (and `hosts`, `addresses`) | Lists a table's columns, types and keys, to check them against the design. |
| `SHOW CREATE TABLE addresses\G` | Prints the full definition, including indexes and constraints. |
| `SHOW TABLES;` | Lists the tables in the current database. |

## 7. Loading the data

```sql
INSERT INTO networks (name, cidr, dhcp_start, dhcp_end, purpose) VALUES
  ('home', '192.168.1.0/24', '192.168.1.64', '192.168.1.253', 'Home network behind the ISP modem'),
  ('lab', '10.10.10.0/24', '10.10.10.100', '10.10.10.199', 'Isolated lab network behind OPNsense (vmbr1)'),
  ('wireguard', '10.77.0.0/24', NULL, NULL, 'VPN tunnel network (the Pi is .1, the phone is .2)');

INSERT INTO hosts (name, kind, os, ram_mb, disk_gb, role) VALUES
  ('pve', 'hardware', 'Proxmox VE 9.2.2', 32768, NULL, 'Virtualization server'),
  ('modem', 'hardware', NULL, NULL, NULL, 'Home modem, gateway and DHCP server'),
  ('BananaCream', 'hardware', 'Raspberry Pi OS (Debian 13)', 512, NULL, 'Pi-hole, Unbound and WireGuard'),
  ('custom-pc', 'hardware', 'Windows 11 Home 25H2', 32768, 2000, 'Admin workstation');

INSERT INTO hosts (name, kind, os, ram_mb, disk_gb, role) VALUES
  ('dc01', 'vm', 'Windows Server 2025 Standard (evaluation)', 4096, 80, 'Domain controller (Active Directory)'),
  ('client01', 'vm', 'Windows 11 Enterprise (evaluation)', 4096, 80, 'Domain-joined test client'),
  ('glpi01', 'vm', 'Ubuntu Server 24.04.5', 2048, 32, 'GLPI help-desk and asset system'),
  ('wsus01', 'vm', 'Windows Server 2025 Standard (evaluation)', 8192, 120, 'Windows update server (WSUS)'),
  ('opnsense01', 'vm', 'OPNsense 26.7', 4096, 40, 'Firewall and router for the lab network'),
  ('labtest01', 'vm', 'Ubuntu Desktop 24.04.5.1', 4096, 30, 'Test machine on the lab network'),
  ('db01', 'vm', 'Ubuntu Server 24.04.5', 2048, 32, 'MariaDB database server');

INSERT INTO addresses (host_id, network_id, ip_address, assignment, reserved, notes) VALUES
  (1, 1, '192.168.1.100', 'static', 1, 'Reserved on the modem, inside its DHCP pool'),
  (2, 1, '192.168.1.254', 'static', 0, 'The modem itself (the gateway)'),
  (3, 1, '192.168.1.189', 'dhcp', 1, 'Reserved on the modem so Pi-hole keeps its address'),
  (4, 1, '192.168.1.126', 'dhcp', 0, NULL),
  (5, 1, '192.168.1.50', 'static', 0, 'Address read from the device list on the modem'),
  (6, 1, '192.168.1.223', 'dhcp', 0, NULL),
  (7, 1, '192.168.1.60', 'static', 0, 'Address read from the device list on the modem'),
  (8, 1, '192.168.1.55', 'static', 0, NULL),
  (9, 1, '192.168.1.40', 'static', 0, 'Home-side address of the firewall'),
  (11, 1, '192.168.1.45', 'static', 0, 'Outside the DHCP pool on the modem, so no reservation needed');

INSERT INTO addresses (host_id, network_id, ip_address, assignment, reserved, notes) VALUES
  (9, 2, '10.10.10.1', 'static', 0, 'Lab-side address of the firewall (the lab gateway)'),
  (10, 2, '10.10.10.138', 'dhcp', 0, 'Last address seen; handed out by OPNsense'),
  (3, 3, '10.77.0.1', 'static', 0, 'WireGuard address of the Pi');
```

Text and `ENUM` values are in single quotes. Numbers and `NULL` are not. `host_id` and `network_id` are the numbers from the other tables. A single apostrophe inside text would end the text early, which is why the notes avoid them.

## 8. Reading the data (the queries)

```sql
-- Readable list: names instead of ids (two JOINs), sorted
SELECT hosts.name AS host, networks.name AS network, ip_address, assignment, reserved
FROM addresses
JOIN hosts ON addresses.host_id = hosts.host_id
JOIN networks ON addresses.network_id = networks.network_id
ORDER BY networks.name, ip_address;

-- Fixed addresses inside a DHCP pool
SELECT hosts.name AS host, networks.name AS network, ip_address, networks.dhcp_start, networks.dhcp_end, reserved
FROM addresses
JOIN hosts ON addresses.host_id = hosts.host_id
JOIN networks ON addresses.network_id = networks.network_id
WHERE assignment = 'static' AND ip_address BETWEEN networks.dhcp_start AND networks.dhcp_end
ORDER BY networks.name, ip_address;

-- The gap finder: the same query with   AND reserved = 0   added to the WHERE
-- (answer today: Empty set)

-- Totals
SELECT COUNT(*) FROM hosts;        -- 11
SELECT COUNT(*) FROM addresses;    -- 13
SELECT SUM(ram_mb) AS vm_ram_mb FROM hosts WHERE kind = 'vm';   -- 28672 (28 GiB)

-- Machines per network
SELECT networks.name AS network, COUNT(DISTINCT host_id) AS machines
FROM addresses
JOIN networks ON addresses.network_id = networks.network_id
GROUP BY networks.name;            -- home 10, lab 2, wireguard 1
```

`JOIN ... ON a.col = b.col` combines tables through the foreign keys. `WHERE` filters, `BETWEEN` tests a range, `ORDER BY` sorts, `GROUP BY` groups for counting, and `AS` labels a column.

## 9. Proving the rules

```sql
START TRANSACTION;
UPDATE addresses SET reserved = 0 WHERE address_id = 1;
-- (run the gap finder: it now catches pve at 192.168.1.100)
ROLLBACK;
```

A transaction is a safety net: nothing is final until `COMMIT`, and `ROLLBACK` undoes everything since `START TRANSACTION`. `UPDATE` and `DELETE` must always have a `WHERE`.

| Test (each breaks exactly one rule) | Error MariaDB gave |
|---|---|
| `INSERT INTO addresses (host_id, network_id, ip_address, assignment, reserved, notes) VALUES (11, 1, '192.168.1.100', 'static', 0, NULL);` | `ERROR 1062 (23000): Duplicate entry '1-192.168.1.100' for key 'network_id'` |
| `... VALUES (99, 1, '192.168.1.200', 'static', 0, NULL);` | `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (... addresses_ibfk_1 ...)` |
| `INSERT INTO hosts (name, kind, os, ram_mb, disk_gb, role) VALUES ('test01', 'router', NULL, NULL, NULL, NULL);` | `ERROR 1265 (01000): Data truncated for column 'kind' at row 1` |
| `DELETE FROM hosts WHERE host_id = 9;` | `ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (... addresses_ibfk_1 ...)` |

Failed inserts still use up `AUTO_INCREMENT` numbers, so ids have gaps.

## 10. Accounts and permissions

```sql
CREATE USER 'lab_admin'@'localhost' IDENTIFIED BY 'PASSWORD_HERE';
CREATE USER 'lab_report'@'localhost' IDENTIFIED BY 'PASSWORD_HERE';
GRANT SELECT ON lab_inventory.* TO 'lab_report'@'localhost';
GRANT ALL PRIVILEGES ON lab_inventory.* TO 'lab_admin'@'localhost';
```

| Command | What it does |
|---|---|
| `SELECT user, host FROM mysql.user;` | Lists all accounts. Never select the password column. |
| `SHOW GRANTS FOR 'lab_report'@'localhost';` | Shows what an account may do. The first line can contain a password hash, so keep it out of anything public. |
| `SELECT CURRENT_USER();` | Shows which account this session is logged in as. |
| `SHOW DATABASES;` (as `lab_admin`) | Lists only `information_schema` and `lab_inventory`. |
| `UPDATE hosts SET role = 'test' WHERE host_id = 99;` (as `lab_report`) | Refused: `ERROR 1142 (42000): UPDATE command denied ...` |

Account names are `'name'@'host'`. Without `@'localhost'`, MariaDB would create a `'%'` account (any host). `GRANT` takes effect at once, so `FLUSH PRIVILEGES` is not needed.

## 11. Backup, copy off the machine, restore test

| Where | Command | What it does |
|---|---|---|
| db01 shell | `mkdir -m 700 ~/backups` | Makes a backup folder only the owner can open. |
| db01 shell | `ls -ld ~/backups` | Checks it exists and its permissions (`drwx------`). |
| db01 shell | `mariadb-dump -u lab_admin -p --single-transaction lab_inventory > ~/backups/lab_inventory_first.sql` | Writes the whole database (structure and data) as SQL text. `--single-transaction` gives one consistent moment without locking. |
| db01 shell | `grep -n "CREATE TABLE" ~/backups/lab_inventory_first.sql` | Shows the backup holds the rebuild instructions (3 tables). |
| db01 shell | `grep -c "INSERT INTO" ~/backups/lab_inventory_first.sql` | Counts the data lines (3, one per table). |
| PC Command Prompt | `mkdir "%USERPROFILE%\homelab-backups"` | Makes the backup folder on the PC. |
| PC Command Prompt | `scp labadmin@192.168.1.45:backups/lab_inventory_first.sql "%USERPROFILE%\homelab-backups\lab_inventory_first.sql"` | Copies the backup to the PC. |
| PC Command Prompt | `dir "%USERPROFILE%\homelab-backups"` | Checks the copy arrived with the same size. |
| MariaDB client (root) | `CREATE DATABASE lab_restore_test CHARACTER SET utf8mb4;` | An empty scratch database for the restore test. |
| db01 shell | `sudo mariadb lab_restore_test < ~/backups/lab_inventory_first.sql` | Replays the backup into the scratch database. `<` feeds a file in. The database name must be the scratch one. |
| MariaDB client | `SHOW TABLES;` and three `SELECT COUNT(*) FROM ...;` | Checked 3 tables and 13, 11 and 3 rows, the same as the real database. |
| MariaDB client | `SHOW CREATE TABLE addresses\G` | Checked the `UNIQUE` rule and both foreign keys came back. |
| MariaDB client (root) | `DROP DATABASE lab_restore_test;` | Deletes the scratch database (permanently; never the real name). |
| db01 shell | `mariadb-dump -u lab_admin -p --single-transaction lab_inventory > ~/backups/lab_inventory_$(date +%F).sql` | The second backup, with today's date in the name. |
| db01 shell | `grep -n "idx_ip_address" ~/backups/lab_inventory_$(date +%F).sql` | Shows the new index is in the backup. |
| db01 shell | `ls -l ~/backups` | Lists the backups and their sizes. |

The backup holds tables, rules and rows. It does **not** hold the accounts and permissions, so those are rebuilt with the statements in section 10.

## 12. Proving the database port is closed (PC Command Prompt)

```
powershell -NoProfile -Command "Test-NetConnection -ComputerName 192.168.1.45 -Port 22"
powershell -NoProfile -Command "Test-NetConnection -ComputerName 192.168.1.45 -Port 3306"
```

Port 22 (SSH) answered `TcpTestSucceeded : True` (the control test). Port 3306 (MariaDB) gave `TCP connect to (192.168.1.45 : 3306) failed` and `TcpTestSucceeded : False`.

## 13. Performance checks

```sql
EXPLAIN SELECT * FROM addresses WHERE network_id = 1 AND ip_address = '192.168.1.100';  -- const, key network_id, 1 row
EXPLAIN SELECT * FROM addresses WHERE host_id = 9;                                      -- ref, key host_id, 2 rows
EXPLAIN SELECT * FROM addresses WHERE ip_address = '192.168.1.100';                     -- ALL, no key (full scan)

CREATE INDEX idx_ip_address ON addresses (ip_address);

EXPLAIN SELECT * FROM addresses WHERE ip_address = '192.168.1.100';                     -- ref, key idx_ip_address, 1 row

SHOW INDEX FROM addresses;
ANALYZE TABLE addresses;
SELECT COUNT(DISTINCT network_id) AS networks_used, COUNT(DISTINCT host_id) AS hosts_used FROM addresses;   -- 3 and 11
```

`EXPLAIN` in front of a `SELECT` shows the plan instead of running it (`type` is how rows are found, `key` is which index, `rows` is an estimate). The `UNIQUE` index starts with `network_id`, so it cannot serve a search on `ip_address` alone, which is why the extra index was added. `Cardinality` in `SHOW INDEX` is an estimate: it said 6 and 13 for `network_id` and `host_id` before and after `ANALYZE TABLE`, while the exact counts are 3 and 11.

## 14. Proxmox snapshots taken (web page, not commands)

| Name | When |
|---|---|
| `after_install` | Fresh Ubuntu install, static address, SSH works |
| `after_update` | After the 33 package updates |
| `before_mariadb` | Firewall on, before installing MariaDB |
| `after_mariadb` | MariaDB installed and secured |
| `after_data_load` | Tables built and data loaded |
| `after_accounts_backup` | Accounts created, first backup made and restore tested |
| `after_index` | Extra index added, second backup made and copied to the PC |

Snapshots live on the same drive as the VM, so they are rollback points, not backups. The real backup is the copy on the PC.
