# Redux Toolkit Todo App

A modern, responsive todo application built with React and Redux Toolkit, featuring a clean dark theme UI with Tailwind CSS.

## 🚀 Features

- ✅ Add new todos with a clean, intuitive interface
- 🗑️ Delete todos with a single click
- 🎨 Modern dark theme UI with Tailwind CSS
- ⚡ Fast and responsive design
- 🔄 State management with Redux Toolkit
- 📱 Mobile-friendly interface

## 🛠️ Tech Stack

- **Frontend**: React 19.1.0
- **State Management**: Redux Toolkit 2.8.2
- **Styling**: Tailwind CSS 4.1.8
- **Build Tool**: Vite 6.3.5
- **Development**: ESLint for code quality

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/reduxtoolkit-todo.git
   cd reduxtoolkit-todo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to see the application

## 🏗️ Project Structure

```
src/
├── App/
│   └── store.js          # Redux store configuration
├── components/
│   ├── AddTodo.jsx       # Add todo form component
│   └── Todos.jsx         # Todo list display component
├── features/
│   └── todoSlice.js      # Redux slice for todo state
├── App.jsx               # Main application component
└── main.jsx              # Application entry point
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🎯 Usage

1. **Adding Todos**: Type your todo in the input field and click "Add Todo" or press Enter
2. **Deleting Todos**: Click the red delete button (trash icon) next to any todo item
3. **Real-time Updates**: All changes are reflected immediately in the UI

## 🏛️ Redux Architecture

The application uses Redux Toolkit for efficient state management:

- **Store**: Configured using `configureStore` for optimal performance
- **Slice**: `todoSlice` manages the todo state with `addTodo` and `removeTodo` actions
- **Components**: Connected using `useSelector` and `useDispatch` hooks

### State Shape
```javascript
{
  todos: [
    {
      id: "unique-id",
      text: "Todo item text"
    }
  ]
}
```

## 🎨 Styling

The application features a modern dark theme built with Tailwind CSS:
- Dark gray/zinc background colors
- Indigo accent colors for primary actions
- Red accent for delete actions
- Responsive design with proper spacing and hover effects

## 🚧 Future Enhancements

- [ ] Edit existing todos
- [ ] Mark todos as complete/incomplete
- [ ] Filter todos (All, Active, Completed)
- [ ] Persist todos in localStorage
- [ ] Due dates and priorities
- [ ] Search functionality

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with [React](https://reactjs.org/)
- State management powered by [Redux Toolkit](https://redux-toolkit.js.org/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Bundled with [Vite](https://vitejs.dev/)

---

**Happy Coding!** 🎉
