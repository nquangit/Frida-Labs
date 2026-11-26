---
title: Getting Started With Reversing Android Apps
type: concept
category: Reversing_and_Mobile_Pwn
tags:
- enterprise
- reversing
- android
- reversing-and-mobile-pwn
last_reviewed: '2026-05-23'
mitre_technique: T1657
---

# Getting Started with Reversing Android Apps

Now that we’ve reviewed the basics of Android applications, it’s time to start reversing them!

## Starting Points for RE

One of the main keys of reverse engineering, regardless of platform, that all reverse engineers need to do, is figure out where to start their analysis. As a reverse engineer, when you’ve decided that your next step to solve your problem/answer your question is to use static analysis, then you need to know where you want to begin the static analysis.

Android applications can be very large and realistically, you likely won’t be able to review every line of code. So where do you begin? My guidance when deciding where to begin doing static analysis is:

1. **What is your goal?** In _most_ cases, you are doing RE/static analysis to answer a specific question. Remember what that is and go back to it often. It’s very easy to go down a rabbit hole of code that is not related to the problem you’re trying to solve.
2. **API Calls** Most interesting behaviors that you may want to identify in Android, ultimately come down to a single, or a set of API calls. For example, let’s say you’re evaluating an application to see if it’s doing [Premium SMS Fraud](https://developers.google.com/android/play-protect/phacategories#billing-fraud). Premium SMS Fraud means that an app is sending a premium SMS message without user consent. Therefore, to do the fraud, the app must send an SMS message. There’s a finite number of API calls that will allow an application to send an SMS message. For example, `sendTextMessage`, `sendMultipartMessage`,`smsto:`. Therefore one of the key places to begin analysis, is to find the API calls that are required for the behavior you’re interested in, and then search for them in your application. You can then begin your reversing around those API calls.
3. **App Entry Points** In many cases, you’re only interested in code that can be executed, not dead code, in the application. Therefore, starting at an application entry point (detailed in [this section](https://www.ragingrock.com/AndroidAppRE/app_fundamentals.html#application-entry-points)) is a good choice if you’re not sure where else to start.
4. **Decryption Methods** Java largely relies on strings to do many of its operations. For example, to send intents or call methods through reflection. If your application has no human readable strings, then it likely means its obfuscated or encrypted. A good starting point is to find if either “jumbled” strings or binary arrays are all passed to the same methods. If they are, those methods are likely the deobfuscation or decryption methods.

---

---

---

## 🧠 Spaced Repetition (Anki Flashcards)

What is the primary technical concept or objective of 'Getting Started with Reversing Android Apps'?  
It represents the configuration settings, command operations, and structural properties defined under 'Getting Started with Reversing Android Apps' in this documentation.  
<!--ID: 8710853969-->

---
What key operational aspect does the section 'Starting Points for RE' cover in relation to 'Getting Started with Reversing Android Apps'?  
It specifies the exact workflow, settings, commands, or principles required to implement or evaluate 'Starting Points for RE'.  
<!--ID: 4572080210-->

---
What security monitoring focus should be applied to events related to 'Getting Started with Reversing Android Apps'?  
System log aggregation, auditing access controls on relevant assets, and checking process telemetry for anomalies.  
<!--ID: 8605539236-->

