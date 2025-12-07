# 🔐 Secure File Transfer System

A Java-based file transfer application that ensures secure transmission of files using strong encryption techniques such as AES, DES, and Blowfish. This project enables authenticated users to encrypt, send, receive, and decrypt files securely over a network.

---

## 📌 Project Features

- User registration and login system
- File encryption using AES, DES, or Blowfish (user-selected)
- Secure file transmission between users
- Decryption module to restore received files
- Logging and transfer tracking for audit purposes

---

## 🧱 Technologies Used

- **Frontend/Backend**: Java (JDK 8+), NetBeans
- **Database**: MySQL (5.7 or later)
- **Server**: WampServer / XAMPP
- **Encryption**: AES, DES, Blowfish
- **UI Framework**: Java Swing (Desktop GUI)

---

## 🖥️ System Requirements

| Component | Requirement |
|----------|-------------|
| OS | Windows 10 or higher |
| Java | JDK 8 or later |
| IDE | NetBeans (v8.2 recommended) |
| Database | MySQL |
| RAM | Minimum 4 GB |
| Storage | 250 GB (free space) |

---

## ⚙️ Setup Instructions

### 1. Environment Setup
- Download and install:
  - [Java JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
  - [NetBeans IDE](https://netbeans.apache.org/download/index.html)
  - [WampServer](http://www.wampserver.com/en/)

### 2. Database Setup
- Launch **WampServer** and open **phpMyAdmin**.
- Create a database named:
- Import the provided `database.sql` file.

### 3. Project Setup
- Open NetBeans and import the project.
- Build and run the application via the IDE.

---

## 🔐 How to Use

### 👤 Register as a New User
- Launch the app → go to registration page → submit your details.

### 🔓 Login
- Enter your username/password to access the dashboard.

### 📤 Encrypt & Send a File
- Upload a file → select encryption method (AES, DES, Blowfish) → enter recipient info → send.

### 📥 Receive & Decrypt a File
- Access "Inbox" → select received file → input key (if required) → decrypt → download.

---

## 🧪 Testing & Validation

- ✅ User registration and login tested with valid/invalid inputs.
- ✅ File encryption verified for all supported algorithms.
- ✅ Secure transmission and decryption confirmed via sample sessions.
- ✅ SQL schema tested for insert/query performance.

---

## 📚 Documentation

- Full system documentation available in [`Documentation.docx`](./Documentation.docx)  
Includes:
- Architecture diagrams
- Module flow
- Test cases
- User & installation guide

---

## 📌 Future Enhancements

- Add support for RSA & hybrid encryption
- Cloud-based file storage integration
- Mobile app version (Android)
- Role-based user permissions (admin/user)

---

## 👤 Author

**Shitil Shashidhar Shetty**  
M.S. Cybersecurity and Privacy – NJIT  
📧 shitilshetty99@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/shitil-shetty)


