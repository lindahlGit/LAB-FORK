<template>
  <body>
    <section class="welcome">
      <img src="/img/headerimage.webp" alt="headerimage" />
      <h1 class="headline">Välkommen till BurgerOnline</h1>
      <h3>Välj hamburgare</h3>
      <p>Detta är där du exikverar ditt hamburgarval</p>
    </section>
    <section class="burgers">
      <Burger v-for="burger in burgers" 
      v-bind:burger="burger" 
      v-bind:key="burger.name"
      v-on:orderedBurger="addToOrder($event)"/>
    </section>
    <section class="forms">
      <h3>Kundinformation</h3>
      <p>Detta är där man får relevant information</p>
      <h4>Beställningsinformation:</h4>
      <form>
        <label for="fullname">Namn</label>
        <input type="text" id="fullname" v-model="fullName" placeholder="För- och efternamn" />

        <label for="email">E-mail</label>
        <input type="email" id="email" v-model="email" placeholder="E-mailadress" />

        <label for="payment">Betalningsmetoder</label>
        <select id="payment" v-model="payment">
          <option value="" disabled selected>Välj betalningsmetod</option>
          <option value="credit">Kreditkort</option>
          <option value="swish">Swish</option>
          <option value="faktura">Faktura</option>
          <option value="sms">SMS-lån</option>
        </select>

        <legend>Kön</legend>
        <label><input type="radio" v-model="gender" value="man" /> Man</label>
        <label><input type="radio" v-model="gender" value="woman" /> Kvinna</label>
        <label><input type="radio" v-model="gender" value="nonbi" /> Icke-binär</label>
        <label><input type="radio" v-model="gender" value="other" /> Annat</label>
      </form>

      <button type="button" v-on:click="submitOrder">Skicka beställning!</button>
    </section>
    <div class="map-border">
      <div id="dots" v-on:click="setLocation">
        <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px'}">
          T
        </div>
      </div>
    </div>

    <footer>
      <p>© 2026 Burgers</p>
    </footer>
  </body>
</template>

<script>
import Burger from "../components/OneBurger.vue";
import io from "socket.io-client";
import menu from "../assets/menu.json";

const socket = io("localhost:3000");

function MenuItem(name, url, kCal, lactose, gluten) {
  this.name = name;
  this.img = img;
  this.kCal = kCal;
  this.lactose = lactose;
  this.gluten = gluten;
}

//const burgerArray = [
//    new MenuItem("Eldburgaren", "/img/fireburger.jpeg", 750, true, true),
//    new MenuItem("Kalkonburgare", "/img/turkeyburger.jpeg", 600, true, false),
//    new MenuItem("En Dubbel med Ost", "/img/doublecheese.jpeg", 1800, true, true)
//];

export default {
  name: "HomeView",
  components: {
    Burger,
  },
  data: function () {
    return {
      burgers: menu,
      orderedBurgers: {},
      fullName: "",
      email: "",
      payment: "",
      gender: "",
      location: { x: 0, y: 0}
    }
  },
  methods: {
    setLocation: function (event) {
      const offset = event.currentTarget.getBoundingClientRect();
      this.location = {
        x: event.clientX - 10 - offset.left,
        y: event.clientY - 10 - offset.top
      };
      
    },
    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },
    submitOrder: function () {
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: { x: this.location.x, y: this.location.y},
        orderItems: this.orderedBurgers,
        customer: {
          name: this.fullName,
          email: this.email,
          gender: this.gender,
          payment: this.payment
        },
      });
      console.log(this.fullName, this.email, this.location, this.gender);
      console.log(this.orderedBurgers);
      
    },
    getOrderNumber: function () {
      return Math.floor(Math.random() * 100000);
    },
    addOrder: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top,
      };
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: { x: event.clientX - 10 - offset.x, y: event.clientY - 10 - offset.y },
        orderItems: ["Beans", "Curry"],
      });
    },
  },
};
</script>

<style>

.map-border {
  width: 100%;
  height: 400px;
  overflow: scroll;
}


#dots {
    position: relative;
    margin: 0;
    padding: 0;
    background-repeat: no-repeat;
    width:1920px;
    height: 1078px;
    cursor: crosshair;
    background-image: url('/img/polacks.jpg');
  }
  
  #dots div {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width:20px;
    height:20px;
    text-align: center;
  }

.welcome {
  margin: 10px;
  position: relative;
}

.headline {
  position: absolute;
  top: 38%;
  left: 50%;
  transform: translate(-50%, -50%);
  margin: 0;
  color: black;
}

.welcome img {
  display: block;
  width: 100%;
  height: 300px;
  object-fit: cover;
  opacity: 0.8;
}

.burgers {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  border: 5px dashed orange;
  border-radius: 5px;
}

.burger {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  background-color: black;
  color: white;
}

.burger img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.forms {
  border: 5px dashed black;
  border-radius: 5px;
  padding-left: 10px;
}

form {
  margin: 10px;
}

form label {
  display: block;
  padding: 2px;
  margin-top: 5px;
  font-weight: bold;
}

form legend {
  padding: 2px;
  margin-top: 5px;
  font-weight: bold;
}

body {
  font-family: arial;
}

.allergies {
  color: #ff5500;
}

#lactose {
  text-transform: uppercase;
}

#gluten {
  text-transform: uppercase;
  text-decoration: underline dashed;
  text-decoration-color: antiquewhite;
}

button {
  padding: 2px;
  margin: 5px;
}

button:hover {
  background-color: #ff5500;
  cursor: pointer;
}
</style>
