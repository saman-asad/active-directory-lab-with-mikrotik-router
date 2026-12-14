# BANK.LAB: Active Directory, DNS, DHCP & MikroTik Router Home Lab

A step-by-step guide to building a small **bank-style Windows domain at home** in VirtualBox, using real screenshots with numbered pointers.

You build a domain controller (**DC01**, Windows Server 2022), a client PC (**CLIENT01**, Windows 11 Pro) and a **MikroTik RouterOS router (RTR01)** that connects the branch network to the internet with NAT, just like a real bank branch. Then you do the jobs an IT help desk does every day: create users and groups, reset passwords, unlock accounts, push settings with Group Policy and add DNS records.

**[⬇ Download the guide (PDF)](../../releases/latest)**

![Guide cover](images/cover.png)

## What's inside

| Part | Topic |
|---|---|
| Start here | How to use the guide, lab overview, downloads, VirtualBox networking |
| 1–7 | Build DC01: VM, Windows Server install, activation, static IP, AD DS + DHCP roles, promotion to domain controller, DHCP scope |
| 8–9 | Build CLIENT01: Windows 11, RSAT tools, join the domain |
| 10–11 | OUs, users, a separate admin account, security groups |
| 12 | Help-desk basics: lockout policy, finding users, password resets, unlocking accounts |
| 13 | Group Policy: password policy, desktop wallpaper, logon banner |
| 14 | DNS records (reverse zone, A, PTR, CNAME), nslookup tests, DHCP reservation |
| Appendix A | MikroTik CHR router (RTR01): WAN/LAN interfaces, NAT, gateway, DNS forwarders and DHCP router option |

## Lab at a glance

![Lab topology](images/topology.png)

| Item | Value |
|---|---|
| Domain | `bank.lab` (NetBIOS `BANK`) |
| Network | `192.168.50.0/24` on VirtualBox Internal Network `ad-lab` |
| DC01 | `192.168.50.10` (static): AD DS, DNS, DHCP |
| DHCP pool | `192.168.50.100` – `192.168.50.200` |
| CLIENT01 | `192.168.50.150` (DHCP reservation) |
| RTR01 | `192.168.50.1`: MikroTik CHR router (NAT to the internet) |

### OU design

![OU design](images/outree.png)

## Skills you practise

- Installing and promoting a Windows Server domain controller
- Active Directory: OUs, users, groups, admin account separation
- DNS: forward and reverse zones, A, PTR, CNAME and SRV records
- DHCP: scopes, options, authorization and reservations
- Group Policy: password and lockout policy, user and computer GPOs
- Help-desk tasks: password resets, account unlocks, troubleshooting with `ipconfig` and `nslookup`
- MikroTik RouterOS: interfaces, IP addressing, DHCP client, NAT (masquerade) and SSH access
- Connecting a Windows domain to the internet: default gateway, DNS forwarders and DHCP option 003

## Sample pages

![Sample pages](images/pages.png)

## What you need

- A PC with **16 GB RAM** and about **80 GB** free disk space
- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Windows Server 2022 Evaluation](https://www.microsoft.com/evalcenter) (free for 180 days)
- [Windows 11 ISO](https://www.microsoft.com/software-download/windows11)
- [MikroTik CHR](https://mikrotik.com/download) for the router (Appendix A)

The guide uses one lab password, `A10a10a1@`, for every account. That is fine in a private lab. Never reuse passwords on real systems.

## Files

| File | What it is |
|---|---|
| `BANK-LAB-Home-Lab-Guide.pdf` | The full guide (67 pages) |
| `assets/bank-lab-wallpaper.jpg` | Wallpaper used in the Group Policy section |

## Note

`bank.lab` and all names in this lab are fictional. The lab is not connected to or endorsed by any real bank or company.

## License

[CC BY 4.0](LICENSE) © 2026 Saman Asad. You are free to use, share and adapt this guide, as long as you credit the author.

## How this guide was made

I built this lab myself and took every screenshot in this guide from my own setup. I also wrote parts of the text. AI was used only to lay out the PDF, polish the wording, and add a few tips and explanations here and there to save time.

## Author

**Saman Asad**
