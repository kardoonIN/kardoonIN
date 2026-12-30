<a id="top"></a>
<img src="./arcade/ayan.webp" width="100%" alt="Ayan · @kardoonIN · Lucknow at dusk">

<p align="center"><a href="#featured-projects">Projects</a> · <a href="#tech-stack">Tech Stack</a> · <a href="#night-shift">Play</a> · <a href="#about-me">About</a></p>

**Hi, I’m Ayan.** I build privacy tools, Python testing utilities and web apps for campus life.

## Featured Projects

[![Mission 01 · PrivacyBlur](./arcade/privacy.svg)](https://kardoonin.github.io/PrivacyBlur/)

**[PrivacyBlur](https://github.com/kardoonIN/PrivacyBlur)** helps you cover QR codes, names and private details before sharing a screenshot.

[▶ Try the editor](https://kardoonin.github.io/PrivacyBlur/)

<details>
<summary><strong>Preview the boarding pass editor</strong></summary>

![PrivacyBlur editing a fictional boarding pass](./arcade/boarding.png)

In the editor, hold the reveal button to check the original. Review the masks before exporting a flattened PNG.

</details>

[![Mission 02 · pytest-discovery-lab](./arcade/pytest.svg)](https://kardoonin.github.io/pytest-discovery-lab/)

**[pytest-discovery-lab](https://github.com/kardoonIN/pytest-discovery-lab)** finds tests that disappear from CI even when the total stays the same.

[▶ Compare tests](https://kardoonin.github.io/pytest-discovery-lab/) · [Report a case](https://github.com/kardoonIN/pytest-discovery-lab/issues/new/choose)

<details>
<summary><strong>See what changed in a sample run</strong></summary>

Both runs collected 200 tests. Comparing their IDs reveals the swap.

```diff
- tests/test_auth.py::test_logout
+ tests/test_auth.py::test_reset
```

The tool flags the missing logout test. It also reports a rename as one removal and one addition.

</details>

[![Mission 03 · Student Connect](./arcade/campus.svg)](https://github.com/kardoonIN/student-connect)

**[Student Connect](https://github.com/kardoonIN/student-connect)** brings club auditions, event signups and QR passes together. The prototype uses a fictional college.

[Explore the code](https://github.com/kardoonIN/student-connect) · [Full screenshot](https://github.com/kardoonIN/student-connect/blob/main/docs/clubs.webp)

<details>
<summary><strong>Preview the club directory</strong></summary>

![Student Connect club directory with sample clubs](./arcade/clubs.webp)

</details>

[![Mission 04 · DocRescue](./arcade/rescue.svg)](https://kardoonin.github.io/DocRescue/)

**[DocRescue](https://github.com/kardoonIN/DocRescue)** recovers text from damaged Word, PowerPoint and OpenDocument files in your browser. Try the built-in sample without sharing a document.

[▶ Try the damaged sample](https://kardoonin.github.io/DocRescue/) · [Find an unassigned first issue](https://github.com/kardoonIN/DocRescue/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22%20no%3Aassignee) · [Contributor guide](https://github.com/kardoonIN/DocRescue/blob/main/CONTRIBUTING.md)

## Tech Stack

<img src="./arcade/stack-0.svg" alt="Python, TypeScript, JavaScript"> 
<img src="./arcade/stack-1.svg" alt="HTML, CSS, Tailwind"> 
<img src="./arcade/stack-2.svg" alt="React, Next.js, Vitest"> 
<img src="./arcade/stack-3.svg" alt="pytest, Git, GitHub">

## About Me

My favourite bugs are the ones that look like success. A test suite can still report 200 passes after a test goes missing. That’s why I compare test IDs in **pytest-discovery-lab**.

I also work on **Student Connect**, where I’m interested in the details of running campus events, from spotting room conflicts to checking passes at the door.

<a id="night-shift"></a>

![Night Shift · Find the campus cat](./arcade/night.svg)

<details>
<summary><strong>▶ Start game · Find the campus cat</strong></summary>

The festival is over. The campus cat has curled up in a warm equipment case. Solve three clues to find the case number, one digit at a time.

**01　The pass**　A photo of a backstage pass shows a name, a QR code and a private phone number. You cover the name. How many sensitive items can people still see?

**02　The tests**　Before a software update, the tracker ran tests A, B, C and D. Now it runs D, B, E and A. How many original tests disappeared?

**03　The hall**　The stage crew booked the hall from 6 to 9 pm. The dance club booked it from 5 to 8 pm. For how many hours do their bookings overlap?

**Open a case** in the order you found the digits.

<details>
<summary><strong>Case 202</strong></summary>

Just a coil of cables. The number of tests stayed the same, but compare their letters. Try again.

</details>

<details>
<summary><strong>Case 212</strong></summary>

**★ You found the cat!** Two details are still visible, test C is missing and the bookings overlap from 6 to 8 pm.

The cat is asleep on the sound desk manual. You leave the lid open.

</details>

<details>
<summary><strong>Case 213</strong></summary>

A spare microphone! Both bookings last three hours, but they start an hour apart. Try again.

</details>

</details>

---

<p align="center"><a href="#top">↑ Back to top</a> · <a href="https://github.com/kardoonIN?tab=repositories">All repositories →</a></p>
