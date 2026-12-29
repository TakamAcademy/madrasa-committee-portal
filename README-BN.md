# মাদ্রাসা পরিচালনা কমিটি পোর্টাল v3 — Firebase সংযোগ

এই প্যাকেজটি আপনার সর্বশেষ আপলোড করা `index.zip`-এর `index.html`-কে ভিত্তি করে তৈরি। বিদ্যমান প্যানেল, মডিউল, ফ্লোচার্ট ও ডেমো ডেটা বাদ দেওয়া হয়নি।

## যুক্ত হয়েছে
- আপনার Firebase project `madrasa-committee-portal`-এর Web Config।
- Firebase Email/Password Authentication।
- নতুন অ্যাকাউন্ট নিবন্ধন করে `accessRequests/{uid}`-এ pending আবেদন।
- অনুমোদন না হওয়া পর্যন্ত লগইন বন্ধ।
- অনুমোদিত অ্যাকাউন্টের জন্য Firestore live snapshot sync।
- `firestore.rules`-এ অনুমোদিত ব্যবহারকারী ও অ্যাডমিন-ভিত্তিক প্রাথমিক নিয়ন্ত্রণ।

## Firebase Console-এ একবারের সেটআপ
1. Authentication → Sign-in method → Email/Password চালু রাখুন।
2. Firestore Database → Rules-এ এই প্যাকেজের `firestore.rules` সম্পূর্ণ বসিয়ে Publish করুন।
3. Authentication → Users → Add user থেকে আপনার নিজের ইমেইল দিয়ে প্রথম অ্যাডমিন ইউজার তৈরি করুন।
4. Authentication Users তালিকা থেকে ওই ইউজারের UID কপি করুন।
5. Firestore Data-তে `userProfiles` নামে collection তৈরি করুন; document ID হবে ওই UID। নিচের fields দিন:
   - `approved` (boolean): `true`
   - `role` (string): `muhtamim`
   - `name` (string): আপনার নাম
   - `email` (string): আপনার ইমেইল
6. `accessRequests` collection-এ আবেদন জমা হলে UID-কে document ID হিসেবে নিয়ে `userProfiles/{uid}` তৈরি করুন। `approved: true`, `role: আবেদন অনুযায়ী অনুমোদিত role`, `name`, `email` দিন। তারপর `accessRequests/{uid}`-এর `status`-কে `approved` করুন।
7. Firebase Authentication → Settings → Authorized domains-এ আপনার GitHub Pages domain যোগ করুন (যেমন `YOURNAME.github.io`)।

## GitHub Pages প্রকাশ
1. ZIP Extract করুন।
2. `index.html` এবং `firestore.rules` GitHub repository-র root-এ রাখুন।
3. Repository → Settings → Pages → Deploy from a branch → `main` / root নির্বাচন করে Save করুন।
4. GitHub Pages URL খুলে প্রথম অ্যাডমিন ইমেইল/পাসওয়ার্ড দিয়ে লগইন করুন।

## গুরুত্বপূর্ণ নিরাপত্তা সীমাবদ্ধতা
এই সংস্করণে পোর্টালের পুরোনো ডেটা-স্ট্রাকচার অক্ষুণ্ণ রাখতে সমগ্র পোর্টাল state এক Firestore document (`madrasa_portal/main_state`) হিসেবে সিঙ্ক হয়। ফলে বর্তমানে **যে কোনো approved account ওই shared state-এ write করতে পারে**। প্যানেলের UI-তে ভূমিকা অনুযায়ী মেনু সীমাবদ্ধ থাকলেও Firestore স্তরে প্রতিটি record-এর granular role permission এখনো নেই। তাই বাস্তব সংবেদনশীল আর্থিক/শিক্ষার্থী তথ্য ব্যবহারের আগে state-কে পৃথক collections-এ ভাগ করে role-based rules, audit trail ও conflict-safe updates তৈরি করা আবশ্যক। একই সঙ্গে এক document-এর Firestore 1 MiB সীমা আছে।

আরও একটি বিষয়: Firebase client config browser-এ দৃশ্যমান থাকা স্বাভাবিক; নিরাপত্তা নির্ভর করে Authentication ও Firestore Rules-এর ওপর। এই প্যাকেজে Storage ব্যবহার করা হয়নি।

## পরীক্ষার অবস্থা
ফাইলের কাঠামো ও JavaScript syntax যাচাই করা হবে; বাস্তব Firebase project-এ sign-up, approval, multi-device sync এবং GitHub Pages deployment আপনার Firebase Console ও প্রকাশিত domain-এ পরীক্ষা না করা পর্যন্ত সেগুলোকে সফল বলে গণ্য করা যাবে না।
