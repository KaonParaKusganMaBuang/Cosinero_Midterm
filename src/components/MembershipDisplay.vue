<script setup>
defineEmits(['submitForm', 'resetForm'])


</script>
<template>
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