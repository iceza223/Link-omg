คัดลอกsudo systemctl status nginx --no-pager
sudo systemctl status x2-admin-api.service --no-pager
sudo systemctl status x2-hls-manager.service --no-pager
sudo journalctl -u x2-hls-manager.service -n 80 --no-pager
URL หลังติดตั้ง:คัดลอกเว็บ:     https://โดเมนใหม่/
Admin:    https://โดเมนใหม่/admin/
Playlist: https://โดเมนใหม่/live-playlist.m3u
คิว HLS:  https://โดเมนใหม่/hls-queue.html
ไฟล์สำคัญบน VPS ใหม่คัดลอก/var/www/hls/history.json
/var/www/hls/streams.json
/var/www/html/live-playlist.m3u
/usr/local/bin/hls-manager.py
/usr/local/bin/x2-admin-api.py
/var/log/nginx/access.log
หมายเหตุความปลอดภัย•ตั้งรหัสผ่าน Admin ใหม่ระหว่างติดตั้ง อย่าใช้รหัสผ่านที่ส่งผ่านแชตหรืออยู่ในเครื่องเก่า•ตรวจสอบ DNS และ Firewall ก่อนออกใบรับรอง SSL•ตัวติดตั้งจะสำรองไฟล์เดิมไว้ใน /root/x2-backup-* หากพบไฟล์เดิม•หากเปลี่ยน API หรือฐานข้อมูล1 ให้แก้ค่าคงที่ใน hls-manager.py และ Nginx template ก่อนติดตั้ง
