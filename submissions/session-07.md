# Session 07 - DApps, Wallet & Testnet Transactions 

* **Student:** Chu Thị Hương
* **GitHub:** https://github.com/huoniie.git
* **Submitted:** 2026-11-30
* **Commit:** https://github.com/huoniie/dev-lock-bootcamp.git


---

## 1. Summary 

* **Mạng thử nghiệm (Testnet):** Môi trường mô phỏng hoạt động giống hệt Mainnet nhưng sử dụng token thử nghiệm không có giá trị kinh tế thực (`tADA`), giúp lập trình viên và người dùng thử nghiệm ví, giao dịch và dApp an toàn.
* **Ví tự lưu ký (Self-custodial Wallet):** Sử dụng ví **Eternl** (tiện ích mở rộng trên trình duyệt) để tự quản lý khóa bí mật, tạo địa chỉ ví mạng Preprod và tương tác với các ứng dụng phi tập trung (dApps).
* **Luồng hoạt động của dApp:**
  1. **Frontend (Minswap):** Hiển thị giao diện và tạo yêu cầu kết nối ví / giao dịch.
  2. **Wallet (Eternl):** Quản lý tài sản, xác thực quyền sở hữu và ký số giao dịch.
  3. **Smart Contract & Blockchain:** Xử lý logic và ghi nhận trạng thái thay đổi lên sổ cái Cardano.

---

## 2. Practice & Evidence 

Dưới đây là chi tiết các bước thực hành đã hoàn thành dựa trên yêu cầu của buổi học:

### 2.1. Tạo ví Testnet
* **Công cụ:** Eternl Cardano Light Wallet (v2.3.3.1).
* **Cấu hình mạng:** Đã chuyển đổi sang mạng thử nghiệm **Pre-production (Preprod)**.
* **Tên tài khoản:** `_houng._ (#0)`
* **Địa chỉ ví nhận (Testnet Address):**
  ```text
  addr_test1qzazv36l0cgzgmhesgx6pp6f5yafy5fk4gwp7kd0gxaa726qc3cjkttaqtpwlvqrk3pgqmy0aukgdhthsskr43mhnmnsgtptqk
  ```
* *Lưu ý bảo mật:* Tuyệt đối không chia sẻ hay chụp ảnh cụm từ khôi phục (Seed Phrase) và khóa bí mật (Private Key).

### 2.2. Nhận token từ Faucet & Giao dịch thử nghiệm
* **Nguồn nhận:** Cardano Testnets Faucet (Pre-production).
* **Số lượng nhận:** `+10,000 tADA` (Test ADA).
* **Trạng thái:** Thành công (`Success`).
* **Địa chỉ Faucet gửi đi:**
  ```text
  addr_test1vzpwq95z3xyum8vqndgdd9mdnmafh3djcxnc6jemlgdmswcve6tkw
  ```

### 2.3. Kiểm tra giao dịch (Transaction & Explorer)
* **Transaction Hash (TxID):**
  ```text
  db004ebe6432db34a3ead761e636ce337e5289aa77cadf02040bd5e73f680258
  ```
* **Thời gian ghi nhận:** `11/30/2026, 10:27:08 AM` (Epoch 328).
* **Chi tiết trên ví & Explorer:** Giao dịch nhận `tADA` đã được xác nhận trên mạng lưới, số dư ví cập nhật thành `10,000 tADA`.

### 2.4. Kết nối ví (Connect Wallet) vào dApp
* **dApp sử dụng:** **Minswap** (Sàn giao dịch phi tập trung - DEX trên mạng Cardano Preprod: `testnet-preprod.minswap.org`).
* **Phương thức kết nối:** Sử dụng trình duyệt dApp tích hợp trên ví Eternl (dApp Browser) để kết nối trực tiếp tài khoản `_houng._` với giao diện Portfolio của Minswap.
* **Kết quả:** Minswap hiển thị chính xác địa chỉ ví (`addr_t...gtptqk`) và tổng tài sản hiện có là `10,000 tA` (ADA).

---

## 3. Checklist hoàn thành yêu cầu

- [x] Tạo ví testnet (Ví Eternl mạng Cardano Preprod)
- [x] Nhận token faucet (`10,000 tADA`)
- [x] Thực hiện/nhận transaction thành công
- [x] Xem và đối chiếu transaction hash trên lịch sử ví / Explorer
- [x] Connect wallet vào một dApp đơn giản (Kết nối thành công với Minswap Testnet)

---

## 4. Attachments 

1. `01-faucet-success.png`: Xác nhận nhận `10,000 tADA` từ Cardano Testnets Faucet kèm Transaction Hash.
<img width="1214" height="619" alt="image" src="https://github.com/user-attachments/assets/59f0e4c7-f1fa-474f-b412-265e02230e91" />


3. `02-eternl-transactions.png`: Lịch sử giao dịch nhận `+tA10,000` trên ví Eternl
  <img width="1534" height="900" alt="image" src="https://github.com/user-attachments/assets/0f0cf385-d83a-4fdc-a521-117385f17aa6" />


5. `03-eternl-dapp-browser.png`: Trình duyệt dApp trên ví Eternl chọn Minswap.
<img width="1496" height="955" alt="image" src="https://github.com/user-attachments/assets/1ca5181f-e67e-42d7-abf2-85041fd5dd3f" />


7. `04-minswap-connected.png`: Giao diện Minswap Portfolio hiển thị ví Eternl đã kết nối thành công với số dư `10,000 tA`.
   <img width="1530" height="954" alt="image" src="https://github.com/user-attachments/assets/e7a0c62d-00f0-4362-8e10-54a2040a0254" />

