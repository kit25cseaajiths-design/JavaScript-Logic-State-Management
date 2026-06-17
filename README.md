<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>To-Do List</title>
  <style>
    body { font-family: Arial, sans-serif; background:#0D1B2A; color:#F0EDE8; }
    .todo-app { max-width: 400px; margin: 50px auto; }
    ul { list-style: none; padding: 0; }
    li { display: flex; justify-content: space-between; padding: 6px; border-bottom: 1px solid #333; }
    li.completed span { text-decoration: line-through; color: #888; }
    button { margin-left: 5px; }
    .filters button.active { color: #00C9A7; font-weight: bold; }
  </style>
</head>
<body>
  <div class="todo-app">
    <h2>To-Do List</h2>
    <input id="new-task" placeholder="Add a task..." />
    <button id="add-btn">Add</button>
    <ul id="task-list"></ul>
    <div class="filters">
      <button data-filter="all" class="active">All</button>
      <button data-filter="active">Active</button>
      <button data-filter="completed">Completed</button>
    </div>
  </div>

  <script>
    const taskInput = document.getElementById('new-task');
    const addBtn = document.getElementById('add-btn');
    const taskList = document.getElementById('task-list');
    const filterBtns = document.querySelectorAll('.filters button');

    let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
    let currentFilter = 'all';

    function saveTasks() {
      localStorage.setItem('tasks', JSON.stringify(tasks));
    }

    function renderTasks() {
      taskList.innerHTML = '';
      tasks
        .filter(task => {
          if (currentFilter === 'active') return !task.completed;
          if (currentFilter === 'completed') return task.completed;
          return true;
        })
        .forEach((task, index) => {
          const li = document.createElement('li');
          li.className = task.completed ? 'completed' : '';
          li.innerHTML = `
            <span>${task.text}</span>
            <div>
              <button onclick="toggleTask(${index})">✔</button>
              <button onclick="editTask(${index})">✎</button>
              <button onclick="deleteTask(${index})">🗑</button>
            </div>
          `;
          taskList.appendChild(li);
        });
    }

    function addTask() {
      const text = taskInput.value.trim();
      if (!text) return;
      tasks.push({ text, completed: false });
      taskInput.value = '';
      saveTasks();
      renderTasks();
    }

    function toggleTask(index) {
      tasks[index].completed = !tasks[index].completed;
      saveTasks();
      renderTasks();
    }

    function editTask(index) {
      const newText = prompt('Edit task:', tasks[index].text);
      if (newText !== null) {
        tasks[index].text = newText.trim();
        saveTasks();
        renderTasks();
      }
    }

    function deleteTask(index) {
      tasks.splice(index, 1);
      saveTasks();
      renderTasks();
    }

    addBtn.addEventListener('click', addTask);
    taskInput.addEventListener('keypress', e => {
      if (e.key === 'Enter') addTask();
    });

    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        filterBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentFilter = btn.dataset.filter;
        renderTasks();
      });
    });

    renderTasks();
  </script>
</body>
</html>
