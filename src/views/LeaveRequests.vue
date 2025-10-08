<template>
    <div class="main-content">
    <SideNav />
    <div class="leaveRequests">
      <h2 style="text-align: center; text-decoration: underline;">Leave Requests</h2>
      <hr>
      <p>Manage Leave requests and approvals</p>
    <div class="tab-switcher">
      <button
        :class="{ active: activeTab === 'all' }"
        @click="activeTab = 'all'"
      >
        All Requests
      </button>
      <button
        :class="{ active: activeTab === 'pending' }"
        @click="activeTab = 'pending'"
      >
        Pending
      </button>
      <button
        :class="{ active: activeTab === 'approved'}"
        @click="activeTab = 'approved'"
      >
      Approved
      </button>
      <button
      :class="{active: activeTab === 'denied'}"
      @click="activeTab = 'denied'"
      >
      Denied
      </button>
      <button class="add-btn" @click="onAddRequest">
        + Add Request
      </button>
    </div>
    <div class="tab-content">
      <div v-if="activeTab === 'all'">
        <!-- All Requests content goes here -->
        <p>Showing all leave requests.</p>
      </div>
      <div v-else>
        <!-- Pending Requests content goes here -->
        <p>Showing only pending leave requests.</p>
      </div>
    </div>
    <div v-if="showAddRequest" class="add-request-card">
      <h3>Add Leave Request</h3>
      <form @submit.prevent="submitAddRequest">
      <label>
        Employee:
        <select v-model="newRequest.employeeId" required>
          <option disabled value="">Select Employee</option>
          <option v-for="emp in employees" :key="emp.employeeId" :value="emp.employeeId">
            {{ emp.name }}
          </option>
        </select>
      </label>
      <label>
        Date:
        <input type="date" v-model="newRequest.date" required>
      </label>
      <label>
        Reason:
        <input type="text" v-model="newRequest.reason" required>
      </label>
      <button type="submit" class="approve-btn">Submit</button>
      <button type="button" class="deny-btn" @click="showAddRequest = false">Deny</button>
      </form>
    </div>
    <div class="employee-cards">
      <div class="employee-card" v-for="emp in displayedEmployees" :key="emp.employeeId">
        <h3>{{ emp.name }}</h3>
        <p><strong>ID:</strong> {{ emp.employeeId }}</p>
        <div class="leave-section">
          <h4>Leave Requests</h4>
          <div v-if="emp.leaveRequests && emp.leaveRequests.length">
          <ul>
           <li
            v-for="(leave, idx) in filteredLeaveRequests(emp)"
            :key="idx"
           >
            <span class="leave-date">{{ leave.date }}</span> -
            <span class="leave-reason">{{ leave.reason }}</span> -
            <span class="leave-status" :class="leave.status.toLowerCase()">
            {{ leave.status }}
            </span>
            <template v-if="leave.status === 'Pending'">
              <button class="approve-btn" @click="updateLeaveStatus(emp, emp.leaveRequests.indexOf(leave), 'Approved')">Approve</button>
              <button class="deny-btn" @click="updateLeaveStatus(emp, emp.leaveRequests.indexOf(leave), 'Denied')">Deny</button>
            </template>
           </li>
          </ul>
          </div>
        <div v-else>
        <em>No leave requests.</em>
      </div>
    </div>
  </div>
</div>
    </div>
    </div>
</template>
<script>

import SideNav from '@/components/SideNav.vue'

export default {
  components: {
    SideNav
  },
  data() {
  return {
    activeTab: 'all',
    showAddRequest: false,
    newRequest: {
      employeeId: '',
      date: '',
      reason: '',
      status: 'Pending'
    },
    employees: [
      {
        employeeId: 1,
        name: "Sibongile Nkosi",
        leaveRequests: [
          { date: "2025-07-22", reason: "Sick Leave", status: "Approved" },
          { date: "2024-12-01", reason: "Personal", status: "Pending" }
        ]
      },
      {
        employeeId: 2,
        name: "Lungile Moyo",
        leaveRequests: [
          { date: "2025-07-20", reason: "Vacation", status: "Denied" }
        ]
      },
      {
        employeeId: 3,
        name: "Thabo Molefe",
        leaveRequests: [
          { date: "2025-07-10", reason: "Medical Appointment", status: "Approved" },
          { date: "2024-12-05", reason: "Personal", status: "Pending" }
        ]
      },
      {
        employeeId: 4,
        name: "Keshav Naidoo",
        leaveRequests: [
          { date: "2025-07-20", reason: "Bereavement", status: "Approved" }
        ]
      },
      {
        employeeId: 5,
        name: "Zanele Makhumalo",
        leaveRequests: [
          { date: "2024-12-01", reason: "Childcare", status: "Pending" }
        ]
      },
      {
        employeeId: 6,
        name: "Sipho Zulu",
        leaveRequests: [
          { date: "2025-07-18", reason: "Sick leave", status: "Approved" }
        ]
      },
      {
        employeeId: 7,
        name: "Naledi Moeketsi",
        leaveRequests: [
          { date: "2025-07-22", reason: "Vacation", status: "Pending" }
        ]
      },
      {
        employeeId: 8,
        name: "Farai Gumbo",
        leaveRequests: [
          { date: "2024-12-02", reason: "Medical Appointment", status: "Approved" }
        ]
      },
      {
        employeeId: 9,
        name: "Karabo Dlamini",
        leaveRequests: [
          { date: "2025-07-19", reason: "Childcare", status: "Denied" }
        ]
      },
      {
        employeeId: 10,
        name: "Fatima Patel",
        leaveRequests: [
          { date: "2024-12-03", reason: "Vacation", status: "Pending" }
        ]
      },
    ]
  }
},
computed: {
  displayedEmployees() {
    if (this.activeTab === 'pending') {
      return this.employees.filter(emp =>
        emp.leaveRequests.some(lr => lr.status === 'Pending')
      );
    }
    if (this.activeTab === 'approved') {
      return this.employees.filter(emp =>
        emp.leaveRequests.some(lr => lr.status === 'Approved')
      );
    }
    if (this.activeTab === 'denied') {
      return this.employees.filter(emp =>
        emp.leaveRequests.some(lr => lr.status === 'Denied')
      );
    }
    return this.employees;
  }
},
  methods: {
    onAddRequest(){
      this.showAddRequest = true;
    },
    filteredLeaveRequests(emp) {
    if (this.activeTab === 'all') {
      return emp.leaveRequests;
    }
    return emp.leaveRequests.filter(lr => lr.status === this.activeTab.charAt(0).toUpperCase() + this.activeTab.slice(1));
    },
    updateLeaveStatus(emp, idx, newStatus) {
      emp.leaveRequests[idx].status = newStatus;
    },
    submitAddRequest() {
      const emp = this.employees.find(e => e.employeeId === this.newRequest.employeeId);
      if (emp) {
       emp.leaveRequests.push({
         date: this.newRequest.date,
         reason: this.newRequest.reason,
         status: 'Pending'
        });
      }
      this.newRequest = { employeeId: '', date: '', reason: '', status: 'Pending' };
      this.showAddRequest = false;
    }
  }
}
</script>

<style>
.tab-switcher {
  display: flex;
  align-items: center;
  gap: 0;
  margin-bottom: 24px;
  border-radius: 8px;
  overflow: hidden;
  width: 100%;
  box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}
.tab-switcher button {
  padding: 10px 28px;
  border: none;
  background: #EAF6FB;
  color: #34495E;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}
.tab-switcher button.active {
  background: #2196F3;
  color: #fff;
}
.tab-switcher button:not(:last-child) {
  border-right: 1px solid #B5CBE7;
}
.tab-content {
  margin-top: 16px;
}
.add-btn {
  margin-left: 24px;
  background: #27AE60;
  color: #fff;
  border-radius: 0 8px 8px 0;
  font-weight: 600;
  transition: background 0.2s;
  white-space: nowrap;
}
.add-btn:hover {
  background: #219150;
}
.tab-content{
  margin-top: 16px;
}
.employee-cards {
  display: flex;
  flex-direction: column;
  gap: 24px;
  margin-top: 32px;
  width: 100%;
  max-width: 900px;
  margin-left: auto;
  margin-right: auto;
}
.employee-card {
  background: #526372;
  border-radius: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.18);
  padding: 24px 32px 20px 32px;
  width: 100%;
  color: #F8FAFC;
  margin-bottom: 0;
}
.employee-card h3 {
  margin-top: 0;
  color: #D6DADE;
}
.leave-section h4 {
  margin-bottom: 8px;
  color: #2196F3;
}
.leave-date {
  font-weight: 500;
  color: #E0E3E7;
}
.leave-reason {
  color: #E2E6EA;
}
.leave-status {
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 6px;
}
.leave-status.approved {
  background: #E8F8EE;
  color: #218838;
}
.leave-status.pending {
  background: #FFFBE6;
  color: #B7950B;
}
.leave-status.denied {
  background: #FDEAEA;
  color: #C82333;
}
.approve-btn {
  margin-left: 12px;
  background: #27AE60;
  color: #fff;
  border: none;
  border-radius: 6px;
  padding: 4px 12px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}
.approve-btn:hover {
  background: #219150;
}
.deny-btn {
  margin-left: 8px;
  background: #E74C3C;
  color: #fff;
  border: none;
  border-radius: 6px;
  padding: 4px 12px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}
.deny-btn:hover {
  background: #C82333;
}
.add-request-card {
  background: #F8FAFC;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(44,62,80,0.07);
  padding: 24px 32px;
  margin-bottom: 24px;
  max-width: 400px;
  width: 100%;
  box-sizing: border-box;
}
.add-request-card h3 {
  margin-top: 0;
}
.add-request-card label {
  display: block;
  margin-bottom: 12px;
  color: #34495E;
}
.add-request-card input,
.add-request-card select {
  margin-left: 8px;
  padding: 4px 8px;
  border-radius: 4px;
  border: 1px solid #BFC9D1;
}
/* Responsive styles */
@media (max-width: 900px) {
  .employee-cards {
    gap: 16px;
  }
  .employee-card {
    min-width: 220px;
    max-width: 100%;
    flex: 1 1 100%;
    padding: 18px 12px;
  }
  .add-request-card {
    max-width: 100%;
    padding: 18px 12px;
  }
}
@media (max-width: 600px) {
  .employee-cards {
    flex-direction: column;
    gap: 12px;
  }
  .employee-card {
    min-width: 0;
    width: 100%;
    padding: 12px 6px;
  }
  .add-request-card {
    padding: 12px 6px;
  }
  .tab-switcher {
    flex-wrap: wrap;
    gap: 8px;
  }
}

</style>