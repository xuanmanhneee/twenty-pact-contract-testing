---
theme: default
title: Contract Testing (Pact) cho Twenty CRM
info: |
  Nhóm 12 - Kiểm thử Phần mềm - ĐH Đà Lạt
  Số liệu lấy từ docs/testing.md và logs/ (lượt chạy 26/11/2026 trên Docker dựng mới).
layout: cover
class: cover-slide text-left
transition: none
mdc: true
---

<div class="tag">Đề tài R10 × K04 · Kiểm thử Phần mềm · ĐH Đà Lạt</div>

# Contract Testing (Pact) cho Twenty CRM

Phát hiện sớm khi giao diện và máy chủ không còn "hiểu nhau"

<div class="team">
  <div><b>Phan Lê Xuân Mạnh</b>2312686</div>
  <div><b>Liêng Hót Ha Luyến</b>2312682</div>
  <div><b>Mai Quý Phước</b>2312716</div>
</div>

<div class="gv">Nhóm 12 · Giảng viên: Nguyễn Thế Lâm</div>

<!--
Mở đầu 20 giây: giới thiệu nhóm và đề tài. Số liệu trong slide lấy từ lượt chạy ngày 26/11/2026.
-->

---

# Vấn đề

<div class="grid g2" style="align-items:center">
<div>

- Twenty gồm giao diện (**twenty-front**) và máy chủ (**twenty-server**), giao tiếp qua **GraphQL**
- Máy chủ đổi tên, xóa hoặc đổi kiểu một field mà giao diện vẫn dùng → **giao diện vỡ**
- Test riêng từng khối **không thấy** lỗi này
- E2E thì chậm và khó chỉ ra bên nào sai

</div>
<div class="flow" style="flex-direction:column">
  <div class="box blue"><b>twenty-front</b>vẫn gửi <span class="chip">jobTitle</span></div>
  <div class="arrow" style="transform:rotate(90deg)">→</div>
  <div class="box amber"><b>twenty-server</b>đã đổi thành <span class="chip">jobTitleName</span></div>
  <div class="arrow" style="font-size:1.2rem;color:#b91c1c">giao diện vỡ, test riêng từng khối vẫn xanh</div>
</div>
</div>

<div class="callout"><b>Câu hỏi:</b> làm sao phát hiện nhanh khi hai bên không còn "hiểu nhau"?</div>

---

# Contract testing và Pact

<div class="grid g3">
  <div class="card"><div class="step-no">1</div><h3>Consumer khai báo</h3><p>Giao diện nói: tôi gửi request này, tôi mong nhận response dạng này.</p></div>
  <div class="card"><div class="step-no">2</div><h3>Hợp đồng</h3><p>Pact lưu thành file JSON, là cầu nối giữa hai bên.</p></div>
  <div class="card"><div class="step-no">3</div><h3>Provider verify</h3><p>Verifier phát lại từng request vào máy chủ thật và so sánh với hợp đồng.</p></div>
</div>

<br>

| | Contract test | Integration / E2E |
|---|---|---|
| Tốc độ | vài giây | chậm |
| Phạm vi | hình dạng dữ liệu | cả luồng nghiệp vụ |
| Chỉ ra bên sai | có (consumer hay provider) | khó |

---

# Hệ thống và phạm vi

<div class="grid" style="grid-template-columns: 1fr 1.1fr; gap:1.4rem; align-items:center">
<div>

- Twenty CRM **v2.46.0** chạy bằng **Docker** (image pin theo digest, PostgreSQL 16, Redis)
- Consumer: `twenty-front` · Provider: `twenty-server`
- Pact 16.5.0, vitest
- `POST /graphql` (dữ liệu) và `POST /metadata` (người dùng hiện tại)

<div class="callout warn" style="font-size:1rem"><b>Phạm vi:</b> 7 interaction, chỉ kiểm hình dạng dữ liệu. Không kiểm nghiệp vụ, hiệu năng.</div>

</div>
<div>
  <img class="shot" src="/img/people.png" alt="Trang People của Twenty chạy thật" />
  <div class="note">Twenty thật chạy bằng Docker: trang People mà giao diện lấy dữ liệu qua GraphQL.</div>
</div>
</div>

---

# Kiến trúc

<div style="text-align:center">
  <img class="shot" src="/img/kien-truc.png" style="max-height:370px" alt="Sơ đồ kiến trúc: Twenty (consumer, provider) và bộ kiểm thử Pact" />
</div>

<div class="note" style="text-align:center">Trái: hệ thống được kiểm thử (Docker). Phải: bộ kiểm thử Pact của nhóm. Mũi tên đỏ: Verifier phát lại request vào provider thật.</div>

---

# 7 interaction

| ID | Nội dung | Endpoint |
|---|---|---|
| I-01 | Xem danh sách People | <span class="chip">/graphql</span> |
| I-02 | Xem danh sách Companies | <span class="chip">/graphql</span> |
| I-03 | Tạo Person (mutation) | <span class="chip">/graphql</span> |
| I-04 | Xem Opportunities | <span class="chip">/graphql</span> |
| I-05 | Lấy người dùng hiện tại | <span class="chip">/metadata</span> |
| I-06 | Phiên sai → vẫn **HTTP 200** + `errors[]` | <span class="chip">/graphql</span> |
| I-07 | Thiếu Origin → **403** `CSRF_ORIGIN_MISMATCH` | <span class="chip">/graphql</span> |

<div class="note">Request lấy từ <b>twenty-front thật</b>, bắt bằng Chromium, đối chiếu từng byte với <code>tests/queries.js</code>.</div>

---

# Quy trình

<div class="flow">
  <div class="box blue"><b>Request thật</b>của twenty-front<br><span class="note">bắt bằng Chromium</span></div>
  <div class="arrow">→</div>
  <div class="box green"><b>Consumer test</b><span class="chip">test&#58;consumer</span></div>
  <div class="arrow">→</div>
  <div class="box amber"><b>Hợp đồng</b><span class="chip">pacts/*.json</span></div>
</div>

<div class="flow" style="margin-top:0">
  <div class="box amber"><b>Hợp đồng</b><span class="chip">pacts/*.json</span></div>
  <div class="arrow">→</div>
  <div class="box green"><b>Verifier</b><span class="chip">test&#58;provider</span></div>
  <div class="arrow">→</div>
  <div class="box blue"><b>Twenty thật</b><span class="chip">&#58;3000</span><br>so sánh response</div>
</div>

<div class="callout">
<b>Provider state:</b> dữ liệu mẫu, xóa fixture I-03 (setup/teardown). Chạy toàn bộ bằng một lệnh <code>npm run all</code>, khoảng 20 giây (26/11: 23 giây).
</div>

---

# Kết quả (26/11/2026)

<div class="grid g3">
  <div class="card stat"><div class="num">7/7</div><div class="lbl">Consumer</div><div class="sub">2,2 s</div></div>
  <div class="card stat"><div class="num">7/7</div><div class="lbl">Provider verify</div><div class="sub">gọi thẳng <code>&#58;3000</code> · 3,0 s</div></div>
  <div class="card stat"><div class="num">5/5</div><div class="lbl">Thí nghiệm khớp kỳ vọng</div><div class="sub">17,7 s</div></div>
</div>

<div class="callout" style="margin-top:1.2rem"><span class="ok">ĐẠT</span> <code>npm run all</code>: <b>TẤT CẢ ĐẠT</b> trên Docker dựng mới</div>

<div class="note">Thời gian từng interaction (lượt 21/11): I-01 302 ms · I-03 1,10 s (có setup/teardown) · các interaction còn lại dưới 110 ms.<br>Nguồn: <code>logs/run-all-summary.md</code>, <code>docs/testing.md</code></div>

---

# Thí nghiệm phá hợp đồng (negative control)

Proxy sửa JSON response; máy chủ Twenty thật **không bị sửa**.

<table>
<thead><tr><th>Mã</th><th>Thay đổi</th><th>Interaction fail</th><th>Kết quả</th></tr></thead>
<tbody>
<tr><td><b>M-0</b></td><td>Đối chứng (không đổi)</td><td><span class="ok">không</span></td><td><span class="ok">khớp</span></td></tr>
<tr><td><b>M-2</b></td><td>Đổi tên <code>jobTitle</code></td><td><span class="fail">I-01</span> <span class="fail">I-03</span></td><td><span class="ok">khớp</span></td></tr>
<tr><td><b>M-3</b></td><td>Xóa field <code>amount</code></td><td><span class="fail">I-04</span></td><td><span class="ok">khớp</span></td></tr>
<tr><td><b>M-4</b></td><td><code>totalCount</code> từ số sang chuỗi</td><td><span class="fail">I-01</span> <span class="fail">I-02</span> <span class="fail">I-04</span></td><td><span class="ok">khớp</span></td></tr>
<tr><td><b>M-6</b></td><td>Thêm field mới</td><td><span class="ok">không</span></td><td><span class="ok">khớp</span> (không báo động giả)</td></tr>
</tbody>
</table>

<div class="callout">Mỗi thay đổi phá vỡ chỉ làm fail <b>đúng</b> interaction dùng field đó.</div>

---
layout: center
---

# Demo

```bash
npm run test:consumer        # 7 passed
npm run test:provider        # I-01 ... I-07 đều OK
npm run experiments -- M-2   # I-01, I-03 FAILED: missing key jobTitle
npm run experiments -- M-6   # 7/7 OK, thêm field không làm fail
```

<div class="note">Dự phòng: <code>logs/provider-run-direct-21-11.log</code> (lượt 21/11), <code>logs/experiments/summary.md</code></div>

---

# Vấn đề gặp và nguyên nhân gốc

| Mã | Hiện tượng | Nguyên nhân gốc | Xử lý |
|---|---|---|---|
| **KI-1** | I-07 nhận 200 thay vì 403 | Proxy đặt Origin cho mọi request | Chỉ đặt Origin khi request gốc có |
| **KI-2** | Thiếu provider state | Chưa có handler | Đủ 7 handler |
| **KI-3** | I-03 tạo Person thật, chạy lặp trùng UUID | Không có teardown | setup/teardown xóa fixture |
| **KI-4** | Gọi thẳng Twenty: 5 interaction bị 403 | Verifier gửi `Host: 127.0.0.1:<cổng ngẫu nhiên>`, Twenty đối chiếu Origin với Host | `requestFilter` đặt lại Host |

---

# Có phát hiện lỗi của Twenty không?

<div class="callout warn"><b>Chưa.</b> Bốn vấn đề trên thuộc môi trường test của nhóm.</div>

<p style="margin-top:1rem">Thay vào đó, nhóm chứng minh bộ test <b>đáng tin</b>:</p>

<div class="grid g3">
  <div class="card"><span class="ok">ĐẠT</span><h3>Provider thật thỏa hợp đồng</h3><p>7/7</p></div>
  <div class="card"><span class="ok">ĐẠT</span><h3>Bắt được thay đổi phá vỡ</h3><p>M-2, M-3, M-4 fail đúng chỗ</p></div>
  <div class="card"><span class="ok">ĐẠT</span><h3>Không báo động giả</h3><p>M-0, M-6</p></div>
</div>

<div class="note">Quan sát hành vi Twenty v2.46.0 (không phải lỗi): phiên sai trả HTTP 200 thay vì 401; 403 CSRF không có <code>extensions.code</code>.</div>

---

# Hạn chế

<div class="grid g2">
  <div class="card"><h3>Mô phỏng ở lớp proxy</h3><p>Thay đổi chưa sửa mã máy chủ thật; mỗi lượt chạy một lần.</p></div>
  <div class="card"><h3>Phiên đăng nhập thủ công</h3><p>Lấy từ trình duyệt, có thời hạn.</p></div>
  <div class="card"><h3>Mã nguồn đối chiếu</h3><p>Tag <code>sdk/v2.46.0</code> trùng ngày build image nhưng chưa chứng minh khớp từng byte.</p></div>
  <div class="card"><h3>Chưa có Pact Broker và CI</h3><p>Chỉ kiểm hình dạng dữ liệu của 7 interaction.</p></div>
</div>

---

# Đóng góp và lịch sử commit

<div class="grid g3">
  <div class="card stat"><div class="num" style="color:var(--accent)">35</div><div class="lbl">Mạnh</div><div class="sub">Docker, provider verify, KI-1 đến KI-4, thí nghiệm phá hợp đồng, <code>npm run all</code></div></div>
  <div class="card stat"><div class="num" style="color:var(--accent)">21</div><div class="lbl">Luyến</div><div class="sub">Kiến trúc và sơ đồ, báo cáo phần A, B, D, lượt chạy máy sạch, tài liệu cài đặt</div></div>
  <div class="card stat"><div class="num" style="color:var(--accent)">5</div><div class="lbl">Phước</div><div class="sub">Scenario, consumer test I-02 đến I-07, log/metrics</div></div>
</div>

<div class="note">Số commit không tính merge, đến tag <code>v1.0-final</code> (<code>git shortlog -sn v1.0-final</code>). Nhiều commit là tài liệu và log, nên số commit không phản ánh đầy đủ khối lượng công việc.</div>

<!--
Số liệu lấy từ git đến tag v1.0-final. Chi tiết đóng góp từng người nằm trong bản phân công đã nộp. Không nói quá những việc chưa làm.
-->

---

# Kết luận

- Contract testing kiểm tra **nhanh, cô lập, tự động** sự tương thích giữa twenty-front và twenty-server
- 7 interaction pass trên Twenty thật; thí nghiệm phá hợp đồng cho kết quả đúng kỳ vọng
- Bài học lớn nhất: lỗi nằm ở tương tác với **cơ chế bảo mật** (CSRF qua Origin và Host), không phải ở hình dạng dữ liệu
- Hướng mở rộng: thêm interaction (cập nhật, xóa, lọc), Pact Broker + CI, tự động hóa đăng nhập

<div class="callout" style="font-size:1.3rem;text-align:center"><b>Cảm ơn thầy và các bạn. Xin nghe câu hỏi.</b></div>

<!--
Câu hỏi dự kiến và gợi ý trả lời: docs/demo.md mục 5.
-->
