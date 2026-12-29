# X2 HLS Project — แพ็กเกจติดตั้ง VPS ใหม่

แพ็กเกจนี้เป็นซอร์สปัจจุบันของโปรเจกต์เว็บ HLS พร้อมหน้าเว็บทั้งหมด, HLS Manager, Admin Dashboard, Admin API, Nginx template และ systemd services

## สิ่งที่รวมอยู่

- `var/www/html/index.html` — หน้าเว็บหลัก
- `var/www/html/hls-queue.html` — หน้าคิว HLS แบบเรียลไทม์
- `var/www/html/admin/index.html` — Admin Dashboard
- `var/www/html/live-playlist.m3u` — Playlist HLS
- `var/www/hls/streams.json` — สถานะปัจจุบันเริ่มต้น
- `var/www/hls/history.json` — ประวัติเริ่มต้น
- `usr/local/bin/hls-manager.py` — ดึง API, ตรวจ RTMP/HLS และสร้าง Playlist
- `usr/local/bin/x2-admin-api.py` — Admin API และนับผู้ชม
- `etc/nginx/sites-available/x2-template.conf` — Nginx template สำหรับเปลี่ยนโดเมน
- `etc/systemd/system/` — services ของระบบ
- `install.sh` — ตัวติดตั้งอัตโนมัติ

ไม่รวมไฟล์ HLS segment `.ts` ที่กำลังเล่นอยู่ เพราะเป็นไฟล์ชั่วคราวและไม่ควรย้ายไป VPS ใหม่

## ความสามารถปัจจุบัน

- API ต้นทาง: `https://all.x-omgvip.online/api/public/streams`
- ดึงรายการ API อัตโนมัติทุก 20 วินาที
- กรองรายการที่ซ้ำกับฐานข้อมูล1 ออกทั้งหมด:
  `https://omgvip.online/live-playlist.m3u`
- ใช้ชื่อ VJ จาก `vjName`
- ใช้รูป VJ จาก `vjAvatarUrl`
- สร้าง URL HLS ตามโดเมนใหม่ที่ติดตั้ง
- รองรับสูงสุด 30 ห้อง
- สร้าง `live-playlist.m3u` อัตโนมัติ โดยใช้ลำดับจาก API

## วิธีติดตั้งแบบอัตโนมัติ

1. อัปโหลดและแตกไฟล์บน VPS ใหม่:

```bash
tar -xzf x2-project-export-portable.tar.gz
cd x2-project-export-portable
```

2. ตรวจสอบ DNS ก่อนติดตั้ง โดยสร้าง A record:

```text
โดเมนใหม่ -> IP ใหม่ของ VPS
```

3. รันตัวติดตั้ง โดยส่งโดเมนเป็น argument:

```bash
sudo bash install.sh stream.example.com
```

ตัวติดตั้งจะถามชื่อผู้ใช้และรหัสผ่าน Admin ใหม่ จากนั้นจะติดตั้ง Nginx, FFmpeg, Python, Certbot, คัดลอกเว็บ, ติดตั้ง services และสร้าง Basic Auth ใหม่ให้โดยไม่ใช้รหัสผ่านจากเครื่องเก่า

ถ้าไม่ส่งโดเมน ตัวติดตั้งจะถามแบบโต้ตอบ:

```bash
sudo bash install.sh
```

## เปิด HTTPS

หลัง A record ของโดเมนชี้มายัง IP ใหม่แล้ว และเปิดพอร์ต 80/443 ใน Firewall ให้รัน:

```bash
sudo certbot --nginx --redirect -d stream.example.com
```

หากต้องการใช้อีเมลสำหรับแจ้งเตือนการต่ออายุ:

```bash
sudo certbot --nginx --redirect -d stream.example.com -m admin@example.com --agree-tos
```

## ตรวจสอบหลังติดตั้ง

```bash
sudo systemctl status nginx --no-pager
sudo systemctl status x2-admin-api.service --no-pager
sudo systemctl status x2-hls-manager.service --no-pager
sudo journalctl -u x2-hls-manager.service -n 80 --no-pager
```

URL หลังติดตั้ง:

```text
เว็บ:     https://โดเมนใหม่/
Admin:    https://โดเมนใหม่/admin/
Playlist: https://โดเมนใหม่/live-playlist.m3u
คิว HLS:  https://โดเมนใหม่/hls-queue.html
```

## ไฟล์สำคัญบน VPS ใหม่

```text
/var/www/hls/history.json
/var/www/hls/streams.json
/var/www/html/live-playlist.m3u
/usr/local/bin/hls-manager.py
/usr/local/bin/x2-admin-api.py
/var/log/nginx/access.log
```

## หมายเหตุความปลอดภัย

- ตั้งรหัสผ่าน Admin ใหม่ระหว่างติดตั้ง อย่าใช้รหัสผ่านที่ส่งผ่านแชตหรืออยู่ในเครื่องเก่า
- ตรวจสอบ DNS และ Firewall ก่อนออกใบรับรอง SSL
- ตัวติดตั้งจะสำรองไฟล์เดิมไว้ใน `/root/x2-backup-*` หากพบไฟล์เดิม
- หากเปลี่ยน API หรือฐานข้อมูล1 ให้แก้ค่าคงที่ใน `hls-manager.py` และ Nginx template ก่อนติดตั้ง
