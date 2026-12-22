# Useful Commands

## 1. เปิดโปรแกรม Bomb Lab

```bash
gdb ./bomb/bomb
```

## 2. คำสั่ง GDB

| Command | Description |
|---|---|
| `disassemble phase_1` | ดู Assembly ของ Phase 1 |
| `break phase_1` | ตั้งจุดหยุดโปรแกรม |
| `run` | เริ่มโปรแกรม |
| `info registers` | ดูค่า Registers |
| `x/s ADDRESS` | ดู String ใน Memory |
| `layout asm` | แสดง Assembly ใน GDB |

## 3. คำสั่ง Git

```bash
git status
git add .
git commit -m "Update README"
git push
```

## 4. ดูประวัติ Commit

```bash
git log --oneline
```