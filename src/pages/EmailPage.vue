<template>
  <div class="contact-form">
    <h2>Contact Me</h2>
    <form @submit.prevent="submitForm">
      <div>
        <label for="name">Name:</label>
        <input type="text" id="name" v-model="name" required />
      </div>

      <div>
        <label for="email">Email:</label>
        <input type="email" id="email" v-model="email" required />
      </div>

      <div>
        <label for="message">Message:</label>
        <textarea id="message" v-model="message" required></textarea>
      </div>

      <button type="submit">Send</button>
    </form>
  </div>
</template>

<script>


export default {
  data() {
   
  },

 
}
</script>

<style>
.contact-form {
  max-width: 700px;
  position: relative;
  top: 100px;
  margin: 50px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.contact-form div {
  margin-bottom: 15px;
}
.contact-form label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}
.contact-form button {
  padding: 10px 20px;
  cursor: pointer;
}
@media (max-width: 320px) {
  .contact-form {
    width: 90%;
    padding: 10px;    
  
}}
</style>