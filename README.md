import time
from datetime import datetime

# Atur jadwal skincare (format 24 jam)
skincare_pagi = {"jam": 6, "menit": 0, "kegiatan": "Skincare pagi"}
skincare_malam = {"jam": 21, "menit": 0, "kegiatan": "Skincare malam"}

print("=== Program Pengingat Skincare Harian ===")
print("Pagi  :", f"{skincare_pagi['jam']:02d}:{skincare_pagi['menit']:02d}")
print("Malam :", f"{skincare_malam['jam']:02d}:{skincare_malam['menit']:02d}")
print("Program berjalan... jangan ditutup ya.\n")

# Supaya tidak muncul berkali-kali dalam 1 menit
sudah_diingatkan = {"pagi": False, "malam": False}

while True:
    now = datetime.now()
    jam = now.hour
    menit = now.minute

    # Pengingat pagi
    if jam == skincare_pagi["jam"] and menit == skincare_pagi["menit"]:
        if not sudah_diingatkan["pagi"]:
            print("\n⏰ WAKTUNYA SKINCARE PAGI!")
            for _ in range(5):
                print("\a")  # bunyi beep
                time.sleep(1)
            sudah_diingatkan["pagi"] = True
    else:
        sudah_diingatkan["pagi"] = False

    # Pengingat malam
    if jam == skincare_malam["jam"] and menit == skincare_malam["menit"]:
        if not sudah_diingatkan["malam"]:
            print("\n🌙 WAKTUNYA SKINCARE MALAM!")
            for _ in range(5):
                print("\a")
                time.sleep(1)
            sudah_diingatkan["malam"] = True
    else:
        sudah_diingatkan["malam"] = False

    time.sleep(1)