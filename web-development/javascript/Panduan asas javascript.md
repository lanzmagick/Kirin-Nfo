# Panduan Asas JavaScript

JavaScript digunakan untuk menambah tingkah laku interaktif pada halaman web dan juga boleh digunakan di server melalui runtime seperti Node.js.

## 1. Nilai dan pemboleh ubah

~~~js
const siteName = "Kirin";
let counter = 0;

counter += 1;

const settings = {
  theme: "dark",
  enabled: true
};
~~~

Gunakan const sebagai pilihan awal. Gunakan let apabila nilai perlu ditukar. Elakkan var dalam kod baharu kerana skop dan hoisting boleh mengelirukan.

Jenis utama termasuk string, number, bigint, boolean, undefined, symbol, null dan object.

## 2. Fungsi dan array

~~~js
function add(a, b) {
  return a + b;
}

const activeUsers = users.filter(user => user.active);
const names = activeUsers.map(user => user.name);
~~~

Ketahui perbezaan map, filter, find, some, every dan reduce. Jangan menggunakan reduce untuk semua operasi jika map atau filter lebih jelas.

## 3. DOM dan event

~~~js
const button = document.querySelector("#save");

button.addEventListener("click", () => {
  document.querySelector("#status").textContent = "Disimpan";
});
~~~

Semak sama ada elemen wujud sebelum menggunakannya. Untuk data pengguna, gunakan textContent bagi teks biasa; elakkan memasukkan input tidak dipercayai melalui innerHTML.

## 4. Asynchronous code

~~~js
async function loadItems() {
  const response = await fetch("/api/items");

  if (!response.ok) {
    throw new Error("Permintaan gagal: " + response.status);
  }

  return response.json();
}
~~~

Promise mewakili hasil kerja asynchronous. async/await memudahkan pembacaan tetapi error tetap perlu ditangani menggunakan try/catch atau mekanisme yang sesuai.

~~~js
try {
  const items = await loadItems();
  console.log(items);
} catch (error) {
  console.error("Tidak dapat memuatkan data", error);
}
~~~

## 5. Module

Gunakan export dan import untuk memisahkan kod kepada fail yang mempunyai tanggungjawab jelas. Elakkan global variable dan elakkan satu fail mengandungi semua logik aplikasi.

## 6. Keselamatan browser

- Jangan masukkan string pengguna ke HTML mentah.
- Jangan simpan secret server dalam JavaScript frontend.
- Validasi data di server walaupun frontend sudah membuat validation.
- Gunakan HTTPS dan semak permission API.
- Jangan menganggap CORS sebagai sistem authentication.

## 7. Diagnosis

Gunakan DevTools Console untuk exception, Network panel untuk request, dan Sources debugger untuk breakpoint. Semak status HTTP, response body dan timing sebelum menyimpulkan bahawa masalah datang daripada JavaScript.

## Rujukan rasmi

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [ECMAScript Specification](https://tc39.es/ecma262/)
- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
