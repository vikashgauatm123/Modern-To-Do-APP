# 📝 To-Do List App

A simple and beautiful to-do list application built with vanilla HTML, CSS, and JavaScript. Keep track of your daily tasks with an intuitive interface.

![To-Do App](https://img.shields.io/badge/version-1.0.0-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

- ➕ **Add Tasks** - Quickly add new tasks to your list
- ✅ **Mark Complete** - Check off tasks as you complete them
- 🗑️ **Delete Tasks** - Remove tasks you no longer need
- 🔍 **Filter Tasks** - View all, active, or completed tasks
- 📱 **Responsive Design** - Works perfectly on desktop and mobile
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations

## 🚀 Getting Started

### Prerequisites

All you need is a web browser! No installations or dependencies required.

### Installation

1. **Download the files**
   - Create a new folder for your project
   - Download or copy these three files:
     - `index.html`
     - `style.css`
     - `script.js`

2. **Place all files in the same folder**
   ```
   my-todo-app/
   ├── index.html
   ├── style.css
   └── script.js
   ```

3. **Open in browser**
   - Double-click `index.html`
   - Or right-click and select "Open with" your preferred browser

## 📖 How to Use

1. **Add a Task**
   - Type your task in the input field
   - Click the "Add" button or press Enter

2. **Complete a Task**
   - Click the checkbox next to a task to mark it as complete
   - Completed tasks will have a strikethrough style

3. **Delete a Task**
   - Click the "Delete" button on any task to remove it

4. **Filter Tasks**
   - Click "All" to see all tasks
   - Click "Active" to see only incomplete tasks
   - Click "Completed" to see only finished tasks

## 🛠️ Technologies Used

- **HTML5** - Structure and content
- **CSS3** - Styling and animations
- **JavaScript (ES6)** - Functionality and interactivity

## 📂 File Structure

```
├── index.html      # Main HTML structure
├── style.css       # All styling and design
└── script.js       # Application logic and functionality
```

## 🎯 Code Overview

### HTML (`index.html`)
- Container with input section
- Filter buttons (All/Active/Completed)
- Empty list that gets filled dynamically

### CSS (`style.css`)
- Purple gradient background
- Clean white card design
- Responsive layout
- Hover effects and transitions
- Strikethrough for completed tasks

### JavaScript (`script.js`)
- **State Management**: Stores todos array and current filter
- **Add Function**: Creates new task objects
- **Delete Function**: Removes tasks from array
- **Toggle Function**: Marks tasks complete/incomplete
- **Filter Function**: Shows tasks based on selected filter
- **Render Function**: Updates the DOM with current tasks

## 🔧 Customization

### Change Colors
Edit the gradient in `style.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Modify Button Colors
Change the primary color in `style.css`:
```css
#addBtn {
    background: #667eea; /* Change this color */
}
```

## 🌟 Future Enhancements

Possible features to add:
- Local storage to save tasks between sessions
- Edit existing tasks
- Due dates and priorities
- Categories/tags for tasks
- Search functionality
- Dark mode toggle

## 📝 Learning Points

This project teaches:
- DOM manipulation
- Event handling
- Array methods (filter, find, forEach)
- Creating and managing state
- Dynamic HTML generation
- CSS flexbox and transitions

## 👤 Author

Created as a learning project for building web applications with vanilla JavaScript.

## 📄 License

This project is free to use for learning and personal projects.

## 🤝 Contributing

Feel free to fork this project and add your own features! Some ideas:
- Add local storage
- Implement drag-and-drop reordering
- Add task categories
- Create a dark mode theme

---

