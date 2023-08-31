# Software Setup for DAAHS Sports Streaming 🛠️💻

## Introduction

Now that you've got your hardware, it's time to set up the software. This guide walks you through each step to get your computer ready for sports streaming at **Dr. Anne Anderson High School**.

---

## Step-by-Step Guide 📚

### 1. Download Node.js

Start by downloading Node.js, which is necessary for running the server-side scripts. Visit the [official website](https://nodejs.org/en) to download and install it.

### 2. Get the Project Files

Next, you'll need the project files. Download the ZIP file from this [GitHub link](https://github.com/daahsedmonton/DAAHS-Sports-Streaming/archive/refs/heads/main.zip).

### 3. Unpack the ZIP File 📂

Once the ZIP file is downloaded, locate it in your downloads folder and unpack it to access the project files.

### 4. Navigate to the Folder 🗂️

Find the folder containing key files like `public`, `README`, and `server.js`. These are crucial for running the server and displaying the scoreboard.

### 5. Open Terminal 🖥️

Right-click on the folder and select "Open in Terminal". This opens a terminal window that is directly linked to the folder.

### 6. Install Dependencies 📦

The project requires some third-party modules to function correctly. Install them by typing the following command into the terminal and hitting Enter:

```bash
npm i
```

This command runs the npm installer which fetches and installs all the necessary dependencies listed in `package.json`.

### 7. Run the Server 🚀

With the dependencies installed, it's time to start the server. Type the following command into the terminal and hit Enter:

```bash
node server.js
```

This command tells Node.js to execute `server.js`, thereby starting your local server. You should see some output indicating that the server is running.

### 8. Open the Controller and Scoreboard 🎮

Finally, to control and display the scoreboard, open your web browser and navigate to the following URLs:

- [Controller](http://localhost:9999/controller.html)
- [Scoreboard](http://localhost:9999/scoreboard.html)

These pages should load, provided the server is running correctly.

## Let's Start Streaming 🚀

Congratulations, you've successfully set up all the hardware and software needed for sports streaming at Dr. Anne Anderson High School! 🎉

Curious about the next steps? Ready to actually go live and broadcast your first sports event? Let's head over to our next step to learn how to bring it all together and start streaming like a pro! 🎬🌟

---

## Next up 👉 [[Streaming Guide]]