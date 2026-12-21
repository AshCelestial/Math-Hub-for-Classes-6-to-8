# Math Hub for Classes 6 to 8

Lemma is a maths learning website for Classes 6, 7, and 8. It brings together interactive maths tools, clear step-by-step explanations, class-level practice quizzes, and a chatbot to help students understand and practise key topics.

## What is included

- Tools for factors and multiples, fractions and percentages, algebra, geometry, data handling, and powers and roots.
- Learn guides with methods and worked examples.
- Multiple-choice practice quizzes organised by topic and class level.
- A maths chatbot for calculations, explanations, and help with practice questions.

## Download and run on Windows

1. Download `Math-Hub.zip` to your computer. If you are downloading from GitHub, open the repository, click **Code**, then choose **Download ZIP**.
2. Open File Explorer and go to the folder where the ZIP was downloaded, usually **Downloads**.
3. Right-click `Math-Hub.zip` and choose **Extract All…**.
4. Choose where to extract the files, then click **Extract**. Do not try to run the website from inside the ZIP preview.
5. Open the extracted folder. If it contains another folder named `App`, open that too. Find the folder that contains `server.js`, `index.html`, and `web.start_localhost.bat`.
6. Install **Node.js 22 or newer** if it is not already installed. Get it from [nodejs.org](https://nodejs.org/), run the installer, and keep the standard options selected.
7. Double-click `web.start_localhost.bat`. A server window should open and the website should launch in your browser.
8. If the browser does not open automatically, go to <http://127.0.0.1:3000>.

Keep the server window open while using Lemma. Close that window when you are finished. Do not open `index.html` directly: the account and saved-chat features need the local server. The server uses Node’s built-in SQLite support, so you do not need to install extra packages.

### If it does not start

- Make sure you extracted the ZIP and are double-clicking the batch file from the extracted folder.
- Check that Node.js is installed, then close and reopen the batch file.
- If the address does not load, check that the server window is still open and read any error shown there.

## Accounts and chat sessions

Sign-up and login are handled by the local server. Passwords are stored as salted scrypt hashes, and login sessions use HTTP-only cookies. The maths chatbot is available only after login. Each account can keep multiple saved chat sessions in SQLite. The database stays on this computer; this setup is for local use and is not a publicly hosted account service.

The database is created in the project folder when the server starts for the first time. It contains local account and chat data. Do not include `lemma.sqlite` in a public ZIP or upload it to a public repository.
