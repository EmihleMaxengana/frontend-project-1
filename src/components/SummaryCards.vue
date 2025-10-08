<template>
  <div class="row mb-4">
    <div class="col-md-4" v-for="card in cards" :key="card.title">
      <div class="card text-white" :class="card.bg">
        <div class="card-body">
          <h5 class="card-title">{{ card.title }}</h5>
          <p class="card-text">{{ card.value }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { employeeInformation } from '../data/employee_info'
import { payrollData } from '../data/payroll_data'

export default {
  name: 'SummaryCards',
  computed: {
    totalEmployees() {
      return employeeInformation.length
    },
    totalPayroll() {
      return payrollData.reduce((sum, item) => sum + item.finalSalary, 0)
    },
    averageSalary() {
      return Math.round(
        employeeInformation.reduce((sum, emp) => sum + emp.salary, 0) / employeeInformation.length
      )
    },
    cards() {
      return [
        { title: 'Total Employees', value: this.totalEmployees, bg: 'bg-primary' },
        { title: 'Monthly Payroll (R)', value: `R ${this.totalPayroll.toLocaleString()}`, bg: 'bg-success' },
        { title: 'Avg Salary (R)', value: `R ${this.averageSalary.toLocaleString()}`, bg: 'bg-info' }
      ]
    }
  }
}
</script>
<style scoped>
.card {
  transition: transform 0.3s cubic-bezier(.25,.8,.25,1);
}

/* On hover, trigger the animation */
.card:hover {
  animation: liftUp 3s forwards;
}

/* Keyframes for the lift up effect */
@keyframes liftUp {
  0% {
    transform: translateY(0);
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }
  10%,
  90% {
    transform: translateY(-20px) scale(1.03);
    box-shadow: 0 16px 32px rgba(0,0,0,0.2);
  }
  100% { 
    transform: translateY(0);
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }
}
</style>
