# Couple Appointment Planner 💌

A simple and stylish web page that allows two people to plan appointments with each other.
The application lets a user select their name, fill out appointment details, and automatically opens their email client with a pre-formatted appointment request.

This project was built using **HTML, CSS, and JavaScript** and focuses on creating a clean UI, responsive design, and simple user interaction.

---

## ✨ Features

* 👤 **Person Selection**

  * Choose who is sending the appointment request.

* 📝 **Appointment Form**

  * Enter appointment title
  * Select date
  * Select time
  * Add additional notes

* 📧 **Automatic Email Generation**

  * Opens the user's email app with:

    * recipient automatically selected
    * subject filled in
    * formatted message with appointment details

* ⚠️ **Form Validation**

  * Prevents sending the email if any fields are empty.

* 🎨 **Stylish UI**

  * 3D styled buttons
  * centered layout
  * custom background pattern
  * modern typography

* 📱 **Mobile Friendly**

  * Responsive layout
  * optimized form spacing
  * inputs scale properly on small screens

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **JavaScript (Vanilla JS)**
* **LocalStorage API**
* **Mailto Email Integration**

---

## 📂 Project Structure

```
project-folder
│
├── index.html        # Person selection page
├── appointment.html  # Appointment form
├── script.js         # Form logic and email handling
├── style.css         # Styling and layout
└── README.md
```

---

## ⚙️ How It Works

1. The user selects their name on the main page.
2. The name is stored in **localStorage**.
3. The user fills in the appointment form.
4. JavaScript:

   * validates the inputs
   * formats the appointment message
   * opens the email client using a `mailto` link.

Example email format:

```
Appointment Details

Name: Wilson
Title: Dinner Date
Date: 2026-03-12
Time: 19:00

Notes:
Let's meet at the restaurant.
```

---

## 🚀 Future Improvements

Possible upgrades for this project:

* Add **calendar integration**
* Store appointments in a **database**
* Add **real-time notifications**
* Convert to a **React or full-stack application**
* Add **animations and UI transitions**

---

## 📸 Preview

You can add screenshots here of:

* Person selection page
* Appointment form
* Mobile layout

---

## 📄 License

This project is open-source and available for learning and personal use.
