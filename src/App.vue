
<script setup>
import { ref } from 'vue'
import StudentForm from './components/StudentForm.vue'
import StudentDisplay from './components/StudentDisplay.vue'

const student = ref({
  name: '',
  studentId: '',
  course: '',
  yearLevel: '',
  email: ''
})

const handleStudentSubmitted = (studentInfo) => {
  student.value = studentInfo
}
</script>

<template>
  <div>
    <h1>Student Information System</h1>

    <StudentForm @student-submitted="handleStudentSubmitted" />

    <StudentDisplay :student="student" />
  </div>
</template>
