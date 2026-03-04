<template>
 <nav class="nav_info">
    <div class="nav_info-part">
      <div class="nav_info-logo">
          <router-link class="link" to="/">
        <h1>&lt;/&gt;</h1>
    </router-link>
      </div>
      <div 
  class="nav_info-burger" @click="burger = !burger">
  <span></span>
  <span></span>
  <span></span>
</div>
    <ul class="nav_info-links" style="top: 100px;" :class="{ active: burger }" @click="burger = false">
        <li class="nav_info-link" v-for="link in links" :key="link.id">
           <router-link :to="link.url">{{ link.title }}</router-link>
        </li>
    </ul>
    
    </div>
 </nav>
</template>

<script>


export default {
  data(){
    return {
      burger: false,
        links: [
         {title:'Home', url: '/', id:1},
           {title:'About', url: '/about', id:2},
             {title:'Project', url: '/project', id:3},
               {title:'Skills', url: '/skills', id:4},
                 {title:'Contact', url: '/contact', id:5}
        ],
      
    }
    
  },
  methods:{
burgerToggle() {
  this.burger = !this.burger;
}
  }

}
</script>

<style lang="scss">
 .nav_info {
    width: 100%;
  height: 100px;
  top: 0;
  position: fixed;
  z-index: 100;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(3px);
    border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 10px;
  &-part {
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 20px;
  }
  &-burger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    span {
      width: 25px;
      height: 3px;
      top: 30px;
      gap: 5px;
      background-color: white;
      transition: all 0.3s ease;
    }
  }
  &-links {
    display: flex;
    gap: 40px;
    list-style: none; 
  }
  .nav_info-links {
   right: -100%;
}
&-links.active {
  right: 0;
}

  a {
    text-decoration: none;
    color: white;
  }
  li{
    font-size: 20px;
  }
  .link{
    font-size: 20px;
  }

 
}
@media (max-width: 768px) {
  .nav_info {

    &-links {
      top: 200px;
      min-width: 340px;
      border-radius: 7px;
      position: absolute;
      top: 70px;
      right: -100%;
      flex-direction: column;
      display: flex;
      justify-content: center;
      background: rgba(14, 14, 16, 0.7);
      border: 1px solid rgba(148, 146, 146, 0.3);
      backdrop-filter: blur(5px);
      width: 200px;
      padding: 20px;
      transition: 0.3s;
    }

    &-link {
      font-size: 18px;
      display: flex;
      justify-content: center;
    }

    &-links.active {
      right: 0;
    }

    &-burger {
      display: flex;
      position: absolute;
      right: 20px;
    }
  }
}

@media (max-width: 340px) {
  .nav_info {

    &-links {
      top: 100px;
      min-width: 200px;
    }

    &-link {
      font-size: 16px;
      display: flex;
      justify-content: center;
    }
  }
}

</style>