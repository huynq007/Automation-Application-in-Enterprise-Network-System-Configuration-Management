# Automation-Application-in-Enterprise-Network-System-Configuration-Management
<img width="583" height="507" alt="image" src="https://github.com/user-attachments/assets/ca38ac61-c612-4266-9c71-f98dfa26dda8" />

### Giới thiệu chung
Xây dựng giải pháp quản trị mạng tập trung nhằm thay đổi phương thức quản lý thủ công qua CLI sang quản trị tự động. Hệ thống tập trung vào việc đảm bảo tính đồng nhất cấu hình (Configuration Consistency), tự động hóa triển khai và tối ưu hóa quy trình sao lưu/phục hồi cho hạ tầng mạng doanh nghiệp.

### Mô hình hệ thống (Topology)
- **Trạm quản trị (Control Station):** Ubuntu Server cài đặt Ansible và thư viện Python (Netmiko).
- **Thiết bị mạng:** Router Cisco 7206VXR và các Switch Layer 2 (IOL).
- **Môi trường giả lập:** Triển khai trên nền tảng EVE-NG/PNETLab.
- **Kiến trúc mạng:** Chia VLAN (10, 20), thiết lập đường Trunk giữa Router và Switch.

### Công nghệ và Công cụ sử dụng
- **Ngôn ngữ:** Python 3.x.
- **Quản trị cấu hình:** Ansible.
- **Thư viện hỗ trợ:** Netmiko (SSH connection), Jinja2 (Templating).
- **Giao thức:** SSH, SNMP.

### Các nhiệm vụ triển khai chính
## Tự động hóa triển khai hạ tầng (Automated Provisioning)
* **Khởi tạo nền tảng:** Thiết lập IP quản trị, mở cổng SSH và định tuyến cơ bản để xây dựng kênh giao tiếp an toàn giữa máy chủ Ansible và các thiết bị (Switch, Router).
* **Đồng bộ bằng Jinja2:** Sử dụng Playbook kết hợp khuôn mẫu (Template) Jinja2 để tách biệt logic cấu hình và dữ liệu (lưu tại `vars.yml`).
* **Triển khai Topo tự động:**
    * Tự động khởi tạo và gán VLAN, thiết lập chế độ Access/Trunk trên Switch.
    * Cấu hình định tuyến liên VLAN (Inter-VLAN Routing) qua Sub-interface và quảng bá giao thức OSPF trên Router.

## Quản trị bảo mật cổng theo thời gian (Time-based Port Automation)
Biến hạ tầng vật lý thành hệ thống có khả năng lập trình và tự động hóa theo chu kỳ nhằm hạn chế rủi ro an ninh mạng ngoài giờ hành chính.
* **Tích hợp Crontab:** Kết hợp bộ lập lịch của hệ điều hành Linux với Ansible Playbook để thực thi kịch bản hoàn toàn ngầm.
* **Đóng/Mở cổng tự động:** * `18:00` hàng ngày: Tự động ngắt (Shutdown) toàn bộ cổng truy cập (Access Port) của nhân viên.
    * `08:00` sáng hôm sau: Tự động khôi phục (No Shutdown) trạng thái mạng.
* **Cơ chế Fail-safe:** Kịch bản áp dụng bộ lọc đường dẫn nghiêm ngặt để tuyệt đối không tác động đến các cổng Uplink/Trunk, đảm bảo giữ vững đường quản trị SSH cho hệ thống trung tâm.

## Phục hồi thảm họa & Lưu trữ (Disaster Recovery)
Hệ thống bảo vệ dữ liệu cấu hình tự động (Auto-Backup) và khôi phục sự cố khẩn cấp (1-Click Restore).
* **Auto-Backup thời gian thực:** Cấu hình ngầm (`crontab`) tự động kéo bản `running-config` từ toàn bộ thiết bị về máy chủ lưu trữ mỗi 2 phút/lần.
* **Chính sách vòng đời dữ liệu (Retention Policy):** * Phân loại tự động các bản ghi theo thời gian (Time-stamped archive) và tách biệt bản mới nhất (Latest).
    * Module tự động quét và xóa bỏ các bản sao lưu cũ hơn 24 giờ nhằm tối ưu hóa dung lượng ổ cứng cho Server.
* **1-Click Disaster Recovery:** Khi xảy ra sự cố do xóa nhầm hoặc sai lệch cấu hình (Configuration Drift), kỹ sư chỉ cần chạy duy nhất một lệnh Playbook. Hệ thống sẽ tự động đối chiếu và bơm lại bản sao lưu nguyên vẹn gần nhất, khôi phục trạng thái mạng lập tức.

