# **What is the Gym Software Project?**

The Gym Software Project is a web-based fitness application developed using the Ionic Framework. It is designed to help users manage and track their fitness journey by providing features such as:

Workout Creation: Users can create and log workouts tailored to their goals.

Daily Check-Ins: Track gym attendance and consistency with daily check-ins.

Personalized Profiles: Users can customize their profile to track progress and set goals.

Motivational Quotes: Display random motivational quotes to inspire users and keep them motivated.

This app serves as an all-in-one platform for managing fitness routines, monitoring progress, and inspiring the user

## User guide

**Navigation**



![](https://i.imgur.com/eTyxa3R.jpg)

use the **side menu** to access: 

Home (Tabs Page)

Workouts

Profile

Check-In

A universal Home button is available in the app header to return to the dashboard anytime.

** Home Page (Tabs Page)**

![](https://i.imgur.com/3yW3doD.jpeg)
Features:
Glass-style welcome card: “Welcome Back, Legend 👋”

A unique motivational quote appears every time you visit

A progress ring to visually display daily achievements

A clear "Start Now" CTA for engagement

 Quotes are fetched from a dynamic JSON file hosted on GitHub.

**Workouts Page**

![](https://i.imgur.com/V47AtEn.jpeg)

What You Can Do:
Click “Load New Routine” to access a JSON database of 800+ exercises

Scroll or search for exercises by keyword

Select multiple exercises to build your workout

Add a title for your routine

Click "Save Routine" to store it for future access

All data is dynamically loaded and managed within the app interface.

**Check-In Page**
![](https://i.imgur.com/RaOq2ET.jpeg)
Log Your Progress:
Answer 3 check-in questions:

"How are you feeling today?"

"Any extra thoughts?"

Automatic date & time capture

Click "Save Check-In" to record your entry

Past check-ins can be viewed under the save check in button

**Profile Page**
![](https://i.imgur.com/Xq5tS0C.jpeg)
Personalize Your Experience:

Real-time username update via two-way data binding

Upload a custom profile picture using the Capacitor Camera Plugin

View past check-in data for tracking habits & moods over time

🧠 Changes reflect immediately, making your profile feel truly yours.

### Getting started for developers

Assuming you have  visual studio  + git + node.js installed

**here are the steps**

1. Install Angular CLI
Before working with Ionic, you need to install Angular CLI globally on your system. In the terminal or command prompt, run the following command:

`npm install -g @angular/cli
`

2. Create a Folder and Navigate to It
Open your Command Prompt (Windows) or Terminal (macOS/Linux), and create a folder where you want to store your project. Use the cd command to navigate to it.

`mkdir my-app
cd my-app`

3. Clone the Repository
Clone your project repository from GitHub (or any other Git repository) using the git clone command. Replace the URL with your project’s URL.

`git clone https://github.com/Roanbradley/Front_End_Web_Development_Project.git
`

4.Navigate to the Project Folder
After cloning the repository, navigate into the newly created project folder.

`cd Front_End_Web_Development_Project
`

5.Install Project Dependencies
Install the dependencies required for the project. This will download the necessary packages listed in the package.json file.

`npm install
`

6.Run the App with ionic serve
Finally, start the local development server to run the Ionic app.

`ionic serve
`






