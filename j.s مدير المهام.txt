document.addEventListener('DOMContentLoaded', function() {
    // عناصر DOM
    const addTaskForm = document.getElementById('add-task-form');
    const tasksList = document.getElementById('tasks-list');
    const filterItems = document.querySelectorAll('.filter-item');
    const sortSelect = document.getElementById('sort-tasks');
    
    // متغيرات التطبيق
    let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
    let currentFilter = 'all';
    
    // تهيئة التطبيق
    updateStats();
    renderTasks();
    
    // إضافة مهمة جديدة
    addTaskForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        const title = document.getElementById('task-title').value;
        const description = document.getElementById('task-description').value;
        const category = document.getElementById('task-category').value;
        const priority = document.getElementById('task-priority').value;
        const date = document.getElementById('task-date').value;
        
        const newTask = {
            id: Date.now(),
            title,
            description,
            category,
            priority,
            date,
            completed: false,
            createdAt: new Date().toISOString()
        };
        
        tasks.push(newTask);
        saveTasks();
        renderTasks();
        updateStats();
        
        // إعادة تعيين النموذج
        addTaskForm.reset();
    });
    
    // تصفية المهام
    filterItems.forEach(item => {
        item.addEventListener('click', function() {
            filterItems.forEach(i => i.classList.remove('active'));
            this.classList.add('active');
            currentFilter = this.getAttribute('data-filter');
            renderTasks();
        });
    });
    
    // ترتيب المهام
    sortSelect.addEventListener('change', renderTasks);
    
    // وظائف المساعدة
    function saveTasks() {
        localStorage.setItem('tasks', JSON.stringify(tasks));
    }
    
    function updateStats() {
        document.getElementById('total-tasks').textContent = tasks.length;
        document.getElementById('completed-tasks').textContent = tasks.filter(task => task.completed).length;
        document.getElementById('pending-tasks').textContent = tasks.filter(task => !task.completed).length;
        document.getElementById('high-priority').textContent = tasks.filter(task => task.priority === 'high').length;
    }
    
    function renderTasks() {
        let filteredTasks = tasks;
        
        // تطبيق التصفية
        if (currentFilter !== 'all') {
            filteredTasks = tasks.filter(task => task.category === currentFilter);
        }
        
        // تطبيق الترتيب
        const sortValue = sortSelect.value;
        filteredTasks.sort((a, b) => {
            if (sortValue === 'newest') {
                return new Date(b.createdAt) - new Date(a.createdAt);
            } else if (sortValue === 'oldest') {
                return new Date(a.createdAt) - new Date(b.createdAt);
            } else if (sortValue === 'priority') {
                const priorityOrder = { high: 3, medium: 2, low: 1 };
                return priorityOrder[b.priority] - priorityOrder[a.priority];
            }
            return 0;
        });
        
        // عرض المهام
        if (filteredTasks.length === 0) {
            tasksList.innerHTML = `
                <div class="empty-state">
                    <p>لا توجد مهام ${currentFilter !== 'all' ? 'في هذا التصنيف' : ''}. أضف مهمة جديدة لتبدأ!</p>
                </div>
            `;
            return;
        }
        
        tasksList.innerHTML = '';
        filteredTasks.forEach(task => {
            const taskElement = document.createElement('div');
            taskElement.className = `task-item priority-${task.priority} ${task.completed ? 'completed' : ''}`;
            taskElement.innerHTML = `
                <input type="checkbox" class="task-checkbox" ${task.completed ? 'checked' : ''} data-id="${task.id}">
                <div class="task-content">
                    <div class="task-title">${task.title}</div>
                    ${task.description ? `<div class="task-description">${task.description}</div>` : ''}
                    <div class="task-meta">
                        <span class="task-category">${getCategoryName(task.category)}</span>
                        ${task.date ? `<span class="task-date">📅 ${formatDate(task.date)}</span>` : ''}
                    </div>
                </div>
                <div class="task-actions">
                    <button class="btn btn-sm btn-edit" data-id="${task.id}">تعديل</button>
                    <button class="btn btn-sm btn-delete" data-id="${task.id}">حذف</button>
                </div>
            `;
            tasksList.appendChild(taskElement);
        });
        
        // إضافة معالجي الأحداث للمهام
        document.querySelectorAll('.task-checkbox').forEach(checkbox => {
            checkbox.addEventListener('change', function() {
                const taskId = parseInt(this.getAttribute('data-id'));
                toggleTaskComplete(taskId);
            });
        });
        
        document.querySelectorAll('.btn-delete').forEach(button => {
            button.addEventListener('click', function() {
                const taskId = parseInt(this.getAttribute('data-id'));
                deleteTask(taskId);
            });
        });
        
        document.querySelectorAll('.btn-edit').forEach(button => {
            button.addEventListener('click', function() {
                const taskId = parseInt(this.getAttribute('data-id'));
                editTask(taskId);
            });
        });
    }
    
    function toggleTaskComplete(taskId) {
        tasks = tasks.map(task => {
            if (task.id === taskId) {
                return { ...task, completed: !task.completed };
            }
            return task;
        });
        saveTasks();
        renderTasks();
        updateStats();
    }
    
    function deleteTask(taskId) {
        if (confirm('هل أنت متأكد من أنك تريد حذف هذه المهمة؟')) {
            tasks = tasks.filter(task => task.id !== taskId);
            saveTasks();
            renderTasks();
            updateStats();
        }
    }
    
    function editTask(taskId) {
        // في تطبيق حقيقي، سيتم فتح نموذج تعديل
        alert('ميزة التعديل قيد التطوير. سيتم تنفيذها في النسخة القادمة!');
    }
    
    function getCategoryName(category) {
        const categories = {
            work: 'العمل',
            personal: 'شخصية',
            study: 'الدراسة',
            health: 'الصحة'
        };
        return categories[category] || category;
    }
    
    function formatDate(dateString) {
        const options = { year: 'numeric', month: 'short', day: 'numeric' };
        return new Date(dateString).toLocaleDateString('ar-EG', options);
    }
});