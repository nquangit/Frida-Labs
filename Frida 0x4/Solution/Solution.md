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
- Ability to understand Java code.
- Capability to write small JavaScript snippets.
- Familiarity with adb.
- Rooted device.

## Challenge 0x4

Let's take a look at our challenge apk.

![](images/1.png)

Pretty much nothing. Let's see the decompilation.

![](images/2.png)

There's nothing in the `MainActivity`. Let's inspect the class `Check`.

![](images/3.png)

We can see a method named `get_flag`; it's a basic XOR function that decodes the text `I]FKNtW@]JKPFA\\[NALJr` using the key `15`. While we could easily solve it, as mentioned before, our goal is to get better with Frida. As we can see, this method is not called anywhere. Also, at the start of the function, it checks if `a` is equal to `1337`. To get the flag, we can call this method and pass the value `1337` as the argument using Frida. We have done this in the previous post but it had a static method.

## Calling the get_flag()

Let's see how to call the `get_flag` method. As we know, this is not a static method, so first, we need to create an instance of the  class. Using that instance, we can then call the method. Below is the  corresponding Java code:

```java
Check ch = new Check();
String flag = ch.get_flag(1337);
```

The function will return a string, so we  should store that in a variable.

Let's see how to do this in frida.

```javascript
Java.perform(function() {

  var <class_reference> = Java.use("<package_name>.<class>");
  var <class_instance> = <class_reference>.$new(); // Class Object
  <class_instance>.<method>(); // Calling the method

})
```

In Frida, to create an instance of a Java class, you can use the `$new()` method. This is a Frida-specific method allows you to instantiate objects of a particular class.

This is the template. Let's start writing the real script.

- Package name : `com.ad2001.frida0x4`
- Class name : `Check`
- Function name : `get_flag`

```javascript

Java.perform(function() {

  var check = Java.use("com.ad2001.frida0x4.Check");

})
```

Let's create this instance using `$new()` method.

```javascript
Java.perform(function() {

  var check = Java.use("com.ad2001.frida0x4.Check");
  var check_obj = check.$new(); // Class Object

})
```

Now we can easily call the `get_flag` method.

```javascript
Java.perform(function() {

  var check = Java.use("com.ad2001.frida0x4.Check");
  var check_obj = check.$new(); // Class Object
  var res = check_obj.get_flag(1337); // Calling the method
  console.log("FLAG " + res);

})
```

Let's start frida and test this.

```text
frida -U -f com.ad2001.frida0x4
```

![](images/4.png)

Yeyy.. We got the flag.

---

## 🧠 Spaced Repetition (Anki Flashcards)

What is the main objective or operational focus of 'Solution' in Red Team operations?  
It focuses on understanding, executing, and testing techniques associated with 'Solution' to identify security gaps and simulate adversary behavior.  
<!--ID: SolutionCoreObjective-->

---
How does Frida facilitate dynamic analysis in the context of 'Solution'?  
Frida injects a JavaScript engine into the target process, enabling runtime hooks on APIs, functions, and system calls.  
<!--ID: SolutionFridaDynamic-->

---
What is a standard security best practice when deploying payloads or scripts associated with 'Solution'?  
Ensuring all execution channels are secured, obfuscating payload signatures to bypass static AV filters, and monitoring runtime behavior for anomalies.  
<!--ID: SolutionSecurityBestPractice-->

