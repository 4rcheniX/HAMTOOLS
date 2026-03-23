# 🏆 HaLog Setup Guide

This guide explains how to retrieve the required **session cookie (`HAMS`)** and **`log_idaward`** so you can use the halog_qso_export.py script successfully.

---

## 📌 Requirements

* Python3 and required libraries: 

        python --version
        python -m pip install --upgrade pip
        pip install requests
        pip install beautifulsoup4

* A valid account on https://hamaward.cloud
* Logged-in session in your browser (Chrome recommended)

---

# 🆔 1. Get `log_idaward` (Award ID)

This ID identifies a specific award.

---

## 🧭 Steps

1. Open:

   ```
   https://hamaward.cloud/account
   ```

3. Navigate to the:

   ```
   Hunter Award List
   ```

4. Open **DevTools**:

   ```
   * Press `F12`
   * Or right-click → **Inspect**
   ```

3. Click:

   ```
   Fetch/XHR
   ```

4. Click on **any award** in the Hunter list

5. In Network panel, find a request (last):

   ```
   api
   ```

6. Click it → open **Payload tab**

---

## 🔍 You will see:

   ## ✅ Example

   ```
   act: 27
   log_idaward: 530cayoir64l3cypoe2b8uwt6gr1yx
   ```

---

## ✅ Copy this value:

```
530cayoir64l3cypoe2b8uwt6gr1yx
```

---

---

# 🔑 2. Get Your Session Cookie (`HAMS`)

The script does **not perform login automatically**.
Instead, it uses your existing browser session.

---

## 🧭 Steps

1. Stay on HamAward Hunter Award List with the **DevTools** panel opened:

5. Go to:

   ```
   Application → Storage → Cookies → https://hamaward.cloud
   ```

6. Find the cookie named:

   ```
   HAMS
   ```
   ## ✅ Example

   ```
   HAMS=ad9297670c89p83ftrlxnra
   ```

7. Copy its value

---

```
ad9297670c89p83ftrlxnra
```

---

# 🚀 3. Run the Script

Once you have both:

* ✅ `log_idaward`
* ✅ `HAMS` cookie

You can run the script in the INTERACTIVE MODE:

   ```
   python halog_qso_export.py
   ```

```
Provide the LOG_ID and HAMS cookie on the prompt:
    python halog_qso_export.py

    === HA Log Export Script ===

    Enter LOG_ID: PASTE AWARDID HERE
    Enter HAMS cookie: PASTE YOUR COOKIE HERE
    Enter EVENT NAME (optional): NAME YOUR LOGFILE
```    

```
## ⚠️ Notes

* When you paste your cookie on the script prompt, it will remain hidden (empty), just pres enter and continue
* Cookie expires after some time
* If script stops working → repeat this step
```

```
OR run the script with the attribute flags given on run:

    python halog_qso_export.py --logid PASTE AWARDID HERE --cookie PASTE YOUR COOKIE HERE [--event MY EVENT NAME HERE]

    eg.
    python halog_qso_export.py --logid 530ocayoir64lc3ypoe2b8uwtfgr61ryx --cookie ad9297670c89p83ftrlxnra --event myeventname1

```


---

# ⚠️ Troubleshooting

## ❌ "Could not extract QSOs (Incorrect attributes given)" error

* Your cookie is invalid or expired
* Re-copy `HAMS` from browser
OR
* Your award id is invalid
* Re-copy `log_idaward` from browser

---

## ❌ No awards found

* Make sure you're using:

  ```
  act=20
  tab=hunter
  ```
* Ensure you are logged in

---

## ❌ Empty response

* Check:

  * Cookie still valid
  * Correct `log_idaward`

---

# 🔒 Security Notes

* Never share your `HAMS` cookie
* It gives full access to your account
* Treat it like a password

---

# ✅ Summary

| Item          | How to get                 |
| ------------- | -------------------------- |
| `HAMS`        | DevTools → Cookies         |
| `log_idaward` | Network → `act=27` request |

---

## 🎯 You're ready!

You now have everything needed to use the script reliably.

---
