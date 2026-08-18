<script setup>
import MembershipForm from './MembershipForm.vue'
import {ref} from 'vue'

const field = ref ('')
const studentName = ref ('')
const studentId = ref ('')
const email = ref ('')
const club = ref ('')
const membershipType = ref ('')
const confirmation = ref ('')
const ReasonForJoining = ref ('')

function submitForm() {
    alert('Membership Form Submitted')
}

function resetForm() {
    studentName.value = 'studentName'
    studentId.value = 'studentId'
    email.value = 'email'
    club.value = 'club'
    membershipType.value = 'membershipType'
    confirmation.value = 'confirmation'
    ReasonForJoining.value = 'ReasonForJoining'

}

</script>

<template>
    <h2>Membership Form</h2>

    <form @submit.prevent="submitForm">
        <label for="studentName">Student Name:</label>
        <input v-model="studentName" placeholder="Enter your name"><br>
        <label for="studentId">Student ID:</label>
        <input v-model="studentId" placeholder="Enter your student ID"><br>
        <label for="email">Email:</label>
        <input v-model="email" placeholder="Enter your email"><br>
        <label for="club">Club:</label>
        <input v-model="club" placeholder="Enter your club"><br>
        <label for="membershipType">Membership Type:</label>
        <input v-model="membershipType" placeholder="Enter your membership type"><br>
        <label for="confirmation">Confirmation:</label>
        <input v-model="confirmation" placeholder="Enter your confirmation"><br>
        <label for="ReasonForJoining">Reason for Joining:</label>
        <input v-model="ReasonForJoining" placeholder="Enter your reason for joining"><br>
        <button type="submit">Submit</button>
    </form>


    <div>
        <input 
        type="formElement"
        value="field"
        v-model="field"
        />

        <input
        type="text"
        value="studentName"
        v-model="studentName"
        />
        

    </div>

 <div>
        class="membership-display"
        v-if="membershipData"
        <h2>Membership Information</h2>
        <p><strong>Student Name:</strong> {{ membershipData.studentName }}</p>
        <p><strong>Student ID:</strong> {{ membershipData.studentId }}</p>
        <p><strong>Email:</strong> {{ membershipData.email }}</p>
        <p><strong>Club:</strong> {{ membershipData.club }}</p>        
        <p><strong>Membership Type:</strong> {{ membershipData.membershipType }}</p>
        <p><strong>Confirmation:</strong> {{ membershipData.confirmation }}</p>
        <p><strong>Reason for Joining:</strong> {{ membershipData.ReasonForJoining
    }}</p>
          
    </div>
</template>