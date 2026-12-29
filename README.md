<p align="center">
  <img src="./arcade/ayan.png" width="100%" alt="Ayan · @kardoonIN · A pixel-art evening in Lucknow">
</p>

<p align="center">
  <a href="#about-me">About Me</a>　 ✦　 <a href="#night-shift">Play</a>　 ✦　 <a href="#featured-projects">Projects</a>　 ✦　 <a href="#tech-stack">Tech Stack</a>
</p>

## About Me

Hi, I’m **Ayan**. I build browser apps and Python tools. My favourite bugs are the ones that look like success. A test suite can still show 200 passes after a test goes missing.

I’m also building **[Student Connect](https://github.com/kardoonIN/student-connect)**, a campus app for club auditions, event passes and the occasional double-booked hall.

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

## Featured Projects

[![Mission 01 · PrivacyBlur](./arcade/privacy.svg)](https://kardoonin.github.io/PrivacyBlur/)

**Redact a screenshot in your browser.** Try the sample boarding pass, review the suggested masks and cover anything the scanner missed.

[▶ Open PrivacyBlur](https://kardoonin.github.io/PrivacyBlur/)　·　[Source code](https://github.com/kardoonIN/PrivacyBlur)

<details>
<summary><strong>Preview the boarding pass editor</strong></summary>

![PrivacyBlur editing a fictional boarding pass](./arcade/boarding.png)

**Try it**　Hold to reveal the original, then release to check the redacted preview before exporting a flattened PNG.

</details>

[![Mission 02 · pytest-discovery-lab](./arcade/pytest.svg)](https://kardoonin.github.io/pytest-discovery-lab/)

**Find a missing test even when the total stays the same.** Compare two sets of pytest IDs in the browser or run the Python tool in CI.

[▶ Compare tests](https://kardoonin.github.io/pytest-discovery-lab/)　·　[Source code](https://github.com/kardoonIN/pytest-discovery-lab)　·　[Report a case](https://github.com/kardoonIN/pytest-discovery-lab/issues/new/choose)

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

**Explore campus life in one place.** Find a club, sign up for auditions or join an event. This early version uses a fictional college.

[▶ Explore Student Connect](https://github.com/kardoonIN/student-connect)　·　[View full screenshot](https://github.com/kardoonIN/student-connect/blob/main/docs/clubs.webp)

<details>
<summary><strong>Preview the club directory</strong></summary>

![Student Connect club directory with sample clubs](./arcade/clubs.webp)

</details>

## Tech Stack

**Languages & markup**

![Python](./arcade/tech/0.svg) ![TypeScript](./arcade/tech/1.svg) ![JavaScript](./arcade/tech/2.svg) ![HTML](./arcade/tech/3.svg) ![CSS](./arcade/tech/4.svg)

**Frontend**

![React](./arcade/tech/5.svg) ![Next.js](./arcade/tech/6.svg) ![Tailwind](./arcade/tech/7.svg)

**Testing & version control**

![pytest](./arcade/tech/8.svg) ![Vitest](./arcade/tech/9.svg) ![Git](./arcade/tech/10.svg) ![GitHub](./arcade/tech/11.svg)

---

<p align="center"><a href="#about-me">↑ Back to top</a>　 ✦　 <a href="https://github.com/kardoonIN?tab=repositories">All repositories →</a></p>
