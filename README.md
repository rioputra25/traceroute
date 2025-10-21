# traceroute
melacak jalur yang dilewati paket data dari komputermu ke sebuah server tujuan
import os
import subprocess
import statistics

def ping_host(host, count=4):
    print(f"\n🔹 Melakukan ping ke {host}...\n")
    result = subprocess.run(["ping", "-c", str(count), host], capture_output=True, text=True)
    print(result.stdout)
    
    # Ambil waktu ping (ms)
    times = []
    for line in result.stdout.split("\n"):
        if "time=" in line:
            try:
                time_ms = float(line.split("time=")[1].split(" ")[0])
                times.append(time_ms)
            except:
                pass
    return times

def analyze_ping(times):
    if not times:
        print("❌ Ping gagal. Tidak ada respon.")
        return "DOWN"
    
    avg_time = statistics.mean(times)
    print(f"📊 Rata-rata waktu ping: {avg_time:.2f} ms")

    if avg_time < 50:
        print("✅ Koneksi sangat baik.")
        return "OK"
    elif avg_time < 150:
        print("⚠️ Koneksi cukup stabil.")
        return "MEDIUM"
    else:
        print("🚨 Koneksi lambat atau tidak stabil.")
        return "SLOW"

def traceroute(host):
    print(f"\n🛰️ Menjalankan traceroute ke {host}...\n")
    subprocess.run(["traceroute", host])

def main():
    host = input("Masukkan alamat host (contoh: google.com): ").strip()
    times = ping_host(host)
    status = analyze_ping(times)

    if status in ["SLOW", "DOWN"]:
        print("\n🔍 Karena koneksi lambat/gagal, traceroute akan dijalankan...\n")
        traceroute(host)
    else:
        print("\n✅ Tidak perlu traceroute. Koneksi normal.\n")

if __name__ == "__main__":
    main()
