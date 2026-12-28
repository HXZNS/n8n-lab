# n8n-lab: n8n บน Docker
- workflow อยู่ใน workflows/ เป็น JSON
- แก้แล้ว: ทดสอบใน n8n → export
→ ตรวจ git diff
- ห้ามอ่านหรือแก้.env
- ห้ามใส่ credentials ใน JSON
- ทุกงานผ่าน branch + PR
- ห้าม docker compose down -v