<template>
<main class="main">
    <div class="skills_info">
        <div class="skills_info-cart" v-for="item in cart" :key="item.id">
          <img class="img_photo" style="width: 150px; height: 150px;" :src="item.img" alt="">
          <h2>{{ item.name }}</h2>
        </div>
    </div>
</main>
</template>

<script>
import Object from '@/fileImg/skills.js';
export default {
data(){
    return{
    cart: Object
    }
}
}
</script>

<style lang="scss">
.skills_info{
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    padding: 30px;
    color: white;
    position: relative;
    top: 100px;

    &-cart{
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 20px;
        background: rgba(255, 255, 255, 0.1);
        backdrop-filter: blur(2px);
        border-radius: 10px;
        border: 1px solid rgba(255, 255, 255, 0.3);
        padding: 20px;
         transition: 0.5s ease;
        animation: animationCart 1s ease forwards;
    }
    &-cart:hover{
box-shadow:  0 0 10px rgba(255,255,255,0.3),
    0 0 25px rgba(255,255,255,0.2),
    0 0 50px rgba(255,255,255,0.15);;
}
    }
    @keyframes animationCart {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@media (max-width:655px ){
    .skills_info{
        grid-template-columns: repeat(2, 1fr);
        &-cart{
            width: 280px;
            margin: 0 auto;
        }
    }
}
@media (max-width: 570px) {
    .skills_info{
        grid-template-columns: repeat(2, 1fr);
        &-cart{
            width: 250px;
            margin: 0 auto;
        }
    }
}
@media (max-width: 520px) {
    .skills_info{
        grid-template-columns: repeat(2, 1fr);
        &-cart{
            width: 220px;
            margin: 0 auto;
        }
        
    }
}
@media (max-width: 470px) {
    .skills_info{
        grid-template-columns: repeat(2, 1fr);
        &-cart{
            width: 200px;
            margin: 0 auto;
        }
    }
    
}
@media (max-width: 420px) {
    .skills_info{
        grid-template-columns: repeat(1, 1fr);
        &-cart{
            width: 300px;
            margin: 0 auto;
        }
        .img_photo{
            width: 120px;
            height: 120px;
        }
    }
    
}
@media (max-width: 320px) {
    .skills_info{
        grid-template-columns: repeat(1, 1fr);
        &-cart{
            width: 250px;
            margin: 0 auto;
        }
        .img_photo{
            width: 100px;
            height: 100px;
        }
    }
}


</style>