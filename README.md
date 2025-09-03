# Jokes Project 😂

A simple Node.js & Express application that fetches random jokes from [JokeAPI](https://v2.jokeapi.dev/) and displays them on a webpage using EJS templates.

---

## 📌 Features
- Fetches a random joke from JokeAPI
- Displays a user’s name (customizable)
- Shows both single and two-part jokes
- Button to reload the page and get a new joke
- Styled with CSS (from the `public` folder)

---

## 🛠️ Built With
- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [Axios](https://axios-http.com/)
- [EJS](https://ejs.co/)

---

## 📂 Project Structure

5.7 jokesProject/
│
├── index.js # Main server file
├── package.json # Project metadata & dependencies
├── package-lock.json
├── .gitignore # Files ignored by Git
├── README.md # Project documentation
│
├── public/ # Static files (CSS, images, etc.)
│ └── main.css
│
└── views/ # EJS templates
└── index.ejs

yaml
Copy code

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/5.7-jokesProject.git
2. Navigate into the project folder
bash
Copy code
cd "5.7 jokesProject"
3. Install dependencies
npm install
4. Start the server
nodemon index.js

5. Open in browser
Go to:
http://localhost:3000
💡 Usage
When you open the page, a random joke will appear.

Click the "Get Another Joke" button to fetch a new one.

🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

📄 License
This project is licensed under the MIT License.