<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4 text-primary">Employee Management System</h1>

    <!-- Form Section -->
    <div class="card mb-4 shadow-sm">
      <div class="card-header bg-primary text-white">
        <h4 class="mb-0">{{ isEditing ? 'Edit Employee' : 'Add New Employee' }}</h4>
      </div>
      <div class="card-body">
        <form @submit.prevent="isEditing ? updateEmployee() : addEmployee()">
          <div class="row mb-3">
            <div class="col-md-6">
              <label for="name" class="form-label">Name</label>
              <input type="text" id="name" class="form-control" v-model="form.name" required placeholder="Enter name">
            </div>
            <div class="col-md-6">
              <label for="designation" class="form-label">Designation</label>
              <input type="text" id="designation" class="form-control" v-model="form.designation" required placeholder="Enter designation">
            </div>
          </div>
          <div class="row mb-3">
            <div class="col-md-6">
              <label for="department" class="form-label">Department</label>
              <input type="text" id="department" class="form-control" v-model="form.department" required placeholder="Enter department">
            </div>
            <div class="col-md-6">
              <label for="salary" class="form-label">Salary</label>
              <input type="number" id="salary" class="form-control" v-model="form.salary" required placeholder="Enter salary">
            </div>
          </div>
          <div class="d-flex gap-2">
            <button type="submit" class="btn btn-success">
              {{ isEditing ? 'Update Employee' : 'Add Employee' }}
            </button>
            <button type="button" class="btn btn-secondary" v-if="isEditing" @click="cancelEdit">
              Cancel
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Table Section -->
    <div class="card shadow-sm">
      <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center">
        <h4 class="mb-0">Employee List</h4>
        <button class="btn btn-sm btn-outline-light" @click="fetchEmployees">
          <i class="bi bi-arrow-clockwise"></i> Refresh
        </button>
      </div>
      <div class="card-body p-0">
        <div class="table-responsive">
          <table class="table table-striped table-hover mb-0">
            <thead class="table-dark">
              <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Designation</th>
                <th>Department</th>
                <th>Salary</th>
                <th class="text-center">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="employees.length === 0">
                <td colspan="6" class="text-center py-4 text-muted">No employees found.</td>
              </tr>
              <tr v-for="emp in employees" :key="emp.id">
                <td>{{ emp.id }}</td>
                <td>{{ emp.name }}</td>
                <td>{{ emp.designation }}</td>
                <td>{{ emp.department }}</td>
                <td>${{ emp.salary }}</td>
                <td class="text-center">
                  <button class="btn btn-sm btn-warning me-2" @click="editEmployee(emp)">Edit</button>
                  <button class="btn btn-sm btn-danger" @click="deleteEmployee(emp.id)">Delete</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'EmployeeManager',
  data() {
    return {
      // Using the provided MockAPI endpoint
      apiURL: 'https://69f8c617f7044aa0103e7803.mockapi.io/assig2',
      employees: [],
      form: {
        id: null,
        name: '',
        designation: '',
        department: '',
        salary: null
      },
      isEditing: false
    };
  },
  methods: {
    // Read: Fetch all employees
    async fetchEmployees() {
      try {
        const response = await axios.get(this.apiURL);
        this.employees = response.data;
      } catch (error) {
        console.error("Error fetching employees:", error);
      }
    },
    // Create: Add a new employee
    async addEmployee() {
      try {
        const newEmployee = {
          name: this.form.name,
          designation: this.form.designation,
          department: this.form.department,
          salary: this.form.salary
        };
        const response = await axios.post(this.apiURL, newEmployee);
        this.employees.push(response.data);
        this.resetForm();
      } catch (error) {
        console.error("Error adding employee:", error);
      }
    },
    // Populate form for editing
    editEmployee(employee) {
      this.isEditing = true;
      this.form = { ...employee };
    },
    // Update: Modify existing employee data
    async updateEmployee() {
      try {
        const updatedEmployee = {
          name: this.form.name,
          designation: this.form.designation,
          department: this.form.department,
          salary: this.form.salary
        };
        await axios.put(`${this.apiURL}/${this.form.id}`, updatedEmployee);
        this.fetchEmployees();
        this.resetForm();
      } catch (error) {
        console.error("Error updating employee:", error);
      }
    },
    // Delete: Remove an employee
    async deleteEmployee(id) {
      if (!confirm("Are you sure you want to delete this employee?")) return;
      try {
        await axios.delete(`${this.apiURL}/${id}`);
        this.employees = this.employees.filter(emp => emp.id !== id);
      } catch (error) {
        console.error("Error deleting employee:", error);
      }
    },
    // Reset the form state
    resetForm() {
      this.form = {
        id: null,
        name: '',
        designation: '',
        department: '',
        salary: null
      };
      this.isEditing = false;
    },
    // Cancel Edit Mode
    cancelEdit() {
      this.resetForm();
    }
  },
  mounted() {
    this.fetchEmployees();
  }
};
</script>

<style scoped>
/* Bootstrap handles most styling, adding minor tweaks here */
.table th, .table td {
  vertical-align: middle;
}
</style>
