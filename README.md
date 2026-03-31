# 💸 Expense Tracker

A clean and intuitive **Expense Tracker** web application built with **React** that helps you manage your daily finances, track spending habits, and stay on top of your budget.

---

## 🚀 Live Demo

>https://durgeshexpensetrackerapp.netlify.app/
---

## ✨ Features

- ➕ Add income and expense transactions
- 🗑️ Delete transactions
- 📊 Real-time balance, income & expense summary
- 🗂️ Categorize transactions (Food, Travel, Bills, etc.)
- 💾 Persistent data using LocalStorage
- 📱 Fully responsive UI

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| React.js | Frontend UI |
| React Hooks (`useState`, `useEffect`) | State Management |
| CSS / Tailwind (update as needed) | Styling |
| LocalStorage | Data Persistence |

---

## 📁 Project Structure

```
expense-tracker/
├── public/
│   └── index.html
├── src/
|   ├──assests
|   |   ├── images.jpeg
│   ├── components/
│   │   ├── AddTransaction.jsx
│   │   ├── Balance.jsx
│   │   ├── Header.jsx
│   │   ├── IncomeExpenses.jsx
│   │   └── Transaction.jsx
│   │   └── TransactionList.jsx
│   ├── context/
│   │   └── AppReducer.jsx
│   │   └── GlobalState.jsx
│   ├── App.jsx
│   └── index.css
│   └── main.jsx
├── .gitignore
├── package.json
└── README.md
```

> Note: Update the structure above to match your actual project layout.

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v14 or above)
- npm or yarn

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/expense-tracker.git
```

2. **Navigate to the project directory**

```bash
cd expense-tracker
```

3. **Install dependencies**

```bash
npm install
```

4. **Start the development server**

```bash
npm start
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🏗️ Build for Production

```bash
npm run build
```
