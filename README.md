# SysAdmin Pocket Series: ชุดคำสั่งและไฟล์ประกอบหนังสือ

ไฟล์ประกอบหนังสือชุด SysAdmin Pocket Series โดย ดร.อาณัติ รัตนถิรกุล (อ.หมวกแดง) สำนักพิมพ์ SysAdmin Knowledge Press
แต่ละเล่มมีโฟลเดอร์ของตัวเอง ภายในมีคำสั่งทุกบรรทัดในเล่ม ไฟล์ตั้งค่า และสคริปต์ เรียงตามบทเดียวกับหนังสือ
ตอนนี้ดาวน์โหลดได้ 17 จาก 17 เล่ม

## รายชื่อเล่ม

| เล่ม | ชื่อเรื่อง | โฟลเดอร์ | สถานะ |
|---|---|---|---|
| M01 | Linux Server Essentials: คู่มือติดตั้งและบริหารเซิร์ฟเวอร์ Linux ฉบับลงมือปฏิบัติจริง | [`M01-Linux-Server-Essentials/`](M01-Linux-Server-Essentials/) | ดาวน์โหลดได้ |
| M02 | Network & Firewall Essentials: ตั้งเครือข่ายให้ปลอดภัย | [`M02-Network-Firewall-Essentials/`](M02-Network-Firewall-Essentials/) | ดาวน์โหลดได้ |
| M03 | Shell Script Automation: เปลี่ยนงานซ้ำ ๆ เป็นระบบอัตโนมัติ | [`M03-Shell-Script-Automation/`](M03-Shell-Script-Automation/) | ดาวน์โหลดได้ |
| M04 | Python for SysAdmin: สร้างเครื่องมือดูแลระบบด้วยตนเอง | [`M04-Python-for-SysAdmin/`](M04-Python-for-SysAdmin/) | ดาวน์โหลดได้ |
| M05 | Apache & Nginx Web Server: บริหารหลายเว็บไซต์บนเซิร์ฟเวอร์เดียว | [`M05-Web-Server-Apache-Nginx/`](M05-Web-Server-Apache-Nginx/) | ดาวน์โหลดได้ |
| M06 | Docker & Container Essentials: Deploy ระบบด้วย Container | [`M06-Docker-Container-Essentials/`](M06-Docker-Container-Essentials/) | ดาวน์โหลดได้ |
| M07 | MariaDB & PostgreSQL Database Server: ฐานข้อมูลพร้อมใช้งานจริง | [`M07-Database-Server-MySQL-PostgreSQL/`](M07-Database-Server-MySQL-PostgreSQL/) | ดาวน์โหลดได้ |
| M08 | DNS & Essential Network Services: บริการเครือข่ายของสำนักงาน | [`M08-DNS-Essential-Network-Services/`](M08-DNS-Essential-Network-Services/) | ดาวน์โหลดได้ |
| M09 | WireGuard & OpenVPN Server: เชื่อมต่อผู้ใช้และสาขาองค์กรอย่างปลอดภัย | [`M09-VPN-Server-WireGuard-OpenVPN/`](M09-VPN-Server-WireGuard-OpenVPN/) | ดาวน์โหลดได้ |
| M10 | SSL & Security Hardening: ลดช่องโหว่ ยกระดับความปลอดภัยเซิร์ฟเวอร์ | [`M10-SSL-Security-Hardening/`](M10-SSL-Security-Hardening/) | ดาวน์โหลดได้ |
| M11 | Proxmox VE: สร้างเซิร์ฟเวอร์เสมือนและ Virtual Lab | [`M11-Proxmox-VE-Virtualization/`](M11-Proxmox-VE-Virtualization/) | ดาวน์โหลดได้ |
| M12 | CI/CD & Git Essentials: Deploy อัตโนมัติจาก Git | [`M12-CICD-Git-Essentials/`](M12-CICD-Git-Essentials/) | ดาวน์โหลดได้ |
| M13 | Postfix & Dovecot Mail Server: สร้างระบบอีเมลองค์กรบนโดเมนของตนเอง | [`M13-Mail-Server-Postfix-Dovecot/`](M13-Mail-Server-Postfix-Dovecot/) | ดาวน์โหลดได้ |
| M14 | Grafana & Prometheus Monitoring: เฝ้าระวังระบบและแจ้งเตือนอัตโนมัติ | [`M14-Monitoring-Grafana-Prometheus/`](M14-Monitoring-Grafana-Prometheus/) | ดาวน์โหลดได้ |
| M15 | Ansible Automation: บริหารหลายเซิร์ฟเวอร์ด้วยคำสั่งเดียว | [`M15-Ansible-Automation/`](M15-Ansible-Automation/) | ดาวน์โหลดได้ |
| M16 | Reverse Proxy & Load Balancer: กระจายโหลด ลดความเสี่ยงระบบล่ม | [`M16-Reverse-Proxy-Load-Balancer/`](M16-Reverse-Proxy-Load-Balancer/) | ดาวน์โหลดได้ |
| M17 | Backup & Disaster Recovery: สำรองข้อมูลอัตโนมัติ กู้คืนระบบได้จริง | [`M17-Backup-Disaster-Recovery/`](M17-Backup-Disaster-Recovery/) | ดาวน์โหลดได้ |

## วิธีดาวน์โหลด

**ทั้งชุด** กดปุ่ม Code แล้วเลือก Download ZIP หรือใช้ git

```
git clone https://github.com/arnutkmitl/sysadmin-series.git
```

**เฉพาะเล่มเดียว** ใช้ sparse checkout ของ git ตัวอย่างนี้ดึงเฉพาะเล่ม M02

```
git clone --filter=blob:none --sparse https://github.com/arnutkmitl/sysadmin-series.git
cd sysadmin-series
git sparse-checkout set M02-Network-Firewall-Essentials
```

เมื่อเล่มใหม่ออก ให้เพิ่มชื่อโฟลเดอร์ต่อท้ายคำสั่งเดิม เช่น `git sparse-checkout add M05-Web-Server-Apache-Nginx` แล้วสั่ง `git pull` เพื่อรับไฟล์ที่แก้ไขล่าสุด

**ไฟล์เดียว** เปิดไฟล์บนเว็บ GitHub แล้วกดปุ่ม Download raw file หรือ Copy raw file

## ก่อนใช้งาน

- ไฟล์ในโฟลเดอร์ `linux/` และ `windows/` ของแต่ละเล่มเป็นไฟล์รวมคำสั่ง ไม่ใช่สคริปต์ ให้คัดลอกไปรันทีละคำสั่งพร้อมอ่านคำอธิบายในหนังสือ
- คำสั่งที่มี ⚠️ กำกับอาจลบข้อมูล ตัดการเชื่อมต่อ หรือทำให้เข้าเครื่องไม่ได้ อ่านคำเตือนก่อนรันทุกครั้ง
- ทดลองใน VM ที่ถ่าย snapshot ไว้ก่อนใช้กับเครื่องจริง
- README ในโฟลเดอร์ของแต่ละเล่มบอกค่าที่ต้องเปลี่ยนให้ตรงเครื่องของคุณ

## แจ้งปัญหา

พบคำสั่งที่ใช้ไม่ได้หรือผลไม่ตรงกับในเล่ม แจ้งได้ที่ [Issues](https://github.com/arnutkmitl/sysadmin-series/issues) ระบุเล่ม บท และรุ่นของระบบปฏิบัติการที่ใช้
