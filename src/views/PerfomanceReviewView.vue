<template>
    <div class="main-content">
    <SideNav />
      <div class="container py-4">
         <h2 class="mb-4 text-center fw-bold" style="text-decoration: underline;">Employee Performance Reviews</h2>
         <hr>
    <input
      v-model="searchTerm"
      type="text"
      class="form-control mb-3"
      placeholder="Search by name, position, or department"
    />
    <br> <br>
    <div class="table-responsive">
      <table class="table table-striped table-bordered align-middle shadow-sm">
        <thead class="table-primary text-center">
          <tr>
            <th>#</th>
            <th>Employee Name</th>
            <th>Department</th>
            <th>Review Date</th>
            <th>Reviewer</th>
            <th>Rating</th>
            <th>Comments</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(review, index) in filteredReviews" :key="index">
            <td class="text-center">{{ index + 1 }}</td>
            <td>{{ review.name }}</td>
            <td>{{ review.department }}</td>
            <td class="text-nowrap">{{ review.reviewDate }}</td>
            <td>{{ review.reviewer }}</td>
            <td class="text-center">
              <select
                v-model="review.rating"
                :class="['form-select', 'form-select-sm', getBadgeColor(review.rating)]"
                style="width: 90px; display: inline-block;"
                @change="updateComment(review)"
              >
                <option v-for="n in 5" :key="n" :value="n">{{ n }}/5</option>
              </select>
            </td>
            <td>
              <select
                v-model="review.comments"
                class="form-select form-select-sm"
                style="width: 120px; display: inline-block;"
              >
                <option>Excellent</option>
                <option>Good</option>
                <option>Average</option>
                <option>Bad</option>
                <option>Terrible</option>
              </select>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
    </div>
</template>
<script>
import SideNav from '@/components/SideNav.vue';
export default {
  name: 'PerformanceReviewView',
  components : {
    SideNav
  },
  
  data() {
    return {
      reviews: [
        {
          name: 'Sibongile Nkosi',
          department: 'Development',
          reviewDate: '2025-05-15',
          reviewer: 'Lungile Moyo',
          rating: 4,
          comments: 'Excellent'
        },
        {
          name: 'Thabo Molefe',
          department: 'QA',
          reviewDate: '2025-06-05',
          reviewer: 'Karabo Dlamini',
          rating: 3,
          comments: 'Good'
        },
        {
          name: 'Zanele Khumalo',
          department: 'Marketing',
          reviewDate: '2025-04-28',
          reviewer: 'Farai Gumbo',
          rating: 5,
          comments: 'Excellent'
        },
        {
          name: 'Sipho Zulu',
          department: 'Design',
          reviewDate: '2025-03-10',
          reviewer: 'Naledi Moeketsi',
          rating: 4,
          comments: 'Good'
        },
        {
          name: 'Keshav Naidoo',
          department: 'Sales',
          reviewDate: '2025-06-15',
          reviewer: 'Fatima Patel',
          rating: 2,
          comments: 'Average'
        },
        {
          name: 'Naledi Moeketsi',
          department: 'IT',
          reviewDate: '2025-06-01',
          reviewer: 'Sipho Zulu',
          rating: 4,
          comments: 'Good'
        },
        {
          name: 'Lungile Moyo',
          department: 'HR',
          reviewDate: '2025-06-10',
          reviewer: 'Karabo Dlamini',
          rating: 5,
          comments: 'Excellent'
        },
        {
          name: 'Karabo Dlamini',
          department: 'Finance',
          reviewDate: '2025-05-20',
          reviewer: 'Zanele Khumalo',
          rating: 4,
          comments: 'Good'
        },
        {
          name: 'Farai Gumbo',
          department: 'Marketing',
          reviewDate: '2025-06-12',
          reviewer: 'Thabo Molefe',
          rating: 4,
          comments: 'Good'
        },
        {
          name: 'Fatima Patel',
          department: 'Support',
          reviewDate: '2025-06-18',
          reviewer: 'Sibongile Nkosi',
          rating: 3,
          comments: 'Average'
        }
      ],
      searchTerm: ''
    }
  },
  computed: {
    filteredReviews() {
      if (!this.searchTerm) return this.reviews;
      const term = this.searchTerm.toLowerCase();
      return this.reviews.filter(review =>
        (review.name && review.name.toLowerCase().includes(term)) ||
        (review.department && review.department.toLowerCase().includes(term)) ||
        (review.reviewer && review.reviewer.toLowerCase().includes(term))
      );
    }
  },
  methods: {
    getBadgeColor(rating) {
      if (rating >= 4) return 'bg-success';
      if (rating === 3) return 'bg-warning text-dark';
      return 'bg-danger';
    },
    updateComment(review) {
      // Automatically set comments based on rating
      switch (review.rating) {
        case 5:
          review.comments = 'Excellent';
          break;
        case 4:
          review.comments = 'Good';
          break;
        case 3:
          review.comments = 'Average';
          break;
        case 2:
          review.comments = 'Bad';
          break;
        case 1:
          review.comments = 'Terrible';
          break;
        default:
          review.comments = '';
      }
      // Set reviewDate to today's date
      review.reviewDate = new Date().toISOString().slice(0, 10);
    }
  }
}
</script>
<style scoped>
.table th,
.table td {
  vertical-align: middle;
}

</style>

