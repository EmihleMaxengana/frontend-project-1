<template>
    <div>
        <h2 style="text-align: center;"><u>Employees Management</u></h2>
    </div>
    <hr>
    <br><br><br>
    <input
      v-model="searchTerm"
      type="text"
      class="form-control mb-3"
      placeholder="Search by name, position, or department"
    />
    <br> <br>

    
     <!-- <div>
        
        <button class=" btn-primary mb-3" @click="$emit('ad')">
            Add New Employee
        </button>
    </div> -->

    <br><br><br>
    <div class="card">
        <div class="card-body" v-for="employee in filteredEmployees" :key="employee.id">
            <h4 class="card-title">Staff</h4>
            <img src="https://img.freepik.com/free-vector/blue-circle-with-white-user_78370-4707.jpg?semt=ais_hybrid&w=740" alt="profile" width="150" len="150">
            <div class="icon"></div>
            <p class="card-text"> 
                <span> <h3>{{ employee.name }}</h3></span>
                <br>
                <span> Position: {{ employee.position }}</span>
                <br> <hr>
                <span> Department: {{ employee.department}}</span>
                <br><hr>
                <span> Salary: R{{ employee.salary}}</span>
                <br><hr>
                <span> Employment History: {{ employee.employmentHistory}}</span>
                <br><hr>
                <span> Contact: {{ employee.contact}}</span>
                <br><hr><hr>
            </p>
        </div>
        
    </div>

    
</template>

<script>
import Employees from '@/views/Employees.vue'
import { mapState } from 'vuex'

export default {
  name: 'EmployeeTable',
  data() {
    return {
      searchTerm: ''
    }
  },
  computed: {
    ...mapState(['employeeInformation']),
    filteredEmployees() {
      const term = this.searchTerm.toLowerCase()
      return this.employeeInformation.filter(emp =>
        emp.name.toLowerCase().includes(term) ||
        emp.position.toLowerCase().includes(term) ||
        emp.department.toLowerCase().includes(term)
      )
    }
  },
  
}
</script>

<style scoped>

.card {
    width: 100px;
    height: 50px;
    justify-content: center;
    display: grid;
    padding: 10px;
    grid-template-columns: repeat(3, 1fr);
    gap: 45px;
    margin: 0 auto;
    margin-top: -115px;
}
.card-title{
    text-align: center;
    color: blue;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    font-size:large;
}
.card-body{
    align-items: center;
    background-color: lightblue;
        transition:
        transform 0.3s ease,
        background-color 0.3s ease,
        opacity 0.3s ease;
        /* 1rem = 16px */
    padding: 32px ;
    border-radius: 20px;
    text-align: center;
    box-shadow: deepskyblue;
}
 .card-body:hover{
     transform: scale(1.05);
  background-color: lightgreen;
 }
 .card-body .icon{
     width: 50px;
  height: 50px;
  background: darkblue;
  border-radius: 50%;
  margin-bottom: 15px;
  transform: rotate(0deg);
  transition: transform 0.4s ease;
  transform-origin: top right;
}
.card-body:hover .icon{
 transform: rotateZ(180deg);
}
.form-control{
   background-color: azure;
   border-color: black;
   color: black;
   margin-top: -60px;
}
.form-control :hover{
      transform: scale(1.05);
  background-color: lightgreen;
}
.btn{
   background-color: azure;
   border-color: black;
   color: black;
   
}
 /* responsive/ */
@media (max-width: 900px) {
    .card {
        grid-template-columns: repeat(2, 1fr);
        width: 90%;
        gap: 24px;
    }
}
@media (max-width: 600px) {
    .card {
        grid-template-columns: 1fr;
        width: 100%;
        gap: 16px;
        padding: 0;
    }
    .card-body {
        padding: 16px;
        font-size: 1rem;
    }
    .card-title {
        font-size: 1rem;
    }
}
</style>
