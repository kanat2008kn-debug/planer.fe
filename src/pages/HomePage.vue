<template>
    {{ title }}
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
            v-for="task in tasks" 
            :key="task.id">
            <td>{{ task.id }}</td>
            <td>{{ task.data }}</td>
            <td>{{ task.name }}</td>
            <td>{{ task.content }}</td>
            <td>{{ task.deadlines }}</td>
            <td>
                <select 
                    v-model="task.status"
                    @change="updateStatus(task)"
                >
                    <option value="На исполнении">На исполнении</option>
                    <option value="Выполнено">Выполнено</option>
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
                deadlines: ''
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
            async updateStatus(task) {
                await axios.post('http://planer.be/index.php', {
                    id: task.id,
                    status: task.status,
                    action: 'updateStatus'
                })
            },
            
            // Логика для редактирования задачи   
            editTask(task) {
                
            },
            
            // Логика для удаления задачи        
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
    table {
        border-collapse: collapse;
        /* width: 100%; */
    }
    td {
        border: 1px solid black;
        padding: 8px;
    }

    table{
        margin-top: 10px;
    }
</style>