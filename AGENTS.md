# AGENTS.md: Nhóm 10, hệ thống quản lý trung tâm ngoại ngữ

Đồ án môn Phát triển HTTT quản lý. Gồm tài liệu phân tích và thiết kế, CSDL SQL Server, demo ASP.NET, cùng báo cáo và slide sinh từ Markdown.

## Quy tắc chung
- Mọi thứ viết bằng tiếng Việt. Tên file dùng snake_case không dấu.
- Đọc `PLAN.md` và `KE_HOACH.md` trước khi làm.
- Sửa file nguồn `.md`, không sửa `.docx`/`.pdf` sinh ra. Không tự động hóa Word qua COM.

## Stack
C# ASP.NET Core 8 (Razor Pages), xUnit, SQL Server Express. Python (matplotlib vẽ sơ đồ; python-docx làm báo cáo và slide), PowerShell.

## Thư mục
- `phan_tich/`: tài liệu GĐ1, GĐ2, GĐ4, GĐ5.
- `thiet_ke/`: tài liệu GĐ3. Kiểm tra bằng `kiem_tra_chuan_hoa.py`.
- `so_do/`: ảnh sơ đồ. Script sinh ảnh nằm ở `so_do/src/*.py`.
- `csdl/`: `schema.sql`, `views.sql`, `seed.sql` (sinh bởi `sinh_du_lieu.py`), `kiem_tra.sql`, `nang_cap/`, `chay.ps1`.
- `demo/`: ứng dụng `TrungTamNgoaiNgu/`, test `KiemThu/`, `sinh_ma.py`, `kiem_tra_quyen.py`.
- `bao_cao/`: `lam_bao_cao.py` sinh DOCX/PDF. `slide/`: `lam_slide.py`, `lam_kich_ban.py`.

## Lệnh
```powershell
powershell -ExecutionPolicy Bypass -File csdl/chay.ps1 -May .\SQLEXPRESS04   # mong đợi "KẾT QUẢ: ĐẠT" 24/24
dotnet run --project demo/TrungTamNgoaiNgu --launch-profile http              # http://localhost:5223
dotnet test demo/KiemThu
python demo/kiem_tra_quyen.py    # chạy khi app đang mở
python bao_cao/lam_bao_cao.py [nop]
```

## Cẩn thận
- KHÔNG chạy `csdl/chay.ps1` lên DB thật. Dùng DB `TrungTamNgoaiNgu_KiemThu` (cấu hình `demo_kiem_thu` trong `.claude/launch.json`, instance `.\SQLEXPRESS04`).
- Connection string `TrungTam` nằm trong `appsettings.json`.
- Đồng hồ demo cố định ở 04/01/2027 19:30 (`HeThong:ThoiDiem`): đừng "sửa" giá trị này.
- `main` bắt buộc review. Nhánh đặt tên `them/<mô-tả>` hoặc `sua/<mô-tả>`, PR vào main. Repo không có CI.
- `bin/`, `obj/`, `__pycache__` là thư mục sinh ra.
