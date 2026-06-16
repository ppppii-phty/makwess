import streamlit as st

# Mengatur tampilan halaman web
st.set_page_config(page_title="Kuis Marc Marquez", page_icon="🏍️", layout="centered")

# Judul Utama
st.title("🏍️ Kuis MotoGP")
st.write("Coba tebak info tentang pembalap favorit saya di bawah ini!")

# Data asli yang disembunyikan (tidak kelihatan oleh orang lain)
nama = "marc"
jurdun = 9

# Kolom Pertanyaan (Menggantikan fungsi input)
st.write(f"### Pertanyaan: Berapa kali {nama.title()} juara dunia (jurdun)?")
jawaban = st.number_input("Masukkan jawaban angka Anda di sini:", min_value=0, value=0, step=1)

# Tombol untuk mengecek jawaban (Menggantikan fungsi if-else terminal)
if st.button("Cek Jawaban", use_container_width=True):
    if jawaban == jurdun:
        st.success("🎉 Pinter!")
    else:
        st.error("❌ Stupid!")
