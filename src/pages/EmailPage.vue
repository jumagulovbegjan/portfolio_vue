<template>
  <main class="main">
    <div class="email_info">
      <div class="email_info-part">
        <input type="text" placeholder="name">
        <input type="text" placeholder="message">
        <input type="email" placeholder="email">
       <a
  href="https://mail.google.com/mail/?view=cm&fs=1&to=jumagulovbegjan220@gmail.com"
  target="_blank"
>
  Send
</a>
      </div>
    </div>
  </main>

</template>

<script>
export default {

}
</script>

<style lang="scss">
.email_info{
  width: 100%;
  min-height: 100vh;
  position: relative;
  justify-content: center;
  display: flex;
  align-items: center;
  top: 100px;
  &-part{
    border-radius: 10px;
     border: 1px solid rgba(255, 255, 255, 0.3);
     background: rgba(50, 50, 72, 0.2);
    padding: 20px;
    width: 500px;
    height: 300px;
    display: flex;
    gap: 10px;
    justify-content: space-between;
  flex-direction: column;
   a{
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
   text-decoration: none;
   color: white;
   border-radius: 5px;
    background: rgba(250, 250, 250, 0.3);


   }
input{
  height: 40px;
  border-radius: 5px;

}
  }
}


</style>