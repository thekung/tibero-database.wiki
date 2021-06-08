# การใช้งาน Tibero Database
> Auther: Worathan Boonwijit   
> Position: Data Engineer   
> Company: Computer Union Co.,Ltd.
## EP1: การติดตั้ง Tibero Database ในระบบปฏิบัติการวินโดวส์
### Overview
Tibero (ทิเบอร์โร หรือ ทิเบโร) เป็น Enterprise Relational Database (RDBMS) จากบริษัท TmaxSoft ประเทศเกาหลีใต้ โดยสามารถติดตั้งได้ทั้งในระบบปฏิบัติการ Windows, Linux, AIX, HP-UX สำหรับการติดตั้งในตัวอย่างนี้จะเป็นการติดตั้งลงบนระบบปฏิบัติการ Windows ซึ่งเป็น GUI Mode
### Tibero สามารถแบ่งการติดตั้งออกเป็นโหมดได้ 2 โหมดคือ
> 1. GUI Mode สำหรับติดตั้งในระบบปฏิบัติการ WIndows
> 2. Console Mode สำหรับติดตั้งในระบบปฏิบัติการ Linux, AIX, HP-UX
### สรุปขั้นตอนการติดตั้ง
> 1. Download Installer
> 2. Generate License Key
> 3. Installation
> 4. Create Database
> 5. DB Connection
   
โดยสามารถแสดงเป็นแผนผังอย่างง่ายได้ดังนี้   
   
![Tibero step to installation](https://github.com/thekung/tibero-database/blob/main/img/step-to-install.png)
   
### เตรียมเครื่องที่ต้องการติดตั้ง
ในตัวอย่างนี้ผู้เขียนได้ใช้ระบบปฏิบัติการเป็น Windows 10 และติดตั้ง Java Runtime เรียบร้อยแล้ว *(การติดตั้ง Java จะติดตั้งตัว SDK หรือเฉพาะตัว Runtime ก็สามารถใช้งานได้)*

### 1. Download Installer
สามารถดาวน์โหลดตัวติดตั้งได้จาก [Tibero Download Page](https://technet.tmaxsoft.com/en/front/download/findDownloadList.do?cmProductCode=0301) 
```
https://technet.tmaxsoft.com/en/front/download/findDownloadList.do?cmProductCode=0301
```
การดาวน์โหลดและการขอ License ทดลองใช้จะต้องทำการลงทะเบียนก่อนจึงจะสามารถดำเนินการต่อได้
### 2. Generate License Key
บริษัท TmaxSoft อนุญาตให้ผู้ใช้ขอ License Trial เป็นการทดลองใช้งานได้เป็นระยะเวลา 6 เดือน 

### 3. Installation
ติดตั้งตามขั้นตอนที่ Wizard แนะนำ

### 4. Create Database
สร้าง Database โดยสำหรับภาษาไทยนั้นเลือกเป็น UTF8THASCII

### 5. DB Connection
ทดลองเข้าใช้งาน Database ด้วยเครื่องมือ tbStudio ซึ่งเป็นเครื่องมือที่ช่วยในการพัฒนาและบริหารจัดการ Tibero Database

# YOUTUBE VIDEO HERE