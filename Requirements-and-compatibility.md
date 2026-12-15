# Requirements and compatibility

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Check the host before downloading packages. The 2026.08 Debian installation runs on **Ubuntu 26.04 LTS, amd64**. CARLOS brings its own private Tomcat service and eForm rendering browser; the operator supplies a suitable server, network route, site name, and backup destination. The [package guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#requirements) remains the authority for a particular release asset.

## Check the machine

For a dedicated single server, begin with at least **four CPU cores, 8 GB RAM, and 50 GB free disk space**. These are starting figures, not a guarantee: the database, uploaded documents, and the local backup tier grow with use. The installer suggests a Java heap based on available RAM, from 2 GB to 8 GB; MariaDB and the operating system still need memory outside that heap.

Run these on the server you intend to use:

```bash
cat /etc/os-release
dpkg --print-architecture
nproc
free -h
df -h /var /usr
```

Look for Ubuntu 26.04, `amd64`, at least four available CPU cores, and the planned memory and storage. If `/var` is on its own filesystem, the free space shown there matters more than free space elsewhere: CARLOS data and its default local backups live under `/var`. Record the result so another operator can distinguish a later growth problem from a host that was undersized at installation.

## Check package sources and services

The server needs root or `sudo` access during installation and current Ubuntu package lists. Enable the Ubuntu `universe` component if it is not already available. Four package dependencies, including Tomcat libraries and ModSecurity components, come from it. After updating package lists, these checks should show installable candidates rather than `(none)`:

```bash
sudo apt update
apt-cache policy tomcat11-common libtomcat11-java modsecurity-crs libnginx-mod-http-modsecurity
```

![Ubuntu policy output with the required Tomcat version from resolute-updates and resolute-security in universe](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tomcat.png)

*Read the Candidate lines. The original release pocket in this example offers only 11.0.18. Both libraries need at least `11.0.27~us1-0ubuntu1~26.04.1`.*

If the candidates are missing, check the Ubuntu software sources for `universe` and the `resolute-updates` and `resolute-security` suites. On a standard Ubuntu host with only `universe` missing, run the following. Managed mirrors may require the mirror administrator to enable these packages.

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update
apt-cache policy tomcat11-common libtomcat11-java modsecurity-crs libnginx-mod-http-modsecurity
```

If the candidate remains too old, confirm the mirror carries current security and update packages before proceeding. Do **not** install Ubuntu's `tomcat11` service package. CARLOS depends on the Tomcat libraries but starts a separate, private instance behind nginx. The distribution service would listen on its own port and is declared as a package conflict. If the host already runs another application on that service, give CARLOS a dedicated host rather than asking apt to remove it without understanding the other application.

## Check access and choose the site settings

Staff need an HTTPS route to port **443**. The operator needs SSH access to the host. If you choose Let's Encrypt, arrange a public DNS name that resolves to this server and allow inbound **80** for certificate issuance and renewal. The default self-signed certificate allows encrypted access while a trusted certificate is arranged, but browsers will warn about it. A site reached from outside the practice network should use its DNS name rather than a public IP address so requests match the packaged web application firewall rules.

Before the installer starts, decide the host name, listen address, certificate method, billing province, and whether this is an empty clinic system or a disposable evaluation system. The billing-province answer is different from the others: `on` and `bc` create different database structures, while `other` currently creates an Ontario structure and billing setup. **It cannot be changed in place after the database is populated.** The fictitious demonstration dataset is for an empty evaluation or development system, not a clinic system; the only supported way to remove it is to destroy and recreate that database.

Plan storage outside this machine for encrypted backups and keep a separate off-host copy of the backup password. If this server will receive existing patient records, plan the [migration and reconciliation](Data-import-and-export) as its own project. Installing a clean CARLOS database does not transfer records from another system.

## Continue

Once these checks and choices are recorded, follow [Install CARLOS on an Ubuntu server](Installation-and-deployment). For a local coding environment with fictional data, use [Development environment](Development-environment) instead.

## Related pages

[Server basics](Server-basics) · [Backups and recovery](Backups-and-recovery) · [Server security](Server-security)
