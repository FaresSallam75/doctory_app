<div align="center">

<img src="docs/images/logo.png" alt="logo" width="220" />

# Doctory · دكتوري

**Book a doctor, talk to them, and rate the visit, in Arabic and English.**
A Flutter app for patients and doctors, with a PHP/MySQL API and an admin web panel.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![Database](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![State](https://img.shields.io/badge/state-Cubit-8A2BE2)
![Status](https://img.shields.io/badge/status-pre--release-orange)

[Features](#features) · [Engineering](#engineering-highlights) · [How to use](#how-to-use) · [Privacy](#privacy) · [العربية](#نبذة-بالعربية)

</div>

> This is the public showcase. The source code is in a private repository.

| Find a doctor | Book a free slot | Manage visits |
|:---:|:---:|:---:|
| <img src="docs/screenshots/doctors.png" width="220" alt="List of doctors with ratings"/> | <img src="docs/screenshots/booking.png" width="220" alt="Booking screen with free time slots"/> | <img src="docs/screenshots/appointments.png" width="220" alt="Patient appointments grouped by status"/> |
| **Chat with the doctor** | **Doctor's requests** | **Doctor's ratings** |
| <img src="docs/screenshots/chat.png" width="220" alt="Chat between a patient and a doctor"/> | <img src="docs/screenshots/doctor_schedule.png" width="220" alt="Doctor's appointments with approve and cancel"/> | <img src="docs/screenshots/doctor_ratings.png" width="220" alt="Doctor's own ratings and comments"/> |

<sub>Real app screens with invented sample data.</sub>

## Features

| Patient | Doctor | Admin |
|---|---|---|
| Search by specialty, nearest first | Set price, hours, and days off | Get an email for each new licence |
| Book, reschedule, or cancel | Approve, cancel, and complete visits | Review licences before doctors are listed |
| Chat, voice calls, and video calls | Chat and call patients | Suspend or reopen a doctor |
| Reminders 24 and 2 hours before | Confirm cash received | Confirm cash payments |
| Rate a paid visit | Read ratings and comments | Decide refund requests |

## Engineering Highlights

Doctory began in 2025 as a client project for Palcode. In December 2026 I reworked its security, booking, and database. These were the main problems:

| Problem | Solution |
|---|---|
| Two patients could book the same time | A unique key in the database allows only one booking per slot |
| The server trusted the user ID sent by the app | The ID now comes from an expiring access token |
| Passwords used an old hash | They were upgraded to bcrypt, with no forced reset |
| Dates were stored as text | A repeatable migration converts them and reports any it can't read |
| Anyone could be listed as a doctor | An admin reviews the medical licence first |
| A failed reminder could be lost | It is marked as sent only after Firebase accepts it, and retried otherwise |

## Architecture

```mermaid
flowchart LR
    UI[Flutter screens] <--> C[Cubits]
    C --> R[Repositories]
    R -->|access token| API[PHP API]
    API --> DB[(MySQL)]
    ADM[Admin panel] --> DB
    JOB[Reminder job] --> DB
    API --> FCM[Firebase Messaging]
    JOB --> FCM
    FCM --> UI
```

- **App:** Flutter, Cubit, get_it, Hive, Google Maps, ZEGOCLOUD calls
- **Server:** PHP with PDO and no framework, MySQL/MariaDB, Firebase Cloud Messaging, PHPMailer

## How to Use

**Patient**
1. Create an account and accept the privacy policy.
2. Choose a doctor, tap **Book an Appointment**, and pick a free time.
3. Wait for the doctor's approval. You can reschedule until then.
4. After the visit, pay in cash, tap **I paid in cash**, and rate the visit.

**Doctor**
1. Create a doctor account, then add your price, hours, and working days.
2. Send your medical licence from Profile. Patients can find you once it is accepted.
3. Approve requests, complete each visit after its time, and tap **Cash received**.

> Doctory isn't for emergencies. In an emergency, call an ambulance.

## Privacy

- **No ads, no selling of data, and no card details.**
- Chats are between the patient and the doctor, and the admin panel doesn't show them. They are stored on the server and aren't end-to-end encrypted.
- Other patients see only a doctor's average rating and count. Names and comments go to that doctor alone.
- A patient's location is optional. It is used to sort doctors by distance and isn't stored.
- Licence documents can be opened only from the admin panel.
- Deleting your account in the app removes your personal details and chats. Appointment and payment records stay without your name or contact details.
- Firebase delivers notifications, including the start of a new message, and ZEGOCLOUD carries calls.

The full policy is shown in the app. It is a draft awaiting legal review.

## Status

**Pre-release.** The app isn't on any store yet. The API was tested on a copy of the project's database, and a full test on real phones comes next. Payment is **cash only** for now.

**Next:** a full booking test on two phones, then Google Play, then card and wallet payments.

## Contact

Open an [issue](../../issues) for a problem or suggestion, or reach me through my [GitHub profile](https://github.com/FaresSallam75). Please don't post security problems in a public issue.

---

## نبذة بالعربية

<div dir="rtl">

**دكتوري** تطبيق لحجز مواعيد الأطباء والتواصل معهم، مبني بـ Flutter مع سيرفر PHP وقاعدة بيانات MySQL ولوحة إدارة. بدأ عام 2025 كمشروع للعميل Palcode، ثم أعدت بناء الأمان والحجز وقاعدة البيانات فيه في ديسمبر 2026.


**للمريض**
1. أنشئ حسابًا ووافق على سياسة الخصوصية.
2. اختر طبيبًا، واضغط «احجز موعدًا»، ثم اختر وقتًا متاحًا.
3. انتظر تأكيد الطبيب. يمكنك تغيير الموعد قبل ذلك.
4. بعد الكشف ادفع نقدًا، واضغط «دفعت نقدًا»، ثم قيّم الزيارة.

**للطبيب**
1. أنشئ حساب طبيب، وأضف سعرك وساعات عملك وأيامه.
2. أرسل ترخيصك الطبي من الملف الشخصي. تظهر للمرضى بعد قبوله.
3. أكّد المواعيد، ثم سجّل إتمام الزيارة واضغط «استلمت النقد».

**الخصوصية:** لا إعلانات ولا بيع للبيانات. لا تعرض لوحة الإدارة المحادثات، وهي محفوظة على السيرفر وغير مشفرة من طرف إلى طرف. موقع المريض اختياري ولا يُحفظ. حذف الحساب من التطبيق يمحو بياناتك الشخصية ومحادثاتك. السياسة الكاملة داخل التطبيق، وهي مسودة تنتظر المراجعة القانونية.

**الحالة:** لم يُنشر على أي متجر بعد، والدفع نقدي فقط. الخطوة التالية تجربة كاملة على هواتف حقيقية.

</div>

---

© 2026 Fares Sallam. All rights reserved.
