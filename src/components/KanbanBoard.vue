<template>
  <div class="kanban-board">
    <div class="kanban-header">
      <h1>项目看板</h1>
      <button class="add-column-btn" @click="addColumn">
        <span class="icon">+</span> 添加列
      </button>
    </div>

    <div class="kanban-columns">
      <div
        v-for="column in columns"
        :key="column.id"
        class="kanban-column"
        @dragover.prevent
        @drop="handleDrop($event, column.id)"
      >
        <div class="column-header">
          <h3>{{ column.title }}</h3>
          <span class="task-count">{{ column.tasks.length }}</span>
          <button class="delete-column-btn" @click="deleteColumn(column.id)">×</button>
        </div>

        <div class="tasks-container">
          <div
            v-for="task in column.tasks"
            :key="task.id"
            class="task-card"
            :class="`priority-${task.priority}`"
            draggable="true"
            @dragstart="handleDragStart($event, task, column.id)"
          >
            <div class="task-header">
              <span class="task-title">{{ task.title }}</span>
              <button class="delete-task-btn" @click="deleteTask(column.id, task.id)">×</button>
            </div>
            <p class="task-description">{{ task.description }}</p>
            <div class="task-meta">
              <span class="task-tag" v-for="tag in task.tags" :key="tag">{{ tag }}</span>
            </div>
            <div class="task-footer">
              <div class="task-assignee">
                <div class="avatar">{{ task.assignee.charAt(0) }}</div>
                <span>{{ task.assignee }}</span>
              </div>
              <span class="task-due" :class="{ overdue: isOverdue(task.dueDate) }">
                {{ formatDate(task.dueDate) }}
              </span>
            </div>
          </div>
        </div>

        <button class="add-task-btn" @click="addTask(column.id)">
          <span class="icon">+</span> 添加任务
        </button>
      </div>
    </div>

    <!-- 添加任务弹窗 -->
    <div v-if="showTaskModal" class="modal-overlay" @click.self="closeTaskModal">
      <div class="modal">
        <h2>添加新任务</h2>
        <form @submit.prevent="submitTask">
          <div class="form-group">
            <label>任务标题</label>
            <input v-model="newTask.title" type="text" placeholder="输入任务标题" required />
          </div>
          <div class="form-group">
            <label>描述</label>
            <textarea v-model="newTask.description" placeholder="输入任务描述"></textarea>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>优先级</label>
              <select v-model="newTask.priority">
                <option value="low">低</option>
                <option value="medium">中</option>
                <option value="high">高</option>
              </select>
            </div>
            <div class="form-group">
              <label>截止日期</label>
              <input v-model="newTask.dueDate" type="date" />
            </div>
          </div>
          <div class="form-group">
            <label>负责人</label>
            <input v-model="newTask.assignee" type="text" placeholder="输入负责人姓名" />
          </div>
          <div class="form-group">
            <label>标签 (逗号分隔)</label>
            <input v-model="tagsInput" type="text" placeholder="前端, 后端, 设计" />
          </div>
          <div class="modal-actions">
            <button type="button" class="btn-secondary" @click="closeTaskModal">取消</button>
            <button type="submit" class="btn-primary">创建任务</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

// 类型定义
interface Task {
  id: string
  title: string
  description: string
  priority: 'low' | 'medium' | 'high'
  dueDate: string
  assignee: string
  tags: string[]
}

interface Column {
  id: string
  title: string
  tasks: Task[]
}

// 状态
const columns = reactive<Column[]>([
  {
    id: 'todo',
    title: '待办',
    tasks: [
      {
        id: '1',
        title: '设计登录页面',
        description: '完成用户登录页面的 UI 设计',
        priority: 'high',
        dueDate: '2024-01-15',
        assignee: '张三',
        tags: ['设计', 'UI']
      },
      {
        id: '2',
        title: '编写 API 文档',
        description: '完成 RESTful API 接口文档',
        priority: 'medium',
        dueDate: '2024-01-20',
        assignee: '李四',
        tags: ['后端', '文档']
      }
    ]
  },
  {
    id: 'in-progress',
    title: '进行中',
    tasks: [
      {
        id: '3',
        title: '开发用户模块',
        description: '实现用户注册、登录、权限管理功能',
        priority: 'high',
        dueDate: '2024-01-18',
        assignee: '王五',
        tags: ['前端', '后端']
      }
    ]
  },
  {
    id: 'done',
    title: '已完成',
    tasks: [
      {
        id: '4',
        title: '项目初始化',
        description: '完成项目架构搭建和基础配置',
        priority: 'low',
        dueDate: '2024-01-10',
        assignee: '张三',
        tags: ['配置']
      }
    ]
  }
])

const showTaskModal = ref(false)
const currentColumnId = ref('')
const tagsInput = ref('')

const newTask = reactive<Omit<Task, 'id' | 'tags'> & { tags: string[] }>({
  title: '',
  description: '',
  priority: 'medium',
  dueDate: '',
  assignee: '',
  tags: []
})

// 拖拽状态
const draggedTask = ref<Task | null>(null)
const draggedFromColumn = ref<string>('')

// 方法
const generateId = () => Math.random().toString(36).substr(2, 9)

const addColumn = () => {
  const title = prompt('请输入列名称：')
  if (title) {
    columns.push({
      id: generateId(),
      title,
      tasks: []
    })
  }
}

const deleteColumn = (columnId: string) => {
  if (confirm('确定要删除这一列吗？')) {
    const index = columns.findIndex(col => col.id === columnId)
    if (index > -1) {
      columns.splice(index, 1)
    }
  }
}

const addTask = (columnId: string) => {
  currentColumnId.value = columnId
  showTaskModal.value = true
}

const closeTaskModal = () => {
  showTaskModal.value = false
  resetTaskForm()
}

const resetTaskForm = () => {
  newTask.title = ''
  newTask.description = ''
  newTask.priority = 'medium'
  newTask.dueDate = ''
  newTask.assignee = ''
  newTask.tags = []
  tagsInput.value = ''
}

const submitTask = () => {
  const column = columns.find(col => col.id === currentColumnId.value)
  if (column) {
    column.tasks.push({
      id: generateId(),
      title: newTask.title,
      description: newTask.description,
      priority: newTask.priority,
      dueDate: newTask.dueDate,
      assignee: newTask.assignee || '未分配',
      tags: tagsInput.value.split(',').map(tag => tag.trim()).filter(Boolean)
    })
  }
  closeTaskModal()
}

const deleteTask = (columnId: string, taskId: string) => {
  const column = columns.find(col => col.id === columnId)
  if (column) {
    const index = column.tasks.findIndex(task => task.id === taskId)
    if (index > -1) {
      column.tasks.splice(index, 1)
    }
  }
}

// 拖拽方法
const handleDragStart = (event: DragEvent, task: Task, columnId: string) => {
  draggedTask.value = task
  draggedFromColumn.value = columnId
  if (event.dataTransfer) {
    event.dataTransfer.effectAllowed = 'move'
  }
}

const handleDrop = (event: DragEvent, targetColumnId: string) => {
  if (!draggedTask.value) return

  // 从原列移除
  const fromColumn = columns.find(col => col.id === draggedFromColumn.value)
  if (fromColumn) {
    const index = fromColumn.tasks.findIndex(task => task.id === draggedTask.value!.id)
    if (index > -1) {
      fromColumn.tasks.splice(index, 1)
    }
  }

  // 添加到目标列
  const toColumn = columns.find(col => col.id === targetColumnId)
  if (toColumn) {
    toColumn.tasks.push(draggedTask.value)
  }

  draggedTask.value = null
  draggedFromColumn.value = ''
}

// 工具方法
const formatDate = (date: string) => {
  if (!date) return ''
  const d = new Date(date)
  return `${d.getMonth() + 1}/${d.getDate()}`
}

const isOverdue = (date: string) => {
  if (!date) return false
  return new Date(date) < new Date()
}
</script>

<style scoped>
.kanban-board {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.kanban-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  padding: 0 10px;
}

.kanban-header h1 {
  color: white;
  font-size: 28px;
  font-weight: 600;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.add-column-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s ease;
}

.add-column-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.kanban-columns {
  display: flex;
  gap: 20px;
  overflow-x: auto;
  padding-bottom: 20px;
}

.kanban-column {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 12px;
  min-width: 320px;
  max-width: 320px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
}

.column-header {
  display: flex;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #eee;
}

.column-header h3 {
  flex: 1;
  margin: 0;
  font-size: 16px;
  color: #333;
}

.task-count {
  background: #e0e0e0;
  color: #666;
  padding: 2px 10px;
  border-radius: 12px;
  font-size: 12px;
  margin-right: 10px;
}

.delete-column-btn {
  background: none;
  border: none;
  color: #999;
  font-size: 20px;
  cursor: pointer;
  padding: 0 5px;
}

.delete-column-btn:hover {
  color: #e74c3c;
}

.tasks-container {
  flex: 1;
  padding: 12px;
  overflow-y: auto;
  max-height: calc(100vh - 280px);
}

.task-card {
  background: white;
  border-radius: 8px;
  padding: 14px;
  margin-bottom: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  cursor: grab;
  transition: all 0.2s ease;
  border-left: 4px solid transparent;
}

.task-card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  transform: translateY(-2px);
}

.task-card.priority-high {
  border-left-color: #e74c3c;
}

.task-card.priority-medium {
  border-left-color: #f39c12;
}

.task-card.priority-low {
  border-left-color: #27ae60;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 8px;
}

.task-title {
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

.delete-task-btn {
  background: none;
  border: none;
  color: #ccc;
  font-size: 16px;
  cursor: pointer;
  padding: 0;
  line-height: 1;
}

.delete-task-btn:hover {
  color: #e74c3c;
}

.task-description {
  color: #666;
  font-size: 12px;
  margin: 0 0 10px;
  line-height: 1.5;
}

.task-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 12px;
}

.task-tag {
  background: #e8f4fd;
  color: #3498db;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 11px;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 10px;
  border-top: 1px solid #f0f0f0;
}

.task-assignee {
  display: flex;
  align-items: center;
  gap: 6px;
}

.avatar {
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 11px;
  font-weight: 600;
}

.task-assignee span {
  font-size: 12px;
  color: #666;
}

.task-due {
  font-size: 11px;
  color: #999;
}

.task-due.overdue {
  color: #e74c3c;
  font-weight: 600;
}

.add-task-btn {
  margin: 12px;
  padding: 12px;
  background: #f8f9fa;
  border: 2px dashed #ddd;
  border-radius: 8px;
  color: #888;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s ease;
}

.add-task-btn:hover {
  background: #e9ecef;
  border-color: #aaa;
  color: #555;
}

/* Modal 样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: white;
  border-radius: 16px;
  padding: 30px;
  width: 100%;
  max-width: 480px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.modal h2 {
  margin: 0 0 24px;
  color: #333;
  font-size: 20px;
}

.form-group {
  margin-bottom: 18px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  color: #555;
  font-size: 13px;
  font-weight: 500;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  transition: border-color 0.2s;
  box-sizing: border-box;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: #667eea;
}

.form-group textarea {
  min-height: 80px;
  resize: vertical;
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .form-group {
  flex: 1;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

.btn-primary,
.btn-secondary {
  padding: 10px 24px;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border: none;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  background: #f0f0f0;
  color: #666;
  border: none;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

/* 滚动条样式 */
.tasks-container::-webkit-scrollbar {
  width: 6px;
}

.tasks-container::-webkit-scrollbar-track {
  background: transparent;
}

.tasks-container::-webkit-scrollbar-thumb {
  background: #ddd;
  border-radius: 3px;
}

.tasks-container::-webkit-scrollbar-thumb:hover {
  background: #ccc;
}
</style>
