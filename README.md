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
- **Tự động hóa triển khai (Automated Provisioning):**
  - Sử dụng Ansible Playbook để đẩy cấu hình nền tảng (Hostname, Account, SSH, SNMP) đồng loạt cho toàn bộ thiết bị.
  - Ứng dụng Jinja2 Templating để tách biệt dữ liệu biến (IP, VLAN ID) và file cấu hình mẫu, giúp sinh lệnh cấu hình chuẩn xác cho từng thiết bị.
- **Giám sát và Kiểm tra tính tuân thủ (Compliance & Monitoring):**
  - Phát triển Python Script để đối soát cấu hình thực tế với cấu hình chuẩn nhằm phát hiện các thay đổi trái phép (Configuration Drift).
  - Tự động thu thập dữ liệu và xuất báo cáo trạng thái Interface, bảng định tuyến dưới định dạng `.json`/`.csv`.
- **Sao lưu và Phục hồi tự động (Backup & Recovery):**
  - Thiết lập kịch bản tự động sao lưu cấu hình (Running-config) định kỳ từ thiết bị về server.
  - Xây dựng quy trình khôi phục cấu hình tự động từ bản sao lưu gần nhất khi xảy ra sự cố mất dữ liệu.

### Kết quả đạt được
- Giảm thiểu sai sót do thao tác thủ công và loại bỏ tình trạng cấu hình không nhất quán giữa các thiết bị.
- Hoàn thiện bộ mã nguồn quản trị gồm Ansible Playbooks và Python Scripts có khả năng tái sử dụng cao.
- Tối ưu hóa thời gian quản trị thông qua việc tự động hóa các tác vụ lặp đi lặp lại.
