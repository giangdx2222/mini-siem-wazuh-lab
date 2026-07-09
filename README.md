\# Mini SIEM \& Endpoint Monitoring Lab using Wazuh



Dự án xây dựng hệ thống giám sát an ninh (SIEM) thu nhỏ phục vụ mục đích nghiên cứu và phát hiện tấn công mạng.



\## 🏗️ Kiến trúc Hệ thống Lab

\- \*\*SIEM Server:\*\* Ubuntu Server (Chạy Wazuh qua Docker)

\- \*\*Monitored Agent:\*\* Kali Linux 



\## 🛠️ Giai đoạn 1: Chuẩn bị Môi trường SIEM Server

Cấu hình máy ảo Ubuntu Server: RAM 4GB, 2 Cores, Ổ cứng 15GB (Dynamic).



\### Các lệnh cài đặt Docker trên Ubuntu Server:

```bash

sudo apt update \&\& sudo apt upgrade -y

sudo apt install -y curl apt-transport-https ca-certificates gnupg lsb-release

curl -fsSL \[https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb \[arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \[https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(lsb\_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update \&\& sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin



