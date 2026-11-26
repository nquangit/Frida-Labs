---
title: Solution
type: playbook
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
- enterprise
- reversing
- android
last_reviewed: '2026-05-23'
mitre_technique: T1657
---

## Prerequisites

- Basics of Reverse Engineering using jadx.
- Ability to read and understand Java code.
- Capability to write small JavaScript snippets.
- Familiarity with adb.
- Rooted device.

## Challenge 0x2

Let's start with our apk. So let's install the application and take a look.

![](images/1.png)



The application is quite simple,it only consists of a TextView, without any buttons or additional elements. The text displayed in the TextView reads 'HOOK ME!'. Well, that's precisely what we're going to do.

Let's use jadx to reverse engineer the application.

![](images/2.png)



As we can see, it's a very small application. The only thing the application is currently doing is setting up the TextView. It's evident that our flag is within the `get_flag()` method. However, the method is not being called from anywhere. The `get_flag()` method is responsible for decrypting the flag and setting it into the TextView. From our initial observation, it's clear that AES is being used. While there are other methods to easily obtain the flag, that's not the primary goal here. There is also an `if` condition that checks if the argument variable `a` equals `4919`.

So to obtain the flag, we just need to call the `get_flag()` method. We can easily call this method using frida.

Let's start off by finding the package name of our application.

![](images/3.png)

So the package name is `com.ad2001.frida0x2`. We can also find this in jadx.

![](images/4.png)

Let's start writing our frida script.

```javascript

Java.perform(function() {

    var <class_reference> = Java.use("<package_name>.<class>");
    <class_reference>.<static_method>();

})
```

This is the template that we can use to call a static method. We can just use the `<class_reference>.<method>` to invoke the method.

```javascript

Java.perform(function() {

    var a = Java.use("com.ad2001.frida0x2.MainActivity");

})
```

We got the reference to `MainActivity`, now let's call the `get_flag()` method. We also need to pass the argument in this function. To get the flag, we need to satisfy the `if` condition, and for that, we need to pass `4919` as the argument.

```javascript

Java.perform(function() {

    var a = Java.use("com.ad2001.frida0x2.MainActivity");
    a.get_flag(4919);  // method name

})
```

Let's try using this script.

```text
frida -U -f com.ad2001.frida0x2
```

![](images/5.png)

Pressing enter will run the script. Now let's check our device.

![](images/6.png)



BOOM !!  We got our flag. So this is how you can call static methods in frida.

---

---

---

## 🧠 Spaced Repetition (Anki Flashcards)

What is the primary technical concept or objective of 'Solution'?  
It represents the configuration settings, command operations, and structural properties defined under 'Solution' in this documentation.  
<!--ID: 5347084104-->

---
What key operational aspect does the section 'Prerequisites' cover in relation to 'Solution'?  
It specifies the exact workflow, settings, commands, or principles required to implement or evaluate 'Prerequisites'.  
<!--ID: 1381767451-->

---
What technical configurations or details are analyzed under the 'Challenge 0x2' section?  
It provides the detailed syntax, configurations, or audit parameters required to manage or verify 'Challenge 0x2'.  
<!--ID: 2764366338-->

