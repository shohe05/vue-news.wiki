```bash
npm install --save-dev node-sass style-loader sass-loader bootstrap@3
```


App.vue
```vue
<template>
    <a href="" class="btn btn-info">BUTOON</a>
</template>

<script>
export default {
  name: 'app'
}
</script>

<style>
@import "bootstrap/dist/css/bootstrap.css";
</style>

```