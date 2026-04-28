Hệ thống quản trị cơ hội kinh doanh & dự án theo địa bàn

---
1. Tổng quan sản phẩm
1.1. Tên hệ thống
Hệ thống quản trị cơ hội kinh doanh & dự án theo địa bàn

---
1.2. Mục tiêu
Xây dựng một hệ thống web nội bộ giúp:
- Quản lý tập trung cơ hội kinh doanh (pipeline)
- Theo dõi vòng đời dự án
- Trực quan hóa dữ liệu theo địa bàn (bản đồ)
- Hỗ trợ lãnh đạo ra quyết định dựa trên dashboard realtime

---
1.3. Đối tượng sử dụng
This content is only supported in a Lark Docs

---
1.2 Phạm vi hệ thống
In-scope
- Quản lý cơ hội kinh doanh
- Quản lý dự án
- Dashboard báo cáo
- Bản đồ dự án
- Quản lý doanh thu/chi phí
- Báo cáo tiến độ
2. Đối tượng sử dụng & Phân quyền
2.1 Các role
Role
Mô tả
Ví dụ nhân sự
Admin
Quản trị hệ thống, phân quyền
IT Manager
Trưởng kinh doanh
Quản lý team, duyệt chuyển trạng thái
Sales Manager
Nhân viên kinh doanh
Tạo và quản lý cơ hội của mình
Sales Rep
Kỹ thuật
Đánh giá tính khả thi
Technical Lead
Lãnh đạo
Xem báo cáo, không thao tác
Giám đốc
2.2 Ma trận quyền (chi tiết)
Chức năng
Admin
Trưởng KD
NV KD
Kỹ thuật
Lãnh đạo
Tạo cơ hội
✅
✅
✅
❌
❌
Sửa cơ hội của mình
✅
✅
✅
❌
❌
Sửa cơ hội của người khác
✅
✅ (trong team)
❌
❌
❌
Xóa cơ hội
✅
❌
❌
❌
❌
Chuyển trạng thái cơ hội
✅
✅
❌
✅ (chỉ đánh giá)
❌
Xem dashboard
✅
✅ (team mình)
❌
❌
✅ (toàn hệ thống)
Xem bản đồ
✅
✅ (team mình)
✅ (team mình)
❌
✅
Export báo cáo
✅
✅
❌
❌
✅
3. User Flow (Luồng người dùng)
STT
Trạng thái
Ai có thể chuyển đến
Điều kiện chuyển
1
New
NV KD
Khi mới tạo
2
Đang đánh giá
Trưởng KD
Sau khi phân công kỹ thuật
3
Qualified
Kỹ thuật
Đánh giá khả thi
4
Rejected
Kỹ thuật
Đánh giá không khả thi (phải ghi rõ lý do)
5
Đang làm proposal
NV KD
Chỉ khi từ Qualified
6
Đang đàm phán
NV KD
Sau khi có proposal
7
Đã ký hợp đồng
Trưởng KD
Có file hợp đồng đính kèm
8
Mất
Trưởng KD
Ghi rõ lý do thua
9
Đóng
Admin
Cơ hội đã chuyển thành dự án
 Trạng thái dự án (Project)
STT
Trạng thái
Mô tả
1
Khởi tạo
Vừa được tạo từ hợp đồng
2
Lên kế hoạch
Đang phân công, lập timeline
3
Đang triển khai
Đang thực hiện
4
Tạm dừng
Khách hàng yêu cầu dừng tạm thời
5
Nghiệm thu
Đang nghiệm thu với KH
6
Đối soát
Đối soát tài chính
7
Đóng
Hoàn thành
8
Hủy bỏ
Dự án bị hủy (có lý do)
3.1. Flow tổng thể
Tạo cơ hội → Đánh giá → Proposal → Đàm phán → Ký hợp đồng → Tạo dự án → Triển khai → Nghiệm thu → Đối soát

---
3.2. Flow chi tiết
3.1.1 Kinh doanh tạo cơ hội
- Nhập thông tin khách hàng
- Nhập nhu cầu
- Gán Line SPDV
- Chọn địa bàn
👉 Trạng thái: New

---
3.1.2 Đánh giá cơ hội
- Kỹ thuật tham gia đánh giá
- Xác định khả thi
👉 Trạng thái: Qualified

---
3.1.3 Proposal / Đề xuất
- Tạo báo giá
- Upload tài liệu
👉 Trạng thái: Proposed

---
3.1.4 Đàm phán
👉 Trạng thái: Negotiation

---
3.1.5 Ký hợp đồng
👉 Trạng thái: Won
➡️ Tự động tạo Project

---
3.1.6 Triển khai dự án
- Phân công nhân sự
- Cập nhật tiến độ
- Báo cáo tuần

---
3.1.7 Nghiệm thu & đối soát
- Upload biên bản
- Cập nhật doanh thu

---
4. Yêu cầu chức năng (Functional Requirements)
4.1. Dashboard
Chức năng:
- Hiển thị:
  - Tổng doanh thu
  - Tổng chi phí
  - Lợi nhuận
Bộ lọc:
- Theo tháng / năm
- Theo Line SPDV
- Theo địa bàn

---
4.2. Quản lý cơ hội kinh doanh
Chức năng:
- CRUD cơ hội
- Pipeline theo trạng thái:
  - New
  - Qualified
  - Proposed
  - Negotiation
  - Won / Lost
Thuộc tính:
- Tên cơ hội
- Khách hàng
- Địa bàn
- Line SPDV
- Giá trị dự kiến
- Xác suất (%)
- Trạng thái

---
4.3. Quản lý dự án
Chức năng:
- Tạo dự án từ cơ hội
- Theo dõi tiến độ
- Quản lý task
- Upload tài liệu
Thuộc tính:
- Tên dự án
- Khách hàng
- Thời gian bắt đầu/kết thúc
- Trạng thái
- Nhân sự
- Ngân sách

---
4.4. Bản đồ dự án
Chức năng:
- Hiển thị dự án theo tỉnh/thành
- Màu theo trạng thái:
  - Xanh: Hoàn thành
  - Vàng: Đang làm
  - Đỏ: Trễ
Tính năng:
- Click tỉnh → xem danh sách dự án
- Filter:
  - Theo thời gian
  - Theo SPDV

---
4.5. Báo cáo tiến độ
Chức năng:
- Import Excel
- Tổng hợp theo:
  - Tuần
  - Địa bàn
  - SPDV
Nội dung:
- Công việc đã làm
- Vấn đề
- Rủi ro
- Kế hoạch tuần tới

---
4.6. Quản lý doanh thu
- Biểu đồ theo tháng/năm
- So sánh với kế hoạch
- Ranking SPDV

---
4.7. Quản lý chi phí
- Import dữ liệu
- Biểu đồ chi phí
- Cơ cấu chi phí

---
4.8. Phân quyền
This content is only supported in a Lark Docs
4. Luồng xử lý ngoại lệ (Edge Cases)

4.1 Trùng cơ hội
- Tình huống: NV KD tạo cơ hội với cùng khách hàng + địa bàn + line SPDV
- Xử lý: Hệ thống hiển thị cảnh báo "Cơ hội tương tự đã tồn tại ở trạng thái [X]. Bạn vẫn muốn tạo mới?"
- Quyết định: Cho phép tạo, nhưng gắn tag "Trùng lặp" để review sau
  
4.2 Kỹ thuật đánh giá không khả thi
- Tình huống: Kỹ thuật chọn Rejected
- Xử lý:
  - Bắt buộc nhập lý do (text, tối thiểu 20 ký tự)
  - Cơ hội chuyển sang trạng thái "Rejected"
  - Gửi thông báo email cho NV KD và Trưởng KD
  - Cho phép "Tái kích hoạt" trong vòng 30 ngày nếu có thông tin bổ sung
    
4.3 Hợp đồng đã ký nhưng chưa tạo dự án
- Tình huống: Cơ hội ở trạng thái "Đã ký hợp đồng" quá 7 ngày mà chưa có dự án nào được tạo
- Xử lý: Hàng ngày lúc 9h sáng, hệ thống gửi reminder cho Trưởng KD và NV KD
  
4.4 Thay đổi phạm vi khi dự án đang triển khai
- Tình huống: Khách hàng yêu cầu thêm việc ngoài hợp đồng
- Xử lý:
  - Cho phép tạo "Change Request" trong dự án
  - Change request có giá trị riêng, trạng thái riêng
  - Nếu được duyệt, cập nhật lại doanh thu dự kiến
    
4.5 Xóa dữ liệu
- Xóa mềm (soft delete) mặc định: dữ liệu chuyển vào thùng rác, ẩn khỏi danh sách chính
- Xóa cứng (hard delete): Chỉ Admin, và phải có lý do, log lại ai xóa lúc nào
- Thùng rác: Tự động xóa cứng sau 30 ngày
  
4.6 Chuyển trạng thái không hợp lệ
- Tình huống: NV KD cố gắng chuyển từ "New" → "Đã ký hợp đồng"
- Xử lý: Hệ thống chặn, hiển thị thông báo "Không thể chuyển từ [trạng thái hiện tại] sang [trạng thái đích]. Các trạng thái hợp lệ: [danh sách]"

---
5. Yêu cầu phi chức năng
Performance
- Load dashboard < 3s
Security
- Role-based access control
Data
- Real-time hoặc near real-time

---
6. Kiến trúc hệ thống
Kiến trúc đề xuất:
- Web-based (3-tier)
Stack gợi ý:
- Frontend: React
- Backend: Node.js / NestJS
- DB: PostgreSQL

---
7. Mô hình dữ liệu (rút gọn)
Opportunity
id
name
customer_id
location
status
value
probability
Project
id
name
opportunity_id
start_date
end_date
status
8. Yêu cầu chi tiết cho prototype (bổ sung)

8.1 Luồng cơ hội kinh doanh
- Trạng thái: [Mới] → [Đang đàm phán] → [Chốt thành công] / [Thất bại]
- Mỗi cơ hội có: Tên, Khách hàng, Giá trị (VNĐ), Địa bàn, Ngày dự kiến chốt, Người phụ trách.
  
8.2 Luồng dự án
- Dự án được tạo từ cơ hội "Chốt thành công".
- Trạng thái dự án: [Ký hợp đồng] → [Triển khai] → [Tạm dừng] → [Hoàn thành] → [Thanh lý].
- Mỗi dự án có: Tên, Mã dự án, Địa bàn, Ngày bắt đầu, Ngày kết thúc, Ngân sách, Chi phí thực tế.
  
8.3 Địa bàn & bản đồ
- Địa bàn cấp tỉnh: lưu tên tỉnh + kinh độ/vĩ độ.
- Bản đồ hiển thị các điểm là cơ hội/dự án, click vào xem thông tin nhanh.
  
8.4 Dashboard realtime
- Biểu đồ thanh: Số lượng cơ hội theo địa bàn.
- Biểu đồ đường: Doanh thu theo tháng.
- Card hiển thị: Tổng giá trị pipeline, Tổng doanh thu đạt được, Tổng chi phí, ROI.
  
8.5 Phân quyền đơn giản (prototype)
- Admin: Toàn quyền.
- Trưởng phòng KD: Xem tất cả cơ hội, sửa cơ hội của team.
- Nhân viên KD: Chỉ xem/sửa cơ hội do mình tạo.
  
8.6 Công nghệ dùng cho prototype
- Frontend: React + Vite + TailwindCSS + Recharts (dashboard) + Leaflet (bản đồ).
- Backend: Node.js + Express.
- Database: SQLite (hoặc PostgreSQL nếu muốn mạnh hơn).
- Realtime: SWR hoặc React Query refresh mỗi 10s (không cần WebSocket cho prototype).

---
📊 1. MOCKUP DỮ LIỆU (Sample Data)
1.1. Opportunity (Cơ hội kinh doanh)
[
  {
    "id": 1,
    "name": "Triển khai hệ thống Smart City Bình Dương",
    "customer": "UBND Bình Dương",
    "location": "Bình Dương",
    "line_spdv": "Chính quyền số",
    "value": 5000000000,
    "probability": 70,
    "status": "Proposed",
    "created_at": "2026-03-01"
  },
  {
    "id": 2,
    "name": "Hệ thống camera AI giám sát",
    "customer": "Công an TP.HCM",
    "location": "TP.HCM",
    "line_spdv": "AI/Camera",
    "value": 2000000000,
    "probability": 50,
    "status": "Negotiation",
    "created_at": "2026-03-10"
  }
]

---
1.2. Project (Dự án)
[
  {
    "id": 101,
    "name": "Smart City Bình Dương Phase 1",
    "customer": "UBND Bình Dương",
    "location": "Bình Dương",
    "status": "In Progress",
    "progress": 65,
    "start_date": "2026-02-01",
    "end_date": "2026-08-01",
    "budget": 4500000000
  }
]

---
1.3. Weekly Report
[
  {
    "project_id": 101,
    "week": "2026-W14",
    "completed_work": "Triển khai hạ tầng server",
    "issues": "Thiếu thiết bị mạng",
    "risks": "Chậm tiến độ 1 tuần",
    "next_plan": "Lắp đặt camera"
  }
]

---
1.4. Revenue / Cost
{
  "revenue": [
    { "month": "2026-01", "value": 2000000000 },
    { "month": "2026-02", "value": 3000000000 }
  ],
  "cost": [
    { "month": "2026-01", "value": 1200000000 },
    { "month": "2026-02", "value": 1800000000 }
  ]
}

---
🎨 2. UI MOCKUP & SPEC 

---
2.1. Dashboard
Layout
Header (Filter: Month, Year, SPDV)
-----------------------------------
[ Total Revenue ] [ Total Cost ] [ Profit ]

[ Revenue Chart (line) ]
[ Cost Chart (line) ]

[ Opportunity Pipeline (bar) ]
[ Project Status (pie) ]

---
Component spec
- Card:
  - title
  - value
  - % change
- Chart:
  - line chart (revenue/cost)
  - bar chart (pipeline)
  - pie chart (project status)

---
2.2. Opportunity List Page
Layout
[ + Create Opportunity ]

Filter: Status | Location | SPDV

-----------------------------------
| Name | Customer | Value | Status | Action |
-----------------------------------
| ...  | ...      | ...   | ...    | Edit |

---
Create/Edit Form
- Name (text)
- Customer (text)
- Location (dropdown)
- Line SPDV (dropdown)
- Value (number)
- Probability (%)
- Status (dropdown)

---
UI Behavior
- Click row → View detail
- Status có màu:
  - New → gray
  - Proposed → blue
  - Negotiation → orange
  - Won → green
  - Lost → red

---
2.3. Project Management Page
Layout
[ + Create Project ]

-----------------------------------
| Name | Progress | Status | End Date |
-----------------------------------
| ...  | 65%      | Active | ...      |

---
Project Detail
Project Info
------------
- Name
- Customer
- Timeline
- Budget

Progress Bar: 65%

Tabs:
[ Tasks ] [ Documents ] [ Reports ]

---
2.4. Project Map
UI
[ Map Vietnam ]

- Marker theo tỉnh
- Size = số dự án
- Color = trạng thái

Click → Popup:
- Tên dự án
- Trạng thái
- Progress

---
Filter
- Theo SPDV
- Theo thời gian

---
2.5. Weekly Report Page
Layout
[ Import Excel ]

-----------------------------------
| Project | Week | Status | Action |
-----------------------------------

---
Report Detail
- Completed Work
- Issues
- Risks
- Next Plan

---
2.6. Revenue & Cost Page
Layout
[ Revenue Chart ]
[ Cost Chart ]

[ Compare with Plan ]

[ SPDV Ranking ]

---
🧠 3. COMPONENT LIST (CHO AI)
Danh sách component để AI build:
- DashboardPage
- OpportunityPage
- OpportunityForm
- ProjectPage
- ProjectDetail
- MapView
- ReportPage
- FinancePage

---

---
🔥 5. PROMPT CHUẨN ĐỂ AI CODE
Bạn có thể đưa cho AI như sau:
Bạn hãy code một web prototype hoàn chỉnh cho "Hệ thống quản trị cơ hội kinh doanh & dự án theo địa bàn" dựa trên các yêu cầu chi tiết dưới đây.

YÊU CẦU CHI TIẾT (đã được bổ sung từ tài liệu gốc):

1. Các trang/ màn hình cần có:
   - Trang Dashboard: hiển thị 4 card KPI (tổng pipeline value, tổng doanh thu, tổng chi phí, ROI), biểu đồ cột cơ hội theo địa bàn, biểu đồ đường doanh thu theo tháng.
   - Trang Quản lý cơ hội: danh sách cơ hội (CRUD), mỗi cơ hội có: tên, khách hàng, giá trị, địa bàn (tỉnh), ngày dự kiến chốt, người phụ trách, trạng thái (Mới/Đang đàm phán/Chốt thành công/Thất bại).
   - Trang Quản lý dự án: danh sách dự án (CRUD), mỗi dự án có: tên, mã dự án, địa bàn, ngày bắt đầu, ngày kết thúc, ngân sách, chi phí thực tế, trạng thái (Ký hợp đồng/Triển khai/Hoàn thành).
   - Trang Bản đồ: hiển thị bản đồ (Leaflet) với các marker là cơ hội/dự án theo địa bàn tỉnh. Click marker hiện tooltip tên + giá trị/ngân sách.
   - Trang Báo cáo tiến độ: bảng đơn giản thể hiện % hoàn thành của từng dự án (dựa trên ngày thực tế so với kế hoạch).

2. Phân quyền (mock login):
   - Có 3 role: Admin (xem/sửa/xóa mọi thứ), Trưởng phòng KD (xem tất cả cơ hội, sửa cơ hội của team mình), Nhân viên KD (chỉ xem/sửa cơ hội mình tạo).
   - Chưa cần đăng nhập phức tạp, có thể hardcode dropdown chọn role để test.

3. Dữ liệu mẫu (seed data):
   - Tự tạo 5-10 cơ hội, 5 dự án, thuộc 3-4 tỉnh (Hà Nội, TP.HCM, Đà Nẵng, Cần Thơ).
   - Có ít nhất 2 nhân viên KD (Nguyễn Văn A, Trần Thị B) và 1 trưởng phòng KD (Lê Văn C).

4. Công nghệ sử dụng:
   - Frontend: html, css, javascripts
   - Lưu trữ: dùng JSON hoặc localStorage để prototype có thể demo được.

5. Giao diện: tối giản nhưng dùng được (sidebar menu, responsive cơ bản).

Hãy sinh toàn bộ code (cấu trúc thư mục, file chính) và hướng dẫn chạy.
