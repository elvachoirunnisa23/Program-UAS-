# Program-UAS
Link youtube: https://youtu.be/yeDnvJlapnU
# ==============================
# CLASS DATA
# ==============================
class Data:
    def __init__(self):
        self.items = []

    def add_item(self, name, age):
        self.items.append({"name": name, "age": age})

    def get_all(self):
        return self.items


# ==============================
# CLASS PROCESS (Validasi)
# ==============================
class Process:
    def validate_age(self, age_input):
        try:
            age = int(age_input)
            if age <= 0:
                raise ValueError("Usia harus lebih dari 0.")
            return age
        except ValueError:
            raise ValueError("Input usia harus berupa angka positif.")


# ==============================
# CLASS VIEW (Tabel Output)
# ==============================
class View:
    def show_table(self, data_list):
        print("\n=== DATA PENGGUNA ===")
        print("{:<5} {:<15} {:<5}".format("No", "Nama", "Usia"))
        print("-" * 30)

        if not data_list:
            print("Tidak ada data.")
        else:
            for i, item in enumerate(data_list, start=1):
                print("{:<5} {:<15} {:<5}".format(i, item["name"], item["age"]))

        print("-" * 30)


# ==============================
# PROGRAM UTAMA
# ==============================
def main():
    data = Data()
    process = Process()
    view = View()

    while True:
        print("\n=== MENU ===")
        print("1. Tambah Data")
        print("2. Tampilkan Data")
        print("3. Keluar")

        pilihan = input("Pilih menu: ")

        if pilihan == "1":
            nama = input("Masukkan nama: ")

            usia_input = input("Masukkan usia: ")
            try:
                usia = process.validate_age(usia_input)
                data.add_item(nama, usia)
                print("Data berhasil ditambahkan!")
            except ValueError as e:
                print(f"Error: {e}")

        elif pilihan == "2":
            view.show_table(data.get_all())

        elif pilihan == "3":
            print("Program selesai. Terima kasih!")
            break

        else:
            print("Menu tidak valid. Coba lagi.")


# Jalankan program
if __name__ == "__main__":
    main()
