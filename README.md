# To-Do List Application

A modern, feature-rich to-do list application with local storage functionality. Built with vanilla HTML, CSS, and JavaScript.

## Features

✨ **Core Features:**
- ✅ Add, complete, and delete tasks
- 💾 Local storage persistence (tasks saved between sessions)
- 🔍 Filter tasks (All, Active, Completed)
- 📊 Task statistics (Total, Completed, Remaining)
- 🗑️ Clear all completed tasks at once
- 🎨 Modern, responsive UI with smooth animations
- ⌨️ Enter key support for quick task addition
- 🛡️ XSS protection with HTML escaping

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Siddhartha-shukla-bhardwaj/to-do-list-app.git
cd to-do-list-app
```

2. Open `index.html` in your web browser:
   - Simply double-click the file, or
   - Use a local server (recommended):
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Python 2
     python -m SimpleHTTPServer 8000
     
     # Node.js (with http-server)
     npx http-server
     ```

3. Visit `http://localhost:8000` (or your server's address)

## Usage

### Adding Tasks
1. Type your task in the input field
2. Click "Add Task" or press Enter
3. Task will be saved to local storage automatically

### Managing Tasks
- **Complete Task**: Click the checkbox next to a task
- **Delete Task**: Click the "Delete" button on any task
- **Clear Completed**: Click "Clear Completed" to remove all finished tasks

### Filtering Tasks
- **All**: Show all tasks (default)
- **Active**: Show only incomplete tasks
- **Completed**: Show only completed tasks

### Statistics
The app displays:
- **Total**: Total number of tasks
- **Completed**: Number of finished tasks
- **Remaining**: Number of incomplete tasks

## Technical Details

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with gradients, flexbox, and grid
- **Vanilla JavaScript**: No dependencies required

### Local Storage
- Tasks are automatically saved to browser's local storage
- Data persists across browser sessions
- Storage key: `todos_data`
- Each task contains:
  - `id`: Unique identifier (timestamp)
  - `text`: Task description
  - `completed`: Boolean status
  - `createdAt`: ISO timestamp

### Project Structure
```
to-do-list-app/
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── script.js       # Application logic and local storage
└── README.md       # Documentation
```

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE 11: ⚠️ Partial support (no CSS gradients)

## Features Explained

### Local Storage
The app uses the browser's `localStorage` API to persist tasks:
```javascript
// Save
localStorage.setItem('todos_data', JSON.stringify(todos));

// Load
const todos = JSON.parse(localStorage.getItem('todos_data'));
```

### Class-Based Architecture
The application uses a single `TodoApp` class for organization:
- Centralized state management
- Event listener management
- Rendering and DOM updates
- Storage operations

### Security
- XSS protection: Task text is sanitized using `textContent`
- HTML escaping for user input
- No use of `innerHTML` for user-generated content

## Customization

### Change Storage Key
Edit line in `script.js`:
```javascript
this.storageKey = 'todos_data'; // Change this
```

### Change Color Scheme
Edit CSS variables in `styles.css`:
```css
/* Primary gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Modify Statistics
Update the stats display by editing the stats section in `index.html`.

## Limitations & Future Enhancements

### Current Limitations
- Single browser storage (not synced across devices)
- No task categories or priorities
- No due dates
- No subtasks

### Possible Enhancements
- 🌐 Cloud sync with Firebase
- 🏷️ Categories/Tags support
- ⏰ Due dates and reminders
- 🎨 Theme customization
- 📱 Progressive Web App (PWA)
- 🔐 User authentication
- 📤 Export/Import functionality
- 🌙 Dark mode

## Performance

- **Bundle Size**: < 20KB (combined)
- **Load Time**: < 1 second
- **No External Dependencies**: Zero dependency overhead
- **Optimized Animations**: Using CSS transforms and transitions

## Testing

Manually test these scenarios:
1. Add multiple tasks
2. Refresh the page (tasks should persist)
3. Toggle tasks as complete
4. Filter by status
5. Clear completed tasks
6. Delete individual tasks
7. Test on mobile devices
8. Check localStorage in DevTools

## License

MIT License - Feel free to use and modify!

## Contributing

Contributions are welcome! To contribute:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

If you find any bugs or have suggestions, please create an issue on GitHub.

---

**Happy task tracking!** 🚀