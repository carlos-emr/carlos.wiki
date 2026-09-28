# Requirements and compatibility

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Set aside time to check the host before installing anything. A wrong operating system, missing package source, or too little storage is much easier to correct before the installer has changed the machine. This page collects the requirements you and the clinic should agree on, then points to the package guide for the exact release details.

## Choose an environment

The Debian package guide for this release targets Ubuntu 26.04 LTS on amd64. It uses OpenJDK 25, MariaDB 11.8, nginx, and a private Tomcat 11 instance. Do not install the separate `tomcat11` service package alongside CARLOS. For a single server, the project suggests at least four CPU cores, 8 GB RAM, and disk sized for the database, documents, and backups; 50 GB free is a starting point, not a capacity guarantee.

The administrator needs root access for installation. Enable Ubuntu's `universe` component and update package lists before installing. Plan DNS, clinic access to HTTPS port 443, administrator SSH access, and port 80 if using Let's Encrypt. Confirm that document storage and backup storage have room to grow. If the clinic is moving existing data, plan that work separately from installing an empty system.

## Check the release you have

Use the [release page](https://github.com/carlos-emr/carlos/releases) and the application's About page to identify the exact build. Requirements for another release or deployment method may differ. The [package installation guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/install-deb.md) is the source for package and host requirements.

Record what you checked and the result. That short record helps the next person distinguish an installation problem from a host that never met the requirements. If this is a move from an existing system, also write down who owns the migration and how the clinic will confirm the transferred records.

## Related pages

[Server basics](Server-basics) · [Installation and deployment](Installation-and-deployment) · [Release notes](Release-notes)
