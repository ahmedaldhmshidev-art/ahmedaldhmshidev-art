<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:7C3AED&height=200&section=header&text=Ahmed%20Ali%20Aldhmshi&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Mobile%20%C2%B7%20Web%20%C2%B7%20Software%20Engineering&descAlignY=58&descSize=18" alt="header" />

<a href="https://github.com/ahmedaldhmshidev-art">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2563EB&center=true&vCenter=true&width=620&lines=Android+Developer+(Kotlin+%C2%B7+MVVM+%C2%B7+Room+%C2%B7+Retrofit);Flutter+%26+PHP%2FMySQL+Developer;B.Sc.+Computer+Science+Graduate+%7C+2026" alt="Typing SVG" />
</a>

<br/>

**B.Sc. Computer Science** · Faculty of Engineering · Amran University · Yemen · 2022–2026

<br/>

<a href="https://www.linkedin.com/in/ahmed-ali-aldhmshi-603889406"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ahmed.aldhmshi.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://wa.me/967771091519"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>

<br/><br/>

[**About**](#-about-me) ·
[**Projects**](#-featured-projects) ·
[**Skills**](#-technical-skills) ·
[**Academic Work**](#-academic-foundations) ·
[**Exploring**](#-currently-exploring) ·
[**Contact**](#-contact)

</div>

---

## 👋 About Me

I work across the stack — from the interface the user sees to the database behind it.

- 📱 **Android** — apps built with MVVM, Room, Retrofit, Coroutines/Flow, Hilt and Firebase
- 🌐 **Web** — database-driven sites with PHP & MySQL: authentication, sessions, admin panels
- 🧠 **Studies** — algorithms, data structures, databases, and AI

I learn by building. A computer-vision project on image-based fire detection taught me more about CNNs than the lectures did — and that gap between *knowing a concept* and *making it run* is where I do my best work.

---

## 🚀 Featured Projects

| Project | What it demonstrates | Stack | Links |
|:--|:--|:--|:--|
| 💬 **ChatterFlow** | Real-time chat: typing indicators, unread counts, sent / delivered / seen | Kotlin · Firestore · MVVM · Use Cases | [Code](https://github.com/ahmedaldhmshidev-art/ChatterFlow-Android) · [APK](https://drive.google.com/file/d/1ik90zePMXKlf1uyM5PjgALP7ASfoOx0K/view?usp=drivesdk) |
| 📰 **News Explorer** | Offline-first caching, reactive search, clean DTO → Entity → Domain mapping | Kotlin · Retrofit · Room · Hilt · Flow | [Code](https://github.com/ahmedaldhmshidev-art/NewsExplorer-Android) |
| 🌍 **Arabic–English Translator** | On-device ML translation that works offline, TTS, local history | Kotlin · ML Kit · Room · DataStore | [Code](https://github.com/ahmedaldhmshidev-art/Arabic-English-Translator) · [APK](https://drive.google.com/file/d/12kUzC9O4liGeoHxT0YaDVuBZ71hjpQTH/view?usp=drivesdk) |
| 🛒 **Shopping Website** | Secured & deployed PHP/MySQL store with admin dashboard | PHP · MySQL · Bootstrap | [Code](https://github.com/ahmedaldhmshidev-art/Shopping-Website) · [Live Demo](https://ahmedshop.infinityfreeapp.com/) |

<details>
<summary><b>📱 More Android & Flutter projects</b></summary>
<br/>

| Project | Description | Links |
|:--|:--|:--|
| 🛍️ **Products App** | Online/offline product list with Room cache, details screen, manual refresh | [Code](https://github.com/ahmedaldhmshidev-art/products-online-offline) |
| 📝 **Notes App** | Full CRUD over a REST API with a `Result` wrapper and MVVM state separation | [Code](https://github.com/ahmedaldhmshidev-art/Notes-retrofit-crud-app) |
| 📲 **Mobile Store UI** (Flutter) | Responsive e-commerce prototype: auth, catalog, cart, purchase confirmation | [Code](https://github.com/ahmedaldhmshidev-art/MobileStore-Flutter) |

</details>

---

### 💬 ChatterFlow — Real-Time Chat Application

A complete messaging app: authentication, live conversations, and the small details that make chat feel alive.

- Real-time messaging with live status indicators and typing awareness
- Account management: registration, profile updates, password changes
- Arabic & English support with light and dark themes
- MVVM with Repository and Use Cases — Firestore for the real-time layer, DataStore for local preferences

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/XML-E34F26?style=flat-square" />
<img src="https://img.shields.io/badge/Firebase_Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/Cloud_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/MVVM-2563EB?style=flat-square" />
<img src="https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square" />
<img src="https://img.shields.io/badge/DataStore-4285F4?style=flat-square" />
<img src="https://img.shields.io/badge/Material_3-6750A4?style=flat-square" />

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/ChatterFlow-Android)
[![APK](https://img.shields.io/badge/Download_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://drive.google.com/file/d/1ik90zePMXKlf1uyM5PjgALP7ASfoOx0K/view?usp=drivesdk)

---

### 📰 News Explorer

A country-based news app: browse countries, search with reactive queries, and read country-specific news — with offline-first caching so the last fetched data is always available.

- Countries and news via REST Countries API + Currents API
- Reactive search using `debounce`, `distinctUntilChanged`, and `flatMapLatest`
- Offline-first: Room cache loads before/alongside remote fetches
- Clean mapping between DTOs, Room entities, and domain models
- Structured UI states — Loading, Success, Empty, Error — with error normalization and retry

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/XML-E34F26?style=flat-square" />
<img src="https://img.shields.io/badge/Retrofit-48B983?style=flat-square" />
<img src="https://img.shields.io/badge/Room-4285F4?style=flat-square" />
<img src="https://img.shields.io/badge/Hilt-34A853?style=flat-square" />
<img src="https://img.shields.io/badge/MVVM-2563EB?style=flat-square" />
<img src="https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square" />
<img src="https://img.shields.io/badge/Flow-009688?style=flat-square" />
<img src="https://img.shields.io/badge/Glide-00AEEF?style=flat-square" />

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/NewsExplorer-Android)

---

### 🌍 Arabic–English Translator

An offline-capable translator with voice support: bidirectional Arabic ↔ English translation powered by on-device machine learning.

- On-device translation with Google ML Kit — works offline once language models are downloaded
- Real-time translation with debounced input
- Text-to-Speech playback for source and translated text
- Local history: browse, review, and delete past translations
- MVVM with Repository — Room for history, DataStore for language preferences

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/XML-E34F26?style=flat-square" />
<img src="https://img.shields.io/badge/Google_ML_Kit-4285F4?style=flat-square&logo=google&logoColor=white" />
<img src="https://img.shields.io/badge/Text_to_Speech-00897B?style=flat-square" />
<img src="https://img.shields.io/badge/Room-4285F4?style=flat-square" />
<img src="https://img.shields.io/badge/DataStore-4285F4?style=flat-square" />
<img src="https://img.shields.io/badge/MVVM-2563EB?style=flat-square" />

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Arabic-English-Translator)
[![APK](https://img.shields.io/badge/Download_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://drive.google.com/file/d/12kUzC9O4liGeoHxT0YaDVuBZ71hjpQTH/view?usp=drivesdk)

---

### 🛒 Shopping Website — PHP & MySQL

Not just a store: I took an existing project, understood its structure, improved its security and functionality, and deployed it online as a live, working application.

- Full customer flow: registration, login, browsing, cart, checkout
- Admin dashboard: add, edit, and delete products
- Security improvements: prepared statements, `password_hash()` / `password_verify()`, session ID regeneration after login, input validation
- Session-based authentication separating administrator and customer access
- Deployed online with demo accounts

<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/MySQLi-4479A1?style=flat-square" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" />
<img src="https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white" />

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Shopping-Website)
[![Live Demo](https://img.shields.io/badge/Live_Demo-16A34A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ahmedshop.infinityfreeapp.com/)

---

## 🛠️ Technical Skills

<table>
<tr>
<td width="50%" valign="top">

**Languages**

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" />
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" />

**Mobile**

- Android SDK · XML · Jetpack
- Flutter · Material Design
- MVVM · Repository · Use Cases
- Coroutines · Flow · StateFlow · SharedFlow
- Room · Retrofit · Firebase · DataStore
- Hilt · Navigation Component

</td>
<td width="50%" valign="top">

**Web**

- PHP · MySQL · MySQLi
- HTML5 · CSS3 · Bootstrap
- Sessions · Authentication · CRUD

**Databases**

- Oracle SQL · MySQL · SQLite
- Database Design · Relational Modeling

**AI & Data**

- OpenCV · Google ML Kit
- NumPy · Pandas · Matplotlib
- Weka · ML Fundamentals

**Tools**

- Git · GitHub
- Android Studio · VS Code · IntelliJ IDEA · PyCharm
- Linux · Windows
- WampServer · Apache · phpMyAdmin

</td>
</tr>
</table>

---

## 🎓 Academic Foundations

My studies gave me the foundations behind the software I build. Each area below includes the projects where I applied it.

<details>
<summary><b>🧮 Data Structures & Algorithms</b></summary>
<br/>

Arrays, linked lists, stacks, queues, trees — and the algorithms that operate on them: searching, sorting, recursion, dynamic programming. Big-O analysis taught me that working code and *good* code are not the same thing.

**Algorithm Analysis (Kotlin)** — Linear Search, Binary Search, Merge Sort, Recursive Factorial, and 0/1 Knapsack, analyzed for time and space complexity.

[![Project](https://img.shields.io/badge/Algorithm_Analysis_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments/tree/main/Algorithm-Analysis-Project_%D9%83%D9%88%D8%AA%D9%84%D9%86)
[![All](https://img.shields.io/badge/All_Academic_Assignments-6D28D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments)

</details>

<details>
<summary><b>🤖 Artificial Intelligence & Machine Learning</b></summary>
<br/>

Neural networks, CNNs, supervised and unsupervised learning — always with the same question: how does a model learn from data, and where does it fail?

**Heart Disease Data Mining (Weka)** — classification, clustering, and association rule mining on medical data.
[![Project](https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Heart-Disease-Data-Mining)

**Object Detection (Python, OpenCV)** — real-time detection with SSD MobileNet V3 on the COCO dataset.
[![Project](https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/ai-object-detection-things)

</details>

<details>
<summary><b>🗄️ Database Systems & SQL</b></summary>
<br/>

Relational design, joins, aggregations, and subqueries on Oracle SQL — treating SQL as the language applications speak to their data.

**Oracle SQL Fundamentals** — a documented walkthrough with examples, explanations, and execution screenshots, reviewed and approved by the university as an official scientific reference for the Database Systems course.

[![Project](https://img.shields.io/badge/View_Oracle_SQL_Fundamentals-DC2626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Oracle-SQL-Fundamentals)

</details>

<details>
<summary><b>📊 Data Management & Office Automation</b></summary>
<br/>

The same relational thinking applied to Microsoft Access and Excel — and with VBA, from writing queries to writing code that runs them.

**Employee Management System (Access)** — tables, relationships, data-entry forms, and reports.
[![Project](https://img.shields.io/badge/View_Project-217346?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Access-Employee-Management-System)

**Excel Functions & VBA** — organizing and analyzing data with functions, then automating management tasks with VBA.
[![Excel](https://img.shields.io/badge/Excel_Functions-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Excel-Functions-Practical-Projects)
[![VBA](https://img.shields.io/badge/Excel_VBA-166534?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Excel-VBA-Data-Management)

</details>

<details>
<summary><b>🏗️ Software Engineering & Architecture</b></summary>
<br/>

Designing software that stays understandable, maintainable, and extensible.

**Architecture study — Now in Android (Google, open source):** how UI, domain, and data layers stay separated, and why unidirectional data flow makes state predictable.
[![Study](https://img.shields.io/badge/Study_Now_in_Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/android/nowinandroid)

**Applied in my own apps:** ViewModels holding UI state, Repositories as the single source of truth, Use Cases isolating business logic.

**SE course assignments:**
[![Assignments](https://img.shields.io/badge/View_Assignments-7C3AED?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments/tree/main/Software-Engineering-Assignments)

</details>

<details>
<summary><b>💻 Programming Languages & Practical Projects</b></summary>
<br/>

**C++ Lexical Analyzers** — a basic and an advanced version that tokenize source code, classifying keywords, identifiers, and operators.
[![C++](https://img.shields.io/badge/C++_Compiler_Projects-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments/tree/main/%D8%A8%D9%86%D8%A7%D8%A1-%D9%85%D8%AA%D8%B1%D8%AC%D9%85%D8%A7%D8%AA-C%2B%2B-Compiler-Projects)

**Python** — problem-solving, text processing, and data analysis with NumPy, Pandas, Matplotlib.
[![Python](https://img.shields.io/badge/Python_Assignments-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments/tree/main/Python-Course-Assignments)

**Dart** — functions, control flow, and OOP (classes, inheritance, enums): the groundwork for Flutter.
[![Dart](https://img.shields.io/badge/Dart_Assignments-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://github.com/ahmedaldhmshidev-art/Academic-Assignments/tree/main/Dart-Chapter-Assignments)

</details>

---

## 🔭 Currently Exploring

I'm moving from building individual applications toward understanding how complete software systems are designed, integrated, and maintained.

| 🏗️ Software Engineering & System Design | 🔌 Backend & Integration | 🧠 AI & LLMs |
|:--|:--|:--|
| Production-grade architectures through open-source projects | REST APIs, networking, authentication, backend architecture | LLMs, AI APIs, practical integration |
| Design patterns and maintainable code | How mobile apps, backend services, and databases form one system | RAG, embeddings, semantic search |
| How components communicate | | AI that solves real problems beyond simple chatbots |

---

## 📈 GitHub Statistics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=ahmedaldhmshidev-art&show_icons=true&hide_border=true&theme=transparent" height="165" alt="GitHub stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ahmedaldhmshidev-art&layout=compact&hide_border=true&theme=transparent" height="165" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=ahmedaldhmshidev-art&hide_border=true&theme=transparent" alt="GitHub streak" />

</div>

---

## 📬 Contact

<div align="center">

I'm open to learning opportunities, collaboration, and connecting with developers.

<a href="mailto:ahmed.aldhmshi.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/ahmed-ali-aldhmshi-603889406"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://wa.me/967771091519"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,100:2563EB&height=100&section=footer" alt="footer" />

</div>