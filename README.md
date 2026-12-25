# SEPRO Learning Tracks

A training portal prototype. Learners read a chapter, follow a walkthrough, pass a quiz, then take a final test and claim a certificate.

**This is a demo. All course content, accounts and certificates in it are samples.** It is not an official Sarawak Energy service.

## Features

- **Learning track:** seven chapters, each with reading, a walkthrough and a quiz, opened in order.
- **Final test:** timed, with a limited number of attempts and a score by chapter.
- **Certificate:** a sample certificate with a number that can be checked on the Verify page.
- **Reference:** Key Terms, a Know Bank and an FAQ.
- **Admin area:** manage learners, chapters, quizzes, the certificate and settings.

## Try it

1. Choose **Guest Login** to see the portal as a learner. Open the track, read Chapter 1 and take its quiz.
2. Sign out, then choose **Admin Login**. Every chapter is unlocked, and **Admin** opens the management area.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## How it works

The app is one self-contained HTML file with React, fonts and icons embedded. It has no backend: accounts and progress are kept in each visitor's own browser, so visitors do not see each other's changes. The sign-in is for demonstration only, so do not enter a real password.
