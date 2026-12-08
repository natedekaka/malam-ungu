# Malam Ungu

Tema Omarchy bertema malam dalam nuansa ungu: langit plum yang pekat, teks
lavender, dan aksen amethyst yang tenang. Dibuat untuk menemani kerja malam
tanpa silau.

![Malam Ungu di desktop](preview.png)

![Langit musim dingin ungu](backgrounds/1-purple-winter-sky.jpg)

| Hutan violet | Pohon berbintang | Laut malam ungu |
| --- | --- | --- |
| ![Hutan violet](backgrounds/2-violet-forest.jpg) | ![Pohon berbintang](backgrounds/3-starry-trees.jpg) | ![Laut malam ungu](backgrounds/4-purple-sea-night.jpg) |

## Isi tema

- **Palet gelap**: latar plum `#151020`, teks lavender `#e8e0f5`
  (kontras 14,6:1), aksen amethyst `#b388ff` (7:1). Seluruh warna aksen
  terbaca minimal 5,8:1 di atas latar.
- **Border Hyprland**: amethyst pada jendela aktif, kaca malam pada jendela
  lain.
- **Ikon aplikasi**: bentuk utama gradien amethyst `#a06bff` → `#c9a6ff`,
  mark lilac `#f0e6ff`, dan detail netral yang menyatu dengan latar — bukan
  warna pinjaman dari tema lain.
- **Empat wallpaper**, semuanya lanskap minimal 1920x1080.
- **Intro dan loop animasi**: tiap wallpaper punya intro 5 detik yang menyala
  saat login atau ganti tema, lalu loop 16 detik yang bergerak halus dan
  kembali ke bingkai awal tanpa lompatan. Semua 2560x1440, 24 fps, H.264.

## Animasi

- Intro diputar sekali saat login, saat tema dipilih, atau saat wallpaper
  berganti lewat `omarchy theme bg next`.
- Setelah intro selesai, loop berjalan terus; Omarchy menjeda loop saat di
  baterai, layar penuh, atau saat animasi dimatikan.
- `omarchy theme bg intro toggle` menyalakan atau mematikan intro.
  Pengaturan Appearance > Animations mematikan intro dan loop sekaligus.

## Pasang

```bash
git clone --depth 1 https://github.com/natedekaka/malam-ungu \
  ~/.config/omarchy/themes/malam-ungu
rm -rf ~/.config/omarchy/themes/malam-ungu/.git
omarchy theme set malam-ungu
omarchy theme set icons
```

`omarchy theme set icons` menggambar ulang set ikon aktif dengan warna tema.
Ganti wallpaper lewat `omarchy theme bg-switcher`.

## Kredit wallpaper

Wallpaper diunduh dari [Wallhaven](https://wallhaven.cc) dan dipilih agar
sesuai suasana malam ungu. Hak cipta setiap gambar tetap milik pembuatnya:

| Berkas | Pembuat | Sumber |
| --- | --- | --- |
| `1-purple-winter-sky.jpg` | Sam50 | <https://wallhaven.cc/w/6qywjl> |
| `2-violet-forest.jpg` | Cyb3rCr0w | <https://wallhaven.cc/w/x6rmko> |
| `3-starry-trees.jpg` | microcosmos | <https://wallhaven.cc/w/48qwlj> |
| `4-purple-sea-night.jpg` | xbcn | <https://wallhaven.cc/w/4gw21q> |

## Lisensi

Palet, konfigurasi, dan README dilisensikan MIT — lihat [LICENSE](LICENSE).
Wallpaper tidak termasuk lisensi MIT dan tetap menjadi milik pembuatnya.
