```bash
npm install --save-dev node-sass style-loader sass-loader bootstrap@3
```


App.vue
```vue
<template>
  <div id="app">
    <a href="" class="btn btn-info">BUTOON</a>
  </div>
</template>

<script>
export default {
  name: 'app'
}
</script>

<style lang="scss">
@import "~bootstrap/dist/css/bootstrap.css";

#app {
  a {
    color: green;
  }
}
</style>
```