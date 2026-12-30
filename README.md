<div align="center">

<img src="docs/images/logo.png" alt="Doctory logo" width="240" />

# Doctory · دكتوري

**A clinic booking and telemedicine app for patients, doctors, and admins, built with Flutter and a PHP/MySQL API.**
Find a doctor, book a free slot, chat or call, pay in cash at the clinic, and rate the visit, in Arabic and English.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/backend-PHP%208.1%2B-777BB4?logo=php&logoColor=white)
![Database](https://img.shields.io/badge/database-MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![State](https://img.shields.io/badge/state-BLoC%20%2F%20Cubit-8A2BE2)
![Payment](https://img.shields.io/badge/payment-cash-0F4C3A)
![Status](https://img.shields.io/badge/status-pre--release-orange)

[العربية](#نبذة-بالعربية) · [Features](#features) · [Architecture](#architecture) · [How to Use](#how-to-use) · [Privacy](#privacy)

</div>

> This repository is the public showcase for Doctory. The source code is maintained in a private repository.

---

## Table of Contents

1. [Overview](#overview)
2. [Screenshots](#screenshots)
3. [Features](#features)
4. [How to Use](#how-to-use)
5. [Appointment Lifecycle](#appointment-lifecycle)
6. [Tech Stack](#tech-stack)
7. [Architecture](#architecture)
8. [Engineering Highlights](#engineering-highlights)
9. [From Old Project to Current Version](#from-old-project-to-current-version)
10. [Privacy](#privacy)
11. [Security](#security)
12. [Project Status](#project-status)
13. [Roadmap](#roadmap)
14. [Contact](#contact)
15. [License](#license)
16. [نبذة بالعربية](#نبذة-بالعربية)

---

## Overview

**Doctory** connects patients with licensed doctors. It has three roles:

- **Patient:** finds a doctor by specialty, books a free slot, chats or calls, pays in cash, and rates the visit.
- **Doctor:** submits a medical licence, sets working hours and days off, approves visits, and confirms cash received.
- **Admin:** reviews licences and handles refund requests from a web panel.

It began as an older project of mine. I later reworked its security, booking logic, database, and interface. [What changed](#from-old-project-to-current-version) is described below.

---

## Screenshots

| Doctors | Book a slot | Patient appointments |
|:---:|:---:|:---:|
| <img src="docs/screenshots/doctors.png" width="220" alt="List of doctors with ratings"/> | <img src="docs/screenshots/booking.png" width="220" alt="Booking screen with free time slots"/> | <img src="docs/screenshots/appointments.png" width="220" alt="Patient appointments grouped by status"/> |

| Chat | Doctor's appointments | Doctor's ratings |
|:---:|:---:|:---:|
| <img src="docs/screenshots/chat.png" width="220" alt="Chat between a patient and a doctor"/> | <img src="docs/screenshots/doctor_schedule.png" width="220" alt="Doctor's appointments with approve and cancel"/> | <img src="docs/screenshots/doctor_ratings.png" width="220" alt="Doctor's own ratings and comments"/> |

<sub>Rendered from the app's own screens with sample data. All names, numbers, and comments are invented.</sub>

---

## Features

### 🧍 Patient
- Browse doctors, or search by specialty with the **nearest doctor first**.
- See only the times that are **actually free**. Days off are greyed out.
- Reschedule a pending visit, or cancel within the clinic's cancellation window.
- Chat with text and images, and make voice or video calls.
- Record a cash payment, request a refund, and rate a paid visit once.
- Get reminders about **24 hours and 2 hours** before an approved visit.

### 🩺 Doctor
- Submit a **medical licence** (image or PDF). The profile stays hidden from patients until an admin accepts it.
- Set the price, working hours, weekly working days, and single days off.
- Approve, cancel, and complete visits. A visit can't be completed before its time.
- Confirm cash received.
- Read ratings and comments in **My ratings**.

### 🛠️ Admin (web panel)
- Get an email when a new licence is waiting, then accept the doctor or ask for a new document.
- Suspend a doctor, or reopen the account for review.
- View appointments and payments, confirm cash, and decide refund requests.

### ⚙️ App
- **Arabic and English**, with right-to-left layout. Push notifications arrive in the recipient's language.
- Privacy policy consent, which is asked again when the policy changes.
- In-app account deletion.
- A clear screen when there is no connection.

---

## How to Use

The app isn't on a store yet. These steps show how it works in the current version.

### Patient
1. **Create an account** as a patient, and accept the privacy policy.
2. **Find a doctor** in the Doctors tab, or search by specialty. If you allow location access, the nearest doctors come first.
3. **Book:** open the doctor's page, tap **Book an Appointment**, then choose a day and a free time.
4. **Wait for approval.** The visit is under **Upcoming** until the doctor approves it, then it moves to **Approved**. You can reschedule while it is still upcoming.
5. **Talk to the doctor** by chat, voice call, or video call if you need to.
6. **After the visit,** pay in cash and tap **I paid in cash**. The doctor confirms the payment.
7. **Rate the visit** from the **Paid** tab. You can also request a refund there within the refund window.

### Doctor
1. **Create a doctor account** and choose your specialty.
2. **Complete your profile:** price, working hours, working days, and days off.
3. **Send your medical licence** from Profile, as a photo or PDF. Patients can find you after an admin accepts it.
4. **Approve or cancel** new requests in the Appointments tab.
5. **Complete the visit** once its time comes, then tap **Cash received**.
6. **Read your ratings** in Profile, under **My ratings**.

To change the language or notifications, or to see archived visits, open **Profile → Settings**.

> Doctory is for booking and communication. It isn't for emergencies: call an ambulance instead.

---

## Appointment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: Patient books
    Pending --> Approved: Doctor approves
    Pending --> Cancelled: Either side cancels
    Approved --> Cancelled: Doctor cancels, or patient in time
    Approved --> Completed: Doctor completes the visit
    Completed --> Paid: Cash recorded
    Paid --> Rated: Patient rates
    Rated --> [*]
    Cancelled --> [*]
```

A pending or approved visit is **archived** two days after its time. This is worked out from the date on each read, so it needs no scheduled job. The doctor can still complete an approved visit from the archive, so payment and rating aren't lost.

---

## Tech Stack

| Layer | Technology |
|---|---|
| App | Flutter · Dart |
| State management | BLoC / Cubit · Equatable · `ValueNotifier` for local UI state |
| Dependency injection | get_it |
| Networking | http · dartz (`Either`) |
| Local storage | Hive |
| Backend | PHP 8.1+ (no framework) · PDO |
| Database | MySQL / MariaDB |
| Notifications | Firebase Cloud Messaging, sent from the server · flutter_local_notifications |
| Calls | ZEGOCLOUD |
| Maps & location | Google Maps · geolocator · geocoding |
| Email | PHPMailer |

---

## Architecture

```mermaid
flowchart LR
    UI[Screens & Widgets] -->|calls| C[Cubits]
    C -->|emit states| UI
    C --> R[Repositories]
    R --> H[HTTP client<br/>Bearer token]
    H --> API[PHP API]
    ADM[Admin web panel] --> DB
    API --> DB[(MySQL)]
    CRON[Reminder job] --> DB
    API --> FCM[Firebase Cloud Messaging]
    CRON --> FCM
    FCM --> UI
    UI <--> Z[ZEGOCLOUD calls]
```

- **The server decides.** Prices, free slots, status changes, and permissions are checked on the server, not trusted from the app.
- **One client, one place for errors.** Expired sessions, required consent, timeouts, and lost connections are handled in a single HTTP client.
- **Dependencies are injected**, so screens can run against a fake API. The screenshots above were made that way.

---

## Engineering Highlights

**Two patients can't take the same slot.**
Checking for a free slot and then inserting leaves a gap where two requests can both succeed. Here a unique key on doctor, time, and an active flag decides, so the second insert fails and that patient is asked to pick another time. Cancelling sets the flag to `NULL`, which frees the slot because MySQL allows repeated `NULL`s in a unique key.

**Identity comes from the token, never from the request.**
The API takes the caller's ID from the access token and ignores any ID the app sends. Each status change is one `UPDATE` that also checks the owner and the current status.

**Old passwords were upgraded without a forced reset.**
The migration wraps each legacy hash in bcrypt right away. At the next successful login, it is replaced with a clean bcrypt hash of the password.

**The migration doesn't guess.**
Dates that were stored as text are converted to real dates, and the original text is kept. A date that can't be read is reported for a person to fix. The script can be run again safely.

**Reminders aren't lost or repeated.**
A reminder is marked as sent only after Firebase accepts it, so a failed one is retried on the next run. Moving a visit schedules its reminders again.

---

## From Old Project to Current Version

| Area | Before | Now |
|---|---|---|
| Access | The app sent the user's ID | Expiring access token per login, checked on the server |
| Passwords | Legacy hashes | bcrypt, with limits on login and reset attempts |
| Booking | Fixed list of hours | Real free slots, with double booking blocked by the database |
| Dates | Stored as text | Real date columns, converted by a repeatable migration |
| Doctors | Listed without review | Licence review before a doctor appears |
| Ratings | Placeholder numbers | Tied to a real, paid visit |
| Language | English | Arabic and English, in the app and in notifications |

---

## Privacy

Appointments can reveal something about a person's health, so the app treats them as sensitive.

| Data | Why it is used | Who sees it |
|---|---|---|
| Name, email, phone, photo | Account and booking | The doctor you book or message, and admins |
| Appointments | Booking and reminders | Your doctor and admins |
| Chat messages and files | Talking to your doctor | You and that doctor. The admin panel doesn't show them |
| Rating and comment | Feedback | The rated doctor. Other patients see only the average and count |
| Payment amount, method, and status | Fees and refunds | Your doctor and admins. No card details are collected |
| Patient location (optional) | Sorting doctors by distance | Used for the search and not stored |
| Doctor's licence | Review before listing | Admins only |

- **No ads, and no selling of data.**
- **Consent comes first.** The app asks again when the policy changes in substance.
- **You can delete your account in the app** (Profile → Delete Account). This removes your name, contact details, photo, and chats, and cancels upcoming visits. Appointment and payment records stay without your name or contact details.
- **Other services involved:** Firebase delivers notifications, including the start of a new message. ZEGOCLOUD carries calls. The phone's map services look up addresses.
- **Chats aren't end-to-end encrypted.** They are stored on the app's server.

The full policy is shown inside the app in Arabic and English. It is still a draft awaiting legal review, and will be published before release.

---

## Security

- Access tokens are random, stored only as hashes, and expire. Resetting a password signs out every device.
- Passwords are stored with bcrypt, and repeated wrong attempts are limited.
- Licence documents are stored outside public access and open only from the admin panel.
- Uploads are checked by content, renamed, and limited in size.
- No keys or user data are published in this repository. If you find a security problem, contact me through my [GitHub profile](https://github.com/FaresSallam75) and don't post the details in a public issue.

---

## Project Status

**Pre-release.** The API has been tested over HTTP on a copy of the project's database, and key screens have been checked with widget tests. A full test on real phones comes next, and the app isn't on any store yet.

Payment is **cash only** for now. Card and wallet payment through Paymob is built but turned off, and hasn't been tested with a live account.

---

## Roadmap

- [ ] Full booking test on two phones
- [ ] Google Play release
- [ ] Card and wallet payments
- [ ] Server-issued tokens for calls

---

## Contact

To report a problem or suggest a feature, open an [issue](../../issues). For work inquiries, contact me through my [GitHub profile](https://github.com/FaresSallam75).

---

## License

© 2026 Fares Sallam. All rights reserved.
Screenshots and descriptions in this repository may not be reused without permission.

---

## نبذة بالعربية

<div dir="rtl">

**دكتوري** تطبيق لحجز مواعيد الأطباء والتواصل معهم، مبني بـ Flutter مع API بلغة PHP وقاعدة بيانات MySQL. بدأ كمشروع قديم، ثم طوّرت الأمان والحجز وقاعدة البيانات والواجهة.

- **المريض:** يبحث عن طبيب حسب التخصص، ويحجز من المواعيد المتاحة فعلًا، ويتواصل بالمحادثة أو المكالمات، ويدفع نقدًا، ثم يقيّم الزيارة.
- **الطبيب:** يرسل ترخيصه الطبي للمراجعة، ويحدد سعره ومواعيده وإجازاته، ويؤكد المواعيد واستلام النقد، ويرى تقييماته.
- **المدير:**  يصله بريد عند كل ترخيص جديد، ويراجع التراخيص والمدفوعات وطلبات الاسترداد من لوحة ويب.

### كيفية الاستخدام

**للمريض:**
1. أنشئ حسابًا ووافق على سياسة الخصوصية.
2. اختر طبيبًا من تبويب الأطباء، أو ابحث بالتخصص.
3. اضغط «احجز موعدًا»، ثم اختر اليوم والوقت المتاح.
4. انتظر تأكيد الطبيب. يمكنك تغيير الموعد قبل تأكيده.
5. بعد الكشف ادفع نقدًا واضغط «دفعت نقدًا»، ثم قيّم الزيارة.

**للطبيب:**
1. أنشئ حساب طبيب واختر تخصصك.
2. أكمل بياناتك: السعر، وساعات العمل، وأيام العمل والإجازات.
3. أرسل ترخيصك الطبي من الملف الشخصي. تظهر للمرضى بعد قبوله.
4. أكّد المواعيد أو ألغها، ثم سجّل إتمام الزيارة واستلام النقد.

التطبيق للحجز والتواصل، ولا يناسب الحالات الطارئة.

### الخصوصية

- لا إعلانات، ولا بيع للبيانات، ولا طلب لبيانات البطاقات.
- محادثاتك بينك وبين الطبيب، ولا تعرضها لوحة الإدارة. وهي محفوظة على السيرفر وغير مشفرة من طرف إلى طرف.
- يرى المرضى متوسط تقييم الطبيب وعدد التقييمات فقط، أما الاسم والتعليق فيراهما الطبيب نفسه.
- موقع المريض اختياري، ويُستخدم لترتيب الأطباء حسب المسافة ولا يُحفظ.
- يمكنك حذف حسابك من التطبيق، فتُحذف بياناتك الشخصية ومحادثاتك، وتبقى سجلات المواعيد والدفع دون اسمك أو بيانات تواصلك.
- السياسة الكاملة معروضة داخل التطبيق، وما زالت مسودة تنتظر المراجعة القانونية.

**أبرز الحلول التقنية:** قاعدة البيانات نفسها تمنع حجز موعد واحد مرتين، وهوية المستخدم تُؤخذ من رمز الدخول لا من الطلب، وكلمات المرور القديمة رُقّيت دون إجبار أحد على تغييرها.

**الحالة:** لم يُنشر التطبيق على أي متجر بعد، والخطوة التالية تجربة كاملة على هواتف حقيقية. الدفع نقدي فقط حاليًا.

الكود المصدري محفوظ في مستودع خاص، وهذا المستودع للعرض فقط.

</div>

<div align="center">

Made with ❤️ by **Fares Sallam**

</div>
