
# User Data Fetch App

A simple web app that fetches and displays user data from the [JSONPlaceholder API](https://jsonplaceholder.typicode.com/users).  
Built using **HTML, JavaScript (Fetch API), and Tailwind CSS**.

---

## 🚀 Features
- Fetches user data (name, email, address) from a public API.
- Displays data in responsive, styled cards using Tailwind CSS.
- Handles network/API errors with a visible error message.
- Reload button to re-fetch user data without refreshing the page.
- Responsive grid layout that adapts to screen sizes.

---

## 📂 Project Structure
```

user-data-fetch/
│── index.html   # Main HTML file with Tailwind + JS
│── README.md    # Project documentation

```

---

## ⚡ How It Works
1. On page load, the app sends a `fetch` request to `https://jsonplaceholder.typicode.com/users`.
2. The response is parsed as JSON and displayed in user cards.
3. If there’s a network error (e.g., internet disconnected), an error message appears.
4. The **Reload** button allows users to re-fetch the data.

---

## 🎨 Tech Stack
- **HTML5**
- **JavaScript (Fetch API)**
- **Tailwind CSS** (via CDN)

---

## 🛠️ Usage
1. Clone or download this repository.
2. Open `index.html` in your browser.
3. You’ll see user data displayed in styled cards.
4. Disable your internet to test error handling.
5. Click **Reload Data** to fetch again.

---



## ✅ Example User Card
```

Name: Leanne Graham
Email: [Sincere@april.biz](mailto:Sincere@april.biz)
Address: Kulas Light, Gwenborough

```

---

## 📌 Future Improvements
- Add a loading spinner while fetching.
- Show more user details (company, phone, website).
- Add search/filter functionality for users.


