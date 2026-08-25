<script setup>
import { ref } from 'vue'

const emit = defineEmits(['student-submitted'])

const student = ref({
  name: '',
  studentId: '',
  course: '',
  yearLevel: '',
  email: ''
})

const submitStudent = () => {
  emit('student-submitted', {
    name: student.value.name,
    studentId: student.value.studentId,
    course: student.value.course,
    yearLevel: student.value.yearLevel,
    email: student.value.email
  })
}
</script>

<template>
  <form @submit.prevent="submitStudent">
    <h2>Student Information Form</h2>

    <div>
      <label>Student Name:</label>
      <input
        type="text"
        v-model="student.name"
        required
      />
    </div>

    <br />

    <div>
      <label>Student ID:</label>
      <input
        type="text"
        v-model="student.studentId"
        required
      />
    </div>

    <br />

    <div>
      <label>Course:</label>
      <select v-model="student.course" required>
        <option value="" disabled>Select Course</option>
        <option value="BSIT">BSIT</option>
        <option value="BSCS">BSCS</option>
        <option value="BSIS">BSIS</option>
      </select>
    </div>

    <br />

    <div>
      <label>Year Level:</label>

      <label>
        <input
          type="radio"
          value="1st Year"
          v-model="student.yearLevel"
          required
        />
        1st Year
      </label>

      <label>
        <input
          type="radio"
          value="2nd Year"
          v-model="student.yearLevel"
        />
        2nd Year
      </label>

      <label>
        <input
          type="radio"
          value="3rd Year"
          v-model="student.yearLevel"
        />
        3rd Year
      </label>

      <label>
        <input
          type="radio"
          value="4th Year"
          v-model="student.yearLevel"
        />
        4th Year
      </label>
    </div>

    <br />

    <div>
      <label>Email:</label>
      <input
        type="email"
        v-model="student.email"
        required
      />
    </div>

    <br />

    <button type="submit">Submit Student</button>
  </form>
</template>
