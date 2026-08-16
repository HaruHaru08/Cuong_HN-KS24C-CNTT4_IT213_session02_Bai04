# BÀI 4: THỰC HÀNH CẤU HÌNH — CÀI ĐẶT HYBRID AI RUNTIME

## CÁCH CHẠY ỨNG DỤNG Ở PROFILE CLOUD TỪ CLI

Khi cần chuyển ứng dụng từ môi trường **local** (chạy Ollama) sang môi trường **cloud** (gọi Gemini 2.5 Flash qua OpenRouter), ta cần kích hoạt profile `cloud` và cung cấp giá trị biến môi trường `OPENROUTER_API_KEY`.

Dưới đây là các lệnh CLI áp dụng cho từng hệ điều hành:

### 1. Trên Windows PowerShell
```powershell
# Bước 1: Thiết lập biến môi trường API Key
$env:OPENROUTER_API_KEY="sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

# Bước 2: Khởi chạy ứng dụng với Profile 'cloud'
.\gradlew bootRun --args='--spring.profiles.active=cloud'
```

### 2. Trên Windows Command Prompt (CMD)
```cmd
:: Bước 1: Thiết lập biến môi trường API Key
set OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

:: Bước 2: Khởi chạy ứng dụng với Profile 'cloud'
gradlew bootRun --args="--spring.profiles.active=cloud"
```

### 3. Trên Linux / macOS (Bash hoặc Zsh)
```bash
# Đặt biến môi trường và chạy trực tiếp trên 1 dòng lệnh
OPENROUTER_API_KEY="sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" ./gradlew bootRun --args='--spring.profiles.active=cloud'
```

### 4. Chạy trực tiếp từ file JAR đóng gói (Production Deployment)
```bash
# Biên dịch file executable JAR
./gradlew bootJar

# Chạy file JAR với System Property hoặc Environment Variable
java -jar -Dspring.profiles.active=cloud -DOPENROUTER_API_KEY="sk-or-v1-xxxx" build/libs/IT213_Al_Integration_in_Action-0.0.1-SNAPSHOT.jar

