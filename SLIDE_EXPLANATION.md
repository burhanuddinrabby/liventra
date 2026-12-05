# Liventra Final Defense — স্লাইড বাই স্লাইড ব্যাখ্যা

> **ফাইল:** `others/LIV/Liventra_Final_Defense.pptx` (মোট ৩৫টি স্লাইড)
> **উদ্দেশ্য:** প্রতিটা স্লাইডে কী আছে, সেটার মানে কী, আর ডিফেন্সে মুখে কী বলতে হবে — বাংলায় ব্যাখ্যা। টেকনিক্যাল শব্দগুলো ইংরেজিতেই রাখা হয়েছে, কারণ বোর্ডও ওগুলো ইংরেজিতেই জিজ্ঞেস করবে।
> প্রতিটা স্লাইডের শেষে **"বোর্ড যা জিজ্ঞেস করতে পারে"** অংশে সম্ভাব্য প্রশ্ন আর ছোট উত্তর দেওয়া আছে। যেখানে স্লাইডের বাইরের প্রজেক্ট কনটেক্সট (কোড, আর্কিটেকচার) দরকার, সেটাও যোগ করা হয়েছে।

---

## পুরো প্রেজেন্টেশনের গঠন (এক নজরে)

| অংশ | স্লাইড | কী বলা হচ্ছে |
|---|---|---|
| শুরু | ১–২ | টাইটেল, আউটলাইন |
| সমস্যা ও লক্ষ্য | ৩–৫ | Introduction, Problem Statement, Objectives |
| গবেষণা | ৬–৮ | Background Study, Existing Solutions, Gap Analysis |
| ডিজাইন | ৯–১৪ | Methodology, Architecture, Roles, Data Model, Feed Engine, Security |
| ফলাফল | ১৫–১৮ | Test results, Performance, Discussion, Novelty |
| ডেমো ডেটা | ১৯–২০ | একটা আসল ষাঁড়ের (Kalu) feed plan কীভাবে বের হলো |
| ইন্টারফেস | ২১–২৬ | অ্যাপের স্ক্রিনশট |
| স্ট্যান্ডার্ড ও প্রভাব | ২৭–২৯ | Engineering standards, Impact/Ethics/Cost, Complex Engineering Problem |
| শেষ | ৩০–৩৫ | Conclusion, Limitations, References, Thank you |

**মূল গল্পটা এক লাইনে:** বাংলাদেশের খামারিরা খাতায় হিসাব রাখেন, তাই সরকারি গাইডলাইন (DLS/BLRI) মানতে পারেন না। Liventra প্রতিটা পশুর পুরো রেকর্ড এক জায়গায়, বাংলায় রাখে; কে কী দেখবে সেটা role দিয়ে নিয়ন্ত্রণ করে; আর সেই রেকর্ড থেকে প্রতিটা পশুর জন্য আলাদা খাবারের পরিমাণ (ration) হিসাব করে দেয়।

---

## স্লাইড ১ — Title Slide

**স্লাইডে যা আছে:**
- টাইটেল: **Liventra: Smart Livestock Farm Management**
- প্রেজেন্টার: Burhan Uddin (ID: 0242310005101018) এবং Md. Samiur Rahman (ID: 0242310005101531), CSE, Daffodil International University
- Supervisor: Dr. Sheak Rashed Haider Noori, Professor & Head, Dept. of CSE
- Co-Supervisor: Md. Mizanur Rahman, Lecturer (Senior Scale)
- উপরে লেখা "B.Sc. Final-Defense"

**ব্যাখ্যা:**
এটা পরিচয়ের স্লাইড। "Liventra" নামটা হলো এমন একটা web platform, যা দিয়ে বাংলাদেশের গরু, ছাগল, মহিষের খামার চালানো যায়। এটা **bilingual**, মানে ইংরেজি আর বাংলা দুই ভাষাতেই পুরোপুরি চলে।

**মুখে যা বলবে (Speaker note):**
> "শুভ সকাল। আমরা Liventra উপস্থাপন করছি। এটা বাংলাদেশের পশু খামার ব্যবস্থাপনার জন্য একটা দ্বিভাষিক (English + Bangla) web platform। আমাদের Final Year Design Project হিসেবে এটা বানিয়েছি Dr. Sheak Rashed Haider Noori স্যারের তত্ত্বাবধানে।"

**টিপস:** এই স্লাইডে বেশিক্ষণ থাকবে না। ১৫–২০ সেকেন্ডই যথেষ্ট।

---

## স্লাইড ২ — Outline

**স্লাইডে যা আছে:** দুই কলামে প্রেজেন্টেশনের সূচি:
- বাম কলাম: Introduction → Problem Statement & Motivation → Objectives → Background Study → Gap Analysis → Methodology → System Design → Feed Recommendation Engine
- ডান কলাম: Results & Analysis → Novelty of the Work → Sample Dataset & Expected Output → Web Interface → Standards, Impact & Cost → Conclusion & Future Work → References

**ব্যাখ্যা:**
এই সূচিটা একটা যুক্তির ধারা মেনে সাজানো: **সমস্যা কী → অন্যরা কী করেছে → তাদের ঘাটতি কোথায় → আমরা কীভাবে বানিয়েছি → কাজ করছে কিনা তার প্রমাণ → আমাদের নতুনত্ব কী → ভবিষ্যতে কী করা বাকি।**

**মুখে যা বলবে:**
> "প্রথমে সমস্যা আর উদ্দেশ্য বলবো, তারপর আগের গবেষণা আর বাজারের প্রোডাক্টগুলোর ঘাটতি দেখাবো। এরপর আমাদের system design আর feed recommendation engine, তারপর test result, একটা আসল ডেটার উদাহরণ, আর ইন্টারফেস। শেষে standards, খরচ আর future work।"

---

## স্লাইড ৩ — Introduction

**স্লাইডে যা আছে:**

বাম পাশে (মূল প্রেক্ষাপট):
1. গরু, ছাগল আর মহিষ বাংলাদেশে আয় আর পুষ্টির বড় উৎস। **DLS** (Department of Livestock Services) আর **BLRI** (Bangladesh Livestock Research Institute) স্বাস্থ্য, পুষ্টি আর খামার উন্নয়নের গাইডলাইন দেয় [1], [2]।
2. কিন্তু গাইডলাইন মানতে হলে **রেকর্ড** লাগে:
   - booster dose দিতে হলে প্রথম dose কবে দেওয়া হয়েছিল জানতে হবে
   - ration (খাবারের পরিমাণ) ঠিক করতে ওজন আর দুধের ডেটা লাগবে
   - লাভ হচ্ছে কিনা বুঝতে খরচকে উৎপাদনের সাথে মেলাতে হবে
3. বেশিরভাগ ছোট ও মাঝারি খামারে এই রেকর্ড থাকে খাতায়, কোনো এক কর্মচারীর মাথায়, অথবা এমন একটা spreadsheet-এ যেটা শুধু মালিক খোলেন।
4. খাবার সাধারণত সবচেয়ে বড় চলতি খরচ। তবু খামারগুলো সব পশুকে একই মিশ্রণ দেয়, কারণ হাতে হিসাব করে প্রতিটা পশুর আলাদা ration বের করা বাস্তবে সম্ভব না [3], [4], [5]।

ডান পাশে **"What goes wrong on paper"** (খাতায় রাখলে কী সমস্যা হয়):
- রেকর্ড অসঙ্গত থাকে, সহজে হারিয়ে যায়
- টিকার তারিখ আর দুধ/মাংসের **withdrawal period** মিস হয়
- খাবার আর ওষুধের স্টক হঠাৎ শেষ হয়ে যায়, আগে কেউ টের পায় না
- মালিক, ম্যানেজার, কর্মী, ডাক্তার, হিসাবরক্ষক সবার রেকর্ডের আলাদা অংশ দরকার, কিন্তু বেছে বেছে শেয়ার করার উপায় নেই
- বেশিরভাগ farm software শুধু ইংরেজিতে

**গুরুত্বপূর্ণ টার্ম:**
- **Withdrawal period:** পশুকে antibiotic বা কিছু ওষুধ দেওয়ার পর নির্দিষ্ট কিছুদিন তার দুধ বা মাংস বিক্রি/খাওয়া যায় না, কারণ শরীরে ওষুধের অবশিষ্টাংশ (residue) থাকে। এটা মিস হলে মানুষের স্বাস্থ্যঝুঁকি তৈরি হয়।
- **Ration:** একটা পশুকে দিনে কোন খাবার কতটুকু দিতে হবে তার হিসাব।

**মুখে যা বলবে:**
> "বাংলাদেশে পশুপালন পরিবারের আয়ের জন্য গুরুত্বপূর্ণ, আর DLS ও BLRI গাইডলাইন দেয়। সমস্যা হলো গাইডলাইন তখনই কাজে আসে যখন খামার রেকর্ড রাখে, আর বেশিরভাগ ছোট খামার রেকর্ড রাখে খাতায়।"

---

## স্লাইড ৪ — Problem Statement & Motivation

**স্লাইডে যা আছে:**

উপরে **Problem Statement (এক বাক্যে):**
> বাংলাদেশের পশু খামারগুলোর এমন কোনো সাশ্রয়ী, বাংলা-সক্ষম system নেই যা প্রতিটা পশুর সম্পূর্ণ রেকর্ড এক জায়গায় রাখে, খামারে যারা কাজ করে তাদের মধ্যে নিরাপদে শেয়ার করে, আর সেই রেকর্ডকে খাবার, স্বাস্থ্য ও অর্থ নিয়ে বাস্তব পরামর্শে রূপ দেয়।

নিচে তিনটা চ্যালেঞ্জ, যেগুলো এটাকে সাধারণ CRUD অ্যাপ না রেখে একটা **engineering problem** বানিয়েছে:

**১. Access control**
- খামারে পাঁচ ধরনের role, আর module ভেদে প্রত্যেকের permission আলাদা
- যেমন: Accountant finance দেখতে পারে কিন্তু treatment লিখতে পারে না; Vet purchase price দেখতে পারে না
- এটা server-এ প্রায় ত্রিশটা module জুড়ে enforce করা হয়

**২. Data integrity**
- খাওয়ালে stock কমে; treatment দিলে ওষুধ খরচ হয় আর withdrawal period শুরু হয়
- breeding confirm হলে pregnancy record খোলে
- এই আপডেটগুলো হয় সব একসাথে সফল হবে, নয়তো একসাথে ব্যর্থ হবে। Stock history কখনো edit হয় না

**৩. Decision support**
- ওজন, stage, সাম্প্রতিক দুধ আর ঋতু থেকে দৈনিক **dry-matter requirement** বের হয়
- একটা feed formula-কে সেই চাহিদা অনুযায়ী scale করা হয় [3], [6]
- কোনো কর্মচারী চলে গেলেও খামারের জ্ঞান system-এ থেকে যায়

**ব্যাখ্যা:**
- **CRUD** = Create, Read, Update, Delete, মানে শুধু ফর্ম পূরণ করে ডেটা সেভ করা। বোর্ডকে বোঝাতে হবে আমাদের অ্যাপ তার চেয়ে অনেক বেশি কিছু করে।
- **"সব একসাথে সফল বা ব্যর্থ"** মানে **atomicity**। যেমন ১০ কেজি খড় খাওয়ানো রেকর্ড হলো কিন্তু stock থেকে কাটা গেল না, এমন অর্ধেক অবস্থা যেন কখনো না হয়।
- **Dry matter (DM):** খাবার থেকে পানি বাদ দিলে যা থাকে। পুষ্টির হিসাব সবসময় DM-এর ভিত্তিতে হয়, কারণ সবুজ ঘাসে পানি অনেক বেশি আর খড়ে কম।

**মুখে যা বলবে:**
> "আমাদের problem statement এক বাক্যে এটা। তারপর তিনটা জিনিস এটাকে সাধারণ CRUD অ্যাপের বদলে engineering problem বানিয়েছে: access control, data integrity আর decision support।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"Access control client-side-এ করলে সমস্যা কী?"* → Client-side চেক যে কেউ browser থেকে বাইপাস করতে পারে। তাই প্রতিটা request server আবার চেক করে। Frontend-এর permission helper শুধু UI-তে বাটন লুকায়।

---

## স্লাইড ৫ — Objectives

**স্লাইডে যা আছে:** তিনটা objective, প্রতিটার নিচে **"Delivered"** অংশে কী বানানো হয়েছে:

| # | Objective | কী Delivered হয়েছে |
|---|---|---|
| 1 | **Centralized animal records:** পশুর সম্পূর্ণ রেকর্ড রাখার জন্য একটা কেন্দ্রীয় platform | **31টা backend module:** herd, feeding, milk, weight, health, breeding, inventory, finance, devices, reports |
| 2 | **Intelligent feed recommendation:** breed আর growth stage অনুযায়ী খাবারের সুপারিশ | **Rule-based engine v1.0:** ধাপে ধাপে ব্যাখ্যা, warning, আর immutable plan snapshot |
| 3 | **User friendly web application:** MERN stack দিয়ে, খামারি, ম্যানেজার আর ডাক্তারের উপযোগী | **Next.js 16 + Express 5 + MongoDB;** 160টা page, পুরো English ও Bangla ইন্টারফেস |

**ব্যাখ্যা:**
- এগুলো রিপোর্টের **Section 1.3**-এর তিনটা objective।
- **MERN** = MongoDB, Express, React, Node.js। আমরা React-এর উপরে **Next.js** (React framework) ব্যবহার করেছি, তাই এটা এখনও MERN-এর মধ্যেই পড়ে।
- **Immutable snapshot:** একবার feed plan সেভ হলে সেটা আর বদলানো যায় না। ওজন বা ঋতু বদলালে নতুন plan তৈরি হয়। এতে পরে দেখা যায় কোন সময়ে কোন সুপারিশ দেওয়া হয়েছিল।
- **Rule-based:** এটা machine learning না। পুষ্টিবিজ্ঞানের নির্দিষ্ট নিয়ম (NRC) থেকে হিসাব করে, তাই প্রতিটা সংখ্যা কোথা থেকে এলো সেটা ব্যাখ্যা করা যায়।

**মুখে যা বলবে:**
> "এগুলো Section 1.3-এর তিনটা objective, আর প্রতিটার জন্য আমরা কী বানিয়েছি।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"Intelligent বলছেন, কিন্তু ML নেই কেন?"* → ML-এর জন্য বাংলাদেশি খামারের বড় labelled dataset দরকার, যা এখন নেই। Rule-based পদ্ধতি স্বচ্ছ, প্রতিটা ধাপ ব্যাখ্যা করা যায়, আর NRC-এর মতো স্বীকৃত উৎসের উপর ভিত্তি করে। ভবিষ্যতে research data থেকে স্থানীয় coefficient fit করার পরিকল্পনা আছে (স্লাইড ৩১)।

---

## স্লাইড ৬ — Background Study (Literature Review)

**স্লাইডে যা আছে:** আগের গবেষণাগুলোর একটা টেবিল:

| লেখক | বছর | পদ্ধতি | মূল অবদান | আমাদের প্রজেক্টের জন্য সীমাবদ্ধতা |
|---|---|---|---|---|
| St-Pierre & Harvey [5] | 1986 | Chance-constrained least-cost ration model | খাবারের উপাদানের অনিশ্চয়তা হিসাবে নেয় | শুধু optimisation model; farm record নেই |
| Tozer [4] | 2000 | Linear ও stochastic programming | deterministic বনাম stochastic ration-এর খরচ তুলনা | শুধু Holstein heifer; গবেষণা মডেল |
| Chellapilla, DairyMAP [13] | 2003 | Web-based expert system | ওয়েবে rule-based herd পরামর্শ | US dairy herd; স্থানীয় অভিযোজন নেই |
| Mijić et al., OPTIMILK [3] | 2024 | Web-based linear programming | browser-এ least-cost dairy ration | শুধু ration; ইনপুট হাতে টাইপ করতে হয় |
| Cabrera [14] | 2026 | Web-based herd simulation | বিভিন্ন নীতিতে herd structure ও cash flow | herd planning, প্রতি-পশুর record না |

নিচে **Takeaway:** ration-এর পদ্ধতিগুলো ঠিক আছে, কিন্তু সেগুলোর জন্য নির্ভরযোগ্য পশুর ডেটা লাগে। Decision-support tool-গুলো herd-কে model করে, record রাখে না। আর কোনোটাই বাংলাদেশের জন্য বা বাংলায় বানানো না। Reference data: NRC [6], BLRI [1], DLS [2], BAU [7], FAO [8]।

**ব্যাখ্যা:**
- **Least-cost ration:** সবচেয়ে কম খরচে পশুর পুষ্টির চাহিদা মেটানোর মতো খাবারের মিশ্রণ খোঁজা। সাধারণত **Linear Programming (LP)** দিয়ে করা হয়।
- **Stochastic / chance-constrained:** খাবারের পুষ্টিমান সবসময় একরকম থাকে না, তাই সম্ভাব্যতা (probability) ধরে হিসাব।
- **Holstein heifer:** Holstein একটা বিদেশি দুধের গরুর জাত; heifer মানে যে বকনা এখনও বাচ্চা দেয়নি।
- আসল যুক্তিটা হলো: **গবেষণা দুই ভাগে বিভক্ত।** একদল ভালো ration হিসাব করে কিন্তু ডেটা হাতে টাইপ করতে হয়; আরেকদল herd simulate করে কিন্তু প্রতিটা পশুর রেকর্ড রাখে না। **Liventra দুটো জোড়া লাগায়:** রেকর্ড থেকে সরাসরি ration।

**মুখে যা বলবে:**
> "Farm software নিয়ে গবেষণা মূলত দুই সমস্যায় কাজ করেছে: least-cost ration আর herd-level decision support। প্রত্যেকটা সিস্টেম সমস্যার একটা অংশ সমাধান করে, কিন্তু কোনোটাই প্রতি-পশুর record রাখে না।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"আপনারা LP ব্যবহার করেননি কেন, যখন এটা better?"* → v1.0-এ formula scaling বেছে নিয়েছি কারণ খামারিরা পরিচিত formula ব্যবহার করে আর ফলাফল সহজে ব্যাখ্যা করা যায়। LP-based least-cost ration future work-এ আছে (স্লাইড ৩১)।

---

## স্লাইড ৭ — Background Study: Existing Solutions

**স্লাইডে যা আছে:** বাজারের বাণিজ্যিক প্রোডাক্টগুলো, দুই ভাগে:

**Record-keeping products (রেকর্ড রাখার সফটওয়্যার):**
- **CattleMax [15]:** পশু, breeding, calving, treatment, বিক্রি
- **AgriWebb [16]:** রেকর্ড আর paddock/grazing (চারণভূমি), mobile-first
- **HerdWatch [17]:** পশু, ওষুধ, breeding রেকর্ড; compliance
- **Uniform-Agri [18]:** dairy, beef, goat herd; adviser access
- **Herdlync [19]:** dairy fertility আর herd performance

**Sensor and analytics platforms (সেন্সর ও বিশ্লেষণ):**
- **smaXtec [9]:** rumen bolus দিয়ে শরীরের তাপমাত্রা আর activity মাপে
- **SenseHub [10], CowManager [11]:** activity, rumination (জাবর কাটা) আর heat detection
- **Afimilk [20]:** smart dairy farming tools
- **Connecterra Ida [12]:** farm data থেকে AI পরামর্শ
- এগুলো এমন বিনিয়োগ আর ইন্টারনেট সংযোগ ধরে নেয় যা বেশিরভাগ বাংলাদেশি খামারে এখনও নেই

নিচে **In Bangladesh:** যেসব খামার কোনো ডিজিটাল টুল ব্যবহার করে, তারা spreadsheet বা messaging app (যেমন WhatsApp/Messenger) দিয়ে চালায়। প্রতি-পশুর record, staff role, ration guidance আর finance একসাথে বাংলায় দেয় এমন কোনো স্থানীয় প্রোডাক্ট আমরা পাইনি।

**ব্যাখ্যা:**
- **Rumen bolus:** একটা ছোট সেন্সর যা গরুকে খাইয়ে দেওয়া হয়, পাকস্থলীর rumen অংশে থেকে তাপমাত্রা মাপে।
- **Heat detection:** গাভী কখন গরম হয়েছে (প্রজননের জন্য প্রস্তুত) সেটা ধরা।
- এই প্রোডাক্টগুলো আমরা তাদের **public website** দেখে review করেছি। ভেতরে লগইন করে ব্যবহার করে দেখিনি, এটা সৎভাবে স্বীকার করতে হবে।

**মুখে যা বলবে:**
> "বাণিজ্যিক প্রোডাক্টগুলো আমরা তাদের public page থেকে দেখেছি। রেকর্ড রাখা আর sensing-এ তারা ভালো, কিন্তু অন্য বাজারের জন্য বানানো, আর দামও সেই বাজার অনুযায়ী।"

---

## স্লাইড ৮ — Gap Analysis

**স্লাইডে যা আছে:** একটা comparison matrix:

| Criterion | CattleMax | AgriWebb | HerdWatch | Uniform-Agri | Sensor platforms | OPTIMILK | **Liventra** |
|---|---|---|---|---|---|---|---|
| Per-animal herd and health records | Yes | Yes | Yes | Yes | Partial | No | **Yes** |
| Bangla interface | No | No | No | No | No | No | **Yes** |
| Bangladeshi breeds, feeds, currency | No | No | No | No | No | No | **Yes** |
| Per-animal ration from live records | Not found | Not found | Not found | Not found | No | Manual input | **Yes** |
| Inventory ledger and finance together | Partial | Partial | Partial | Not found | No | No | **Yes** |
| Sensor data and alerts | Not found | Not found | Not found | Not found | Yes | No | **Partial** |
| Consent-based research export | Not found | Not found | Not found | Not found | Not found | No | **Yes** |

নিচে ফুটনোট: **"Not found"** মানে প্রোডাক্টের public page-এ ফিচারটার উল্লেখ নেই; এতে প্রমাণ হয় না যে ফিচারটা আসলেই নেই।

**ব্যাখ্যা:**
- শেষ কলামটা আমাদের। দেখার বিষয় হলো **Bangla interface, Bangladeshi breeds/feeds/currency (৳), live record থেকে ration, আর consent-based research export**: এই চারটায় শুধু Liventra-ই "Yes"।
- **Sensor data-তে আমরা নিজেরাই "Partial" দিয়েছি।** কারণ আমাদের system sensor data নিতে পারে (manual, CSV, device API key দিয়ে), কিন্তু আসল কোনো physical sensor লাগিয়ে পরীক্ষা করা হয়নি। এই সততা বোর্ডের কাছে ভালো দেখায়।
- **"Not found" বনাম "No"-এর পার্থক্যটা খেয়াল রাখো।** "No" মানে আমরা নিশ্চিত যে নেই (যেমন বাংলা কোনোটাতেই নেই)। "Not found" মানে public তথ্যে খুঁজে পাইনি। এটা academic honesty।
- **Consent-based research export:** খামার মালিক রাজি হলে তার খামারের ডেটা গবেষণার জন্য **pseudonymised** (আসল নাম/ID বদলে) আকারে export করা যায়।

**মুখে যা বলবে:**
> "পাঁচটা gap: ভাষা, স্থানীয় প্রেক্ষাপট আর খরচ, record আর feeding এক জায়গায়, সূক্ষ্ম staff role, আর সম্মতিভিত্তিক research data। শেষ কলামটা আমাদের।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"Not found দিয়ে তুলনা কি ন্যায্য?"* → আমরা সেজন্যই ফুটনোটে স্পষ্ট করেছি এটা অনুপস্থিতির প্রমাণ না। Bangla আর বাংলাদেশি catalog-এর ক্ষেত্রে আমরা নিশ্চিত, তাই সেখানে "No"।

---

## স্লাইড ৯ — Methodology

**স্লাইডে যা আছে:** একটা ১০-ধাপের flow diagram (বাম থেকে ডানে, তারপর নিচে):

| ধাপ | নাম | মূল কাজ |
|---|---|---|
| 01 | **Requirement Analysis** | খামারিদের চাহিদা বোঝা, খাতায় রেকর্ড রাখার পদ্ধতি পর্যবেক্ষণ, functional ও non-functional requirement ঠিক করা, bilingual requirement |
| 02 | **System Design** | Client–server architecture (REST API); module ভাগ (animals, health, feed, finance, reports); farm-scoped RBAC; tech stack বাছাই |
| 03 | **Database Design (MongoDB + Mongoose)** | data entity চিহ্নিত করা, schema ও index ডিজাইন, relationship, farm data বনাম global catalog |
| 04 | **UI/UX Design** | খামারি-কেন্দ্রিক user research, wireframe ও prototype, English ও Bangla interface, role-aware responsive design |
| 05 | **Backend Development (Node.js + Express)** | RESTful API, খামারের business logic, JWT authentication ও role authorization, Zod server-side validation |
| 06 | **Frontend Development (Next.js + React)** | reusable component, centralised API client, English/Bangla localisation, permission-based responsive UI |
| 07 | **System Integration** | frontend-backend জোড়া, unified response format, PDF export সহ রিপোর্ট, data flow যাচাই |
| 08 | **Testing & Validation** | API testing (Vitest + Supertest), role ও permission test, performance test, bug fixing ও security review |
| 09 | **Deployment** | backend, frontend আর database deploy, environment configuration |
| 10 | **Maintenance & Future Enhancement** | performance monitor, খামারির feedback, offline recording (PWA), নতুন ফিচার |

**ব্যাখ্যা (প্রজেক্ট কনটেক্সট সহ):**
- আমরা **module by module** কাজ করেছি। প্রতিটা domain-এর (যেমন breeding, inventory) জন্য আগে একটা লিখিত **business-logic spec** বানানো হয়েছে। পরে সব spec মিলিয়ে একটা final schema হয়েছে (প্রজেক্টে "Business Logics" ডকুমেন্ট)।
- প্রতিটা module-এ আগে **backend + API contract** (`Backend/api_documentation/<module>.md`), তারপর frontend। Contract আগে লিখে রাখায় frontend আর backend একে অপরের সাথে মিলে যায়।
- **Unified response format** মানে backend সবসময় একই আকারে উত্তর দেয়: `{ success, message, data, errorSources }`। Frontend-এর `request<T>()` ফাংশন এটা খুলে নেয়, আর validation error হলে সেটা ফর্মের সঠিক ঘরের নিচে দেখায়।
- **Zod** একটা validation library। ভুল ডেটা (যেমন ঋণাত্মক ওজন) database-এ পৌঁছানোর আগেই আটকে দেয়।
- ধাপ ১০-এর "Offline recording (PWA)" এখনও বানানো হয়নি, শুধু plan লেখা আছে।

**মুখে যা বলবে:**
> "আমরা module ধরে ধরে কাজ করেছি। প্রতিটা domain-এর জন্য লিখিত business-logic spec, সেগুলো মিলিয়ে একটা schema, আর প্রতিটা module-এ backend আর API contract আগে, frontend পরে।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"এটা কোন SDLC model?"* → মূলত **iterative / incremental**: প্রতিটা module-এ design → build → test চক্র ঘুরেছে, পুরো system একবারে না।

---

## স্লাইড ১০ — System Architecture

**স্লাইডে যা আছে:** **Figure 3.1: System architecture of Liventra**, চারটা ভাগ (tier):

**ডায়াগ্রামে যা দেখা যাচ্ছে:**
- **Client tier:** Web browser (Next.js 16 / React 19, English and Bangla)। sign-in-এর জন্য Google sign-in (external)
- **Application tier:**
  - **Express 5 REST API `/api/v1`**: browser থেকে HTTPS, JSON, Bearer token দিয়ে request আসে
  - **Socket.IO server**: browser-এর সাথে real-time event (দুই দিকে)
  - **Scheduled jobs (node-cron)**: নির্দিষ্ট সময়ে নিজে নিজে চলা কাজ
- **Data tier:** MongoDB (Mongoose 9)
- **External services:** Farm devices (sensor readings, Device API key দিয়ে), Cloudinary (images), SMTP / mail provider

**পাশের টেক্সট:**
- **Client tier:** Next.js; প্রতিটা call যায় `request<T>()` দিয়ে, যেটা token যোগ করে, ২০ সেকেন্ড timeout দেয়, আর response envelope খুলে দেয়
- **Application tier:** Express 5 REST API `/api/v1`-এর নিচে, একটা Socket.IO server, আর hourly/nightly job
- **Data tier:** MongoDB, প্রতিটা domain-এর জন্য একটা collection; `AN-000001`-এর মতো পড়া যায় এমন ID, atomic counter দিয়ে তৈরি
- **External:** Cloudinary, SMTP/mail provider, Google sign-in, আর per-device API key সহ device

**ব্যাখ্যা:**
- **Three-tier architecture:** presentation (frontend), logic (backend), data (database) আলাদা। একটা বদলালে অন্যগুলোতে কম প্রভাব পড়ে।
- **Bearer token (JWT):** লগইনের পর পাওয়া একটা টোকেন। প্রতিটা request-এ `Authorization: Bearer <token>` header-এ পাঠানো হয়। Frontend এটা `liventra_access_token` cookie থেকে পড়ে।
- **Socket.IO:** সাধারণ HTTP-তে browser জিজ্ঞেস না করলে server কিছু পাঠাতে পারে না। Socket.IO খোলা সংযোগ রাখে, তাই sensor alert বা notification সাথে সাথে browser-এ পৌঁছায়।
- **node-cron jobs:** যেমন প্রতি ঘণ্টায় overdue vaccination চেক, রাতে inventory status হিসাব বা reminder পাঠানো।
- **Readable ID (AN-000001):** MongoDB-র নিজস্ব ID (`65f3a...`) মানুষের পক্ষে পড়া কঠিন। তাই প্রতিটা পশু, formula (FF-000011), recommendation (REC-2026-000012) ইত্যাদির জন্য মানুষের পড়ার উপযোগী ID। **Atomic counter** ব্যবহার করায় দুইজন একসাথে পশু যোগ করলেও একই নম্বর দুবার আসে না।
- **Device API key:** sensor device মানুষের মতো লগইন করে না, তার নিজস্ব key দিয়ে ডেটা পাঠায়।

**মুখে যা বলবে:**
> "তিনটা tier। Next.js client একটা typed helper দিয়ে Express API-কে call করে, MongoDB ডেটা রাখে, আর external service-গুলো বাইরের দিকে থাকে।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"MongoDB কেন, SQL কেন না?"* → document model পশুর ভিন্ন ভিন্ন ধরনের রেকর্ডের সাথে স্বাভাবিকভাবে মেলে, MERN stack-এর requirement ছিল, আর Mongoose দিয়ে schema validation ও replica set-এ transaction দুটোই পাওয়া যায়।
- *"২০ সেকেন্ড timeout কেন?"* → গ্রামের দুর্বল নেটওয়ার্কে request অনন্তকাল আটকে না থেকে যেন user-কে পরিষ্কার error দেখায়।

---

## স্লাইড ১১ — Stakeholders and Access Control

**স্লাইডে যা আছে:**

বাম পাশে **Figure 3.2: Context diagram**। মাঝে "Liventra", চারপাশে:
- **Owner / Manager:** in: farm, members, animals, feed plans, stock; out: reports, dashboards, notifications
- **Worker:** in: feeding, milk, weight
- **Veterinarian:** in: vaccinations, treatments, plan review; out: alerts, due lists
- **Accountant:** in: expenses, income; out: profit and loss
- **Platform admin:** in: catalogues, farm activation, users
- **Farm device:** in: sensor readings
- নিচে external: **Mail service** (emails), **Cloudinary** (images)

ডান পাশে Role টেবিল:

| Role | মূল চাহিদা |
|---|---|
| Owner | সম্পূর্ণ নিয়ন্ত্রণ, member, finance, delete |
| Manager | পশু, feeding, stock, staff |
| Worker | বাংলায় দ্রুত feeding, milk, weight entry |
| Veterinarian | টিকা, চিকিৎসা, feed plan review |
| Accountant | খরচ, আয়, দাম, লাভ-ক্ষতি |
| admin / superAdmin | catalogue, farm activation, user |

নিচে:
- প্রতিটা request server-এ আবার চেক হয়: **auth → Zod validation → resolveFarmAccess → permission table**
- Query সবসময় `farmId` দিয়ে filter করা, তাই অন্য খামারের ID দিলে **404** আসে

**ব্যাখ্যা:**
- **Context diagram:** পুরো system-কে একটা বৃত্ত ধরে দেখায় বাইরের কে কী ডেটা দেয় (in) আর কী পায় (out)। এটা system boundary বোঝায়।
- **দুইটা আলাদা role layer** (এটা গুরুত্বপূর্ণ পয়েন্ট):
  1. **Platform role** (পুরো অ্যাপের স্তরে): `user`, `admin`, `superAdmin` (৩টা)
  2. **Farm role** (প্রতিটা খামারের ভেতরে, `FarmMember` collection-এ): Owner, Manager, Worker, Veterinarian, Accountant (৫টা)
  - একজন মানুষ এক খামারে Owner আর অন্য খামারে Vet হতে পারে।
  - **Platform admin catalogue (breed, vaccine ইত্যাদি) চালায়, কিন্তু কোনো খামারের member না হলে সেই খামারের ডেটা পড়তে পারে না।** এটা privacy-র জন্য।
- **Request pipeline:**
  1. `auth`: token বৈধ কিনা
  2. `Zod validation`: ডেটার আকার ঠিক কিনা
  3. `resolveFarmAccess`: এই user এই খামারের সক্রিয় member কিনা, role কী (কোডে `farmMember.service.ts`-এ আছে, প্রায় প্রতিটা farm module এটা call করে)
  4. `permission table`: এই role এই module-এ এই কাজ করতে পারে কিনা
- **কেন 403 না দিয়ে 404?** অন্য খামারের ID দিলে যদি "403 Forbidden" বলি, তাহলে attacker বুঝে যায় যে ওই ID-র রেকর্ড আছে। **404** দিলে রেকর্ডের অস্তিত্বই ফাঁস হয় না।

**মুখে যা বলবে:**
> "দুইটা স্বাধীন role layer। Platform admin catalogue পরিচালনা করে, কিন্তু member না হলে কোনো খামারের ডেটা পড়তে পারে না।"

---

## স্লাইড ১২ — Data Model

**স্লাইডে যা আছে:**

বাম পাশে **Figure 3.3: Entity-relationship diagram**। মূল দুইটা entity হাইলাইট করা: **Farm** আর **Animal**।
- **User 1:N FarmMember N:1 Farm** (একজন user অনেক খামারের member হতে পারে)
- **Farm** থেকে 1:N: Report, Audit Log, Inventory (→ 1:N Inventory Transaction), Expense, Income, Animal
- **Breed 1:N Animal**
- **Animal** থেকে 1:N: Milk Record, Weight Record, Vaccination (→ Vaccine), Treatment (→ Disease), Breeding (→ **1:0..1** Pregnancy), Device Assignment (→ Device → Sensor Data), Feed Recommendation
- **Feed Formula M:N Feed Ingredient**; Feed Formula 1:N Feed Recommendation 1:N Feed Record

ডান পাশে চারটা নিয়ম:
1. **Global vs farm data:** catalogue (breed, feed, vaccine, disease, medicine)-এর কোনো `farmId` নেই; বাকি সবকিছু farm-scoped
2. **History is never rewritten:** stock movement, feed record, sensor reading, audit log শুধু append-only; ভুল হলে কারণসহ **void** করা হয়
3. **Server-derived status:** inventory status, overdue vaccination, pregnancy server হিসাব করে, client থেকে নেয় না
4. **Database-level uniqueness:** partial unique index: একজন user-এর এক খামারে একটাই active membership, একটা device-এর একটাই active assignment

**ব্যাখ্যা:**
- **1:N** = one-to-many (এক খামারে অনেক পশু)। **M:N** = many-to-many (এক formula-তে অনেক উপাদান, এক উপাদান অনেক formula-তে)। **1:0..1** = একটা breeding থেকে হয় শূন্য নয়তো একটা pregnancy (ব্যর্থ হলে pregnancy হয় না)।
- **Append-only / void:** হিসাবের খাতার মতো। ভুল এন্ট্রি মুছে ফেলা হয় না, "বাতিল, কারণ: ভুল পরিমাণ" লিখে রাখা হয়। এতে audit trail থাকে, আর কেউ চুপচাপ stock-এর হিসাব বদলাতে পারে না।
- **Server-derived status:** client যদি বলে "এই stock OK", server সেটা বিশ্বাস করে না, নিজে পরিমাণ আর reorder level দেখে হিসাব করে "low stock" বা "expired"।
- **Partial unique index:** সাধারণ unique index-এ একজন user একবার খামার ছেড়ে আবার যোগ দিতে পারবে না (পুরোনো রেকর্ড থাকায়)। Partial index শুধু **active** রেকর্ডগুলোর মধ্যে unique-ness চেক করে। আর এটা database-এ থাকায় দুইটা request একই মুহূর্তে এলেও duplicate হয় না (race condition থেকে সুরক্ষা)।

**মুখে যা বলবে:**
> "ER diagram-এ প্রধান collection-গুলো দেখানো আছে। ডান পাশের চারটা নিয়ম সবগুলোর ক্ষেত্রে প্রযোজ্য।"

---

## স্লাইড ১৩ — Feed Recommendation Engine ⭐ (সবচেয়ে গুরুত্বপূর্ণ টেকনিক্যাল স্লাইড)

**স্লাইডে যা আছে:**

উপরে চারটা ধারণার চেইন:
**FeedIngredient** (এটা কী) → **FeedFormula** (সাধারণ পরিকল্পনা) → **FeedRecommendation** (এই পশুর জন্য এখনকার পরিকল্পনা) → **FeedRecord** (আসলে কী খাওয়ানো হয়েছে)

Engine-এর চারটা ধাপ:
1. **Context:** বয়স, ওজন, স্বাস্থ্য আর প্রজনন অবস্থা, ৭ দিনের দুধের গড়, stage, বাংলাদেশি ঋতু
2. **Formula:** user যেটা চেয়েছে সেটা, নয়তো stage আর উদ্দেশ্যের সাথে সবচেয়ে মেলে এমনটা; পরিষ্কার মিল না পেলে plan না দিয়ে **blocker** দেয়
3. **Requirement:** নিচের সমীকরণ দিয়ে দৈনিক **dry-matter intake (DMI)**; formula-কে **DMI ÷ formula DM** দিয়ে scale করা, সীমা **0.5–2.0**
4. **Price and warn:** উপাদানের বর্তমান দাম; warning দেয় যদি ওজন ৩০ দিনের বেশি পুরোনো হয়, পশু চিকিৎসাধীন থাকে, উপাদান পাওয়া না যায়, বা crude protein কম হয়

**সমীকরণ:**

$$\text{DMI} = \left(W \cdot \frac{p_s}{100} + 0.1 \cdot Y + (G_r - G_f) \cdot 1.0\right) \cdot f_{season}$$

- **W** = শরীরের ওজন (kg)
- **p_s** = stage অনুযায়ী intake % (নিচের টেবিল থেকে)
- **Y** = দুধ (লিটার/দিন)
- **G_r / G_f** = চাওয়া / লক্ষ্য **ADG** (Average Daily Gain, দিনে কত কেজি ওজন বাড়বে)
- **f** = গ্রীষ্মে 0.95, শীতে 1.05, বাকি সময় 1.0

**Table 3.4 (rule v1.0):**

| Stage | Intake (% of BW) | Min. CP (% of DM) |
|---|---|---|
| Calf (বাছুর) | 3.0 | 16 |
| Growing (বাড়ন্ত) | 2.75 | 14 |
| Heifer (বকনা) | 2.5 | 12 |
| Lactating (দুধ দেওয়া) | 2.5 | 14 |
| Dry (দুধ বন্ধ) | 2.0 | 10 |
| Breeding (প্রজনন) | 2.25 | 12 |

নিচে নোট: intake range NRC [6] অনুসরণ করে। **Preview কিছু লেখে না; শুধু Owner বা Manager plan সেভ করতে পারে।**

**সমীকরণের প্রতিটা অংশের মানে (সহজ ভাষায়):**
- `W × p_s/100`: **মূল চাহিদা।** একটা বাড়ন্ত গরু দিনে তার ওজনের ২.৭৫% শুষ্ক খাবার খায়। ৩০০ কেজির গরু ≈ ৮.২৫ কেজি DM।
- `0.1 × Y`: **দুধের জন্য অতিরিক্ত।** প্রতি লিটার দুধের জন্য ০.১ কেজি বাড়তি DM। ১০ লিটার দুধ দিলে +১ কেজি।
- `(G_r − G_f) × 1.0`: **বাড়তি বৃদ্ধির জন্য।** user যদি লক্ষ্যের চেয়ে বেশি দ্রুত ওজন বাড়াতে চায়, প্রতি কেজি বাড়তি ADG-এর জন্য ১ কেজি বাড়তি DM। সমান হলে এটা শূন্য।
- `f_season`: **ঋতুর প্রভাব।** গরমে পশু কম খায় (heat stress), শীতে শরীর গরম রাখতে বেশি খায়।

**Scaling কীভাবে কাজ করে:**
একটা formula ধরো মোট ৭.৫ কেজি DM দেয়। পশুর লাগবে ৭.৩৬ কেজি। তাহলে scale factor = ৭.৩৬ ÷ ৭.৫ ≈ ০.৯৮১। Formula-র প্রতিটা উপাদান ০.৯৮১ দিয়ে গুণ হবে। **0.5–2.0 সীমা** দেওয়া আছে যাতে ভুল formula বেছে নিলে (যেমন বাছুরের formula ষাঁড়কে) অবাস্তব পরিমাণ (১০ গুণ) না আসে।

**Crude Protein (CP):** খাবারে প্রোটিনের পরিমাণ। প্রতিটা stage-এর ন্যূনতম CP আছে, কম হলে engine warning দেয় (কিন্তু plan আটকায় না)।

**Blocker বনাম Warning:**
- **Blocker:** plan দেওয়াই যাবে না (যেমন কোনো মানানসই formula নেই)। ভুল plan দেওয়ার চেয়ে না দেওয়া ভালো।
- **Warning:** plan দেওয়া যাবে, কিন্তু সতর্কতাসহ (পুরোনো ওজন, চিকিৎসাধীন, কম প্রোটিন)।

**Explanation list:** প্রতিটা ধাপ একটা বাক্য লেখে ("Base intake 2.75% × 255 kg = 7.01 kg"), তাই user বা vet দেখতে পারে সংখ্যাটা কোথা থেকে এলো। এটাই **explainable** recommendation।

**মুখে যা বলবে:**
> "Engine-টা rule version 1.0। এটা context সংগ্রহ করে, formula বাছে, dry-matter intake হিসাব করে, formula scale করে, আর দাম বসায়। প্রতিটা ধাপ explanation list-এ একটা বাক্য লেখে।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"এই coefficient (0.1, 1.0) কোথা থেকে?"* → NRC-এর সাধারণ range থেকে নেওয়া সরল rule। বাংলাদেশি জাতের জন্য field-এ যাচাই করা হয়নি, এটা আমরা Limitation-এ স্বীকার করেছি।
- *"Preview আর Save-এর পার্থক্য?"* → Preview শুধু হিসাব দেখায়, database-এ কিছু লেখে না, তাই Vet বা Worker-ও দেখতে পারে। Save করলে immutable snapshot তৈরি হয়, সেটা শুধু Owner/Manager পারে।

---

## স্লাইড ১৪ — Integrity and Security Design

**স্লাইডে যা আছে:** ছয়টা বক্স:

| বক্স | কী করে |
|---|---|
| **Atomic operations** | `executeAtomically` replica set-এ transaction ব্যবহার করে; standalone server-এ রেকর্ড করা undo step উল্টো ক্রমে চালায় |
| **Farm isolation** | প্রতিটা farm call-এ `resolveFarmAccess`; সব query `farmId` দিয়ে filter; অন্য খামারের ID দিলে 404 |
| **Sessions** | স্বল্পমেয়াদি access token; refresh token **hash** করে রাখা ও rotate করা; পুরোনো একটা আবার ব্যবহার করলে পুরো session family বাতিল |
| **Health safety** | treatment-এ ওষুধ **first-expiry-first-out** নিয়মে খরচ হয় আর দুধ/মাংসের withdrawal তারিখ সেট হয়; milk record-এ withdrawal flag থাকে |
| **Breeding rules** | যোগ্য সক্রিয় স্ত্রী পশু ≥ ১২ মাস; ৩ দিনের মধ্যে duplicate বাতিল; confirmed result এক transaction-এ pregnancy খোলে |
| **Device ingestion** | `Authorization: Device keyId.secret`, secret hash করা; manual, CSV আর device সবার জন্য একটাই `ingestReadings()` |

**ব্যাখ্যা:**
- **Transaction / executeAtomically:** MongoDB-তে multi-document transaction শুধু **replica set**-এ চলে। Development-এ অনেক সময় standalone MongoDB থাকে। তাই আমাদের helper দুই অবস্থাই সামলায়: replica set থাকলে আসল transaction; না থাকলে প্রতিটা ধাপের "undo" মনে রাখে, আর মাঝপথে fail করলে উল্টো ক্রমে undo চালায় (compensating actions)।
- **Refresh token rotation + reuse detection:** লগইন করলে দুইটা token পাওয়া যায়। Access token কয়েক মিনিট বাঁচে, refresh token দিয়ে নতুন access token নেওয়া হয়। প্রতিবার refresh করলে পুরোনো refresh token বাতিল হয়ে নতুন আসে। কেউ যদি চুরি করা **পুরোনো** token ব্যবহার করে, system বুঝে যায় কিছু গড়বড় হয়েছে, আর ওই লগইন থেকে তৈরি সব token (session family) বাতিল করে দেয়। Database-এ token **hash** হিসেবে থাকে, তাই database ফাঁস হলেও token ব্যবহার করা যায় না।
- **FEFO (First-Expiry-First-Out):** যে ওষুধের মেয়াদ আগে শেষ হবে সেটা আগে খরচ হয়। এতে ওষুধ নষ্ট কম হয়।
- **Breeding rules:** ১২ মাসের কম বয়সী বা পুরুষ পশুর breeding রেকর্ড করা যায় না; একই পশুর ৩ দিনের মধ্যে দুইবার breeding রেকর্ড হলে সেটাকে ভুল হিসেবে ধরে বাতিল করা হয়।
- **একটাই ingestion path:** হাতে লেখা, CSV upload, বা device থেকে, তিনভাবে আসা sensor data একই ফাংশন দিয়ে যায়। তাই validation আর alert-এর নিয়ম সবার জন্য একই।

**মুখে যা বলবে:**
> "এগুলো সেই mechanism যা ডেটাকে বিশ্বাসযোগ্য রাখে। প্রতিটা পরের স্লাইডে দেখানো test suite দিয়ে cover করা।"

---

## স্লাইড ১৫ — Result and Analysis

**স্লাইডে যা আছে:**

উপরে চারটা বড় সংখ্যা:
- **387**: backend test, সবগুলো pass
- **18**: test file
- **8**: role matrix-এ actor
- **0**: type error (দুই repo-তেই)

**Table 4.4: Verification results, 2 December 2026**

| Check | Command | Result |
|---|---|---|
| Backend test suite | `npm test` | 18 test file, 387 test, সব pass (112.5 s) |
| Performance test | `npm run test:perf` | 2 test pass (23.3 s): প্রতিটা list query 2,000 ms-এর মধ্যে, কোনো collection scan নেই |
| Backend type check | `tsc --noEmit` | কোনো error নেই |
| Frontend type check | `tsc --noEmit` | কোনো error নেই |
| Backend lint | `eslint src` | 0 error, 14 warning (সবগুলো `no-explicit-any`) |

**ব্যাখ্যা:**
- **8 actors:** ৫টা farm role (Owner, Manager, Worker, Vet, Accountant) + ৩টা platform role (user, admin, superAdmin)। প্রতিটা actor দিয়ে প্রতিটা module-এ test চালানো হয়েছে।
- **`tsc --noEmit`:** TypeScript compiler দিয়ে পুরো কোডের type চেক করা, কোনো file বানানো ছাড়া। 0 error মানে type-এর দিক থেকে কোড সঙ্গতিপূর্ণ।
- **`no-explicit-any` warning:** কোডের কিছু জায়গায় `any` type ব্যবহার করা হয়েছে। এটা error না, কোডের মান নিয়ে একটা সতর্কতা। সৎভাবে দেখানো হয়েছে।
- **Collection scan (COLLSCAN):** index ছাড়া query চালালে MongoDB পুরো collection একটা একটা করে পড়ে, যা ডেটা বাড়লে খুব ধীর হয়।

**মুখে যা বলবে:**
> "২ ডিসেম্বর ২০২৬-এ final verification চালানো হয়েছে। ৩৮৭টা backend test-ই pass করেছে, performance test pass করেছে, আর কোনো repo-তেই type error নেই।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"Test কি আসল database-এ চলে?"* → না। Test চলে **in-memory MongoDB replica set**-এ (প্রতিবার নতুন করে তৈরি হয়), তাই আসল ডেটা কখনো ছোঁয় না। কিন্তু test-গুলো আসল Express app দিয়ে চলে (supertest), তাই auth, validation, permission সব layer পার হয়।

---

## স্লাইড ১৬ — Results: Coverage and Performance

**স্লাইডে যা আছে:**

বাম পাশে টেবিল, কোন test file কী চেক করে:

| Test file | কী চেক করে |
|---|---|
| `rbac.test.ts` | ~20টা module × 8 actor, documented permission table-এর সাথে মিলিয়ে |
| `crossFarmIsolation.test.ts` | প্রতিটা module-এ অন্য খামারের ID দিলে 404 আসে কিনা |
| `criticalPaths.test.ts` | stock ledger, feeding, health-এ stock খরচ, breeding → pregnancy, finance total |
| `auth.session / security` | token rotation, reuse detection, security review-এর fix |
| `ingest / research` | device key, THI হিসাব, consent, pseudonymised export |

ডান পাশে চার্ট **"Performance test dataset (farm of 50 animals)"** (bar chart):
- Milk records: **100,000** row
- Audit-log rows: **100,000** row
- Sensor readings: **200,000** row

নিচে:
- প্রতিটা list আর dashboard query ২,০০০ ms-এর মধ্যে উত্তর দিয়েছে
- MongoDB profiler কোনো **COLLSCAN** দেখায়নি, মানে প্রতিটা query index ব্যবহার করেছে

**ব্যাখ্যা:**
- **RBAC test-এর বিশেষত্ব:** test-গুলো `Backend/api_documentation`-এর লিখিত permission table-এর সাথে আসল আচরণ মেলায়। তাই "documentation যা বলে, কোডও তাই করে", এটা প্রমাণিত।
- **কেন এই তিনটা collection?** এগুলোই সবচেয়ে দ্রুত বাড়ে। দুধ প্রতিদিন দুইবার, sensor প্রতি কয়েক মিনিটে, audit log প্রতিটা পরিবর্তনে। ৫০টা পশুর খামারে কয়েক বছরে এই পরিমাণ ডেটা জমতে পারে।
- **THI (Temperature-Humidity Index):** তাপমাত্রা আর আর্দ্রতা মিলিয়ে একটা সংখ্যা, যা দিয়ে বোঝা যায় পশু heat stress-এ আছে কিনা।
- **MongoDB profiler:** database-এর একটা টুল যা দেখায় প্রতিটা query কীভাবে চলেছে (index দিয়ে নাকি পুরো collection পড়ে)।

**মুখে যা বলবে:**
> "Test-গুলো আসল Express app আর in-memory MongoDB replica set-এর উপর চলে, তাই আসল user-এর মতোই auth, validation আর permission layer পার হয়। Performance test সবচেয়ে দ্রুত বাড়া তিনটা collection-এ ডেটা ভরে চালানো হয়েছে।"

---

## স্লাইড ১৭ — Results: Discussion

**স্লাইডে যা আছে:** দুই কলাম।

**What the results show (ফলাফল যা দেখায়):**
- Role test আচরণকে documented permission table-এর সাথে মেলায়, তাই test করা প্রতিটা role-এর ক্ষেত্রে লিখিত আর বাস্তবায়িত নিয়ম মিলে যায়
- এক খামারের ID দিয়ে অন্য খামারের রেকর্ড পড়া যায় না
- Feeding, vaccination আর treatment stock সরায়; confirmed breeding pregnancy খোলে; finance total আর report-এর row সংখ্যা রেকর্ডের সাথে মেলে
- একটা খামারে কয়েক বছরে যে পরিমাণ ডেটা হতে পারে, সেখানেও index টিকে থাকে

**What they do not show yet (যা এখনও প্রমাণিত না):**
- Test critical path আর permission matrix cover করে, প্রতিটা branch না
- Frontend-এ কোনো automated test নেই; ১৬০টা page প্রতিটা role দিয়ে হাতে চেক করা
- Feed পরামর্শ গাণিতিকভাবে test করা, কিন্তু আসল বৃদ্ধি বা দুধের সাথে যাচাই করা হয়নি
- আসল খামার কর্মীরা এখনও ব্যবহার করেননি; mobile network-এ response time মাপা হয়নি
- বাণিজ্যিক প্রোডাক্টের সাথে পাশাপাশি সংখ্যাভিত্তিক তুলনা নেই

**ব্যাখ্যা:**
এই স্লাইডটা **academic honesty** দেখায়। বোর্ড সাধারণত দুর্বলতা খোঁজে; আমরা নিজেরাই আগে বলে দিচ্ছি। এতে বিশ্বাসযোগ্যতা বাড়ে। মূল কথা: **software হিসেবে সঠিক কিনা তা প্রমাণিত; খামারে কাজে লাগে কিনা তা এখনও প্রমাণ বাকি।**

**মুখে যা বলবে:**
> "Test কী প্রমাণ করে আর কী করে না, সেটা আমরা পরিষ্কার রাখতে চাই। সবচেয়ে বড় gap হলো feed engine এখনও আসল পশুর ফলাফলের সাথে মিলিয়ে দেখা হয়নি।"

---

## স্লাইড ১৮ — Novelty of the Work

**স্লাইডে যা আছে:** পাঁচটা নতুনত্ব:

1. **Ration from the animal's own record:** ওজন, stage, দুধ আর ঋতু সরাসরি engine-এ যায়; প্রতিটা plan ধাপে ধাপে ব্যাখ্যা করা আর immutable snapshot হিসেবে সেভ
2. **Bangla first, not translated later:** পুরো English ও Bangla interface, **type-checked key parity** সহ; **Hind Siliguri** font দিয়ে বাংলা PDF report
3. **Two-layer role model:** ৫টা farm role আর ৩টা platform role server-এ enforce করা; যাদের দরকার নেই তাদের কাছ থেকে purchase price লুকানো
4. **Consented research data:** Protocol **RDC-1.0**, ছয় ধরনের observation, plausibility check, THI আর heat-stress band, pseudonymised export
5. **Vendor-neutral sensing:** manual entry, CSV import বা device API key, একটাই ingestion path দিয়ে; alert-গুলো **observation** হিসেবে লেখা (diagnosis না)

**ব্যাখ্যা:**
- **Type-checked key parity:** English আর Bangla translation file-এ একই key থাকতে হবে। কোনো বাংলা অনুবাদ বাদ পড়লে TypeScript compile-এ error দেয়। তাই কোনো page-এ হঠাৎ অনুবাদহীন ইংরেজি বা খালি লেখা আসে না।
- **Hind Siliguri:** একটা font যাতে বাংলা আর Latin অক্ষর দুটোই আছে। Noto Bengali-তে Latin অক্ষর না থাকায় PDF-এ বাক্স (□) দেখাত, তাই এটা বেছে নেওয়া হয়েছে।
- **Plausibility check:** অবাস্তব মান (যেমন গরুর তাপমাত্রা ৬০°C) আটকানো।
- **Vendor-neutral:** কোনো নির্দিষ্ট কোম্পানির sensor-এ বাঁধা না। যেকোনো device API key দিয়ে ডেটা পাঠাতে পারে।
- **"Observation, not diagnosis":** sensor বললো তাপমাত্রা বেশি, system বলবে "তাপমাত্রা স্বাভাবিকের চেয়ে বেশি দেখা যাচ্ছে", "জ্বর হয়েছে" বলবে না। রোগ নির্ণয় vet-এর কাজ। এটা নৈতিক আর আইনি দিক থেকে নিরাপদ।

**মুখে যা বলবে:**
> "আমরা যে সিস্টেমগুলো তুলনা করেছি, তার মধ্যে শুধু Liventra-তেই বাংলা interface, পশুর নিজের রেকর্ড থেকে ration সুপারিশ, আর সম্মতিভিত্তিক research export আছে।"

---

## স্লাইড ১৯ — Sample Data For the App

**স্লাইডে যা আছে:** system থেকে নেওয়া একটা আসল উদাহরণ।

**Input: animal context (Kalu, AN-000013)**

| Field | Value |
|---|---|
| Breed | Local (Deshi) |
| Age | 2 yr 8 mo |
| Body weight | 255 kg |
| Stage / purpose | Growing / Growth |
| Season | Winter |
| Health / reproductive | Healthy / Open |
| Milk yield | None (not lactating) |
| Target ADG | 0.6 kg/day |

**Formula FF-000011 (Local Bull Fattening, Winter)**, scale করার পরের পরিমাণ:

| Ingredient | প্রতিদিন | খরচ/দিন (৳) |
|---|---|---|
| Rice Straw (খড়) | 2.94 kg | 23.52 |
| Napier Grass (সবুজ নেপিয়ার ঘাস) | 7.85 kg | 31.40 |
| Wheat Bran (গমের ভুষি) | 1.47 kg | 73.50 |
| Crushed Maize (ভাঙা ভুট্টা) | 0.98 kg | 39.20 |
| Mustard Oil Cake (সরিষার খৈল) | 0.78 kg | 46.80 |
| Molasses (চিটাগুড়) | 0.29 kg | 13.05 |
| Common Salt (লবণ) | 0.04 kg | 1.20 |
| **Total** | | **228.67** |

**ব্যাখ্যা:**
- **Kalu** একটা দেশি ষাঁড়, ২ বছর ৮ মাস বয়স, ২৫৫ কেজি, মোটাতাজাকরণের জন্য।
- **Open** মানে গর্ভবতী না (ষাঁড়ের ক্ষেত্রে প্রজনন অবস্থা "open" হিসেবেই থাকে)।
- দুধ নেই, তাই সমীকরণে `0.1 × Y = 0`।
- Target ADG 0.6 kg/day, মানে দিনে ৬০০ গ্রাম ওজন বাড়ানোর লক্ষ্য। Requested আর target সমান হওয়ায় `(G_r − G_f) = 0`।
- উপাদানগুলো **বাংলাদেশের খামারে সত্যিই ব্যবহৃত** (খড়, নেপিয়ার, ভুষি, খৈল, চিটাগুড়), আর দাম **টাকায় (৳)**। এটাই Gap Analysis-এর "Bangladeshi breeds, feeds, currency" পয়েন্টের প্রমাণ।
- **লক্ষ্য করার বিষয়:** নেপিয়ার ঘাস সবচেয়ে বেশি ওজনের (7.85 kg) কিন্তু তাতে পানি বেশি, তাই DM কম। আবার গমের ভুষি মাত্র 1.47 kg হলেও সবচেয়ে দামি (৳73.50)।

**মুখে যা বলবে:**
> "এটা system-এর একটা আসল plan: REC-2026-000012, ষাঁড় Kalu-র জন্য (AN-000013)। বাম পাশে engine যে input পড়েছে, ডান পাশে মিলে যাওয়া formula-র উপাদান, scale করার পর।"

---

## স্লাইড ২০ — Sample Data and Expected Output

**স্লাইডে যা আছে:**

**Engine explanation (user যেভাবে দেখে), ৫ ধাপ:**
1. **Formula FF-000011 নিজে থেকে মিলেছে:** ওজন 255 kg, 180–300 kg range-এর মধ্যে; Growing, Growth, Winter
2. **Base intake:** 2.75% × 255 kg = **7.01 kg DM/day** (Growing stage)
3. **Winter adjustment:** × 1.05 = **7.36 kg DM/day** (season factor)
4. **Formula-র পরিমাণ × 0.981 দিয়ে scale** করা, যাতে 7.36 kg DM/day মেটে
5. **বর্তমান উপাদান মূল্যে দাম বসানো**, rule version v1.0

তিনটা বড় সংখ্যা:
- **7.35** kg DM/day
- **৳228.67** প্রতিদিন
- **7** উপাদান

**Warning:** Low protein diet, **10.43% CP of DM** (Growing-এর জন্য প্রস্তাবিত ≥ 14%)

নিচে:
- **REC-2026-000012** হিসেবে সেভ করা; একজন expert reviewer অনুমোদন দিয়েছেন
- Snapshot edit করা যায় না; ওজন, ঋতু বা formula বদলালে নতুন plan তৈরি হয়
- **Recommended vs actual** view এটাকে আসল feeding log-এর সাথে তুলনা করে

**হিসাবটা নিজে মিলিয়ে দেখো (বোর্ড জিজ্ঞেস করলে কাজে লাগবে):**
```
DMI = (W × p_s/100 + 0.1 × Y + (Gr − Gf) × 1.0) × f_season
    = (255 × 2.75/100 + 0.1 × 0 + 0) × 1.05
    = 7.0125 × 1.05
    = 7.363 kg DM/day   (≈ 7.36)

Formula-র মূল DM ≈ 7.36 ÷ 0.981 ≈ 7.50 kg
তাই scale factor = 0.981 (0.5–2.0 সীমার মধ্যে ✓)
```
- **7.36 বনাম 7.35:** scale করার পর প্রতিটা উপাদান দুই দশমিক পর্যন্ত round করা হয়, তাই চূড়ান্ত মোট DM হয় 7.35। এটা rounding-এর পার্থক্য, ভুল না।
- **Protein warning কেন:** এই formula-তে CP 10.43%, কিন্তু Growing stage-এর minimum 14% (Table 3.4)। Engine plan আটকায়নি, কিন্তু সতর্ক করেছে। সমাধান হতে পারে বেশি খৈল বা প্রোটিনসমৃদ্ধ উপাদান যোগ করা। **এটা দেখায় যে engine অন্ধভাবে formula মেনে নেয় না, নিজে যাচাই করে।**

**মুখে যা বলবে:**
> "Engine এখানে কীভাবে পৌঁছালো দেখুন। ২৫৫ কেজির ২.৭৫% হলো ৭.০১, শীতকাল ৫% যোগ করে ৭.৩৬ করে, আর formula-কে ০.৯৮১ দিয়ে scale করা হয়েছে। Crude protein stage-এর minimum-এর নিচে, সেটাও engine সতর্ক করেছে।"

---

## স্লাইড ২১ — Web Interface: Sign-up and Farm Setup

**স্লাইডে যা আছে:** দুইটা স্ক্রিনশট:
- **Figure 4.1:** Registration আর email verification
- **Figure 4.2:** Farm তৈরি আর admin-এর farm list

ক্যাপশন: email বা Google দিয়ে sign-up, ছয় অঙ্কের code দিয়ে। নতুন খামার **Setup** status-এ শুরু হয়, platform admin activate না করা পর্যন্ত।

**ব্যাখ্যা:**
- **৬ অঙ্কের code (OTP):** email-এ পাঠানো হয়। এতে নিশ্চিত হয় email-টা সত্যিই ওই user-এর।
- **Setup → Active:** যে কেউ ভুয়া খামার খুলে system অপব্যবহার করতে না পারে, তাই admin যাচাই করে activate করেন। এটা context diagram-এর "Platform admin: farm activation"।

**মুখে যা বলবে:** ক্যাপশনটাই বলো, তারপর স্ক্রিনশটে আঙুল দিয়ে দেখাও কোথায় code দিতে হয় আর admin list-এ status কোথায়।

---

## স্লাইড ২২ — Web Interface: Animals

**স্লাইডে যা আছে:**
- **Figure 4.3:** Animal list (সব পশুর তালিকা)
- **Figure 4.4:** Animal profile (একটা পশুর বিস্তারিত)

ক্যাপশন: প্রতিটা পশুর profile তার feeding, milk, weight, health আর breeding history এক জায়গায় দেখায়।

**ব্যাখ্যা:**
এটাই Objective ১-এর (centralized record) দৃশ্যমান প্রমাণ। খাতায় যে তথ্য পাঁচ জায়গায় ছড়ানো থাকত, এখন এক পাতায়। প্রতিটা পশুর `AN-0000xx` ID দেখা যায়।

---

## স্লাইড ২৩ — Web Interface: Feeding and Milk

**স্লাইডে যা আছে:**
- **Figure 4.5:** Feed recommendation page
- **Figure 4.6:** Milk records আর summary

ক্যাপশন: plan page-এ DMI, পরিমাণ, খরচ, ব্যাখ্যা আর warning দেখায়। **Withdrawal-এ থাকা দুধ flag করা থাকে।**

**ব্যাখ্যা:**
- Figure 4.5 হলো স্লাইড ১৩/২০-এর engine-এর UI রূপ।
- Milk-এ withdrawal flag: যে গাভী antibiotic নিচ্ছে তার দুধ রেকর্ড করা যায়, কিন্তু চিহ্নিত থাকে যে এটা বিক্রি বা খাওয়ার উপযোগী না। এতে দুধে ওষুধের অবশিষ্টাংশ বাজারে যাওয়া আটকায় (স্লাইড ১৪-এর "Health safety")।

---

## স্লাইড ২৪ — Web Interface: Health and Reproduction

**স্লাইডে যা আছে:**
- **Figure 4.7:** Vaccination compliance
- **Figure 4.8:** Pregnancy analytics

ক্যাপশন: due আর overdue dose, withdrawal period সহ চলমান treatment, আর breeding ও pregnancy analytics।

**ব্যাখ্যা:**
- **Vaccination compliance:** কোন পশুর কোন টিকা কবে due, কোনটা overdue (সময় পার হয়ে গেছে)। Overdue status server নিজে হিসাব করে (স্লাইড ১২: server-derived status)।
- **Pregnancy analytics:** কোন গাভী গর্ভবতী, সম্ভাব্য বাচ্চা দেওয়ার তারিখ, conception rate ইত্যাদি।

---

## স্লাইড ২৫ — Web Interface: Stock and Finance

**স্লাইডে যা আছে:**
- **Figure 4.9:** Inventory dashboard
- **Figure 4.10:** Profit and loss

ক্যাপশন: derived status অনুযায়ী item, সাথে movement ledger; রসিদ সহ খরচ, আয়, আর লাভ-ক্ষতি।

**ব্যাখ্যা:**
- **Derived status:** in stock / low stock / out of stock / expired, server হিসাব করে।
- **Movement ledger:** প্রতিটা stock ঢোকা-বের হওয়ার append-only খাতা (স্লাইড ১২)।
- **রসিদ (receipt):** খরচের ছবি upload করা যায়, Cloudinary-তে সংরক্ষিত।
- **P&L** শুধু Owner, Manager, Accountant দেখতে পারে (স্লাইড ২৮-এর Ethics)।

---

## স্লাইড ২৬ — Web Interface: Sensors, Reports, Bangla

**স্লাইডে যা আছে:** তিনটা স্ক্রিনশট:
- **Figure 4.11:** Sensor trends
- **Figure 4.12:** একটা বাংলা PDF report
- **Figure 4.13:** বাংলায় dashboard

ক্যাপশন: sensor alert live notification হিসেবে আসে। পনেরো ধরনের report, PDF, Excel বা CSV-তে। Interface যেকোনো সময় ভাষা বদলাতে পারে।

**ব্যাখ্যা:**
- **Live notification:** Socket.IO দিয়ে (স্লাইড ১০)।
- **১৫টা report type:** যেমন herd summary, milk production, feed cost, vaccination, finance ইত্যাদি, তিন format-এ।
- **বাংলা PDF:** PDF-এ বাংলা লেখা ঠিকভাবে দেখানো কঠিন (যুক্তাক্ষর, কার-চিহ্ন)। Hind Siliguri font embed করে এটা সমাধান করা হয়েছে। এটা Novelty #2-এর প্রমাণ।
- **ডেমো দেওয়ার সুযোগ থাকলে** এখানে live ভাষা বদলে দেখানো খুব প্রভাবশালী হবে।

---

## স্লাইড ২৭ — Engineering Standards

**স্লাইডে যা আছে:**

| Area | Standard | Liventra কীভাবে প্রয়োগ করে |
|---|---|---|
| Requirements | ISO/IEC/IEEE 29148 [21] | প্রতিটা requirement-এর ID আছে, যাচাইযোগ্য, আর একটা test বা demonstration-এর সাথে যুক্ত |
| Quality | ISO/IEC 25010 [22] | functional suitability, security, maintainability আর usability লক্ষ্য |
| Security | OWASP Top 10 [23] | server-side access check, bcrypt আর hash করা token/key, Zod validation, helmet header |
| Data | JSON RFC 8259 [24], ISO 8601 | তারিখ UTC মধ্যরাতে রাখা, যাতে +৬ ঘণ্টার পার্থক্যে এক দিন এদিক-ওদিক না হয় |
| Text | Unicode UTF-8 | বাংলা UTF-8-এ সংরক্ষিত; PDF-এ বাংলা আর Latin-এর জন্য Hind Siliguri embed |
| Communication | HTTP [26], TLS 1.3 [27], JWT [28], WebSocket [29] | development ছাড়া সবখানে HTTPS; REST status code 401/403/404/409 |
| Accessibility | WCAG 2.1 [25] | label দেওয়া field, contrast, ছোট স্ক্রিনের layout (এখনও formal audit হয়নি) |

**ব্যাখ্যা:**
- **bcrypt:** password hash করার algorithm, ধীর হওয়ায় brute-force কঠিন।
- **helmet:** Express middleware, নিরাপত্তার HTTP header বসায় (XSS, clickjacking থেকে সুরক্ষা)।
- **UTC মধ্যরাতের সমস্যা (এটা একটা ভালো গল্প):** বাংলাদেশ UTC+6। কেউ "৫ ডিসেম্বর" টিকার তারিখ দিলে, local মধ্যরাত হলো UTC-তে ৪ ডিসেম্বর সন্ধ্যা ৬টা। ভুলভাবে রাখলে report-এ ৪ ডিসেম্বর দেখাতে পারে। তাই তারিখ-only ফিল্ড UTC মধ্যরাতে রাখা হয়।
- **Status codes:** 401 = লগইন নেই, 403 = লগইন আছে কিন্তু অনুমতি নেই, 404 = নেই (বা অন্য খামারের), 409 = conflict (যেমন duplicate)।
- WCAG-এ **"no formal audit yet"** সৎভাবে লেখা।

**মুখে যা বলবে:**
> "শুধু সেই standard-গুলোই রেখেছি যেগুলো আসলে design-কে প্রভাবিত করেছে।"

---

## স্লাইড ২৮ — Impact, Ethics and Cost

**স্লাইডে যা আছে:** তিন অংশ।

**Impact (প্রভাব):**
- এমন একটা রেকর্ড যা কর্মী বদলালেও টিকে থাকে
- কম টিকা মিস; withdrawal flag দুধে ওষুধের অবশিষ্টাংশ ঠেকায়
- কর্মীরা বাংলায় রেকর্ড লিখতে পারেন
- চাহিদার কাছাকাছি খাওয়ালে খাবার অপচয় কমতে পারে [8] (**এখনও মাপা হয়নি**)

**Ethics (নৈতিকতা):**
- Finance শুধু Owner, Manager আর Accountant দেখতে পারে
- Platform admin member না হলে খামারের ডেটা পড়তে পারে না
- Research export শুধু মালিকের সম্মতিতে, pseudonymised
- Symptom checker আর sensor alert রোগ নির্ণয় না; audit log প্রতিটা পরিবর্তন রেকর্ড করে

**First-year running cost (প্রথম বছরের চলতি খরচ):**
- **Option A, free আর entry tier: ৳1,540**
- **Option B, paid managed service: ৳301,141**
- Pilot-এর জন্য Option A বেছে নেওয়া হয়েছে: MongoDB Atlas M0, Render, Vercel, Cloudinary-র free tier, সাথে ৳1,400-এর domain আর 10% contingency

**ব্যাখ্যা:**
- **৳1,540 কীভাবে:** ৳1,400 (domain) + 10% contingency (৳140) = ৳1,540। Hosting সব free tier-এ।
- **Hosting map:** MongoDB Atlas M0 → database; Render → Express backend; Vercel → Next.js frontend; Cloudinary → ছবি।
- **Option B কেন এত বেশি:** paid database cluster, dedicated server, paid email service ইত্যাদি। খামার সংখ্যা বাড়লে এটা লাগবে।
- Development খরচ ছিল আমাদের সময়, কারণ সব tool free/open-source।
- **Pseudonymised বনাম anonymised:** pseudonymised মানে আসল ID বদলে একটা code বসানো; গবেষক জানে না কোন খামার, কিন্তু একই পশুর একাধিক রেকর্ড একসাথে মেলানো যায়।

**মুখে যা বলবে:**
> "Development খরচ ছিল free আর open-source tool-এ আমাদের সময়। Pilot-এর জন্য free tier ব্যবহার করলে বছরে চলতি খরচ প্রায় ১,৫৪০ টাকা, মূলত domain name।"

**বোর্ড যা জিজ্ঞেস করতে পারে:**
- *"Free tier-এ কতগুলো খামার চলবে?"* → Pilot-এর কয়েকটা খামারের জন্য যথেষ্ট (Atlas M0-তে 512 MB storage)। বড় হলে Option B-র দিকে যেতে হবে। Render free tier-এ কিছুক্ষণ অব্যবহৃত থাকলে server ঘুমিয়ে পড়ে, প্রথম request ধীর হয়।

---

## স্লাইড ২৯ — Complex Engineering Problem Mapping

**স্লাইডে যা আছে:** BAETE/OBE-র **Complex Engineering Problem (EP1–EP7)** attribute-গুলোর সাথে প্রজেক্টের মিল:

| Attribute | যুক্তি ও প্রমাণ |
|---|---|
| **EP1 Depth of knowledge** | web architecture, transaction, security, i18n, সাথে পশু পুষ্টি আর herd health (2.1, 3.2.4) |
| **EP2 Conflicting requirements** | কর্মীর দ্রুত entry বনাম দামের গোপনীয়তা; অপরিবর্তনীয় history বনাম ভুল সংশোধন; অনেক ফিচার বনাম কম দামি ফোন |
| **EP3 Depth of analysis** | 28টা domain, প্রতি module-এ permission table, আর একটা nutrition model (3.1.1, 3.2.4) |
| **EP4 Familiarity of issues** | পর্যালোচিত সিস্টেমগুলোর মধ্যে অভিযোজন করার মতো কোনো বাংলা farm system নেই (2.3) |
| **EP5 Applicable codes** | security, data আর communication standard; veterinary withdrawal practice (5.1) |
| **EP6 Stakeholder involvement** | owner, manager, worker, vet, accountant আর admin, যাদের চাহিদা আংশিক পরস্পরবিরোধী (Table 3.1) |
| **EP7 Interdependence** | feeding stock বদলায়, treatment দুধ আর stock-কে প্রভাবিত করে, breeding status বদলায়, finance বিক্রি থেকে আসে (3.2.4) |

**ব্যাখ্যা:**
- এটা বাংলাদেশের engineering accreditation (BAETE)-এর একটা requirement: final year project-কে "complex engineering problem" হতে হবে। বন্ধনীর সংখ্যাগুলো রিপোর্টের section নম্বর।
- **EP2 সবচেয়ে ভালো উদাহরণ:** "immutable history বনাম ভুল সংশোধন"। history মুছতে দেবো না, আবার ভুলও ঠিক করতে দিতে হবে। সমাধান: **void with reason** (স্লাইড ১২)। "Worker-এর দ্রুত entry বনাম দামের গোপনীয়তা": worker feed রেকর্ড করতে পারে কিন্তু খাবারের কেনা দাম দেখতে পায় না।
- **EP7:** এক module-এর কাজ অন্য module-কে প্রভাবিত করে, এজন্যই atomic transaction দরকার হয়েছে।
- **28 domain বনাম 31 module:** domain হলো business-এর ক্ষেত্র; module হলো কোডের ভাগ (কিছু domain একাধিক module-এ ভাগ হয়েছে, যেমন auth, user, notification)।

**মুখে যা বলবে:**
> "সাতটা EP attribute-ই প্রযোজ্য; evidence কলাম রিপোর্টের section দেখায়।"

---

## স্লাইড ৩০ — Conclusion

**স্লাইডে যা আছে:**

মূল পয়েন্ট:
- Liventra বাংলাদেশি খামারগুলোকে তাদের পশু আর ব্যবসার সম্পূর্ণ রেকর্ডের জন্য একটা দ্বিভাষিক জায়গা দেয়
- নিবন্ধন থেকে বিক্রি বা মৃত্যু পর্যন্ত প্রতিটা পশুর রেকর্ড রাখে: feeding, milk, weight, health, breeding, stock, finance, device আর 15 ধরনের report
- Rule-based engine ওজন, stage, দুধ আর ঋতুকে scaled, ব্যাখ্যাসহ ration-এ রূপ দেয়
- ৫টা farm role আর ৩টা platform role প্রতিটা request-এ enforce হয়; history void করা হয়, কখনো মোছা হয় না
- 387টা backend test-ই pass, role matrix আর critical path সহ

**Objectives vs outcome:**
- ✓ Centralized animal records: **Delivered**
- ✓ Feed recommendation system: **Delivered (field validation pending)**
- ✓ User-friendly bilingual web app: **Delivered (field usability pending)**

**ব্যাখ্যা:**
তিনটা objective-ই পূরণ, কিন্তু দুইটায় "pending" সৎভাবে লেখা। এটা স্লাইড ১৭-এর "What they do not show yet"-এর সাথে সামঞ্জস্যপূর্ণ।

**মুখে যা বলবে:**
> "সংক্ষেপে: platform-টা record system হিসেবে সম্পূর্ণ, আর এর চারপাশের engineering test করা। খামারের ফলাফল এটা উন্নত করে কিনা, তা এখনও মাঠে প্রমাণ করতে হবে।"

---

## স্লাইড ৩১ — Limitations and Future Work

**স্লাইডে যা আছে:**

**Limitations (সীমাবদ্ধতা):**
- চালু খামারে কোনো field evaluation হয়নি
- Feed engine মাপা ফলাফলের সাথে যাচাই হয়নি; সাধারণ NRC range [6] ব্যবহার করে, আর least-cost optimisation-এর বদলে formula scale করে [3], [4]
- Frontend-এ automated test নেই
- শুধু web আর শুধু online; offline-এ রেকর্ড করা যায় না
- Sensor শুধু manual, CSV আর simulated input দিয়ে test করা
- সংরক্ষিত notification শুধু একটা ভাষায়

**Future work (ভবিষ্যৎ কাজ):**
- কয়েকটা খামারে field pilot; বাংলায় usability feedback
- Sync সহ offline-capable **Progressive Web App** (phased plan লেখা আছে)
- Research outcome দিয়ে স্থানীয় intake coefficient fit করা, আর **linear-programming least-cost ration** যোগ করা [3] [4] [5]
- প্রতিটা farm role-এর জন্য browser end-to-end test
- আসল physical sensor সংযোগ; device maintenance history; পুরোনো reading archive
- দ্বিভাষিক notification; vet-দের সাথে মিলে alert limit ঠিক করা

**ব্যাখ্যা:**
- প্রতিটা limitation-এর বিপরীতে একটা future work আছে, এভাবে সাজানো।
- **Offline সবচেয়ে বাস্তব সমস্যা:** গ্রামে ইন্টারনেট অনিয়মিত। PWA plan (প্রজেক্টে `future1.md`): phone-এ ডেটা জমা থাকবে (outbox), নেটওয়ার্ক এলে server-এ sync হবে।
- **"Notification এক ভাষায়":** notification database-এ যে ভাষায় তৈরি হয় সেভাবেই থাকে; পরে user ভাষা বদলালে পুরোনো notification বদলায় না।
- **Research data → coefficient:** consent-based research export (Novelty #4) থেকে আসল দেশি গরুর ওজন আর খাবারের ডেটা জমবে, তা দিয়ে NRC-এর বিদেশি সংখ্যার বদলে বাংলাদেশি সংখ্যা বের করা যাবে। মানে প্রজেক্টের অংশগুলো একে অপরকে সাহায্য করে।

**মুখে যা বলবে:**
> "Future work-এর কোনোটাই এখনও বাস্তবায়িত না। প্রথম ধাপ হলো field pilot।"

---

## স্লাইড ৩২–৩৪ — References

**স্লাইডে যা আছে:** IEEE format-এ ২৯টা reference, তিন স্লাইডে ভাগ করা:

| গ্রুপ | Reference | কোথায় ব্যবহৃত |
|---|---|---|
| বাংলাদেশি প্রতিষ্ঠান | [1] BLRI, [2] DLS, [7] BAU | Introduction, local reference data |
| পুষ্টি ও খাদ্য | [6] NRC Nutrient Requirements of Dairy Cattle, [8] FAO | Feed engine-এর intake range, impact |
| Ration গবেষণা | [3] OPTIMILK (2024), [4] Tozer (2000), [5] St-Pierre & Harvey (1986) | Background study, future LP work |
| Decision support | [13] DairyMAP (2003), [14] Cabrera (2026) | Background study |
| Sensor প্রোডাক্ট | [9] smaXtec, [10] SenseHub, [11] CowManager, [12] Connecterra Ida, [20] Afimilk | Existing solutions, gap analysis |
| Record প্রোডাক্ট | [15] CattleMax, [16] AgriWebb, [17] HerdWatch, [18] Uniform-Agri, [19] Herdlync | Existing solutions, gap analysis |
| Standards | [21] ISO 29148, [22] ISO 25010, [23] OWASP Top 10, [24] JSON RFC 8259, [25] WCAG 2.1, [26] HTTP RFC 9110, [27] TLS 1.3 RFC 8446, [28] JWT RFC 7519, [29] WebSocket RFC 6455 | Engineering standards (স্লাইড ২৭) |

**টিপস:** এই স্লাইডগুলো পড়ে শোনানোর দরকার নেই। "সব reference IEEE format-এ, রিপোর্টে বিস্তারিত আছে" বলে এগিয়ে যাও।

---

## স্লাইড ৩৫ — Thank You

**স্লাইডে যা আছে:** "THANK YOU"

**মুখে যা বলবে:**
> "ধন্যবাদ। আমরা প্রশ্নের উত্তর দিতে প্রস্তুত, আর বোর্ড চাইলে live system দেখাতে পারি।"

**টিপস:** Live demo-র জন্য আগে থেকে backend আর frontend চালু রাখো (`Backend/`-এ `npm run dev`, `frontend/`-এ `pnpm dev`), আর Kalu (AN-000013)-র profile আর REC-2026-000012 খুলে রাখো, যাতে স্লাইড ১৯–২০-এর সংখ্যা সরাসরি দেখানো যায়।

---

## পরিশিষ্ট ক — সম্ভাব্য সাধারণ প্রশ্ন ও উত্তর

| প্রশ্ন | সংক্ষিপ্ত উত্তর |
|---|---|
| আপনাদের মূল contribution কী? | প্রতিটা পশুর live record থেকে ব্যাখ্যাসহ ration, পুরো বাংলায়, server-enforced দুই স্তরের role সহ। পর্যালোচিত কোনো system এই তিনটা একসাথে দেয় না। |
| দুইজনের কাজ কীভাবে ভাগ করেছেন? | (নিজেদের আসল ভাগটা বলো, যেমন module ধরে বা backend/frontend ধরে।) |
| খামারি কি web app ব্যবহার করতে পারবে? | Interface বাংলায় আর mobile-responsive, worker-এর entry form ছোট রাখা। তবে field usability test এখনও বাকি, সেটা আমরা স্বীকার করেছি। |
| Data security কীভাবে নিশ্চিত করেছেন? | bcrypt password, hash করা refresh token আর rotation, Zod validation, helmet, প্রতিটা request-এ server-side role check, farmId filter, cross-farm test। |
| Transaction কেন দরকার? | Feeding রেকর্ড হলো কিন্তু stock কমলো না, এমন অর্ধেক অবস্থা ঠেকাতে। হয় সব হবে, নয়তো কিছুই না। |
| ML ব্যবহার করেননি কেন? | স্থানীয় labelled data নেই; rule-based ব্যাখ্যাযোগ্য। Research export থেকে ডেটা জমলে ভবিষ্যতে সম্ভব। |
| Frontend test নেই কেন? | সময়ের সীমাবদ্ধতা; ১৬০টা page প্রতিটা role দিয়ে হাতে চেক করা। Browser E2E test future work-এ আছে। |
| Scalability? | Performance test-এ ৪ লাখ row-তেও প্রতিটা query ২ সেকেন্ডের মধ্যে আর index ব্যবহার করে। আরও বড় হলে paid tier (Option B)। |
| Expert reviewer কে? | (REC-2026-000012 কে অনুমোদন দিয়েছেন সেটা নিজেরা নিশ্চিত হয়ে বলো।) |

## পরিশিষ্ট খ — গুরুত্বপূর্ণ সংখ্যাগুলো (মুখস্থ রাখো)

| সংখ্যা | কী |
|---|---|
| 31 | backend module |
| 160 | frontend page (EN + BN) |
| 5 + 3 = 8 | farm role + platform role = role matrix-এর actor |
| 387 / 18 | backend test / test file, সব pass |
| 112.5 s | পুরো test suite-এর সময় |
| 2,000 ms | performance budget প্রতি query |
| 400,000 | performance test-এ মোট seeded row (1 লাখ milk + 1 লাখ audit + 2 লাখ sensor) |
| 15 | report type (PDF / Excel / CSV) |
| 0.5–2.0 | formula scale factor-এর সীমা |
| 0.95 / 1.05 | গ্রীষ্ম / শীতের season factor |
| 7.35 kg, ৳228.67 | Kalu-র দৈনিক DM আর খরচ |
| 10.43% vs 14% | Kalu-র formula-র CP বনাম Growing minimum |
| ৳1,540 / ৳301,141 | প্রথম বছরের খরচ: Option A / Option B |
| 12 মাস, 3 দিন | breeding-এর ন্যূনতম বয়স, duplicate window |
| 30 দিন | এর বেশি পুরোনো ওজন হলে warning |
