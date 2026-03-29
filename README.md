
markdown
# Microsoft Office 2021 Activation Guide


## 📥 Download Office Image

Download Office from the official link below:

[Download Office IMG](https://officecdn.microsoft.com/db/492350f6-3a01-4f97-b9c0-c7c6ddf67d60/media/en-us/ProPlus2024Retail.img)

---

## 📁 Step 1: Open Command Prompt
Run Command Prompt as **Administrator**, then go to Office folder:


## 📁 Step 1: Open Command Prompt
Run Command Prompt as **Administrator**, then go to Office folder:

```

cd "C:\Program Files\Microsoft Office\Office16"

```

---

## 📄 Step 2: Install All License Files

```

for /f %x in ('dir /b ..\root\Licenses16\ProPlus2021VL_KMS*.xrm-ms') do cscript ospp.vbs /inslic:"..\root\Licenses16%x"

```

---

## 📄 Step 3: Install Required License Files

```

cscript ospp.vbs /inslic:"..\root\Licenses16\ProPlus2021VL_KMS_Client_AE-ppd.xrm-ms"
cscript ospp.vbs /inslic:"..\root\Licenses16\ProPlus2021VL_KMS_Client_AE-ul-oob.xrm-ms"
cscript ospp.vbs /inslic:"..\root\Licenses16\ProPlus2021VL_KMS_Client_AE-ul.xrm-ms"

```

---

## ⚙️ Step 4: Set Port

```

cscript ospp.vbs /setprt:1688

```

---

## 🧹 Step 5: Remove Old Product Key

```

cscript ospp.vbs /unpkey:6F7TH >nul

```

---

## 🔑 Step 6: Install New Product Key

```

cscript ospp.vbs /inpkey:FXYTK-NJJ8C-GB6DW-3DYQT-6F7TH

```

---

## 🌐 Step 7: Set KMS Server

```

cscript ospp.vbs /sethst:e8.us.to

```

---

## ✅ Step 8: Activate Office

```

cscript ospp.vbs /act

```

---

## ⚠️ Notes

- Run CMD as **Administrator**
- Internet connection required
- Works for **Office 2021 Volume License (KMS Client)**

```

If you want, I can also make:

* ✅ `.bat` auto-run file
* ✅ step-by-step screenshots guide
* ✅ error troubleshooting section

Just tell me 👍
