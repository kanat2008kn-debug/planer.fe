<template>
    <h1>{{ title }}</h1>
    <table>
        <tr>
            <td>№</td>
            <td>Дата и время добавления</td>
            <td>Название</td>
            <td>Содержание</td>
            <td>Срок</td>
            <td>Статус исполнения</td>
            <td></td>
        </tr>
        <tr
            v-for="(task, index) in sortedTasks" 
            :key="task.id">
            <td>{{ index + 1 }}</td>
            <td>{{ task.data }}</td>
            <td>{{ task.name }}</td>
            <td>{{ task.content }}</td>
            <td>{{ task.deadlines }}</td>
            <td>
                <select 
                    v-model="task.status"
                    @change="updateStatus(task)"
                >
                <option value="Выполнено">Выполнено</option>
                    <option value="На исполнении">На исполнении</option>
                    <option value="Отменен">Отменен</option>
                </select>
            </td>
            <td>
                <button
                @click="editTask(task)"
                >✏️</button>
                <button 
                @click="deleteTask(task.id)"
                >❌</button>
            </td>
        </tr>
    </table>
    <form>
        <input type="text" placeholder="Название задачи" v-model="name">
        <input type="text" placeholder="Содержание задачи" v-model="content">
        <label>
            Срок выполенения задачи:
            <input type="date" v-model="deadlines">
        </label>
        <button
            @click.prevent="addTaskc"
        >Добавить задачу</button>

            <button
                v-if="editingTask"
                @click.prevent="saveTask"
            >Сохранить изменения</button>
            <button @click.prevent="editingTask = null; name = ''; content = ''; deadlines = '';">Отмена</button>
    </form>
</template>

<script>
    import axios from 'axios';

    export default {
        data() {
            return {
                title: '',
                tasks: [],
                name: '',
                content: '',
                deadlines: '',
                editingTask: null
            }
        },
        computed: {
            sortedTasks() {
                // Сортировка по id
                return [...this.tasks].sort((a, b) => a.id - b.id)
            }
        },
        
        mounted() {
            this.loadTitle()
        },
        methods: {
            async loadTitle () {
                const result = await axios.get('http://planer.be/index.php')
                this.title = result.data.title
                this.tasks = result.data.tasks
            },
            
            async addTaskc() {
                console.log(this.deadlines)   // проверка
                await axios.post('http://planer.be/index.php', {
                    name: this.name,
                    content: this.content,
                    deadlines: this.deadlines
                    // status: 'В процессе'
                })
                this.name = ''
                this.content = ''
                this.deadlines = ''
                this.loadTitle()
            },
            // async updateStatus(task) {
            //     await axios.put('http://planer.be/index.php', {
            //         id: task.id,
            //         status: task.status,
            //         action: 'updateStatus'
            //     })
            // },
            
            
            // Редактирование задачи   
            editTask(task) {
                    this.editingTask = task;
                    this.name = task.name;
                    this.content = task.content;
                    this.deadlines = task.deadlines;
                },
            
             async saveTask() {
                if (this.editingTask) {
                    await axios.put('http://planer.be/index.php', {
                        id: this.editingTask.id,
                        name: this.name,
                        content: this.content,
                        deadlines: this.deadlines,
                        action: 'editTask'
                    });
                    
                    this.cleanForm();
                    this.loadTitle();
                }
            },

            cleanForm() {
                this.name = '';
                this.content = '';
                this.deadlines = '';
                this.editingTask = null;
            },
            
            // Логика для удаления       
            async deleteTask(id) {
                if (confirm('Вы уверены, что хотите удалить эту задачу?')) {
                    await axios.delete('http://planer.be/index.php?id=' + id);
                    this.loadTitle()
                }
            }
        }
    }
</script>

<style scoped>
    h1 {
        font-size: 24px;
        font-weight: 700;
        color: #000000;
    }

    table {
        border-collapse: collapse;
        width: 100%;
        background: rgb(255, 255, 255);
        border-radius: 12px;
        overflow: hidden;
        box-shadow: 0 2px 8px rgba(236, 25, 25, 0.1);
        font-size: 25px;
        color: #000000;
        font-style: italic;
    }

    td, th {
        border: 1px solid #082b71;
        padding: 12px;
        font-size: 18px;
    }
    
    th {
        background: linear-gradient(135deg, #667eea 0%, #7037a9 100%);
        color: white;
        font-weight: 600;
        font-size: 18px;
    }

    tr:hover {
        background: #f9fafb;
        transition: 0.2s;
        font-size: 18px;
    }
    
    button {
        padding: 6px 12px;
        margin: 0 4px;
        border: none;
        border-radius: 6px;
        cursor: pointer;
        background: #6087d6;
        transition: 0.2s;
        font-size: 18px;
    }
    
    button:hover {
        transform: scale(1.05);
        background: #c7a036;
        font-size: 18px;
    }
    
    form {
        background: #13d329;
        padding: 20px;
        border-radius: 12px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        margin-bottom: 20px;
        font-size: 18px;
        color: #082543
    }
    
    input, select {
        padding: 8px 12px;
        border: 1px solid #d1d5db;
        border-radius: 6px;
        margin: 5px 0;
        font-size: 18px;
    }

    
</style>