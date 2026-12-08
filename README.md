# VIMS — Vindhya Group Of Institutions (College Management App)

An Android application built in **Java** with **XML layouts** and **Firebase** for managing students, faculty, subject allotments, lecture attendance, timetables, year promotions, and campus notices.

---
## 📥 Download VIMS App

Download and install the latest version of the VIMS Android application.

[**Download VIMS APK**](https://github.com/Dheerendra22/VIMS-Android-App/releases/latest/download/app-debug.apk)

**Installation:**
1. Download the APK file.
2. Open the downloaded APK on your Android device.
3. Allow installation from unknown sources if Android asks.
4. Install and launch the VIMS app.

## Tech Stack & Build Configuration

| Component | Details |
| :--- | :--- |
| **App Name** | `VIMS` (`app/src/main/res/values/strings.xml`) |
| **Namespace / Application ID** | `com.College.Vindhya_Group_Of_Institutions` |
| **Language & UI** | Java 8 (`VERSION_1_8`), XML Views |
| **SDK Versions** | `minSdk = 24`, `compileSdk = 34`, `targetSdk = 34` |
| **Build System** | Gradle `8.2`, AGP `8.2.2`, Google Services `4.4.1` |
| **Recommended Gradle JDK** | JDK 17 (Gradle 8.2 supports Java `1.8` – `19`) |

### Key Dependencies (`app/build.gradle.kts`)
- **AndroidX & UI**: `appcompat:1.6.1`, `material:1.11.0`, `constraintlayout:2.1.4`, `activity:1.8.2`
- **Responsive Sizing**: `com.intuit.sdp:sdp-android:1.1.0`, `com.intuit.ssp:ssp-android:1.1.0`
- **Firebase**: `firebase-auth:22.3.1`, `firebase-firestore:24.10.3`, `firebase-database:20.3.1`, `firebase-storage:20.3.0`
- **Image Loading & Dialogs**: `picasso:2.8`, `de.hdodenhof:circleimageview:3.1.0`, `com.orhanobut:dialogplus:1.11@aar`
- **Networking**: `com.android.volley:volley:1.2.1`

---

## Architecture Overview

The app follows an **Activity-centric MVC** structure without ViewModels, Repositories, or Dependency Injection:
- Activities and `RecyclerView.Adapter` classes interact directly with **Firebase Auth**, **Cloud Firestore**, **Firebase Realtime Database**, **Firebase Storage**, **Volley**, and `SharedPreferences`.
- **Session Cache**: `SharedPreferences("Profile", MODE_PRIVATE)` stores the logged-in user's details locally for fast dashboard rendering and Firestore verification.

### Navigation Flow

```text
Splash (1.5s)
  └── Login
        ├── Role = "Admin" / "Teacher" ──▶ Admin_Dashboard
        │     ├── Student_Register       (Add Student)
        │     ├── Faculty_Register       (Add Faculty)
        │     ├── Filter_Student ──▶ Update_Student (Edit/Delete Student)
        │     ├── Update_Faculty         (Edit/Delete Faculty)
        │     ├── Sub_Allot ──▶ Subject_List (Assign/Remove Subjects)
        │     ├── Teacher_Attendance     (Manual Attendance Entry)
        │     ├── Attend_Lecture         (Increment Held Lectures Count)
        │     ├── PutCode                (Set/Clear Attendance Code)
        │     ├── TimeTable              (Upload Timetable Image)
        │     ├── Promotion              (Promote Students Between Years)
        │     ├── UploadNotice           (Post Notice + Image)
        │     └── DeleteNotice           (View & Delete Notices)
        │
        └── Role = "Student" ────────────▶ Student_Dash
              ├── Attendance             (Mark Attendance with Code + Rating)
              └── Student_TimeTable      (Pinch-Zoom Timetable Viewer)
```

---

## Project Directory & File Reference

All Java source files live under `app/src/main/java/com/College/Vindhya_Group_Of_Institutions/`.

### 1. Entry, Authentication & Dashboards
| File | Layout | Responsibility |
| :--- | :--- | :--- |
| `Splash.java` | `activity_splash.xml` | Fullscreen splash screen; navigates to `Login` after 1500ms. |
| `Login.java` | `login_activity.xml` | Authenticates via `FirebaseAuth`, resolves role from Firestore (`Faculty` then `Students`), caches credentials/role in `SharedPreferences`, and routes to dashboard. |
| `Admin_Dashboard.java` | `admin_dash.xml` | Shared dashboard for `"Admin"` and `"Teacher"` roles. Loads profile photo/data and links to all management screens. |
| `Student_Dash.java` | `student_dash.xml` | Student dashboard showing greeting, department, year, profile photo, and links to `Attendance` and `Student_TimeTable`. (`Track` and Notice icons are currently unwired.) |

### 2. User Registration, Editing & Promotion
| File | Layout | Responsibility |
| :--- | :--- | :--- |
| `Data_Model.java` | — | Model POJO representing both Student and Faculty documents from Firestore. |
| `Student_Register.java` | `student_register.xml` | Registers a student in Firebase Auth and creates `Students/{email}` plus nested `Lectures/Attend`. Validates 10-digit Indian phone, 10-char roll number, and 12-char enrollment number. |
| `Faculty_Register.java` | `faculty_register.xml` | Registers an `Admin` or `Teacher` in Firebase Auth and creates `Faculty/{email}` with an empty `SubjectList`. |
| `Filter_Student.java` | `filter_student.xml` | Department + Year filter screen launching `Update_Student`. |
| `Update_Student.java` | `update_student.xml` | Searchable `RecyclerView` listing filtered students using `Student_Adapter`. |
| `Update_Faculty.java` | `update_faculty.xml` | Searchable `RecyclerView` listing all faculty using `Student_Adapter`. |
| `Student_Adapter.java` | `student_row.xml`, `edit_student.xml`, `edit_faculty.xml` | Shared `RecyclerView.Adapter` for students and faculty. Uses `DialogPlus` to edit Firestore fields and `AlertDialog` to delete Firestore docs + Storage avatars. |
| `Promotion.java` | `activity_promotion.xml` | Queries `Students` by `Department` and `fromYear`, updates `Year` to `toYear`, and clears all fields in each student's `Lectures/Attend` document. |

### 3. Subject Allotment & Attendance
| File | Layout | Responsibility |
| :--- | :--- | :--- |
| `Sub_Allot.java` | `activity_sub_allot.xml` | Searchable list of faculty (`Allotment_Adapter`). |
| `Allotment_Adapter.java` | `allot_subject_row.xml` | Displays faculty rows and passes `SubjectList` + `email` to `Subject_List`. |
| `Subject_List.java` | `activity_subject_list.xml` | Dynamically adds/removes subject `EditText` rows and updates `Faculty/{email}.SubjectList`. |
| `PutCode.java` | `activity_put_code.xml` | Allows faculty to set or clear `Faculty/{email}.Code` for live class attendance verification. |
| `Attendance.java` | `activity_attendance.xml` | Student attendance form. Validates lecture time (`LectureTimeValidator`), faculty `Code`, and rating; POSTs to Google Apps Script via Volley; increments `Students/{email}/Lectures/Attend.{subject}`. |
| `Teacher_Attendance.java` | `activity_teacher_attendance.xml` | Manual attendance entry form that POSTs directly to the Google Apps Script endpoint without code or time-window checks. |
| `Attend_Lecture.java` | `attend_lecture.xml` | Increments total held lectures for a department/year/subject at `Track_Sub/Departments/{Department}/{Year}`. |
| `LectureTimeValidator.java` | — | Enforces lecture schedule windows and prevents attending the same lecture slot twice in one day (in-memory per app process). |
| `Track_Attendence.java` | `activity_track_attendence.xml` | Empty placeholder activity for future attendance tracking. |
| `FirestoreHelper.java` | — | Standalone helper for storing a `JSONArray` of `RollNumber`/`Percentage` pairs in Firestore (currently unused). |

### 4. Timetable, Notices & UI Helpers
| File | Layout | Responsibility |
| :--- | :--- | :--- |
| `TimeTable.java` | `activity_time_table.xml` | Admin/Teacher screen to pick an image and upload it to Storage at `{Department}/{Year}`. |
| `Student_TimeTable.java` | `activity_student_time_table.xml` | Loads the student's `{Department}/{Year}` timetable image into `ZoomableImageView`. |
| `Time_Table_Handler.java` | — | Handles gallery selection, upload, and Picasso loading for timetable images. |
| `ZoomableImageView.java` | — | Custom `AppCompatImageView` supporting pinch-to-zoom (`0.1x`–`5.0x`) and single-finger panning. |
| `UploadNotice.java` | `activity_upload_notice.xml` | Compresses a selected image (`JPEG` quality `50`), uploads to Storage `Notice/`, and writes `NoticeData` to Realtime DB `Notice/{title}`. |
| `DeleteNotice.java` | `activity_delete_notice.xml` | Streams `Notice` items from Realtime DB into `NoticeAdapter`. |
| `NoticeAdapter.java` | `newsfeed_item_layout.xml` | Displays notice title/image and removes the entry from Realtime DB. |
| `NoticeData.java` | — | Model POJO (`title`, `date`, `time`, `image`, `key`) for Realtime DB notices. |
| `Profile_Image_Handler.java` | — | Handles gallery picking, uploading, and loading `Profile_Images/{userId}` into `R.id.imgProfile`. |
| `Progress_Dialog.java` | `progress_dialog.xml` | Custom non-cancelable transparent loading dialog. |

---

## Backend Data Schema

### 1. Cloud Firestore
- **`Students/{email}`**
  - Fields: `FirstName`, `LastName`, `Department`, `Year`, `Phone`, `RollNumber`, `EnrollmentNumber`, `FatherName`, `Password`, `Role` (`"Student"`), `Email`, `UserId`, `Collection` (`"Students"`)
  - Subcollection **`Lectures/Attend`**: Numeric counters keyed by subject name (e.g., `"DBMS": 12`).
- **`Faculty/{email}`**
  - Fields: `FirstName`, `LastName`, `Department`, `Phone`, `Password`, `Role` (`"Admin"` or `"Teacher"`), `Email`, `UserId`, `Collection` (`"Faculty"`), `SubjectList` (`ArrayList<String>`), `Code` (`String`)
- **`Track_Sub/Departments/{Department}/{Year}`**
  - Fields: Numeric counters keyed by subject name tracking total lectures conducted.

### 2. Firebase Realtime Database
- **`Notice/{node}`**: Stores `NoticeData` objects (`title`, `date`, `time`, `image`, `key`).

### 3. Firebase Storage
- **`Profile_Images/{userId}`**: User profile pictures.
- **`{Department}/{Year}`**: Timetable image for that department and year.
- **`Notice/image_{timestamp}.jpg`**: Notice attachment images.

### 4. External HTTP Endpoint (Volley POST)
- `Attendance` and `Teacher_Attendance` send `POST` form parameters (`action=Student`, `sheetName`, `Name`, `Department`, `Year`, `Lecture`, `Teacher`, `Subject`, `Code`, `Rating`) to a Google Apps Script `/exec` URL.

### 5. `SharedPreferences("Profile", MODE_PRIVATE)` Keys
- Common: `Email`, `Password`, `Role`, `FirstName`, `LastName`, `Phone`, `Department`
- Student-only: `FatherName`, `EnrollmentNumber`, `RollNumber`, `Year`

---

## Domain Constants & Rules

- **Departments**: `BCA`, `BCOM`, `BSC`
- **Academic Years**: `1st_Year`, `2nd_Year`, `3rd_Year`
- **Lecture Schedule (`LectureTimeValidator`)**:
  - `Lecture 1`: `09:30 – 10:20`
  - `Lecture 2`: `10:21 – 11:10`
  - `Lecture 3`: `11:11 – 12:00`
  - `Lecture 4`: `12:01 – 12:50`
  - `Lecture 5`: `13:31 – 14:20`
  - `Lecture 6`: `14:21 – 15:10`

---

## Setup & Running Locally

1. Open the root directory in **Android Studio**.
2. Place your Firebase configuration file at `app/google-services.json`.
3. Ensure **Gradle JDK** is set to **Java 17** (Gradle `8.2` is incompatible with Java 20+; `.gradle/config.properties` or Android Studio's Gradle JDK setting should point to a JDK 17 installation).
4. Sync Gradle and run the `app` configuration (`./gradlew :app:assembleDebug`).

---

## Known Quirks & Contributor Notes

- **Manifest Declarations**: `AndroidManifest.xml` currently declares several non-Activity helper/model/adapter classes (`Data_Model`, `Student_Adapter`, `Allotment_Adapter`, `FirestoreHelper`, `LectureTimeValidator`, `Profile_Image_Handler`, `Progress_Dialog`) as `<activity>` entries. Keep real new Activities registered in `AndroidManifest.xml`.
- **Client-side Registration Session Switch**: `Student_Register` and `Faculty_Register` call `FirebaseAuth.createUserWithEmailAndPassword()`, which automatically signs in the newly created user on the device and replaces the Admin's active Auth session.
- **Notice Key Mismatch**: `UploadNotice` writes notices under `databaseReference.child(title)`, whereas `NoticeAdapter` deletes `reference.child(currentItem.getKey())`.
- **Faculty Name Lookup**: `Attendance` and `Teacher_Attendance` query `Faculty` by `FirstName` (`limit(1)`), which assumes unique `FirstName` values across faculty members.
- **Incomplete Student UI**: `Student_Dash` has `Track` and Notice (`imageView7`) buttons without click listeners, and `txtPercent` in `student_dash.xml` shows a static placeholder value.
- **Edge-case Null Handling**: `PutCode.deleteCode()` uses `email`, which is only initialized inside `setCodeInFireStore()`; `Subject_List.saveEditTextContents()` calls `subjectList.add(...)` even if `subjectList` from Intent extras is `null`.
