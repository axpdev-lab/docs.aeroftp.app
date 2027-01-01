# SFTP

> SFTP is a file protocol that runs as a subsystem inside one SSH connection. It is not FTP, and it is not the legacy [SCP](/protocols/scp) protocol. The IETF Secure Shell working group drafted it from 2001. The version almost every client implements is version 3, and it was never published as an RFC. The protocol grew out of Tatu Ylönen's SSH (1995) and the later secsh drafts. OpenSSH made version 3 the common dialect.
>
> After the SSH login, the client opens an `sftp` subsystem channel. Listings, reads, and writes are binary packets on that one channel. AeroFTP 4.3.1 uses `russh` 0.67.1 and `russh-sftp` 4.0.0. Login starts with `none`, then the password or the key. If the server has no SFTP subsystem, the same connection can continue over SCP unless the profile turns that off.

SFTP is the recommended protocol for a Linux server, a Unix host, or a NAS that runs an SSH daemon. Commands and data share one encrypted connection, so there is no second port to open in the firewall.

AeroFTP's client supports current key exchange, host-key verification, and streaming transfers with no file-size limit of its own.

## Key Exchange and Host Keys

AeroFTP offers post-quantum hybrid key exchange first, so a server that supports one never settles for a classical exchange. Since AeroFTP 4.2.9 the order is:

1. `mlkem768x25519-sha256` (ML-KEM hybrid, OpenSSH 9.9 and later)
1. `sntrup761x25519-sha512` and `sntrup761x25519-sha512@openssh.com` (Streamlined NTRU Prime hybrid, OpenSSH 9.0 to 9.8)
1. `curve25519-sha256` and `curve25519-sha256@libssh.org`
1. `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`
1. `diffie-hellman-group-exchange-sha256`, then the fixed groups 18, 17, 16, 15 and 14 (SHA-2 only)

A server that offers neither hybrid gets the first exchange in this list that it also supports: curve25519 when it has it, otherwise ECDH or Diffie-Hellman. Host keys are accepted in this order: Ed25519, ECDSA (P-256, P-384, P-521), RSA with SHA-2 (`rsa-sha2-512`, `rsa-sha2-256`), the ML-DSA hybrids `ssh-mldsa44-ed25519` and `ssh-mldsa87-p384`, and last the legacy `ssh-rsa` (SHA-1 signatures), chosen only when the server offers nothing else. Ciphers are ChaCha20-Poly1305, AES-256-GCM and AES-CTR (256, 192 and 128 bits).

## Connection Settings

![SFTP connection dialog with key file option](/images/sftp-connection.png)
<!-- SCREENSHOT: SFTP connection fields showing Host, Port (22), Username, Password, and the Private Key file selector with a "Browse" button. -->

| Field | Value | Notes |
| ----- | ----- | ----- |
| Host | Server hostname or IP | e.g. `myserver.com` or `192.168.1.50` |
| Port | `22` | Default SSH port; some NAS devices use `2222` |
| Username | Your SSH username | Often `root`, your system user, or a NAS admin account |
| Password | Your SSH password | Optional if using key-based authentication |
| Private Key | Path to SSH private key file | Supports RSA, Ed25519, ECDSA formats |

## Authentication Methods

AeroFTP supports two authentication methods, attempted in order of priority:

### 1. Key-Based Authentication (Recommended)

If a private key path is provided, AeroFTP uses it to authenticate. This is the most secure method and is standard practice for production servers.

- **Supported key types**: Ed25519, RSA (2048/4096-bit), ECDSA (P-256, P-384)
- **Passphrase-protected keys**: Fully supported. AeroFTP prompts for the passphrase when the key is loaded.
- **Key file formats**: OpenSSH format (`-----BEGIN OPENSSH PRIVATE KEY-----`) and PEM format are both accepted.

> **Recommendation**: Ed25519 keys are preferred over RSA for both security and performance. Generate one with: `ssh-keygen -t ed25519 -C "your@email.com"`. Some services do not accept Ed25519 keys: Azure Blob Storage, for example, takes only RSA (at least 2048 bits) and ECDSA keys.

### 2. Password Authentication

Standard username and password login. When the server asks for it through `keyboard-interactive`, AeroFTP answers with the same password, alone or after the key. The password is transmitted over the encrypted SSH channel, so it is never exposed on the network. However, key-based authentication is preferred because it eliminates the risk of brute-force attacks.

## TOFU Host Key Verification

On the first connection to a new server, AeroFTP displays a **Trust On First Use** (TOFU) dialog modeled after PuTTY's host key verification prompt.

![TOFU host key verification dialog](/images/sftp-tofu.png)
<!-- SCREENSHOT: The host key verification dialog showing the server hostname, key algorithm (e.g. Ed25519), SHA-256 fingerprint, and Accept/Reject buttons. The dialog should show the MITM warning text. -->

The dialog displays:

- **Server hostname and port**: So you can verify you are connecting to the intended host.
- **Key algorithm**: Ed25519, RSA, or ECDSA.
- **SHA-256 fingerprint**: The cryptographic hash of the server's public key, shown in the OpenSSH form `SHA256:` followed by base64. You can compare it with the fingerprint shown by `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server.
- **MITM warning**: A clear explanation that accepting an unverified key carries risk.

Once you accept the host key, AeroFTP stores it locally. On all subsequent connections:

- If the server presents the **same key**, the connection proceeds silently.
- If the server presents a **different key**, AeroFTP displays a prominent warning indicating a potential man-in-the-middle attack. You must explicitly accept the new key before connecting.

This behavior mirrors how OpenSSH's `known_hosts` file works, but with a graphical interface instead of a terminal prompt.

## Symlink Directory Detection

AeroFTP follows symbolic links and correctly identifies symlinked directories. When listing a directory, AeroFTP calls `sftp.metadata()` on each symlink target to determine whether it points to a file or a directory.

This is critical for NAS devices that use symlinks extensively:

- **Synology DiskStation**: Shared folders under `/volume1/` are often symlinked from user home directories.
- **WD MyCloud**: Network shares may appear as symlinks in the SFTP filesystem.
- **QNAP**: Similar symlink patterns for shared folders.

Without symlink resolution, directories would appear as files and could not be browsed. AeroFTP handles this transparently.

Since AeroFTP 4.3.0 a link to a file shows the size and the date of the file it points to, so the first sync after the update may transfer such files once more. AeroCloud does not follow links to folders on the server.

## File Permissions

AeroFTP displays full Unix file permissions in the **PERMS** column of the file list:

- Permissions are shown in the standard `rwxrwxrwx` format (owner / group / others).
- The PERMS column is sortable and responsive -- it hides on narrow viewports to save space.
- Permission values are read directly from the SFTP server's file attributes.

To change them, open the permissions dialog of the file or folder. For anything `chmod` alone does not cover, such as the owner, use the [SSH shell](/features/terminal#open-the-ssh-shell-of-a-server) of the server, one click away on the **SSH** button.

## Large File Transfers

SFTP transfers are fully streaming -- files are read and written in chunks without loading the entire file into memory. There is no practical file size limit beyond what the server's filesystem supports.

- **Downloads**: Data is streamed from the server and written to disk in chunks.
- **Uploads**: Data is read from disk and streamed to the server.
- **Resume**: If a transfer is interrupted, AeroFTP can continue where it stopped. An upload continues only when the part on the server is provably the beginning of the same file: see [Resuming uploads](/features/aerosync#resuming-uploads).

## CLI Usage

Use a saved SFTP profile so its password or SSH-key configuration is resolved by the backend. The remote host-key verification policy still applies.

```bash
aeroftp-cli ls --profile "My SFTP" /home/user/ --json
aeroftp-cli get --profile "My SFTP" /var/log/syslog ./syslog
aeroftp-cli put --profile "My SFTP" ./report.pdf /home/user/docs/report.pdf
aeroftp-cli tree --profile "My SFTP" /var/www/ -d 3
aeroftp-cli sync --profile "My SFTP" ./website/ /var/www/html/ --direction upload --dry-run --json
```

Review the plan before executing. See [CLI commands](/cli/commands) for connection flags and [Delta Sync](/features/delta-sync) for rsync eligibility.

## Common Issues

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Connection refused` | SSH daemon not running or wrong port | Verify `sshd` is running; check the port with `ss -tlnp \| grep ssh` |
| `Permission denied (publickey)` | Key not authorized on server | Add your public key to `~/.ssh/authorized_keys` on the server |
| `Permission denied (password)` | Password auth disabled on server | Enable `PasswordAuthentication yes` in `/etc/ssh/sshd_config`, or use a key |
| `Host key changed` warning | Server was reinstalled or key rotated | Verify the new fingerprint with the server admin, then accept |
| Symlinked directories show as files | Rare; metadata call failed | Check that the SSH user has read permission on the symlink target |
| Slow directory listings | Server under load or high latency | SFTP lists sequentially; consider reducing directory sizes |
| NAS uses non-standard port | Synology defaults to `22`, some use `2222` | Check your NAS admin panel for the SSH port setting |

## Tips

- For NAS devices, always verify the SSH port in the NAS administration interface. Synology uses port 22 by default, but this can be changed.
- Ed25519 keys are recommended over RSA for both security and connection speed.
- SFTP is the best protocol for AeroSync when connecting to self-hosted servers, as it provides encryption, reliable file metadata (size, mtime, permissions), and transfer resumption.
- If you see "Permission denied" errors, verify that the SSH user has read/write access to the target directory with `ls -la` on the server.
