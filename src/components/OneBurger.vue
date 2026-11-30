<template>
  <article class="burger">
    <h3>{{ burger.name }}</h3>
    <img v-bind:src="burger.img" v-bind:alt="burger.name" />
    <ul>
      <li>{{ burger.kCal }} kCal</li>
      <li v-if="burger.gluten" class="allergies">
        Innehåller <span id="gluten">gluten</span>
      </li>
      <li v-if="burger.lactose" class="allergies">
        Innehåller <span id="lactose">laktos</span>
      </li>
    </ul>

    <div class="order">
      <button type="button" v-on:click="removeBurger">-</button>
      <span>{{ amountOrdered }}</span>
      <button type="button" v-on:click="addBurger">+</button>
    </div>
  </article>
</template>

<script>
export default {
  name: "OneBurger",
  props: {
    burger: Object,
  },
  data: function () {
    return {
      amountOrdered: 0,
    };
  },
  methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', { name: this.burger.name, amount: this.amountOrdered });
    },
    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', { name: this.burger.name, amount: this.amountOrdered });
      }
    },
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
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
</style>
