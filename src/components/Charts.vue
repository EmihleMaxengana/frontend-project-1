<template>
  <div class="row">
    <div class="col-md-6 mb-4">
      <div class="card p-3">
        <h5 class="mb-3">Employee Salaries</h5>
        <Bar class="mb-3 pb-3" :data="barChartData" :options="chartOptions" />
      </div>
    </div>
    <div class="col-md-6 mb-4">
      <div class="card p-3 align-items-center">
        <h5 class="mb-3">Department Breakdown</h5>
        <Pie class="mb-3 pb-3" :data="pieChartData" :options="chartOptions" />
      </div>
    </div>
  </div>
</template>

<script>
 import { Bar, Pie } from 'vue-chartjs'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  ArcElement,
  CategoryScale,
  LinearScale
} from 'chart.js'

import { employeeInformation } from '../data/employee_info'

ChartJS.register(Title, Tooltip, Legend, BarElement, ArcElement, CategoryScale, LinearScale)

export default {
  name: 'Charts',
  components: {
    Bar,
    Pie
  },
  computed: {
    barChartData() {
      return {
        labels: employeeInformation.map(emp => emp.name),
        datasets: [
          {
            label: 'Salary (R)',
            backgroundColor: '#42A5F5',
            data: employeeInformation.map(emp => emp.salary)
          }
        ]
      }
    },
    pieChartData() {
      const departmentCounts = {}
      employeeInformation.forEach(emp => {
        departmentCounts[emp.department] = (departmentCounts[emp.department] || 0) + 1
      })

      return {
        labels: Object.keys(departmentCounts),
        datasets: [
          {
            label: 'Department Count',
            backgroundColor: ['#36A2EB', '#FF6384', '#FFCE56', '#4BC0C0', '#9966FF', '#FF9F40'],
            data: Object.values(departmentCounts)
          }
        ]
      }
    },
    chartOptions() {
      return {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: {
            position: 'top'
          }
        }
      }
    }
  }
}
</script>

<style scoped>
.card {
  height: 400px;
}
.mb-3 {
  height: 200px; /* Adjust height for better visibility */
}
.legend{
  display: flex;
  flex-direction: row;


}
</style>
