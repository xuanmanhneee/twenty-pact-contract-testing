# Slide thuyết trình (Slidev)

Nội dung ở `slides.md`. Số liệu lấy từ `docs/testing.md` và `logs/` (lượt chạy 26/11/2026).

```bash
cd slides
npm install
npm run dev      # xem và trình chiếu tại http://localhost:3030
npm run build    # sinh bản web tĩnh vào dist/
```

Giao diện nằm ở `style.css` (màu, thẻ, nhãn OK/FAILED) và `global-bottom.vue` (chân trang có số trang). Ảnh ở `public/img/` (`kien-truc.png` là sơ đồ của Luyến, `people.png` và `companies.png` là ảnh chụp từ `logs/`).

Xuất PDF: `npx slidev export slides.md --output twenty-pact-bao-ve.pdf` (cần `npm i --no-save playwright-chromium`).
