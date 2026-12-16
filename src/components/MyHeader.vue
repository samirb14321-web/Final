<template>


<div>
<h1> {{bookName}} </h1>
<h2> {{authorName}} </h2>
</div>


</template>

<script>
export default {
  name: 'MyHeader',

  props:{
    bookName: String,
    authorName: String
  }
};

</script>


<style scoped>

div {
    text-align: center;
    margin-bottom: 1em;
}
</style>