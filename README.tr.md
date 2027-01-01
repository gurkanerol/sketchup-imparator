# SketchUp Imparator

[![English](https://img.shields.io/badge/English-2563eb)](README.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-dc2626)](README.tr.md)
[![Author](https://img.shields.io/badge/Author-gurkanerol-111827)](https://github.com/gurkanerol)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/gurkanerol/sketchup-imparator)
[![Blender](https://img.shields.io/badge/Blender-5.1%2B-orange)](https://github.com/gurkanerol/sketchup-imparator)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C)](https://github.com/gurkanerol/sketchup-imparator)

**SketchUp `.skp` dosyalarını Blender’a aktar — hızlı, yerel, SketchUp kurulumu gerekmez.** 🚀

## ⚡ Öne çıkanlar
- 🧱 **Yerel C++ eklenti** (pybind11) — `.skp`’yi doğrudan okur
- 🎨 Malzeme ve dokular korunur (doku yöneticisiyle)
- 🗂️ Hiyerarşi / bileşenler / instance’lar / gruplar korunur
- 📐 Otomatik eksen ve birim dönüşümü
- 🧩 Blender 5.1 eklentisi olarak çalışır

## 🚀 Hızlı başlangıç
1. Platformunuza uygun release zip’ini indirin.
2. Blender → *Edit > Preferences > Extensions* → zip’i kurun.
3. *File > Import > SketchUp (.skp)*

## 🛠️ Derleme (geliştirici)
Yerel derleme için `CMakeLists.txt` / `build.ps1` dosyalarına bakın; SketchUp SDK ve pybind11 gerekir.

## 📄 Lisans
GPL-3.0. (Bkz. `LICENSE`.)

## 👤 Yazar
gurkanerol
